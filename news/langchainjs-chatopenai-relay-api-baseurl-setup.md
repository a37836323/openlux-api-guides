---
layout: default
title: "LangChain.js 怎么接入 OpenAI 兼容中转 API：ChatOpenAI 的 configuration.baseURL、Key 与模型设置，报 401、404 怎么办"
description: "LangChain.js 用 @langchain/openai 的 ChatOpenAI 接 OpenAI 兼容中转：configuration.baseURL 填带 /v1 的地址、OPENAI_API_KEY 放中转 Key、model 填在售模型 ID；附 /v1/models 验证、streamUsage、useResponsesApi 注意事项和 401、404 排查表。"
permalink: /news/langchainjs-chatopenai-relay-api-baseurl-setup/
date: 2026-12-08
---

> 更新日期：2026-12-08 · 一手来源：[LangChain 官方文档（JavaScript ChatOpenAI）](https://docs.langchain.com/oss/javascript/integrations/chat/openai)

# LangChain.js 怎么接入 OpenAI 兼容中转 API：ChatOpenAI 的 configuration.baseURL、Key 与模型设置，报 401、404 怎么办

直接回答：在 LangChain.js（JavaScript / TypeScript 版 LangChain）里接 OpenAI 兼容中转，用 `@langchain/openai` 的 `ChatOpenAI`，把中转地址写进 `configuration.baseURL`（OpenLux 填 `https://api.openlux.ai/v1`），Key 放环境变量 `OPENAI_API_KEY`，`model` 填中转在售的模型 ID。LangChain 官方 JS 文档写明：`configuration` 字段用来自定义 SDK 请求的 Base URL，还能接收官方 OpenAI SDK 的其他 `ClientOptions` 参数。见 [LangChain 官方文档：ChatOpenAI（JavaScript）](https://docs.langchain.com/oss/javascript/integrations/chat/openai)。

本文只讲 Node.js 里的 LangChain.js。Python 版的 `ChatOpenAI`、`init_chat_model` 参数名不一样（`base_url`），见另一篇：[LangChain（Python）怎么接入 OpenAI 兼容中转 API](https://a37836323.github.io/openlux-api-guides/news/langchain-chatopenai-relay-api-base-url-setup/)。

## 适用范围和前提

- 包：`@langchain/openai` 加 `@langchain/core`。官方文档给的安装命令是 `npm install @langchain/openai @langchain/core`，yarn、pnpm 换成对应的 `add` 命令即可。
- 本文的写法基于官方文档的 `configuration` 参数。文中提到的 `useResponsesApi`，官方注明适用于 `@langchain/openai>=0.4.5-rc.0`，版本太旧先升级。
- 一个中转 Key：在 OpenLux 控制台「令牌」页创建（`https://www.openlux.ai/console/token`）。
- 一个在售模型 ID：以 OpenLux 价格页为准，例如 `gpt-6.1-sol`、`claude-sonnet-5-5`、`deepseek-v4-pro`。

LangChain 官方在聊天模型总览里也说明：有些服务商提供兼容 OpenAI（旧版）Chat Completions API 的接口，可以用 `ChatOpenAI` 加自定义 Base URL 连接；但建在 Chat Completions 之上的某些功能，`ChatOpenAI` 不一定完整支持，有对应服务商专用类时可以考虑改用专用类（[聊天模型总览：Chat Completions API](https://docs.langchain.com/oss/javascript/integrations/chat)）。

## 要填的设置项一览

| 设置项 | 写在哪里 | OpenLux 填什么 | 说明 |
|---|---|---|---|
| `configuration.baseURL` | `new ChatOpenAI({...})` 的参数 | `https://api.openlux.ai/v1` | 要带 `/v1`，原因见第二步 |
| `OPENAI_API_KEY` | 运行 Node 的环境变量 | 控制台「令牌」页创建的 Key | 官方文档给出的 Key 环境变量 |
| `model` | `new ChatOpenAI({...})` 的参数 | 价格页在售 ID，如 `gpt-6.1-sol` | 名字要和 `/v1/models` 返回的一字不差 |
| `streamUsage` | `new ChatOpenAI({...})` 的参数 | 一般不用写；流式报 `stream_options` 相关错误时设 `false` | 官方给出的兼容写法 |
| `useResponsesApi` | `new ChatOpenAI({...})` 的参数 | 只对价格页标了 Responses 接口的模型考虑 | Claude、DeepSeek 等不要开 |

## 第一步：安装并设置 Key

```bash
npm install @langchain/openai @langchain/core
export OPENAI_API_KEY="你的 OpenLux Key"
```

Windows PowerShell 用 `$env:OPENAI_API_KEY="你的 OpenLux Key"`。注意：环境变量只对之后从这个终端启动的进程生效；用 IDE 的运行按钮、pm2、Docker 启动时，要在各自的配置里再设一次，否则进程里读不到 Key。

## 第二步：在 configuration.baseURL 填中转地址

```ts
import { ChatOpenAI } from "@langchain/openai";

const llm = new ChatOpenAI({
  model: "gpt-6.1-sol",
  configuration: {
    baseURL: "https://api.openlux.ai/v1",
  },
});

const res = await llm.invoke([
  { role: "system", content: "你是一个简洁的助手。" },
  { role: "user", content: "用一句话介绍你自己。" },
]);
console.log(res.content);
console.log(res.usage_metadata);
```

为什么要带 `/v1`：LangChain 说明 `configuration` 接收的是官方 OpenAI SDK 的客户端参数，所以 `baseURL` 按官方 OpenAI SDK 的规则写。官方 [OpenAI Node SDK 说明](https://github.com/openai/openai-node/blob/master/README.md) 里自定义 `baseURL` 的示例都写到 `/v1` 为止（例如 `https://mtls.api.openai.com/v1`），SDK 再在后面拼 `/chat/completions` 这类路径。所以 OpenLux 也填到 `/v1`，实际请求的是 `https://api.openlux.ai/v1/chat/completions`。

示例里没有写 `temperature`。新模型对采样参数有限制：LangChain 的 Anthropic 页面就提醒，`claude-opus-5`、`claude-sonnet-5` 这类新模型收到非默认的 `temperature`、`topP`、`topK` 会报 400。中转只是转发请求，模型本身不接受的参数照样会报错，所以先不传，确实需要时再按模型文档加。

## 第三步：验证地址、Key 和模型名

先绕开 LangChain，直接用 curl 列模型：

```bash
curl https://api.openlux.ai/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"
```

能返回模型列表，说明地址和 Key 都对；再确认你写在 `model` 里的 ID 在列表里。然后运行上一节的脚本，成功的标准是：

1. `res.content` 打印出模型的回答；
2. `res.usage_metadata` 里有 `input_tokens`、`output_tokens`、`total_tokens`（官方文档的返回示例里就有这个字段）。

curl 能列模型、LangChain 却报错，问题就在代码配置（`baseURL` 没生效、进程没读到 Key、模型名写错），按下面的报错表查。

## 换成 Claude、DeepSeek 模型要注意什么

OpenLux 价格页给每个模型标了支持的接口类型。`claude-sonnet-5-5`、`deepseek-v4-pro` 这类同时标了 Anthropic 和 OpenAI 兼容接口的模型，可以直接把 `model` 换成它们的 ID，仍然走 `ChatOpenAI` 和 `/v1/chat/completions`。

有一点容易踩坑：官方文档说明，用到内置工具或会话状态时，`ChatOpenAI` 会自动改走 OpenAI 的 Responses API；也可以手动写 `useResponsesApi: true`。在 OpenLux，只有价格页标了 Responses 接口的模型才能走 Responses API（例如 GPT 系列）。Claude、DeepSeek 这类没标的模型，不要开 `useResponsesApi`，也不要用会自动切到 Responses API 的功能，否则请求会发到 `/v1/responses`，而这些模型没有开放这个接口。

如果需要 Anthropic 原生接口的功能，要换用 `@langchain/anthropic` 的 `ChatAnthropic`。但 LangChain 的 JS 版 ChatAnthropic 文档页没有写自定义 Base URL 的参数，本文不展开，以官方文档后续说明为准。

## 常见报错怎么查

| 现象 | 常见原因 | 怎么改 |
|---|---|---|
| 401，返回 `Invalid token (request id: ...)` | Key 写错、过期，或进程里根本没有 `OPENAI_API_KEY` | 在运行代码的同一个环境里打印确认变量存在（不要把 Key 打到日志里）；用上面的 curl 单独验 Key |
| 401，但 curl 正常 | 在 `configuration.defaultHeaders` 里自己写了 `Authorization`，值不是中转 Key | 官方文档允许在这里自定义请求头；写了就确保是 `Bearer` 加 OpenLux Key，或者删掉 |
| 404，返回 `Invalid URL (POST /v1/v1/chat/completions)` | `baseURL` 多写了一个 `/v1`，或写成了完整的 `.../v1/chat/completions` | 改成 `https://api.openlux.ai/v1`，末尾不要再加路径 |
| 没有 401、404，但拿到一段网页 HTML、解析返回内容出错 | `baseURL` 少写 `/v1`，请求落到 `https://api.openlux.ai/chat/completions`，那里返回的是网页而不是 API | 补上 `/v1` |
| 模型不存在一类的报错 | `model` 和 `/v1/models` 列表里的 ID 不一致，或模型已下架 | 从列表里复制 ID 原样填写 |
| 流式输出时报 `stream_options` 相关错误 | 有的兼容接口不支持较新的 `stream_options` 参数 | 按官方写法加 `streamUsage: false`（和 `baseURL` 同级写在构造参数里） |
| Claude、DeepSeek 模型报错，GPT 正常 | 开了 `useResponsesApi` 或用了内置工具，请求被切到 Responses API | 去掉 `useResponsesApi` 和内置工具，走 Chat Completions |
| 400，提到 `temperature`、`top_p` 等 | 新模型不接受非默认采样参数 | 去掉这些参数再试 |

另外，官方 OpenAI Node SDK 的说明里写明：默认重试连接错误和 408、409、429、5xx，不重试 401、404。所以遇到 401、404 不用等重试，直接按上表改配置。

`streamUsage: false` 的官方写法如下：

```ts
const llm = new ChatOpenAI({
  model: "gpt-6.1-sol",
  streamUsage: false,
  configuration: {
    baseURL: "https://api.openlux.ai/v1",
  },
});
```

## 小结

LangChain.js 接中转只要改三处：`configuration.baseURL` 写 `https://api.openlux.ai/v1`，`OPENAI_API_KEY` 换成中转 Key，`model` 换成在售模型 ID。先用 `/v1/models` 确认地址和 Key，再跑最小调用，看到回答和 `usage_metadata` 就算接通。非 GPT 模型不要走 Responses API。

还没有 OpenLux 账号的话，可以先[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=langchainjs-chatopenai-relay-api-baseurl-setup&utm_content=footer)，在「令牌」页创建 Key 后按上面的步骤配置。

## 同专题文章

- [GitHub Desktop 的 Copilot 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Format、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-desktop-copilot-relay-api-provider-setup/)
- [Qwen Code 怎么接入 OpenAI 兼容中转 API：settings.json 的 modelProviders、baseUrl、envKey 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/qwen-code-relay-api-model-providers-setup/)
- [LangChain.js ChatAnthropic 怎么接入 Claude 中转 API：anthropicApiUrl、ANTHROPIC_API_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatanthropic-relay-api-baseurl-setup/)
- [Qwen4 工具调用不生效：如何用 vLLM 部署 Qwen4-35B-A3B 的 OpenAI 兼容 API 并设置 `reasoning_effort`？](https://a37836323.github.io/openlux-api-guides/news/qwen4-vllm-tool-calling-reasoning/)
- [Jetson Orin Nano 8GB 跑 π0.5 内存不足：如何改用 Ash 在 TensorRT 部署？](https://a37836323.github.io/openlux-api-guides/news/jetson-orin-nano-8gb-pi05-out-of-memory-ash/)
- [LangChain ChatAnthropic 怎么接入 Claude 中转 API：base_url、ANTHROPIC_API_URL、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/langchain-chatanthropic-relay-api-base-url-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
