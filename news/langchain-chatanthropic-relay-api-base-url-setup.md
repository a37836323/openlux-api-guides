---
layout: default
title: "LangChain ChatAnthropic 怎么接入 Claude 中转 API：base_url、ANTHROPIC_API_URL、Key 与模型设置"
description: "LangChain ChatAnthropic 接 Claude 中转 API：base_url 或 ANTHROPIC_API_URL / ANTHROPIC_BASE_URL 填 https://api.openlux.ai（不带 /v1），api_key 放中转令牌，附环境变量优先级、init_chat_model 写法、验证方法和 401、404、采样参数 400 等报错对照。"
permalink: /news/langchain-chatanthropic-relay-api-base-url-setup/
date: 2026-12-04
---

> 更新日期：2026-12-04 · 一手来源：[LangChain ChatAnthropic API 参考](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/anthropic_api_url)

# LangChain ChatAnthropic 怎么接入 Claude 中转 API：base_url、ANTHROPIC_API_URL、Key 与模型设置

用 `langchain-anthropic` 里的 `ChatAnthropic` 调 Claude 中转，只要改两样：**Base URL 填 `https://api.openlux.ai`（不带 `/v1`）**，**Key 换成中转令牌**。Base URL 可以在代码里传 `base_url=`，也可以放进环境变量 `ANTHROPIC_API_URL` 或 `ANTHROPIC_BASE_URL`，两个变量同时存在时前者优先。

