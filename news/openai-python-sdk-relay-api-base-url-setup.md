---
layout: default
title: "OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用 OpenAI 官方 Python SDK 接入 OpenAI 兼容中转 API：base_url 或 OPENAI_BASE_URL 写到 /v1、换成中转 Key、用 client.models.list() 验证，按模型支持接口选 Chat Completions 或 Responses，401、404、429、连接超时逐项排查。"
permalink: /news/openai-python-sdk-relay-api-base-url-setup/
date: 2026-12-05
---

> 更新日期：2026-12-05 · 一手来源：[OpenAI Python API library（OpenAI 官方参考文档）](https://developers.openai.com/api/reference/python)

# OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办

用官方 `openai` Python 库调用 OpenAI 兼容的中转 API，只要改两处：把 `base_url` 设成中转的地址（带 `/v1`），把 `api_key` 换成中转平台发的 Key。这两项既可以写进 `OpenAI(...)` 的参数，也可以用环境变量 `OPENAI_BASE_URL`、`OPENAI_API_KEY` 设置，业务代码不用改。下面依据 OpenAI 官方的 Python 库参考文档（[OpenAI Python API library](https://developers.openai.com/api/reference/python)），讲清设置方法、验证办法和常见报错的排查顺序。

本文适用于 `openai` 1.x 及以后的版本（`from openai import OpenAI` 这种写法）。如果你的代码还是 `openai.ChatCompletion.create`，那是已经移除的 0.x 旧写法，要先按新写法改。

## 适用版本和前提

| 项目 | 要求或取值 | 依据 |
|---|---|---|
| Python 版本 | 3.10 及以上 | 官方参考文档：「from any Python 3.10+ application」 |
| 安装命令 | `pip install openai` | 官方参考文档 |
| Base URL（OpenLux） | `https://api.openlux.ai/v1` | 官方示例的 `base_url` 都以 `/v1` 结尾 |
| API Key | 在 OpenLux 控制台「令牌」页创建 | https://www.openlux.ai/console/token |
| 模型名 | 用价格页里在售的模型 ID，如 `gpt-6.2-astra`、`gpt-4.1-mini`、`claude-sonnet-5-5` | OpenLux 价格页 |

开始前先确认三件事：

1. `pip show openai` 能看到版本号，而且是 1.x 或更高；
2. 已经在 OpenLux 控制台建好令牌，复制出完整的 Key；
3. 想用的模型在价格页的「支持接口」里写了哪几种，后面选 Chat Completions 还是 Responses 要用到。

## 第一步：在代码里设置 base_url 和 api_key

官方文档在「Configuring the HTTP client」一节的示例里直接给 `OpenAI()` 传了 `base_url`，旁边的注释写着「Or use the `OPENAI_BASE_URL` env var」。所以最直接的写法是：

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.openlux.ai/v1",
    api_key=os.environ.get("OPENAI_API_KEY"),
)
```

注意两点：

- `base_url` 要写到 `/v1` 为止，后面不要再加 `/chat/completions`。SDK 会自己在 `base_url` 后面拼 `/chat/completions`、`/responses`、`/models` 这些路径（官方参考文档里各接口的路径分别写作 `POST /chat/completions`、`GET /models`）。
- Key 不要直接写在源码里。官方文档建议用 python-dotenv，把 `OPENAI_API_KEY` 写进 `.env` 文件，「so that your API key is not stored in source control」。

异步代码把 `OpenAI` 换成 `AsyncOpenAI`，参数完全一样，官方文档写明两种客户端「Functionality … is otherwise identical」。

## 第二步：只用环境变量，不改代码

如果项目里已经是 `client = OpenAI()` 不带参数，可以不改代码，只设环境变量。官方文档说明 SDK 默认从 `OPENAI_API_KEY` 读取 Key；`OPENAI_BASE_URL` 可以代替 `base_url` 参数。

macOS / Linux：

```bash
export OPENAI_BASE_URL="https://api.openlux.ai/v1"
export OPENAI_API_KEY="你的 OpenLux Key"
```

Windows PowerShell（`setx` 写入后要重新打开终端才生效）：

```powershell
setx OPENAI_BASE_URL "https://api.openlux.ai/v1"
setx OPENAI_API_KEY "你的 OpenLux Key"
```

如果代码里已经显式传了 `base_url=`，只设环境变量可能不起作用。排查时先在代码里搜一遍 `base_url`，确认没有别处写死了 `https://api.openai.com/v1`，有的话直接改那一处。

## 第三步：用模型列表验证地址和 Key

先别急着发对话请求，用列模型接口确认连通。官方参考文档里列模型的写法是 `client.models.list()`，返回的每个模型对象都有 `id` 字段：

```python
for m in client.models.list():
    print(m.id)
```

能打印出一串模型 ID，就说明 `base_url` 和 Key 都对了；你要用的模型 ID 也应该在里面。报错的话，直接看下面的报错表。

## 第四步：选对接口发请求

OpenLux 上每个模型支持哪些接口，看价格页的「支持接口」（`supported_endpoint_types`）：标了 `openai` 的能走 Chat Completions，标了 `openai-response` 的能走 Responses。例如在售的 `gpt-6.2-astra` 两种都标了，`gpt-4.1-mini` 只标了 `openai`，Claude 系列（如 `claude-sonnet-5-5`）标的是 `anthropic` 和 `openai`。所以用 OpenAI Python SDK 调 Claude 模型，要走 Chat Completions。

Chat Completions（官方参考文档的写法，`messages` 是角色和内容的列表）：

```python
completion = client.chat.completions.create(
    model="gpt-6.2-astra",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(completion.choices[0].message.content)
```

Responses（官方参考文档的基础示例）：

```python
response = client.responses.create(
    model="gpt-6.2-astra",
    input="How do I check if a Python object is an instance of a class?",
)
print(response.output_text)
```

如果某个模型只标了 `openai`，就不要用 `client.responses.create` 调它；反过来只标了 `openai-response` 的模型（例如 `gpt-5.4`），就要用 Responses。

## 常见报错和对应改法

官方参考文档写明：连不上服务器时抛 `openai.APIConnectionError` 的子类；收到 4xx、5xx 时抛 `openai.APIStatusError` 的子类，带 `status_code` 和 `response`。按状态码对应如下：

| 异常类 / 状态码 | 常见原因 | 怎么改 |
|---|---|---|
| `AuthenticationError`（401） | Key 写错、没带上，或还在用 OpenAI 官方的 Key；OpenLux 对无效 Key 返回 `Invalid token (request id: ...)` | 重新复制 OpenLux 令牌；确认 `OPENAI_API_KEY` 在当前终端或进程里真的生效 |
| `NotFoundError`（404） | `base_url` 少写 `/v1` 或多写了一层 `/v1`；以 OpenLux 为例，路径不对会返回 404 `Invalid URL (...)`，括号里是实际请求的路径 | `base_url` 固定写 `https://api.openlux.ai/v1`，结尾不要再加接口路径 |
| `BadRequestError`（400）或 `NotFoundError`（404） | 模型名拼错，或模型不支持当前接口（比如用 Responses 调只支持 `openai` 的模型），具体以返回的报错信息为准 | 用第三步打印出的模型 ID；按价格页「支持接口」换 Chat Completions 或 Responses |
| `RateLimitError`（429） | 请求太快、触发限流 | 降低并发；SDK 默认会对 429 自动重试 2 次，仍失败就看报错信息里的原因 |
| `InternalServerError`（≥500） | 上游或网关临时出错 | SDK 默认自动重试 2 次；仍失败时记下 `request_id` 再找客服 |
| `APIConnectionError` / `APITimeoutError` | 网络不通、代理、证书问题，或请求超过超时时间 | 检查本机能否访问该域名；需要代理时按官方文档给 `http_client` 设 `proxy` |

排查时用得上的几个官方开关：

- **请求 ID**：捕获 `APIStatusError` 后，`exc.request_id` 就是这次失败请求的 ID，反馈问题时带上它。
- **超时**：默认 10 分钟，可用 `OpenAI(timeout=20.0)` 改，或用 `client.with_options(timeout=5.0)` 只改单次请求。
- **重试**：默认对连接错误、408、409、429 和 ≥500 自动重试 2 次，`max_retries=0` 关掉重试，方便看到第一次的真实报错。
- **日志**：设环境变量 `OPENAI_LOG=info`，或设成 `debug` 看更详细的日志。

一个捕获报错的最小写法（异常类名来自官方文档）：

```python
import openai

try:
    client.models.list()
except openai.APIConnectionError as e:
    print("连不上服务器：", e.__cause__)
except openai.APIStatusError as e:
    print(e.status_code, e.request_id)
```

## 判断是否接入成功

满足下面三条就算接好了：

1. `client.models.list()` 能打印出模型 ID，没有 401、404；
2. 用其中一个模型 ID 发一次 Chat Completions，`completion.choices[0].message.content` 有正常文字；
3. 如果项目要用 Responses，选一个价格页标了 `openai-response` 的模型，`response.output_text` 能拿到结果。

之后只要保持 `base_url`、Key 和模型 ID 三项一致，原来基于 OpenAI Python SDK 写的代码都可以按原样调用。

还没有 OpenLux 账号的话，可以先[注册 OpenLux 并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-python-sdk-relay-api-base-url-setup&utm_content=footer)。

## 同专题文章

- [OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求](https://a37836323.github.io/openlux-api-guides/news/openai-image-api-moderation-blocked-fix/)
- [OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-previous-response-not-found-fix/)
- [OpenAI Batch API 任务 failed、expired 或结果里报 batch_expired 怎么办：输入文件校验、24 小时窗口与错误文件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-batch-api-failed-expired-batch-expired-fix/)
- [OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API：set_default_openai_client、Base URL、Key 与模型设置，追踪报 401 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-relay-api-base-url-setup/)
- [OpenAI Embeddings 接口报 400、输入太长或数组超限怎么办：单条 8192 token、一次 2048 条、每请求 30 万 token 与空字符串逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-embeddings-400-input-too-long-8192-token-fix/)
- [OpenAI API 开 JSON 模式报 400「'messages' must contain the word 'json'」怎么办：json_object 的提示词要求、Responses 写法与改用 Structured Outputs](https://a37836323.github.io/openlux-api-guides/news/openai-api-400-json-object-must-contain-word-json-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
