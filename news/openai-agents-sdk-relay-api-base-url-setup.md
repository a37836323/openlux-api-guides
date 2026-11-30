---
layout: default
title: "OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API：set_default_openai_client、Base URL、Key 与模型设置，追踪报 401 怎么办"
description: "Python 版 OpenAI Agents SDK 接 OpenAI 兼容中转 API：用 OPENAI_BASE_URL 或 set_default_openai_client 改 Base URL 和 Key，Claude、Qwen 切 Chat Completions，追踪报 401 时关闭 Tracing，附验证方法与常见报错对照。"
permalink: /news/openai-agents-sdk-relay-api-base-url-setup/
date: 2026-12-01
---

> 更新日期：2026-12-01 · 一手来源：[OpenAI Agents SDK 官方文档](https://developers.openai.com/api/docs/guides/agents/models)

# OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API：set_default_openai_client、Base URL、Key 与模型设置，追踪报 401 怎么办

用 Python 版 OpenAI Agents SDK（`pip install openai-agents`）接中转 API，只要改三件事：把 Base URL 指到中转地址（带 `/v1`），把 Key 换成中转平台的令牌，再处理好追踪（Tracing）——追踪默认用同一个 Key 往 OpenAI 服务器上传，换成中转令牌后会报 401。如果要用的模型在中转平台上只支持 Chat Completions（例如 Claude、Qwen 走 OpenAI 兼容接口），还要把 SDK 默认的 Responses 接口切成 Chat Completions。

本文依据 OpenAI 官方的 Agents SDK 文档：[Models and providers（developers.openai.com）](https://developers.openai.com/api/docs/guides/agents/models)，以及它指向的 Python SDK 文档 [Configuration](https://openai.github.io/openai-agents-python/config/) 和 [Models](https://openai.github.io/openai-agents-python/models/)。TypeScript 版的设置方法不在本文范围内。

## 先看结论：要改哪几处

| 要改的地方 | 官方提供的写法 | 填什么 |
|---|---|---|
| Base URL | 环境变量 `OPENAI_BASE_URL`，或 `AsyncOpenAI(base_url=...)` 后交给 `set_default_openai_client` | `https://api.openlux.ai/v1`（要带 `/v1`） |
| Key | 环境变量 `OPENAI_API_KEY`，或 `set_default_openai_key`、`AsyncOpenAI(api_key=...)` | 在 OpenLux 控制台「令牌」页创建的令牌 |
| 接口形态 | 默认 Responses；`set_default_openai_api("chat_completions")` 或 `OpenAIChatCompletionsModel` 切成 Chat Completions | 看模型在价格页标的接口类型 |
| 追踪 | `set_tracing_disabled(True)`，或 `set_tracing_export_api_key(...)` 单独给 OpenAI 平台 Key | 没有 OpenAI 平台 Key 就关掉 |
| 模型 | `Agent(model="...")`，或环境变量 `OPENAI_DEFAULT_MODEL` | 价格页在售的模型 ID |

官方 Configuration 页的环境变量示例就是 `OPENAI_BASE_URL="https://your-openai-compatible-endpoint.example/v1"`，路径里带 `/v1`；SDK 会在这个地址后面拼 `/responses` 或 `/chat/completions`，所以不要写成 `/v1/v1`，也不要漏掉 `/v1`。

## 准备：安装、Key 和模型能走的接口

1. 安装：官方 Quickstart 写的是 `pip install openai-agents`（也可以 `uv add openai-agents`）。
2. Key：在 OpenLux 控制台的令牌页 `https://www.openlux.ai/console/token` 创建令牌。不要把令牌写死在代码里，放进环境变量。
3. 模型：只能填 OpenLux 价格页（接口 `https://www.openlux.ai/api/pricing_new`）里在售的模型 ID。每个模型支持哪些接口看 `supported_endpoint_types`：`openai-response` 表示能走 Responses，`openai` 表示能走 Chat Completions。

下面是 2026-12-01 价格接口里的几个例子，以价格页实时显示为准：

| 模型 ID | 支持的接口 | Agents SDK 里怎么用 |
|---|---|---|
| `gpt-5.6-luna`、`gpt-5.6-sol` | openai、openai-response | 默认的 Responses 即可 |
| `gpt-5-mini`、`gpt-5.4` | 只有 openai-response | 只能走 Responses，不要切 Chat Completions |
| `claude-sonnet-5-5`、`claude-opus-5-5` | anthropic、openai | 要切成 Chat Completions |
| `qwen3.8-max` | 只有 openai | 要切成 Chat Completions |

官方 Models 页说明：智能体没有指定 `model` 时，SDK 默认用 `gpt-5.6-luna`；也可以设置环境变量 `OPENAI_DEFAULT_MODEL` 统一改默认模型。为了不依赖默认值，建议在 `Agent` 里显式写模型 ID。

## 方法一：只用环境变量（全部用 GPT 模型时最省事）

官方文档写明，`OPENAI_API_KEY` 在 SDK 第一次创建 OpenAI 客户端时读取，`OPENAI_BASE_URL` 也可以用环境变量提供。macOS / Linux 下：

```bash
export OPENAI_BASE_URL="https://api.openlux.ai/v1"
export OPENAI_API_KEY="你的 OpenLux 令牌"
export OPENAI_DEFAULT_MODEL="gpt-5.6-luna"
```

代码里再关掉追踪（原因见后文）：

```python
import asyncio
from agents import Agent, Runner, set_tracing_disabled

set_tracing_disabled(True)

agent = Agent(name="Assistant", instructions="用中文简洁回答。", model="gpt-5.6-luna")

async def main():
    result = await Runner.run(agent, "用一句话介绍你自己。")
    print(result.final_output)

asyncio.run(main())
```

如果全部智能体都用只支持 Chat Completions 的模型（如 Claude、Qwen），在创建智能体前加一行 `set_default_openai_api("chat_completions")`。官方文档特别说明，这个办法适用于「通过环境变量设置 `OPENAI_API_KEY` 和 `OPENAI_BASE_URL`」的情况。

## 方法二：set_default_openai_client 全局换客户端

官方说明：默认情况下 SDK 自己创建一个 `AsyncOpenAI` 实例；当服务商提供 OpenAI 兼容地址、可以设置 `base_url` 和 `api_key` 时，用 `set_default_openai_client` 换成自己的客户端，全局生效。

```python
import os
from openai import AsyncOpenAI
from agents import set_default_openai_client, set_default_openai_api, set_tracing_disabled

client = AsyncOpenAI(base_url="https://api.openlux.ai/v1", api_key=os.environ["OPENAI_API_KEY"])
set_default_openai_client(client, use_for_tracing=False)
set_tracing_disabled(True)
```

如果只用 Claude、Qwen 这类只支持 Chat Completions 的模型，再加一行 `set_default_openai_api("chat_completions")`。

`use_for_tracing=False` 的意思是这个客户端的 Key 不用于上传追踪数据，避免把中转令牌发到 OpenAI 的追踪服务。官方还提醒：给 `OpenAIProvider` 传了 `openai_client`，就不能同时再传 `api_key`、`base_url` 等参数，否则会报 `UserError`。

## 方法三：按智能体指定模型，GPT 与 Claude 混用

一个流程里既有 GPT 又有 Claude 时，可以给单个智能体传 `OpenAIChatCompletionsModel`，这是官方「Agent.model」用法：

```python
import os
from agents import Agent, AsyncOpenAI, OpenAIChatCompletionsModel, set_tracing_disabled

set_tracing_disabled(disabled=True)

client = AsyncOpenAI(api_key=os.environ["OPENAI_API_KEY"], base_url="https://api.openlux.ai/v1")
claude = OpenAIChatCompletionsModel(model="claude-sonnet-5-5", openai_client=client)

writer = Agent(name="Writer", instructions="用中文写作。", model=claude)
```

注意两点：

- 官方建议**一个工作流只用一种接口形态**，因为 Responses 和 Chat Completions 支持的功能和工具不一样。
- 工具检索（tool search）、命名空间、延迟加载、程序化工具调用这类功能只在 Responses 上有，在 Chat Completions 模型上会被拒绝；`previous_response_id` 这类只属于 Responses 的字段在 Chat Completions 上会被静默丢弃，可以用 `OpenAIProvider(use_responses=False, strict_feature_validation=True)` 让它直接报错，方便发现问题。

## 关掉追踪：中转令牌上传追踪会报 401

官方 Configuration 页写明追踪默认开启，并且默认用和模型请求相同的 Key。换成中转令牌后，追踪数据仍然发往 OpenAI 服务器，所以会出现「Tracing client error 401」。官方给的三种处理：

1. 直接关闭：`set_tracing_disabled(True)`；
2. 单独给一个 OpenAI 平台（platform.openai.com）的 Key 只用来上传追踪：`set_tracing_export_api_key("sk-...")`；
3. 换成非 OpenAI 的追踪处理器。

没有 OpenAI 平台账号的话，选第 1 种即可。这个 401 来自追踪上传，不是模型请求本身的报错，排查时先分清是哪一个。

## 验证：先查模型列表，再跑最小智能体

第一步，用同一个地址和令牌请求模型列表，能列出模型就说明 Base URL 和令牌都对：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"
```

第二步，运行上面方法一或方法二的最小示例，终端打印出 `result.final_output` 的回答，且没有 401、404，就算接通。再接入工具调用、结构化输出等功能时，逐个功能单独验证。

## 常见报错对照

| 现象 | 原因 | 改法 |
|---|---|---|
| 401 `Invalid token (request id: ...)` | 令牌错了、没带，或还是 OpenAI 官方 Key | 换成 OpenLux 令牌，先用 `/v1/models` 验证 |
| 404 `Invalid URL (POST /v1/v1/...)` | Base URL 多写了 `/v1` | Base URL 只写到 `https://api.openlux.ai/v1` |
| 用 Claude、Qwen 时 404 或类似错误 | SDK 默认走 Responses，模型只支持 Chat Completions | `set_default_openai_api("chat_completions")` 或用 `OpenAIChatCompletionsModel` |
| Tracing client error 401 | 追踪用中转令牌往 OpenAI 上传 | `set_tracing_disabled(True)` 或单独设追踪 Key |
| 400 `'response_format.type' : value is not one of the allowed values` | 上游只接受 `text`、`json_object`，不接受指定 `json_schema` | 官方建议换用支持 JSON Schema 输出的模型，否则容易拿到格式不对的 JSON |
| 提示模型不存在 | 模型 ID 写错，或用了不在售的默认模型 | 对照价格页，在 `Agent(model=...)` 显式写 ID |

401 的报错原文和 `/v1/v1` 的 404 原文来自 OpenLux 网关；Responses 404、追踪 401、`response_format` 400 这三条的原因和改法来自官方 Models 页的「Troubleshooting non-OpenAI providers」一节。

## 开通 OpenLux

需要一个同时提供 OpenAI 兼容和 Responses 接口的中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-agents-sdk-relay-api-base-url-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [OpenAI Embeddings 接口报 400、输入太长或数组超限怎么办：单条 8192 token、一次 2048 条、每请求 30 万 token 与空字符串逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-embeddings-400-input-too-long-8192-token-fix/)
- [OpenAI API 开 JSON 模式报 400「'messages' must contain the word 'json'」怎么办：json_object 的提示词要求、Responses 写法与改用 Structured Outputs](https://a37836323.github.io/openlux-api-guides/news/openai-api-400-json-object-must-contain-word-json-fix/)
- [OpenAI API 输入太长报 400、超出上下文窗口怎么办：token 计数、服务器端压缩、truncation 与历史裁剪逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-api-400-context-window-exceeded-fix/)
- [OpenAI API 回答只出一半或返回空、status 是 incomplete 或 finish_reason 是 length 怎么办：输出上限、推理 token 与上下文逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-api-incomplete-max-output-tokens-truncated-fix/)
- [OpenAI API 报 404「The model `xxx` does not exist or you do not have access to it」怎么办：模型 ID、项目权限、Key 与已下线模型逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-api-404-model-not-found-fix/)
- [OpenAI Python 报 APIConnectionError: Connection error 或 APITimeoutError: Request timed out 怎么办：Base URL、代理、证书与超时重试逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-python-apiconnectionerror-timeout-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