本文依据 LangChain 官方的 [ChatAnthropic API 参考](https://reference.langchain.com/python/langchain-anthropic/chat_models/ChatAnthropic/anthropic_api_url) 和 [ChatAnthropic 集成文档](https://docs.langchain.com/oss/python/integrations/chat/anthropic) 整理，适用于 Python 版 `langchain-anthropic`。想走 OpenAI 兼容协议、用 `ChatOpenAI` 的，看另一篇 [LangChain ChatOpenAI 接中转](https://a37836323.github.io/openlux-api-guides/news/langchain-chatopenai-relay-api-base-url-setup/)。

## 前提和适用范围

- 安装集成包：`pip install -U langchain-anthropic`（官方集成页写法）。要用下文的 `init_chat_model`，还要装 `langchain`。
- Key：在 OpenLux 控制台「令牌」页创建（`https://www.openlux.ai/console/token`）。
- 协议：`ChatAnthropic` 走 Anthropic Messages 协议，请求路径是 `/v1/messages`。
- 模型：只填价格接口（`https://www.openlux.ai/api/pricing_new`）里 `supported_endpoint_types` 含 `anthropic` 的模型 ID。12 月初查询时，Claude 系列都标了 `anthropic` 和 `openai`，例如 `claude-sonnet-4-6`、`claude-haiku-4-5-20251001`、`claude-opus-4-8`、`claude-sonnet-5-5`。在售列表会变，以价格页为准。

## ChatAnthropic 里和地址、Key 有关的参数

下表各项说明摘自官方 API 参考：

| 参数 | 别名 | 不传时读哪个环境变量 | 官方说明 | 接中转填什么 |
|---|---|---|---|---|
| `anthropic_api_url` | `base_url` | 先 `ANTHROPIC_API_URL`，没有再读 `ANTHROPIC_BASE_URL`；设了 `LANGSMITH_GATEWAY` 时它排在这两个之后 | 只在用代理或模拟服务时指定 | `https://api.openlux.ai` |
| `anthropic_api_key` | `api_key` | `ANTHROPIC_API_KEY` | 不传就自动读环境变量 | OpenLux 令牌 |
| `default_request_timeout` | `timeout` | — | 请求超时 | 按需，比如 60 |
| `max_retries` | — | — | 允许的重试次数，默认 2 | 按需 |
| `anthropic_proxy` | — | `ANTHROPIC_PROXY` | 所有请求走的网络代理 | 本机要翻代理时才填 |
| `default_headers` | — | — | 每次调用都带上的请求头 | 一般不用填 |

为什么不带 `/v1`：官方参考里旧版 `_AnthropicCommon` 写明默认地址是 `https://api.anthropic.com`，也就是根地址，`/v1/messages` 由客户端自己拼。照着把根地址换成 `https://api.openlux.ai` 即可。多写 `/v1` 会变成 `/v1/v1/messages`，网关返回 404。

另外，官方说明里还有一条：如果开了 `LANGSMITH_GATEWAY`，并且 Base URL 指向那个网关，Key 会改用 `LANGSMITH_GATEWAY_API_KEY`。它只在 `base_url` 和两个地址变量都没设时才兜底，所以接 OpenLux 时把地址明确填好即可；如果地址没生效、请求像是发到了 LangSmith，先查一下是不是设了 `LANGSMITH_GATEWAY`。

## 配置步骤

### 方式一：在代码里直接传

```python
from langchain_anthropic import ChatAnthropic

model = ChatAnthropic(
    model="claude-sonnet-4-6",
    base_url="https://api.openlux.ai",
    api_key="你的 OpenLux 令牌",
    timeout=60,
    max_retries=2,
)
print(model.invoke("用一句话介绍你自己").text)
```

代码里传的值优先于环境变量，排查时最省事。正式项目里不要把令牌写死在代码中，改用下面的环境变量。

### 方式二：用环境变量

```bash
export ANTHROPIC_BASE_URL="https://api.openlux.ai"
export ANTHROPIC_API_KEY="你的 OpenLux 令牌"
```

代码里只写 `ChatAnthropic(model="claude-sonnet-4-6")`。注意：`ANTHROPIC_API_URL` 比 `ANTHROPIC_BASE_URL` 优先。如果机器上留着一个指向别处的 `ANTHROPIC_API_URL`，改 `ANTHROPIC_BASE_URL` 不会生效。先用 `env | grep ANTHROPIC` 看一眼，或者干脆把地址写进 `ANTHROPIC_API_URL`。

### 方式三：用 init_chat_model

```python
from langchain.chat_models import init_chat_model

model = init_chat_model(
    "anthropic:claude-sonnet-4-6",
    base_url="https://api.openlux.ai",
    api_key="你的 OpenLux 令牌",
)
```

官方参考里 `base_url`、`timeout`、`max_retries` 是 `init_chat_model` 的通用参数，其他参数原样交给对应的模型类。模型名建议写带前缀的 `anthropic:`；只写裸名时，官方说法是「尽力推断提供方，不保证」。

## 怎么验证配好了

1. **先单独验地址和 Key**：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

能返回模型列表，并且里面有你要用的模型 ID，说明地址和令牌都对。返回 401 就先换令牌，不用改代码。

2. **再跑最小调用**：执行方式一的代码。打印出一段回复，并且 `model.invoke(...).usage_metadata` 里有 `input_tokens`、`output_tokens`，就算接通了。

## 常见报错对照

| 现象 | 原因 | 改法 |
|---|---|---|
| 401 `Invalid token (request id: ...)` | 令牌错了或没带；也可能环境变量里还是旧 Key | 换成 OpenLux 令牌，或在代码里传 `api_key=`，再用 `/v1/models` 验证 |
| 404 `Invalid URL (POST /v1/v1/messages)` | `base_url` 多写了 `/v1` | 只填 `https://api.openlux.ai` |
| 改了 `ANTHROPIC_BASE_URL`，请求还是发到别处 | 同时存在 `ANTHROPIC_API_URL`，它优先 | 删掉或改对 `ANTHROPIC_API_URL`，或在代码里传 `base_url=` |
| 400，报错指向 `temperature`、`top_p` 或 `top_k` | 官方集成页写明：`claude-opus-5`、`claude-fable-5`、`claude-opus-4-8`、`claude-opus-4-7`、`claude-sonnet-5` 拒绝非默认采样参数 | 删掉这几个参数（官方建议删掉，不要去调数值），用提示词控制风格 |
| 提示模型不存在或不可用 | 模型 ID 写错、已下架，或该模型不支持 `anthropic` 接口 | 对照价格页的模型 ID 和 `supported_endpoint_types` |
| 连接错误或超时 | 网络、代理不通，或单次生成太长 | 检查 `anthropic_proxy` / `ANTHROPIC_PROXY`，按需调大 `timeout` |

## 思考、缓存这些参数怎么写

`ChatAnthropic` 的思考（`thinking`）、提示缓存（`cache_control`）、工具调用（`bind_tools`）都按官方集成页的写法传，接中转时这部分代码不用改，只换地址和 Key。官方集成页的例子是：Sonnet 及更早的模型用 `{"type": "enabled", "budget_tokens": ...}`，Opus 4.6 及以后可以用 `{"type": "adaptive"}`。这些参数会随请求发给中转；本文没有逐项验证每个功能，某个功能能不能用，以实际返回为准。

## ChatAnthropic 和 ChatOpenAI 怎么选

OpenLux 上的 Claude 模型同时标了 `anthropic` 和 `openai` 两种接口。用 `ChatAnthropic` 走原生 Messages 协议，官方集成页里 Anthropic 专有的写法（`thinking`、`cache_control`、工具的 `extras`）可以直接照搬。用 `ChatOpenAI` 走 OpenAI 兼容接口，适合项目里已经统一用 OpenAI 写法、要在多家模型之间切换的情况。两条路的地址不同：`ChatAnthropic` 填 `https://api.openlux.ai`，`ChatOpenAI` 填 `https://api.openlux.ai/v1`。

还没有 OpenLux 令牌的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=langchain-chatanthropic-relay-api-base-url-setup&utm_content=footer)，再到控制台「令牌」页创建 Key。

## 同专题文章

- [在 Amazon Bedrock 部署 Claude Managed Agents，谁运行、谁计费、谁控制访问？](https://a37836323.github.io/openlux-api-guides/news/amazon-bedrock-claude-managed-agents-iam-billing/)
- [Olmicro 2.7B 跑 64K 上下文要多少显存？](https://a37836323.github.io/openlux-api-guides/news/olmicro-2-7b-64k-context-memory/)
- [smolagents 怎么接入 OpenAI 兼容中转 API 调用 GPT、Claude 模型：OpenAIModel 的 api_base、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/smolagents-openaimodel-relay-api-base-url-setup/)
- [Hugging Face Chat UI 怎么接入 OpenAI 兼容中转 API：OPENAI_BASE_URL、Key 与模型设置（npm / Docker）](https://a37836323.github.io/openlux-api-guides/news/huggingface-chat-ui-relay-api-openai-base-url-setup/)
- [LangChain OpenAIEmbeddings 怎么接中转 API 的嵌入模型：base_url、check_embedding_ctx_length、text-embedding-3 与 dimensions 设置](https://a37836323.github.io/openlux-api-guides/news/langchain-openaiembeddings-relay-api-base-url-setup/)
- [LangChain 怎么接入 OpenAI 兼容中转 API：ChatOpenAI、init_chat_model 的 base_url、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/langchain-chatopenai-relay-api-base-url-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
