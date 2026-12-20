---
layout: default
title: "LangChain.js ChatAnthropic 怎么接入 Claude 中转 API：anthropicApiUrl、ANTHROPIC_API_URL、Key 与模型设置，报 401、404 怎么办"
description: "LangChain.js 的 ChatAnthropic 接入 Claude 中转 API：anthropicApiUrl、clientOptions.baseURL、ANTHROPIC_API_URL 与 ANTHROPIC_BASE_URL 的取值顺序，Base URL 不带 /v1，Key 与模型设置、验证方法和 401、404 等报错对照。"
permalink: /news/langchainjs-chatanthropic-relay-api-baseurl-setup/
date: 2026-12-09
---

> 更新日期：2026-12-09 · 一手来源：[LangChain 官方文档](https://docs.langchain.com/oss/javascript/integrations/chat/anthropic)

# LangChain.js ChatAnthropic 怎么接入 Claude 中转 API：anthropicApiUrl、ANTHROPIC_API_URL、Key 与模型设置，报 401、404 怎么办

在 Node.js / TypeScript 里用 `@langchain/anthropic` 的 `ChatAnthropic` 调 Claude 中转，只要改两样：**Base URL 填 `https://api.openlux.ai`（不带 `/v1`）**，**Key 换成中转令牌**。地址可以在构造参数里传 `anthropicApiUrl`，也可以写在 `clientOptions.baseURL`，或者放进环境变量 `ANTHROPIC_API_URL` / `ANTHROPIC_BASE_URL`；几处同时存在时按这个顺序取第一个。

本文依据 LangChain 官方的 [ChatAnthropic（JavaScript）集成文档](https://docs.langchain.com/oss/javascript/integrations/chat/anthropic) 和官方仓库里 `ChatAnthropic` 的[构造函数源码](https://github.com/langchain-ai/langchainjs/blob/main/libs/providers/langchain-anthropic/src/chat_models.ts) 整理，适用于 JS 版 `@langchain/anthropic`。Python 版看 [LangChain ChatAnthropic 接中转](https://a37836323.github.io/openlux-api-guides/news/langchain-chatanthropic-relay-api-base-url-setup/)；想走 OpenAI 兼容协议、用 `ChatOpenAI` 的，看 [LangChain.js ChatOpenAI 接中转](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatopenai-relay-api-baseurl-setup/)。

## 前提和适用范围

- 安装：官方集成页写的是 `npm install @langchain/anthropic @langchain/core`（yarn、pnpm 同理）。
- Key：在 OpenLux 控制台「令牌」页创建（`https://www.openlux.ai/console/token`）。
- 协议：`ChatAnthropic` 底层用的是官方 `@anthropic-ai/sdk` 客户端，走 Anthropic Messages 协议，请求路径是 `/v1/messages`。
- 模型：只填价格接口（`https://www.openlux.ai/api/pricing_new`）里 `supported_endpoint_types` 含 `anthropic` 的模型 ID。12 月 9 日查询时，Claude 系列都带 `anthropic`，例如 `claude-sonnet-4-6`、`claude-haiku-4-5-20251001`、`claude-opus-4-8`、`claude-sonnet-5-5`。在售列表会变，以价格页为准。

## ChatAnthropic 里和地址、Key 有关的参数

官方集成页只演示了 `ANTHROPIC_API_KEY` 和 `clientOptions`，没有专门讲自定义地址。下表的取值顺序来自官方仓库 `chat_models.ts` 的构造函数（12 月初 main 分支，包版本 1.6.7）：

| 参数 / 变量 | 作用 | 取值顺序 | 接中转填什么 |
|---|---|---|---|
| `anthropicApiUrl` | 请求地址（源码注释「Anthropic API URL」） | 第 1 位 | `https://api.openlux.ai` |
| `clientOptions.baseURL` | 传给底层 Anthropic 客户端的地址 | 第 2 位 | 同上，二选一即可 |
| `ANTHROPIC_API_URL` | 环境变量 | 第 3 位 | 同上 |
| `ANTHROPIC_BASE_URL` | 环境变量 | 第 4 位 | 同上 |
| `apiKey` / `anthropicApiKey` | Key，`apiKey` 优先 | 都没传时读 `ANTHROPIC_API_KEY` | OpenLux 令牌 |
| `maxRetries` | 重试次数，官方示例写 2 | — | 按需 |
| `clientOptions.defaultHeaders` | 每次请求都带的请求头 | — | 一般不用填 |

为什么不带 `/v1`：`ChatAnthropic` 把这个地址原样交给官方 Anthropic 客户端，`/v1/messages` 由客户端自己拼在后面。Anthropic 官方默认地址也是根地址 `https://api.anthropic.com`，换成 `https://api.openlux.ai` 即可。多写 `/v1` 会变成 `/v1/v1/messages`，网关返回 404。

还有一处容易踩：源码里，上面四处地址**都没设**时，如果环境变量 `LANGSMITH_GATEWAY` 是 `true` 或一个网址，请求会改发到 LangSmith 网关。接 OpenLux 时把地址明确填好就不会走到这一步。

## 配置步骤

### 方式一：在构造参数里直接传

```ts
import { ChatAnthropic } from "@langchain/anthropic";

const llm = new ChatAnthropic({
  model: "claude-sonnet-4-6",
  anthropicApiUrl: "https://api.openlux.ai",
  apiKey: process.env.OPENLUX_API_KEY,
  maxRetries: 2,
});

const res = await llm.invoke("用一句话介绍你自己");
console.log(res.content);
```

构造参数里的地址优先级最高，排查时最省事。令牌建议从环境变量读，不要写死在代码里提交到仓库。

### 方式二：写在 clientOptions 里

```ts
const llm = new ChatAnthropic({
  model: "claude-sonnet-4-6",
  clientOptions: { baseURL: "https://api.openlux.ai" },
});
```

`clientOptions` 是官方集成页用来加自定义请求头的那个参数，里面的选项会交给底层 Anthropic 客户端。已经在这里放了 `defaultHeaders` 的项目，顺手把 `baseURL` 也写进来即可。注意它排在 `anthropicApiUrl` 后面，两处都写时以 `anthropicApiUrl` 为准。

### 方式三：只用环境变量

```bash
export ANTHROPIC_BASE_URL="https://api.openlux.ai"
export ANTHROPIC_API_KEY="你的 OpenLux 令牌"
```

代码里只写 `new ChatAnthropic({ model: "claude-sonnet-4-6" })`。`ANTHROPIC_API_URL` 比 `ANTHROPIC_BASE_URL` 优先，如果机器或 `.env` 里还留着一个指向别处的 `ANTHROPIC_API_URL`，改 `ANTHROPIC_BASE_URL` 不会生效。先用 `env | grep ANTHROPIC` 看一眼。

## 怎么验证配好了

1. **先单独验地址和 Key**：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

能返回模型列表，并且里面有你要用的模型 ID，说明令牌有效、地址可达。返回 401 就先换令牌，不用改代码。

2. **再跑最小调用**：执行方式一的代码。打印出回复，并且 `res.usage_metadata` 里有 `input_tokens`、`output_tokens`（官方集成页的调用示例输出里就有这一项），就算接通了。

## 常见报错对照

| 现象 | 原因 | 改法 |
|---|---|---|
| 构造时直接抛 `Anthropic API key not found` | `apiKey`、`anthropicApiKey`、`ANTHROPIC_API_KEY` 都没有值（源码里的检查） | 传 `apiKey`，或确认环境变量在 Node 进程里真的读得到 |
| 401 `Invalid token (request id: ...)` | 令牌错了，或环境变量里还是旧的官方 Key | 换成 OpenLux 令牌，再用 `/v1/models` 验证 |
| 404 `Invalid URL (POST /v1/v1/messages)` | 地址多写了 `/v1` | 只填 `https://api.openlux.ai` |
| 改了 `ANTHROPIC_BASE_URL`，请求还是发到别处 | 构造参数、`clientOptions.baseURL` 或 `ANTHROPIC_API_URL` 里有别的地址，它们优先 | 按上表顺序逐处检查，或直接在构造参数里传 `anthropicApiUrl` |
| 400，报错指向 `temperature`、`topP` 或 `topK` | 官方集成页写明：`claude-opus-5`、`claude-fable-5`、`claude-opus-4-8`、`claude-opus-4-7`、`claude-sonnet-5` 拒绝非默认采样参数 | 删掉这几个参数（官方建议删掉，不要去调数值），用提示词控制风格 |
| 提示模型不存在或不可用 | 模型 ID 写错、已下架，或该模型不支持 `anthropic` 接口 | 对照价格页的模型 ID 和 `supported_endpoint_types` |

## 缓存、工具这些写法要不要改

提示缓存（`cache_control`）、工具调用（`.bindTools([...])`）、自定义请求头这些都按官方集成页的写法传，接中转时这部分代码不用改，只换地址和 Key。官方集成页还提到几项有版本要求的功能，例如对话中途改系统消息要 `@langchain/anthropic>=1.5.11`，中途改工具要 `>=1.5.12`，用到时先升级包。这些参数会随请求原样发给中转；本文没有逐项验证每个功能，某个功能能不能用，以实际返回为准。

官方集成页里的 `createClient`（自己构造 Anthropic 客户端，例如云厂商托管的 Claude）是给其他托管平台用的，接 OpenLux 用不到，用上面三种方式之一即可。

## ChatAnthropic 和 ChatOpenAI 怎么选

OpenLux 上的 Claude 模型同时标了 `anthropic` 和 `openai` 两种接口。用 `ChatAnthropic` 走原生 Messages 协议，官方集成页里 Anthropic 专有的写法（`cache_control`、工具缓存、上下文管理）可以直接照搬。用 `ChatOpenAI` 走 OpenAI 兼容接口，适合项目里已经统一用 OpenAI 写法、要在多家模型之间切换的情况。两条路的地址不同：`ChatAnthropic` 填 `https://api.openlux.ai`，`ChatOpenAI` 填 `https://api.openlux.ai/v1`。

还没有 OpenLux 令牌的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=langchainjs-chatanthropic-relay-api-baseurl-setup&utm_content=footer)，再到控制台「令牌」页创建 Key。

## 同专题文章

- [GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-sdk-byok-relay-api-provider-setup/)
- [GitHub Desktop 的 Copilot 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Format、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-desktop-copilot-relay-api-provider-setup/)
- [Qwen Code 怎么接入 OpenAI 兼容中转 API：settings.json 的 modelProviders、baseUrl、envKey 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/qwen-code-relay-api-model-providers-setup/)
- [LangChain.js 怎么接入 OpenAI 兼容中转 API：ChatOpenAI 的 configuration.baseURL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatopenai-relay-api-baseurl-setup/)
- [Qwen4 工具调用不生效：如何用 vLLM 部署 Qwen4-35B-A3B 的 OpenAI 兼容 API 并设置 `reasoning_effort`？](https://a37836323.github.io/openlux-api-guides/news/qwen4-vllm-tool-calling-reasoning/)
- [Jetson Orin Nano 8GB 跑 π0.5 内存不足：如何改用 Ash 在 TensorRT 部署？](https://a37836323.github.io/openlux-api-guides/news/jetson-orin-nano-8gb-pi05-out-of-memory-ash/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
