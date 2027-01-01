---
layout: default
title: "LangChain ChatGoogleGenerativeAI 怎么接入 Gemini 中转 API：base_url、Key 与模型设置，报 401、404 怎么办"
description: "LangChain 的 ChatGoogleGenerativeAI 接 Gemini 中转 API：base_url 只填根地址、不带 /v1 和 /v1beta，api_key 显式传中转令牌；附 init_chat_model 写法、验证方法，以及 401、404 Invalid URL、误走 Vertex 或 Interactions API 的排查。"
permalink: /news/langchain-chatgooglegenerativeai-gemini-relay-api-base-url-setup/
date: 2027-01-01
---

> 更新日期：2027-01-01 · 一手来源：[LangChain ChatGoogleGenerativeAI 官方文档](https://docs.langchain.com/oss/python/integrations/chat/google_generative_ai)

# LangChain ChatGoogleGenerativeAI 怎么接入 Gemini 中转 API：base_url、Key 与模型设置，报 401、404 怎么办

用 `langchain-google-genai` 里的 `ChatGoogleGenerativeAI` 调 Gemini 中转，只改两处：**`base_url` 填 `https://api.openlux.ai`（后面不带 `/v1`，也不带 `/v1beta`）**，**`api_key` 换成中转令牌**。`/v1beta/models/<模型>:generateContent` 这一段由客户端自己拼，多写就会 404。

本文适用于 Python 版，依据 LangChain 官方的 [ChatGoogleGenerativeAI 集成文档](https://docs.langchain.com/oss/python/integrations/chat/google_generative_ai)，其中「Custom endpoints and headers」一节写明 `base_url` 可以把请求转到内部网关。文中的请求路径，是用 `langchain-google-genai` 4.6.1、`google-genai` 3.12.0 向本地模拟服务发请求看到的；对 OpenLux 只用无效令牌看过报错原文，没有用真实令牌跑过完整对话。

## 前提：版本、令牌和模型

- 安装：`pip install -U langchain-google-genai`。要用 `init_chat_model`，再装 `langchain`。官方说明从 4.0.0 起底层换成了 `google-genai` SDK，旧版本的行为可能和本文不同，建议先升级。
- 令牌：在 OpenLux 控制台「令牌」页创建（`https://www.openlux.ai/console/token`）。Google AI Studio 的 Key 不能用在中转上。
- 模型：只填价格接口（`https://www.openlux.ai/api/pricing_new`）里 `supported_endpoint_types` 含 `gemini` 的模型 ID。2027 年 1 月 1 日查询时，`gemini-3.8-flash`、`gemini-4-hydrogen`、`gemini-4-carbon` 都标了 `gemini` 和 `openai`。在售列表会变，以价格页为准。

## 地址和 Key 相关的设置项

| 设置 | 作用 | 接中转填什么 |
|---|---|---|
| `base_url` | 模型级的自定义地址 | `https://api.openlux.ai` |
| `api_key` | 令牌，放在 `x-goog-api-key` 请求头里发出 | OpenLux 令牌 |
| `GOOGLE_API_KEY` | 没传 `api_key` 时先读它 | 建议不用，见下文 |
| `GEMINI_API_KEY` | 上一个没设时才读它 | 同上 |
| `GOOGLE_GENAI_USE_VERTEXAI` | 设为 `true` 会改走 Google Cloud 企业平台后端 | 不要设；已经设了就先 `unset` |
| `max_retries` | 重试次数，4.6.1 的默认值是 6 | 排查时先设 1 |
| `timeout` | 请求超时，默认不设 | 按需，比如 60 |

## 配置步骤

### 第一步：把中转令牌放进单独的环境变量

```bash
export OPENLUX_API_KEY="你的 OpenLux 令牌"
```

变量名是自己取的，LangChain 不会自动读它，要在代码里显式传进去。同时清掉会改变后端的变量：

```bash
unset GOOGLE_GENAI_USE_VERTEXAI
```

单独起变量名是为了避开一个坑：很多机器上已经有 `GOOGLE_API_KEY`，而它排在 `GEMINI_API_KEY` 前面。只改 `base_url`、不传 `api_key`，客户端会把原来的 Google Key 发给中转，既得到 401，也把不该外发的 Key 发了出去。

### 第二步：创建模型

```python
import os
from langchain_google_genai import ChatGoogleGenerativeAI

model = ChatGoogleGenerativeAI(
    model="gemini-3.8-flash",
    base_url="https://api.openlux.ai",
    api_key=os.environ["OPENLUX_API_KEY"],
    timeout=60,
    max_retries=1,
)

reply = model.invoke("只回复 OK")
print(reply.text)
print(reply.usage_metadata)
```

取文字用 `.text`，不要直接打印 `.content`。官方文档说明，Gemini 3 系列的 `.content` 是内容块列表，里面还带思维签名；`.text` 才是纯文本。

### 第三步（可选）：用 init_chat_model

项目里要在几家模型之间切换时，可以这样写：

```python
import os
from langchain.chat_models import init_chat_model

model = init_chat_model(
    "google_genai:gemini-3.8-flash",
    base_url="https://api.openlux.ai",
    api_key=os.environ["OPENLUX_API_KEY"],
)
print(model.invoke("只回复 OK").text)
```

前缀 `google_genai:` 不要省，它决定用哪个集成包。流式输出的写法不变，`base_url` 同样生效：

```python
for chunk in model.stream("用一句话介绍你自己"):
    print(chunk.text, end="", flush=True)
```

## 怎么确认已经接通

1. 先不经过 LangChain，单独验证地址和令牌：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $OPENLUX_API_KEY"
```

能返回模型列表，并且里面有你要用的模型 ID，说明地址和令牌都对。这里的 `/v1/models` 只用来验证，不要把 `/v1` 抄进 `base_url`。

2. 再跑第二步的代码。打印出回复，并且 `usage_metadata` 里有 `input_tokens` 和 `output_tokens`，就算接通。

3. 最后把 `max_retries` 调回需要的值，再放进链或 Agent 里用。

## 报 401、404 怎么办

先看报错里的请求路径，它会直接告诉你地址拼成了什么样。

| 报错里的关键内容 | 原因 | 改法 |
|---|---|---|
| `GoogleAuthenticationError`，401 `Invalid token` | 令牌错了，或读到了机器上原有的 `GOOGLE_API_KEY` | 在代码里显式传 `api_key=`，再用上面的 curl 验证 |
| 404 `Invalid URL (POST /v1beta/v1beta/models/...)` | `base_url` 多写了 `/v1beta` | 只填 `https://api.openlux.ai` |
| 404 `Invalid URL (POST /v1/v1beta/models/...)` | 照搬了 OpenAI 兼容地址，多写了 `/v1` | 同上 |
| 404 `Invalid URL`，路径里有 `publishers/google/models` | 环境里有 `GOOGLE_GENAI_USE_VERTEXAI=true`，走了企业平台路径 | `unset` 这个变量后重启程序 |
| 429 `You have used invalid tokens multiple times, please wait 120 seconds` | 用错误令牌连续请求，被临时限制 | 停下来换对令牌，等 120 秒再试 |
| `API key required for Gemini Developer API` | 没传 `api_key`，两个环境变量也都没有 | 传 `api_key=` |
| `ConnectError` | 没连上服务器 | 检查域名拼写、网络和 `HTTPS_PROXY` |

有一点容易误判：前三种 404 在 LangChain 里的异常类名都是 `GoogleModelNotFoundError`，开头还写着「Error calling model」，看起来像模型名错了。只要后面跟的是 `Invalid URL`，就是地址问题，换模型没有用。

`GOOGLE_GENAI_USE_VERTEXAI` 这一项要从环境里删掉，不要只在代码里传 `vertexai=False`。在 4.6.1 上向模拟服务发请求时，变量还是 `true`、代码传了 `vertexai=False`，路径仍然带 `publishers/google/models`。如果机器上同时有 `GOOGLE_API_KEY`，不传 `vertexai=False` 时发出去的还是那个旧 Key，即使代码里写了 `api_key=`。

## 报「No API key provided」：检查 Interactions API

如果令牌明明传了，却看到 401 `No API key provided`，先看请求是不是走了 Google 的 Interactions API。它的路径是 `/v1beta/interactions`，和默认的 `generateContent` 不是同一个接口。按官方文档，下面几种情况会切过去：

- 传了 `use_interactions_api=True`，或设了环境变量 `LANGCHAIN_GOOGLE_USE_INTERACTIONS_API=true`；
- 用了 `previous_interaction_id`、`background`、`agent` 这类参数；
- 工具里有 `file_search`、`mcp_server` 或 `retrieval`；
- 模型名以 `deep-research-` 或 `antigravity-` 开头。

本文没有确认 OpenLux 支持这个接口，接中转时先固定走 `generateContent`：创建模型时加上 `use_interactions_api=False`，并去掉上面那些专用参数和工具。

## 文件上传和思考参数要注意什么

- **文件上传**：官方示例上传文件时另外创建了一个 `genai.Client()`，它不会读取你给聊天模型设的 `base_url`，文件会按默认配置传到 Google 的服务器。接中转时，小图片和 PDF 可以先改用官方文档里的 Base64 内联方式，能不能用以实际返回为准。
- **思考深度**：Gemini 3 及以后用 `thinking_level`，Gemini 2.5 用 `thinking_budget`，两代不要混用。各模型支持哪些档位，查官方文档的表格。
- **工具调用**：流式接收时，官方建议把各个 chunk 用 `+` 合并后再放回消息历史，这样思维签名不会丢。

## 和 ChatOpenAI 怎么选

这些 Gemini 模型同时标了 `gemini` 和 `openai` 两种接口，所以也能用 `ChatOpenAI` 调。

| | ChatGoogleGenerativeAI | ChatOpenAI |
|---|---|---|
| 协议 | Gemini 原生 | OpenAI 兼容 |
| `base_url` | `https://api.openlux.ai` | `https://api.openlux.ai/v1` |
| 适合 | 要用 `thinking_level` 等 Gemini 原生写法 | 项目已统一用 OpenAI 写法 |

两边的地址不能互换，抄错就会出现上面表里的 404。走 OpenAI 兼容接口的完整步骤，见 [LangChain ChatOpenAI 接中转](https://a37836323.github.io/openlux-api-guides/news/langchain-chatopenai-relay-api-base-url-setup/)；调 Claude 看 [ChatAnthropic 接中转](https://a37836323.github.io/openlux-api-guides/news/langchain-chatanthropic-relay-api-base-url-setup/)。

还没有令牌的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=langchain-chatgooglegenerativeai-gemini-relay-api-base-url-setup&utm_content=footer)，再到控制台「令牌」页创建。

## 同专题文章

- [Mistral Vibe CLI 怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 api_base、api_style 与 Key 设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/mistral-vibe-cli-relay-api-config-toml-setup/)
- [huggingface.js 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：endpointUrl、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/huggingface-js-inferenceclient-relay-api-endpointurl-setup/)
- [huggingface_hub 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：base_url、api_key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/huggingface-hub-inferenceclient-relay-api-base-url-setup/)
- [LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langsmith-playground-relay-api-openai-compatible-endpoint-setup/)
- [Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/deepagents-code-dcode-relay-api-config-toml-setup/)
- [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
