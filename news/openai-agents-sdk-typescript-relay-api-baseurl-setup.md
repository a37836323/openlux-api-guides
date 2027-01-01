---
layout: default
title: "OpenAI Agents SDK TypeScript 版怎么接入 OpenAI 兼容 / Claude 中转 API：baseURL、setOpenAIAPI、Key 与模型设置，报 401、404 怎么办"
description: "TypeScript / JavaScript 版 OpenAI Agents SDK（@openai/agents）接入 OpenAI 兼容中转 API 的步骤：OPENAI_BASE_URL、setDefaultOpenAIClient、setOpenAIAPI 切换 Chat Completions、GPT 与 Claude 混用、关闭追踪，以及 401、404 和漏写 /v1 的排查。"
permalink: /news/openai-agents-sdk-typescript-relay-api-baseurl-setup/
date: 2026-12-31
---

> 更新日期：2026-12-31 · 一手来源：[OpenAI 官方文档](https://developers.openai.com/api/docs/guides/agents/models)

# OpenAI Agents SDK TypeScript 版怎么接入 OpenAI 兼容 / Claude 中转 API：baseURL、setOpenAIAPI、Key 与模型设置，报 401、404 怎么办

用 TypeScript / JavaScript 版 OpenAI Agents SDK（npm 包 `@openai/agents`）接中转 API，要处理四件事：Base URL 指到中转地址（带 `/v1`）；Key 换成中转平台的令牌；用 Claude、Qwen 这类只有 Chat Completions 接口的模型时，把 SDK 默认的 Responses 接口切掉；最后处理追踪（Tracing），否则中转令牌会被拿去往 OpenAI 上传追踪数据，日志里出现 401。

本文依据 OpenAI 官方的 [Models and providers](https://developers.openai.com/api/docs/guides/agents/models) 页，以及它让读者去查的 TypeScript SDK 文档：[Models](https://openai.github.io/openai-agents-js/guides/models/)、[Configuration](https://openai.github.io/openai-agents-js/guides/config/)、[Tracing](https://openai.github.io/openai-agents-js/guides/tracing/)。请求路径和报错另用 `@openai/agents` 0.25.0 在本地模拟服务上核对过，没有调用真实模型。Python 版的写法不同，见[《OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API》](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-relay-api-base-url-setup/)。

## 先看结论：四处设置对照

| 要改的地方 | TypeScript 版写法 | 填什么 |
|---|---|---|
| Base URL | 环境变量 `OPENAI_BASE_URL`，或 `new OpenAI({ baseURL })`、`new OpenAIProvider({ baseURL })` | `https://api.openlux.ai/v1` |
| Key | 环境变量 `OPENAI_API_KEY`，或上面两种写法里的 `apiKey` | OpenLux 控制台「令牌」页创建的令牌 |
| 接口 | 默认 Responses；`setOpenAIAPI('chat_completions')` 或 `useResponses: false` 切换 | 看模型支持哪种接口 |
| 追踪 | `OPENAI_AGENTS_DISABLE_TRACING=1` 或 `setTracingDisabled(true)` | 没有 OpenAI 平台 Key 就关掉 |

SDK 会在 Base URL 后面直接拼 `/responses` 或 `/chat/completions`，所以 `/v1` 要写，而且只写一次。多写和漏写的报错完全不同，见后面的报错对照表。

## 准备：Node 版本、安装、令牌和模型

1. 运行环境：[官方排错页](https://openai.github.io/openai-agents-js/guides/troubleshooting/)写明支持 Node.js 22 及以上、Deno 2.35 及以上、Bun 1.2.5 及以上。
2. 安装：`npm install @openai/agents zod openai`。前两个是官方 Quickstart 的写法，SDK 要求 Zod v4；`openai` 是因为方法二要直接引用它，官方要求自己传入的客户端用 `openai` 7.2 或更新版本。
3. 令牌：在 `https://www.openlux.ai/console/token` 创建，只放服务器端的环境变量，不要写进前端代码。
4. 模型：只填 OpenLux 价格页在售的模型 ID，并看它支持的接口类型。

下表是 2026-12-31 价格接口里的例子，以价格页实时显示为准：

| 模型 ID | 支持的接口 | 在 Agents SDK 里 |
|---|---|---|
| `gpt-5.6-luna`、`gpt-6.2-sol` | openai、openai-response | 用默认的 Responses |
| `gpt-5.4` | 只有 openai-response | 不能切成 Chat Completions |
| `claude-sonnet-5-6`、`claude-opus-5-6` | anthropic、openai | 必须切成 Chat Completions |
| `qwen3.8-max` | 只有 openai | 必须切成 Chat Completions |

官方文档说明，智能体、Runner 和 `OPENAI_DEFAULT_MODEL` 都没指定模型时，SDK 默认用 `gpt-5.6-luna`。官方也建议不要依赖这个默认值，自己写明模型。

## 方法一：只用环境变量（全部用 GPT 模型时最省事）

```bash
export OPENAI_BASE_URL="https://api.openlux.ai/v1"
export OPENAI_API_KEY="你的 OpenLux 令牌"
export OPENAI_AGENTS_DISABLE_TRACING=1
```

新建 `index.mjs`：

```javascript
import { Agent, run } from '@openai/agents';

const agent = new Agent({
  name: 'Assistant',
  instructions: '用中文简洁回答。',
  model: 'gpt-5.6-luna',
});

const result = await run(agent, '用一句话介绍你自己。');
console.log(result.finalOutput);
```

用 `node index.mjs` 运行，请求会发到 `https://api.openlux.ai/v1/responses`。如果整个程序只用 Claude 或 Qwen，就把 `model` 换成对应 ID，并从 `@openai/agents` 引入 `setOpenAIAPI`，在第一次 `run` 之前调用 `setOpenAIAPI('chat_completions')`。

## 方法二：setDefaultOpenAIClient 全局换客户端

已有项目里 `OPENAI_API_KEY` 还要留给 OpenAI 官方用时，给中转令牌单独起一个变量名，再把客户端交给 SDK：

```javascript
import OpenAI from 'openai';
import { Agent, run, setDefaultOpenAIClient, setOpenAIAPI, setTracingDisabled } from '@openai/agents';

setDefaultOpenAIClient(new OpenAI({
  baseURL: 'https://api.openlux.ai/v1',
  apiKey: process.env.OPENLUX_API_KEY,
}));
setOpenAIAPI('chat_completions'); // 只用 GPT 模型时删掉这一行
setTracingDisabled(true);

const agent = new Agent({
  name: 'Writer',
  instructions: '用中文写作。',
  model: 'claude-sonnet-5-6',
});

const result = await run(agent, '写一句产品介绍。');
console.log(result.finalOutput);
```

这三个 `set` 函数是整个进程生效的，放在程序启动处，早于第一次 `run`。

## 方法三：GPT 走 Responses、Claude 走 Chat Completions

`setOpenAIAPI` 是全局开关，一个流程里两类模型都有时不要用它。官方文档说明 `Agent` 的 `model` 可以直接传模型实例，SDK 会原样使用，因此只给 Claude 那个智能体传 `OpenAIChatCompletionsModel`：

```javascript
import OpenAI from 'openai';
import { Agent, OpenAIChatCompletionsModel, OpenAIProvider, Runner } from '@openai/agents';

const client = new OpenAI({
  baseURL: 'https://api.openlux.ai/v1',
  apiKey: process.env.OPENLUX_API_KEY,
});

const planner = new Agent({
  name: 'Planner',
  instructions: '列出三条要点。',
  model: 'gpt-5.6-luna',
});
const writer = new Agent({
  name: 'Writer',
  instructions: '把要点写成一段话。',
  model: new OpenAIChatCompletionsModel(client, 'claude-sonnet-5-6'),
});

const runner = new Runner({
  modelProvider: new OpenAIProvider({ openAIClient: client, useResponses: true }),
  tracingDisabled: true,
});

const plan = await runner.run(planner, '介绍 API 网关的用途。');
const article = await runner.run(writer, plan.finalOutput);
console.log(article.finalOutput);
```

这样设置只作用于这个 `Runner`，不影响进程里其他直连 OpenAI 的智能体。`OpenAIProvider` 传了 `openAIClient`，就不能再传 `apiKey` 或 `baseURL`，否则直接报 `Cannot provide both baseURL and openAIClient`。

例子里前一步只把文字结果交给后一步。如果改用 handoff 在不同提供方的模型之间交接整段对话，官方提醒要先确认接手的模型能处理已有的历史和工具。

## 追踪为什么会报 401

官方 Tracing 页写明，在 Node.js、Deno、Bun 里追踪默认开启；Configuration 页写明，上传默认用 `OPENAI_API_KEY`。改了 `OPENAI_BASE_URL` 也不会改变追踪的上传地址，它仍然发往 OpenAI，所以中转令牌会被拒绝，日志显示：

```text
[non-fatal] Tracing client error 401. Response data is redacted.
```

它带着 `[non-fatal]`，不影响模型回答，和模型请求本身的 401 不是一回事。处理办法任选一种：

- 不需要追踪：设 `OPENAI_AGENTS_DISABLE_TRACING=1`，或调用 `setTracingDisabled(true)`，或在单个 `Runner` 上设 `tracingDisabled: true`。
- 需要在 OpenAI 后台看追踪：用 `setTracingExportApiKey()` 单独传一个 OpenAI 平台的 Key。运行内容会上传到 OpenAI，先确认数据是否允许这样处理。

## 验证：先查模型列表，再跑最小例子

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer 你的令牌"
```

能列出模型，说明地址和令牌都对。然后运行上面的最小例子，终端打印出回答、没有 401 或 404，就算接通。工具调用、结构化输出、流式输出再逐项验证，不要一次全加上。

## 常见报错对照

| 现象 | 原因 | 改法 |
|---|---|---|
| `Missing credentials. Please pass an apiKey...` | 运行程序的进程里没有 Key | 检查环境变量名，或给客户端传 `apiKey` |
| 401 `Invalid token (request id: ...)` | 令牌错误，或仍在用 OpenAI 官方 Key | 换成 OpenLux 令牌，先用 `/v1/models` 验证 |
| 404 `Invalid URL (POST /v1/v1/responses)` | Base URL 多写了一次 `/v1` | 改成 `https://api.openlux.ai/v1` |
| `Chat Completions response has no choices.`，或 `Cannot use 'in' operator to search for 'object' in <!DOCTYPE html>...` | Base URL 漏了 `/v1`：OpenLux 对这种地址返回 200 和一个网页，不是 404，SDK 把网页当成了模型响应 | 补上 `/v1` |
| 只有 Claude、Qwen 调用失败 | 请求走了默认的 Responses | 按方法二或方法三切成 Chat Completions |
| `Tracing client error 401` | 追踪拿中转令牌上传到 OpenAI | 关闭追踪，或单独设追踪 Key |

想看 SDK 实际在做什么，可以加 `DEBUG=openai-agents*` 再运行。官方说明日志默认不包含模型和工具数据。

## 切成 Chat Completions 后哪些功能不能用

- 网页搜索、文件检索、代码执行等托管工具，官方归在「Hosted tools (OpenAI Responses API)」下，在 OpenAI 服务器上运行。用 Claude、Qwen 时，SDK 会直接报 `Hosted tools are not supported with the ChatCompletions API`，改用 `tool()` 自己写函数工具。
- 工具检索 `toolSearchTool()`、`toolNamespace()` 和 `deferLoading: true` 只能走 Responses，Chat Completions 会拒绝。
- `previousResponseId`、`conversationId` 默认只给警告然后忽略，看起来像模型忘了上文。给 `OpenAIProvider` 加 `strictFeatureValidation: true` 可以让它直接报错。多轮对话改为把 `result.history` 传回下一次 `run`。
- `OpenAIConversationsSession` 依赖 OpenAI 的 Conversations 接口，OpenLux 没有这个地址（`/v1/conversations` 返回 404 Invalid URL），无论用哪类模型都不要用它，本地开发可用 `MemorySession`。

## 开通 OpenLux

需要同时提供 Responses 和 Chat Completions 接口的中转地址，可以在这里[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-agents-sdk-typescript-relay-api-baseurl-setup&utm_content=footer)，在控制台创建令牌后按上面的步骤填入。

## 同专题文章

- [Responses API 报 400「Invalid value: 'text'. Supported values are: 'input_text'…」「Missing required parameter: 'tools[0].name'」怎么办：Chat 写法逐项改](https://a37836323.github.io/openlux-api-guides/news/openai-responses-invalid-value-text-input-text-tools-name-fix/)
- [OpenAI 推理摘要拿不到怎么办：summary 是空数组、报 400「must be verified to generate reasoning summaries」逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-reasoning-summary-empty-not-verified-fix/)
- [Responses API 报 400「was provided without its required 'reasoning' item」怎么办：推理项丢失、历史截断、流式中断逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-item-without-required-reasoning-item-fix/)
- [OpenAI file_search 检索不到内容、向量库文件卡在 in_progress 或 failed 怎么办：状态、last_error、过滤条件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-file-search-vector-store-in-progress-failed-no-results-fix/)
- [OpenAI Code Interpreter 报 400「Container is expired.」、cfile_ 文件下载不到怎么办：20 分钟过期、重建容器与及时取回文件](https://a37836323.github.io/openlux-api-guides/news/openai-code-interpreter-container-expired-cfile-download-fix/)
- [OpenAI Webhook 验签失败、报 InvalidWebhookSignatureError 怎么办：原始请求体、签名密钥与时间戳逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-webhook-invalid-signature-error-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
