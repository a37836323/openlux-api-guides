---
layout: default
title: "huggingface_hub 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：base_url、api_key 与模型设置，报 401、404 怎么办"
description: "用 huggingface_hub 2.8.0 的 InferenceClient 接 OpenAI 兼容中转 API：base_url、api_key、model 怎么填，/v1 拼接规则，令牌没读到时会发出本机 Hugging Face token，向量和 json_schema 为什么不能照用，以及 401、404、超时的排查。"
permalink: /news/huggingface-hub-inferenceclient-relay-api-base-url-setup/
date: 2026-12-27
---

> 更新日期：2026-12-27 · 一手来源：[Hugging Face huggingface_hub 文档](https://huggingface.co/docs/huggingface_hub/guides/inference)

# huggingface_hub 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：base_url、api_key 与模型设置，报 401、404 怎么办

用 `huggingface_hub` 的 `InferenceClient` 调中转平台上的 GPT、Claude、Gemini，要填三样东西：`base_url` 写中转地址（OpenLux 是 `https://api.openlux.ai/v1`），`api_key` 写中转平台的令牌，每次调用时用 `model` 写平台在售的模型 ID。`client.chat.completions.create(...)` 的写法和 OpenAI 的 Python 库一致。

有三个坑要先知道：**`api_key` 没传或是空值时，它会自动改用本机登录过的 Hugging Face token**，发到你填的地址上；**向量接口不会跟着 `base_url` 走**；**`json_schema` 结构化输出走自定义地址时会被改写**。这三点下面分别说明。

本文依据 Hugging Face 官方文档 [Run Inference on servers](https://huggingface.co/docs/huggingface_hub/guides/inference)、[InferenceClient 参考页](https://huggingface.co/docs/huggingface_hub/package_reference/inference_client)、[环境变量说明](https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables)，以及官方仓库 2.8.0 版的[源码](https://github.com/huggingface/huggingface_hub/blob/v2.8.0/src/huggingface_hub/inference/_providers/hf_inference.py)。核对时 PyPI 上最新版是 2.8.0（2026-12-17 发布），其他版本的细节可能不同。

## 先看结论：三个设置怎么填

官方文档写明，`InferenceClient` 可以对任何兼容 OpenAI REST API 的地址做对话补全。

| 设置 | 写在哪里 | 对接 OpenLux 填什么 | 注意 |
|---|---|---|---|
| 地址 | `InferenceClient(base_url=...)` | `https://api.openlux.ai/v1` | 是 `model` 参数的别名，构造时两个只能写一个 |
| 令牌 | `InferenceClient(api_key=...)` | OpenLux 控制台「令牌」页创建的令牌 | 是 `token` 参数的别名，两个只能写一个 |
| 模型 | `chat.completions.create(model=...)` | 价格接口里在售、支持 `openai` 接口的模型 ID | 每次调用时传，不要写在构造参数里 |

`provider` 不用填：参考页说明，传了 `base_url` 之后 `provider` 不起作用。

## 准备：安装、令牌和模型 ID

1. **Python 版本**：官方说明在 Python 3.10 及以上测试。
2. **安装**：`pip install --upgrade huggingface_hub`。
3. **令牌**：在 `https://www.openlux.ai/console/token` 创建，放进环境变量，不要写进代码或提交到仓库。
4. **模型**：从价格接口 `https://www.openlux.ai/api/pricing_new` 里选，`supported_endpoint_types` 要包含 `openai`。

2026-12-27 价格接口里符合条件的几个例子，以价格页实时显示为准：

| 模型 ID | 价格接口标注的接口 |
|---|---|
| `gpt-6-luna` | openai、openai-response |
| `claude-sonnet-5-6` | anthropic、openai |
| `gemini-4-carbon` | gemini、openai |
| `deepseek-v4.1-flash` | anthropic、openai |

注意这里填的是中转平台的模型 ID，不是 Hugging Face Hub 上 `组织名/模型名` 那种仓库名。

## 配置步骤：最小可用代码

先设环境变量（macOS / Linux）：

```bash
export OPENLUX_API_KEY="你的 OpenLux 令牌"
```

再写代码：

```python
import os
from huggingface_hub import InferenceClient

client = InferenceClient(
    base_url="https://api.openlux.ai/v1",
    api_key=os.environ["OPENLUX_API_KEY"],
    timeout=120,
)

response = client.chat.completions.create(
    model="gpt-6-luna",
    messages=[{"role": "user", "content": "用一句话介绍你自己。"}],
)
print(response.choices[0].message.content)
```

流式输出加 `stream=True`。逐块读取时先判断 `choices` 是否为空，因为有的数据块可能只带用量、不带正文：

```python
stream = client.chat.completions.create(
    model="gpt-6-luna",
    messages=[{"role": "user", "content": "从 1 数到 10"}],
    stream=True,
)
for chunk in stream:
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="")
```

异步代码把 `InferenceClient` 换成 `AsyncInferenceClient`，调用前加 `await`。官方说明两者的初始化参数和接口相同。

## base_url 带不带 /v1 都行，但不要写两遍

参考页说明，对话补全会在地址后面补上 `(/v1)/chat/completions`。2.8.0 源码里的拼接规则是这样的：

| 你填的 base_url | 实际请求路径 | 结果 |
|---|---|---|
| `https://api.openlux.ai/v1` | `/v1/chat/completions` | 正确，推荐这样写 |
| `https://api.openlux.ai` | `/v1/chat/completions` | 正确，缺的 `/v1` 会自动补上 |
| `https://api.openlux.ai/v1/chat/completions` | `/v1/chat/completions` | 正确，不会重复拼接 |
| `https://api.openlux.ai/v1/v1` | `/v1/v1/chat/completions` | 404 `Invalid URL` |

推荐带 `/v1`，这样同一个地址也能直接给 OpenAI 的 Python 库用。

## 坑一：令牌没读到时，会发出本机的 Hugging Face token

参考页对 `token`（也就是 `api_key`）的说明是：没提供时，默认使用本机保存的 token。接中转时，这会带来两个问题：请求报 401，而且你的 Hugging Face token 被发给了第三方地址。

最容易踩到的写法是 `api_key=os.environ.get("OPENLUX_API_KEY")`。变量没设置时它返回 `None`，程序不报错，而是改用 `HF_TOKEN` 或 `hf auth login` 存下的 token。在 2.8.0 里，传空字符串也是同样的结果。

避免的办法：

- **用 `os.environ["OPENLUX_API_KEY"]`**。变量不存在时会直接抛 `KeyError`，请求不会发出去。
- **启动时检查变量是否为空**，防止变量设了但值是空的。
- **不要指望 `HF_HUB_DISABLE_IMPLICIT_TOKEN=1`**。官方文档说它能关掉自动带 token，但在 2.8.0 里，它对 `InferenceClient` 的对话请求不起作用，`api_key` 为空时照样会带上本机 token。

如果已经误发过，建议到 Hugging Face 的 token 设置页把那个 token 作废重建。

## 坑二：feature_extraction 不会走你的 base_url

做知识库时常想用同一个 `client` 算向量，但 `client.feature_extraction("文本", model="text-embedding-3-small")` 不会请求中转平台。源码里，调用时传的 `model` 会顶替构造时的地址，于是它去 Hugging Face Hub 上找同名仓库，报 `RepositoryNotFoundError`，错误信息里的网址是 `huggingface.co`。

这个方法用的也不是 OpenAI 的 `/v1/embeddings` 格式，所以改地址解决不了。要调中转平台的嵌入模型，请改用 OpenAI 的 Python 库，设置方法见 [OpenAI Python SDK 接入中转 API](https://a37836323.github.io/openlux-api-guides/news/openai-python-sdk-relay-api-base-url-setup/)。

## 坑三：json_schema 结构化输出会被改写

官方指南里 `response_format` 的 `json_schema` 写法，针对的是 Hugging Face 自己的推理服务。填了自定义地址后，2.8.0 源码会把它改成下面这种结构再发出去：

```text
你写的：  type = json_schema，json_schema = 名称 + strict + schema
发出的：  type = json_object，value = schema
```

`strict` 和名称都丢了，`value` 也不是 OpenAI 接口定义的字段，所以不能指望中转平台按 Schema 严格约束输出。把 `response_format` 放进 `extra_body` 也一样会被改写。需要严格的结构化输出时，用 OpenAI 的 Python 库发请求；继续用 `InferenceClient` 的话，就在提示词里写清 JSON 字段，并在自己的代码里校验结果。

## 验证：先列模型，再发一条请求

第一步，用同一个令牌请求模型列表：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $OPENLUX_API_KEY"
```

返回里能看到模型 ID，说明地址和令牌都对。第二步，运行上面的最小代码。成功的标准是终端打印出模型的回答，没有抛异常。两步都通过后，再加流式、工具调用等功能，一次只加一项。

想把状态码和服务端原文一起打印出来，可以这样捕获异常：

```python
from huggingface_hub import InferenceTimeoutError
from huggingface_hub.errors import HfHubHTTPError

try:
    response = client.chat.completions.create(
        model="gpt-6-luna",
        messages=[{"role": "user", "content": "你好"}],
    )
except InferenceTimeoutError:
    print("超时：调大 timeout，或改用流式")
except HfHubHTTPError as err:
    print(err.response.status_code, err)
```

## 常见报错对照

先看错误信息里的网址：如果是 `huggingface.co` 或 `router.huggingface.co`，说明请求根本没发到中转平台，检查 `base_url` 有没有传进去。

| 现象 | 原因 | 改法 |
|---|---|---|
| 401 `Invalid token (request id: ...)` | 令牌错了，或实际发出的是本机的 Hugging Face token | 换成 OpenLux 令牌，按「坑一」检查变量 |
| 404 `Invalid URL (POST /v1/v1/chat/completions)` | `base_url` 里 `/v1` 写了两遍 | 改成 `https://api.openlux.ai/v1` |
| 提示模型不存在，或模型名显示为 `dummy` | 调用时没传 `model`，库自动填了 `dummy`；或者模型 ID 写错 | 在 `create(...)` 里传价格接口中的模型 ID |
| `ValueError: Received both model and base_url arguments` | 构造时同时写了 `model` 和 `base_url` | 构造时只留 `base_url`，`model` 移到调用时 |
| `TypeError: ... unexpected keyword argument 'max_completion_tokens'` | 这个方法没有该参数，只有 `max_tokens` | 写成 `extra_body={"max_completion_tokens": 500}` |
| 400 `Unsupported parameter: 'max_tokens'` | 所选模型不接受旧的长度参数 | 去掉 `max_tokens`，同样用 `extra_body` 传，详见[这篇排查](https://a37836323.github.io/openlux-api-guides/news/openai-unsupported-max-tokens-fix/) |
| 429 或 5xx | 限流或服务端暂时出错 | 2.8.0 的推理请求只发一次，不会自动重试，需要自己加退避重试 |
| 一直没有返回 | 官方说明默认会一直等下去 | 设置 `timeout`（单位秒），长输出改用流式 |

另外，`InferenceClient` 的对话方法走的是 Chat Completions，没有对应 Responses 接口的方法。只能在 Responses 里使用的功能，需要换用 OpenAI 的 Python 库。

## 什么时候该换成 OpenAI 的 Python 库

- **适合继续用 `InferenceClient`**：项目里已经在用它，只需要普通对话或流式输出，想在 Hugging Face 的推理服务和中转平台之间切换。
- **建议换库**：需要向量、严格的结构化输出、Responses 接口，或者希望库自带重试。

两边的 `base_url`、`api_key` 和 `chat.completions.create` 写法一致，换库主要是改导入和类名。如果你用的是 smolagents，可以直接看 [smolagents 接入中转 API](https://a37836323.github.io/openlux-api-guides/news/smolagents-openaimodel-relay-api-base-url-setup/)。

## 开通 OpenLux

需要一个 OpenAI 兼容的中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=huggingface-hub-inferenceclient-relay-api-base-url-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [Mistral Vibe CLI 怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 api_base、api_style 与 Key 设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/mistral-vibe-cli-relay-api-config-toml-setup/)
- [LangChain ChatGoogleGenerativeAI 怎么接入 Gemini 中转 API：base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchain-chatgooglegenerativeai-gemini-relay-api-base-url-setup/)
- [huggingface.js 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：endpointUrl、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/huggingface-js-inferenceclient-relay-api-endpointurl-setup/)
- [LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langsmith-playground-relay-api-openai-compatible-endpoint-setup/)
- [Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/deepagents-code-dcode-relay-api-config-toml-setup/)
- [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
