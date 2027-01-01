---
layout: default
title: "huggingface.js 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：endpointUrl、Key 与模型设置，报 401、404 怎么办"
description: "用 huggingface.js（@huggingface/inference 4.14.3）的 InferenceClient 接 OpenAI 兼容中转 API：endpointUrl、令牌、model 怎么填，/v1 拼接规则，503 默认立刻无限重发怎么关，服务端报错原文在哪看，以及 401、404 的排查。"
permalink: /news/huggingface-js-inferenceclient-relay-api-endpointurl-setup/
date: 2026-12-29
---

> 更新日期：2026-12-29 · 一手来源：[Hugging Face huggingface.js 文档](https://huggingface.co/docs/huggingface.js/inference/README)

# huggingface.js 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：endpointUrl、Key 与模型设置，报 401、404 怎么办

在 Node.js 或 TypeScript 项目里用 `@huggingface/inference` 调中转平台上的 GPT、Claude、Gemini，要填三样东西：构造函数的第一个参数写中转平台的令牌，`endpointUrl` 写中转地址（OpenLux 是 `https://api.openlux.ai/v1`），每次调用时用 `model` 写平台在售的模型 ID。然后用 `chatCompletion` 或 `chatCompletionStream` 发请求。

接之前先知道两件事：**遇到 503 时，这个库默认会不停地立刻重发，没有间隔也没有次数上限**，建议关掉；**非流式调用出错时，错误信息里看不到服务端原文**，要去 `err.httpResponse.body` 里读。下面都有写法。

本文依据 Hugging Face 官方的 [huggingface.js Inference 文档](https://huggingface.co/docs/huggingface.js/inference/README)，以及 4.14.3 版源码中的[请求与重试](https://github.com/huggingface/huggingface.js/blob/inference-v4.14.3/packages/inference/src/utils/request.ts)和[地址拼接](https://github.com/huggingface/huggingface.js/blob/inference-v4.14.3/packages/inference/src/providers/hf-inference.ts)两个文件。4.14.3 是 2026-12-29 核对时 npm 上的最新版，其他版本的细节可能不同。文中的请求行为是用本地模拟服务核对的；对 OpenLux 只发过无效令牌的请求，没有用真实令牌跑通对话。

## 先看结论：三个设置怎么填

官方文档写明，`InferenceClient` 可以对任何兼容 OpenAI REST API 的地址做对话补全。

| 设置 | 写在哪里 | 对接 OpenLux 填什么 | 注意 |
|---|---|---|---|
| 令牌 | `new InferenceClient(令牌, ...)` 第一个参数 | OpenLux 控制台「令牌」页创建的令牌 | 不传也不报错，请求会不带鉴权头发出去 |
| 地址 | 第二个参数里的 `endpointUrl` | `https://api.openlux.ai/v1` | 不叫 `baseURL`，也不叫 `base_url` |
| 模型 | `chatCompletion` 参数里的 `model` | 价格接口里在售、支持 `openai` 接口的模型 ID | 必须写，漏写时库不会提醒 |

`provider` 不要填。它和 `endpointUrl` 同时出现时，库会直接报错，请求发不出去。

## 准备：安装、令牌和模型 ID

1. **Node.js 版本**：包里声明需要 Node.js 18 或更高。
2. **安装**：`npm install @huggingface/inference`，用 pnpm 或 yarn 也可以。
3. **令牌**：在 `https://www.openlux.ai/console/token` 创建，放进环境变量，不要写进代码。
4. **模型**：从价格接口 `https://www.openlux.ai/api/pricing_new` 里选，`supported_endpoint_types` 要包含 `openai`。

2026-12-29 价格接口里符合条件的几个例子，以价格页实时显示为准：

| 模型 ID | 价格接口标注的接口 |
|---|---|
| `gpt-6-luna` | openai、openai-response |
| `claude-sonnet-5-6` | anthropic、openai |
| `gemini-4-carbon` | gemini、openai |
| `qwen4-max` | openai |

这里要填中转平台的模型 ID，不是 Hugging Face Hub 上 `组织名/模型名` 那种仓库名。

## 配置步骤：最小可用代码

先设环境变量（macOS / Linux）：

```bash
export OPENLUX_API_KEY="你的 OpenLux 令牌"
```

把下面的代码存成 `chat.mjs`，用 `node chat.mjs` 运行：

```js
import { InferenceClient } from "@huggingface/inference";

const apiKey = process.env.OPENLUX_API_KEY;
if (!apiKey) throw new Error("没有读到 OPENLUX_API_KEY");

const client = new InferenceClient(apiKey, {
  endpointUrl: "https://api.openlux.ai/v1",
  retry_on_error: false,
});

const out = await client.chatCompletion(
  {
    model: "gpt-6-luna",
    messages: [{ role: "user", content: "用一句话介绍你自己。" }],
  },
  { signal: AbortSignal.timeout(120_000) },
);
console.log(out.choices[0].message.content);
```

- **开头的检查不要省**。这个库不会自己去读环境变量；变量没设置时，它会发出一个没有鉴权头的请求，你看到的只是 401。
- **`retry_on_error: false`** 用来关掉 503 自动重发，原因见后文。
- **`AbortSignal.timeout(120_000)`** 是 120 秒超时，按你的任务长度调整。

流式输出用 `chatCompletionStream`，沿用上面的 `client`：

```js
const stream = client.chatCompletionStream({
  model: "gpt-6-luna",
  messages: [{ role: "user", content: "从 1 数到 10" }],
});
for await (const chunk of stream) {
  if (chunk.choices?.length) {
    process.stdout.write(chunk.choices[0].delta.content ?? "");
  }
}
```

官方示例也会先判断 `choices` 是否为空。再加上 `?? ""`，可以避免没有正文的数据块打印出 `undefined`。

## endpointUrl 带不带 /v1 都行，但不要写两遍

4.14.3 会先去掉地址末尾的斜杠，再按下面的规则补全：

| 你填的 endpointUrl | 实际请求路径 | 结果 |
|---|---|---|
| `https://api.openlux.ai/v1` | `/v1/chat/completions` | 正确，推荐这样写 |
| `https://api.openlux.ai` | `/v1/chat/completions` | 正确，缺的 `/v1` 会自动补上 |
| `https://api.openlux.ai/v1/chat/completions` | `/v1/chat/completions` | 正确，不会重复拼接 |
| `https://api.openlux.ai/v1/v1` | `/v1/v1/chat/completions` | 404 `Invalid URL` |

推荐带 `/v1`，这样同一个地址也能直接给 OpenAI 的 Node.js SDK 用。

## 坑一：503 默认会立刻无限重发

官方文档的说明是，默认会一直等到模型加载好，不想要这个行为就传 `retry_on_error: false`。这是为 Hugging Face 自己的 Inference Endpoints 设计的：那里的端点可能缩容到零，启动时会先返回 503。

接中转平台时，503 多半表示服务暂时不可用，这个默认行为就不合适了。4.14.3 的源码在收到 503 后会马上再发同一个请求，中间不等待，也不计次数。我们让本地模拟服务连续返回 200 次 503，它在不到 0.2 秒里全部重发了一遍。流式调用也是这样。

建议关掉它，自己写带间隔和上限的重试：

```js
import { InferenceClientProviderApiError } from "@huggingface/inference";

async function chatWithRetry(body, maxRetries = 3) {
  for (let i = 0; ; i++) {
    try {
      return await client.chatCompletion(body, { signal: AbortSignal.timeout(120_000) });
    } catch (err) {
      if (!(err instanceof InferenceClientProviderApiError)) throw err;
      const { status, body: detail } = err.httpResponse;
      console.error(status, JSON.stringify(detail));
      if (![429, 500, 502, 503, 504].includes(status) || i >= maxRetries) throw err;
      await new Promise((resolve) => setTimeout(resolve, 1000 * 2 ** i + Math.random() * 500));
    }
  }
}
```

401、404 这类错误重发也没用，函数会直接抛出。除 503 外，其他状态码这个库本来就不会自动重试。

## 坑二：错误信息太笼统，原文在 httpResponse 里

非流式调用遇到 OpenAI 格式的错误时，不管是 401、404 还是 429，`err.message` 都是同一句话：

```text
Failed to perform inference: an HTTP error occurred when requesting the provider.
```

真正的原因要看这两个字段：

- `err.httpResponse.status`：状态码。
- `err.httpResponse.body`：服务端返回的原文，例如 `Invalid token (request id: ...)`。

流式调用不同，它会把服务端原文直接拼进 `err.message`。

记日志时还要注意：`err.httpRequest` 里的令牌已被库替换成 `[redacted]`，但请求正文还在，里面有完整的对话内容。线上环境不要把整个 `err` 原样写进日志，只记状态码和 `httpResponse.body` 就够排查了。

## 坑三：向量等其他方法不能照搬

官方文档说的兼容范围是对话补全。同一个 `client` 上的 `featureExtraction`（向量）不会请求 `/v1/embeddings`，它会把内容直接发到你填的 `endpointUrl` 本身，请求里也不带模型名，所以会得到 404 `Invalid URL (POST /v1)`。

要用中转平台的嵌入模型，请换成 OpenAI 的 Node.js SDK，设置方法见 [OpenAI Node.js SDK 接入中转 API](https://a37836323.github.io/openlux-api-guides/news/openai-node-sdk-relay-api-base-url-setup/)。

## 验证：先列模型，再发一条请求

第一步，用同一个令牌请求模型列表：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $OPENLUX_API_KEY"
```

返回里能看到模型 ID，说明地址和令牌都对。第二步，运行上面的 `chat.mjs`。成功的标准是终端打印出模型的回答，没有抛出异常。两步都通过后，再加流式、工具调用等功能，一次只加一项。

## 常见报错对照

| 现象 | 原因 | 改法 |
|---|---|---|
| 状态码 401，原文 `Invalid token (request id: ...)` | 令牌写错，或填成了 Hugging Face 的 `hf_` 令牌 | 换成 OpenLux 令牌 |
| 状态码 401，令牌确认没错 | 环境变量没读到，请求没带鉴权头 | 按最小代码在启动时检查变量 |
| 404 `Invalid URL (POST /v1/v1/chat/completions)` | `/v1` 写了两遍 | 改成 `https://api.openlux.ai/v1` |
| 404 `Invalid URL (POST /v1)` | 用了 `featureExtraction` 等非对话方法 | 见「坑三」 |
| 提示模型不存在，模型名是一串网址 | 调用时漏了 `model`，库把 `endpointUrl` 当成模型名发了出去 | 在 `chatCompletion` 里写上模型 ID |
| `Specifying both endpointUrl and provider is not supported.` | 同时传了 `provider` | 删掉 `provider` |
| `Cannot select auto-router when using non-Hugging Face API key.` | `endpointUrl` 是空的，库改走 Hugging Face 的路由 | 检查 `endpointUrl` 的变量名和拼写 |
| `server does not support event stream content type` | 流式请求收到的不是事件流 | 先用非流式确认地址和模型，再开流式 |
| `TimeoutError: The operation was aborted due to timeout` | 超过了 `AbortSignal.timeout` 的时间 | 调大时间，长输出改用流式 |

## 两个常见问题

**能在浏览器里直接用吗？** 不建议。写进前端代码的令牌，访问者都能看到。官方文档的建议是架一个代理服务器来保存令牌，前端只请求你自己的后端。

**`max_completion_tokens`、`response_format` 能传吗？** 能发出去。4.14.3 会把 `chatCompletion` 里的这些字段原样放进请求正文，不会改写。模型是否接受，要看所选模型的说明。Python 版的 `huggingface_hub` 在这一点上不同，它会改写 `json_schema`，见 [huggingface_hub 接入中转 API](https://a37836323.github.io/openlux-api-guides/news/huggingface-hub-inferenceclient-relay-api-base-url-setup/)。

## 开通 OpenLux

需要一个 OpenAI 兼容的中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=huggingface-js-inferenceclient-relay-api-endpointurl-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [Mistral Vibe CLI 怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 api_base、api_style 与 Key 设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/mistral-vibe-cli-relay-api-config-toml-setup/)
- [LangChain ChatGoogleGenerativeAI 怎么接入 Gemini 中转 API：base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchain-chatgooglegenerativeai-gemini-relay-api-base-url-setup/)
- [huggingface_hub 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：base_url、api_key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/huggingface-hub-inferenceclient-relay-api-base-url-setup/)
- [LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langsmith-playground-relay-api-openai-compatible-endpoint-setup/)
- [Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/deepagents-code-dcode-relay-api-config-toml-setup/)
- [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
