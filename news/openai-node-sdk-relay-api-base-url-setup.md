---
layout: default
title: "OpenAI Node.js / TypeScript SDK 怎么接入 OpenAI 兼容中转 API：baseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用官方 openai npm 包（Node.js / TypeScript）接 OpenAI 兼容中转 API：baseURL 与 OPENAI_BASE_URL 怎么填、Key 与模型怎么选、用 models.list 验证，以及 401 Invalid token、404 Invalid URL、Missing credentials 等报错排查。"
permalink: /news/openai-node-sdk-relay-api-base-url-setup/
date: 2026-12-06
---

> 更新日期：2026-12-06 · 一手来源：[OpenAI TypeScript SDK 官方参考文档](https://developers.openai.com/api/reference/typescript)

# OpenAI Node.js / TypeScript SDK 怎么接入 OpenAI 兼容中转 API：baseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办

如果你用官方 `openai` npm 包（openai-node）写 Node.js 或 TypeScript 程序，想改成调用 OpenAI 兼容的中转 API，只需要改两处：把 `baseURL` 指向中转地址，再把 `apiKey` 换成中转平台的 Key。代码里的 `client.responses.create`、`client.chat.completions.create` 等调用方式不用改。本文按 [OpenAI 官方 TypeScript SDK 参考文档](https://developers.openai.com/api/reference/typescript) 和 openai-node 仓库源码里的配置说明来写，以 OpenLux 为例，最后给出 401、404 等常见报错的排查方法。Python 项目请看 [OpenAI Python SDK 接入中转篇](https://a37836323.github.io/openlux-api-guides/news/openai-python-sdk-relay-api-base-url-setup/)。

## 适用版本和前提

官方参考文档写明的运行环境要求如下：

| 项目 | 官方要求 |
|---|---|
| TypeScript | 4.9 及以上 |
| Node.js | 支持 22 和 24 LTS，最低 Node.js 22（Node.js 20 已于 2026-04-30 停止支持） |
| 其他运行时 | Deno 1.28.0+、Bun 1.0+、Cloudflare Workers、Vercel Edge Runtime、Nitro 2.6+ |
| 浏览器 | 默认禁止，需显式设置 `dangerouslyAllowBrowser: true` |
| 安装 | `npm install openai`（Deno 用 `import OpenAI from 'npm:openai'`） |

开始前准备：

1. 在 OpenLux 控制台「令牌」页创建 Key：`https://www.openlux.ai/console/token`。
2. 记下 OpenAI 兼容接口的 Base URL：`https://api.openlux.ai/v1`（要带 `/v1`，原因见下一节）。
3. 模型名只用 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里在售的模型 ID，不要自己拼。

关于浏览器：官方文档说明默认禁用浏览器端调用，是为了避免把密钥暴露在前端代码里。中转平台的 Key 同样是密钥，建议只在服务端（Node.js 后端、Serverless 函数）调用，不要为了省事打开 `dangerouslyAllowBrowser`。

## 第一步：设置 baseURL 和 apiKey

openai-node 的客户端配置说明（[源码 `src/client.ts`](https://github.com/openai/openai-node/blob/master/src/client.ts)）写明：

- `apiKey` 默认读取环境变量 `OPENAI_API_KEY`；
- `baseURL` 用来覆盖默认接口地址，默认读取环境变量 `OPENAI_BASE_URL`，两者都没有时用 `https://api.openai.com/v1`。

SDK 会在 `baseURL` 后面直接拼 `/responses`、`/chat/completions`、`/models` 这类路径，所以 `baseURL` 要写到 `/v1` 为止。OpenLux 的 OpenAI 兼容接口实际路径是 `/v1/chat/completions`、`/v1/responses`、`/v1/models`，因此这里填 `https://api.openlux.ai/v1`。

**做法一：用环境变量（代码不改）**

```bash
export OPENAI_BASE_URL="https://api.openlux.ai/v1"
export OPENAI_API_KEY="你在 OpenLux 令牌页创建的 Key"
```

代码里直接 `new OpenAI()` 即可。

**做法二：在构造函数里写明**

```ts
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'https://api.openlux.ai/v1',
  apiKey: process.env['OPENLUX_API_KEY'],
});
```

注意：源码里环境变量只是 `baseURL` 的默认值，构造时显式传了 `baseURL`，就不会再读 `OPENAI_BASE_URL`。如果你改了环境变量却没生效，先搜一下项目里有没有写死的 `baseURL`。另外源码说明 `provider` 选项不能和 `baseURL` 同时用，`dataResidency`（区域端点）也与显式 `baseURL` 互斥，接中转时不要再设这两项。

## 第二步：用 /v1/models 验证地址和 Key

先别急着发对话请求，用列模型确认地址和 Key 都对。官方参考文档里的写法是遍历 `client.models.list()`：

```ts
import OpenAI from 'openai';

const client = new OpenAI(); // 读取 OPENAI_BASE_URL 和 OPENAI_API_KEY

for await (const model of await client.models.list()) {
  console.log(model.id);
}
```

把它存成 `check.mjs`，用 `node check.mjs` 运行。能打印出一串模型 ID，就说明 Base URL 和 Key 都正确；报 401 是 Key 的问题，报 404 多半是地址写错，按后面的报错表排查。

## 第三步：按模型选接口发请求

同一个 Key 下，不同模型支持的接口不一样。OpenLux 价格接口里每个模型都有 `supported_endpoint_types` 字段：`openai` 表示可以走 Chat Completions，`openai-response` 表示可以走 Responses。以发稿时（2026-12-05）价格接口里的几个模型为例：

| 模型 ID | supported_endpoint_types | Node SDK 里该用的方法 |
|---|---|---|
| gpt-6.2-astra | openai、openai-response | `chat.completions.create` 或 `responses.create` 都可以 |
| gpt-4.1-mini | openai | `chat.completions.create` |
| gpt-5.4 | openai-response | `responses.create` |
| claude-sonnet-5-5 | anthropic、openai | `chat.completions.create` |

在售模型和接口类型会变，写代码前以价格接口当时的返回为准。

Chat Completions 的最小请求（写法来自官方参考文档）：

```ts
const completion = await client.chat.completions.create({
  model: 'gpt-4.1-mini',
  messages: [{ role: 'user', content: '用一句话介绍你自己' }],
});
console.log(completion.choices[0].message.content);
```

Responses 的最小请求：

```ts
const response = await client.responses.create({
  model: 'gpt-6.2-astra',
  input: '用一句话介绍你自己',
});
console.log(response.output_text);
```

接入成功的判断标准：列模型能返回 ID；所选模型用对应方法能返回正文；控制台没有抛出 `APIError` 子类。

## 常见报错怎么查

官方文档说明，连不上接口或接口返回 4xx、5xx 时，SDK 会抛出 `APIError` 的子类，对应关系如下（表中「中转场景常见原因」一列是按 OpenLux 接入说明整理的排查方向）：

| HTTP 状态 | SDK 抛出的类 | 中转场景常见原因 |
|---|---|---|
| 400 | BadRequestError | 参数不被该模型或接口接受，看报错原文 |
| 401 | AuthenticationError | Key 错、过期或没传上；OpenLux 返回 `Invalid token (request id: ...)` |
| 403 | PermissionDeniedError | 没有权限，具体原因以报错原文为准 |
| 404 | NotFoundError | Base URL 多写或少写 `/v1`；或模型 ID 不存在 |
| 429 | RateLimitError | 触发限流，降低并发或稍后重试 |
| ≥500 | InternalServerError | 服务端或上游错误，SDK 会自动重试 |
| 无 | APIConnectionError | 网络、DNS、代理问题，连不上接口 |

**401 Invalid token**：确认 Key 是在 OpenLux「令牌」页创建的那串，复制时没带空格；如果用环境变量，确认运行 Node 的那个终端或服务里真的设置了 `OPENAI_API_KEY`。

**还没发请求就报 Missing credentials**：这是 SDK 在构造客户端时自己抛出的 `OpenAIError`，意思是既没传 `apiKey`，也没有 `OPENAI_API_KEY` 环境变量。常见于 `.env` 文件没被加载，或者变量名写成了别的名字。

**404 Invalid URL**：看报错里的请求路径。出现 `/v1/v1/...` 说明 `baseURL` 写成了 `https://api.openlux.ai/v1/v1` 之类，多了一层；`baseURL` 只写成 `https://api.openlux.ai` 则会少一层 `/v1`，请求到的不是网关的接口路径。改成 `https://api.openlux.ai/v1` 后重跑列模型验证。

**模型不支持该接口**：比如用 `chat.completions.create` 调只有 `openai-response` 的模型，会返回 400 或 404，以返回信息为准。按上一节的表换方法或换模型。

**排查时打开日志、记下请求 ID**：官方文档说明可以用环境变量 `OPENAI_LOG`（取值 `debug`、`info`、`warn`、`error`、`off`，默认 `warn`）或客户端选项 `logLevel` 打开日志；捕获到的 `APIError` 上有 `status`、`headers` 和 `requestID`。OpenLux 的 401 报错原文里也带 `request id`，找客服时把它一起发过去。

## 超时、重试和代理

- **重试**：官方文档写明，连接错误、408、409、429 和 ≥500 默认自动重试 2 次（短暂指数退避）。用 `maxRetries` 调整，可以在 `new OpenAI({ maxRetries: 0 })` 里全局设，也可以在单次请求的第二个参数里设。
- **超时**：默认 10 分钟。用 `timeout`（毫秒）调整，例如 `new OpenAI({ timeout: 20 * 1000 })`；超时会抛 `APIConnectionTimeoutError`，并且默认也会重试 2 次，所以实际等待时间可能比单次超时长。
- **代理**：Node.js 下官方示例是用 undici 的 `ProxyAgent`，通过 `fetchOptions: { dispatcher: proxyAgent }` 传入，并且要同时传入配套的 undici `fetch`；Bun 用 `fetchOptions: { proxy: '...' }`，Deno 用 `Deno.createHttpClient`。公司网络需要走代理才能出网时，按自己的运行时选对应写法。

## 小结

接 OpenAI 兼容中转，Node SDK 这边只需要：`baseURL` 写 `https://api.openlux.ai/v1`，`apiKey` 换成 OpenLux 令牌页的 Key，模型名从价格接口里挑，并按 `supported_endpoint_types` 选 Chat Completions 或 Responses。改完先跑一遍 `models.list()`，能列出模型再接业务代码。还没有 Key 的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-node-sdk-relay-api-base-url-setup&utm_content=footer)。

## 同专题文章

- [OpenAI API 流式输出 usage 是 null、拿不到 token 用量怎么办：Chat Completions 加 stream_options.include_usage，Responses 看 response.completed](https://a37836323.github.io/openlux-api-guides/news/openai-api-stream-usage-null-include-usage-fix/)
- [OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-python-sdk-relay-api-base-url-setup/)
- [OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求](https://a37836323.github.io/openlux-api-guides/news/openai-image-api-moderation-blocked-fix/)
- [OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-previous-response-not-found-fix/)
- [OpenAI Batch API 任务 failed、expired 或结果里报 batch_expired 怎么办：输入文件校验、24 小时窗口与错误文件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-batch-api-failed-expired-batch-expired-fix/)
- [OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API：set_default_openai_client、Base URL、Key 与模型设置，追踪报 401 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-relay-api-base-url-setup/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
