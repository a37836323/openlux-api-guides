---
layout: default
title: "Anthropic Python SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "Anthropic Python SDK（pip install anthropic）接 Claude 中转 API：base_url 或 ANTHROPIC_BASE_URL 填 https://api.openlux.ai（不带 /v1），ANTHROPIC_API_KEY 放中转令牌，附凭据优先级、代理设置、验证方法和 401、404、超时等报错对照。"
permalink: /news/anthropic-python-sdk-relay-api-base-url-setup/
date: 2026-12-03
---

> 更新日期：2026-12-03 · 一手来源：[Anthropic 官方文档](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python)

# Anthropic Python SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办

用官方 Python 包 `anthropic` 调 Claude 时，接中转 API 只要改两处：把 `base_url`（或环境变量 `ANTHROPIC_BASE_URL`）指到中转地址，**不要带 `/v1`**；把 Key 换成中转平台的令牌（`ANTHROPIC_API_KEY` 或构造参数 `api_key`）。代码里的 `client.messages.create(...)` 等调用不用改。最常见的两个坑是地址多写了 `/v1`（报 404），以及环境里还留着别的凭据导致 SDK 没用你以为的那个 Key（报 401）。

本文依据 Anthropic 官方文档：[Python SDK（platform.claude.com）](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python)、[Authentication](https://platform.claude.com/docs/en/manage-claude/authentication)、[Credential precedence](https://platform.claude.com/docs/en/manage-claude/wif-reference#credential-precedence) 和 [Claude API errors](https://platform.claude.com/docs/en/api/errors)。TypeScript SDK 的官方页面没有写自定义地址的设置项，不在本文范围内。

## 先看结论：要改哪几处

| 要改的地方 | 官方提供的写法 | 填什么 |
|---|---|---|
| 地址 | 构造参数 `base_url=...`，或环境变量 `ANTHROPIC_BASE_URL` | `https://api.openlux.ai`（不带 `/v1`） |
| Key | 构造参数 `api_key=...`，或环境变量 `ANTHROPIC_API_KEY`（默认读取） | 在 OpenLux 控制台「令牌」页创建的令牌 |
| 模型 | `client.messages.create(model="...")` | 价格页在售、且支持 anthropic 接口的模型 ID |
| 代理（可选） | `http_client=DefaultHttpxClient(proxy="...")` | 你自己的 HTTP 代理地址 |

为什么不带 `/v1`：官方 API 概览写明 Claude API 的地址是 `https://api.anthropic.com`，Messages 接口路径是 `POST /v1/messages`；Python SDK 文档里自定义地址的示例也只写到主机和端口（`base_url="http://my.test.server.example.com:8083"`）。SDK 会自己在后面拼 `/v1/messages`，所以 `base_url` 只填到域名。

## 准备：Python 版本、安装、令牌和模型

1. Python 版本：官方要求 **Python 3.10 或更高**。从 0.x 升上来的项目，先看官方的 v1 迁移说明。
2. 安装：`pip install anthropic`。想用 aiohttp 提升异步并发，可装 `pip install "anthropic[aiohttp]"`。
3. 令牌：在 OpenLux 控制台令牌页 `https://www.openlux.ai/console/token` 创建，放进环境变量，不要写死在代码里或提交到仓库（官方建议可以用 python-dotenv 放在 `.env` 文件里）。
4. 模型：只能填 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里在售的模型 ID，并且该模型的 `supported_endpoint_types` 要包含 `anthropic`，否则不能走 `/v1/messages`。

下面是 2026-12-03 价格接口里的部分 Claude 模型，以价格页实时显示为准：

| 模型 ID | 支持的接口 | 能否用 Anthropic Python SDK |
|---|---|---|
| `claude-opus-5-5` | anthropic、openai | 可以 |
| `claude-sonnet-5-5` | anthropic、openai | 可以 |
| `claude-haiku-5-5` | anthropic、openai | 可以 |
| `claude-fable-5-2` | anthropic、openai | 可以 |

## 方法一：只用环境变量（改动最少）

官方文档写明，客户端默认从 `ANTHROPIC_API_KEY` 读取 Key；HTTP 客户端一节的示例注释也写明地址可以用 `ANTHROPIC_BASE_URL` 环境变量代替 `base_url` 参数。macOS / Linux 下：

```bash
export ANTHROPIC_BASE_URL="https://api.openlux.ai"
export ANTHROPIC_API_KEY="你的 OpenLux 令牌"
```

代码保持官方写法即可：

```python
from anthropic import Anthropic

client = Anthropic()
message = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "用一句话介绍你自己。"}],
)
for block in message.content:
    if block.type == "text":
        print(block.text)
```

这种方式的好处是同一份代码在官方地址和中转地址之间切换时，只改环境变量。Windows PowerShell 用 `$env:ANTHROPIC_BASE_URL="https://api.openlux.ai"` 的写法设置。

## 方法二：在代码里传 base_url 和 api_key

不想依赖环境变量，或者一个进程里要同时连多个地址时，直接传构造参数：

```python
import os
from anthropic import Anthropic

client = Anthropic(
    base_url="https://api.openlux.ai",
    api_key=os.environ["OPENLUX_API_KEY"],
)
```

异步客户端 `AsyncAnthropic` 接受同样的参数。需要走公司代理时，官方给出的方式是传 `http_client`：

```python
from anthropic import Anthropic, DefaultHttpxClient

client = Anthropic(
    base_url="https://api.openlux.ai",
    http_client=DefaultHttpxClient(proxy="http://你的代理地址:端口"),
)
```

官方特别提醒：要用 `DefaultHttpxClient` / `DefaultAsyncHttpxClient`，才能保留 SDK 默认的超时和连接数设置；`http_client` 必须是 `httpx2` 的客户端，传入单独安装的 `httpx` 包里的客户端会报 `TypeError`。

## 设了 Key 还报 401：先查凭据优先级

官方 Credential precedence 一节写明，SDK 按下面的顺序找凭据，**先找到的生效**：

| 顺序 | 来源 | 对接中转时要注意 |
|---|---|---|
| 1 | 构造参数里传的 Key 或令牌 | 优先级最高，覆盖其他所有来源 |
| 2 | 环境变量 `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN` | 设了就不再看后面的登录凭据 |
| 3 | `ANTHROPIC_PROFILE` 指定的配置 | 一般是 Anthropic 官方账号的配置 |
| 4 | 工作负载身份联合（WIF）的一组环境变量 | 同上 |
| 5 | 当前激活的配置（如 `ant auth login` 登录后写入的） | 同上 |

据此排查 401：

- 本机用 `ant auth login` 登录过 Anthropic 官方账号、又没设 `ANTHROPIC_API_KEY` 时，SDK 会用官方登录凭据去请求中转地址，中转平台不认，返回 401。设好 `ANTHROPIC_API_KEY` 或传 `api_key` 即可。
- 官方提醒：环境变量设成**空字符串**也可能占住它在优先级里的位置，导致认证失败。不用的变量要 `unset`，不要写成 `VAR=""`。
- `ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN` 同时设置时谁优先，官方页面没有写。OpenLux 的 `/v1/messages` 同时接受 `x-api-key` 和 `Authorization: Bearer` 两种请求头，用哪个变量放令牌都能鉴权，但建议只留一个，免得把旧的官方 Key 带过去。

## 验证：先查模型列表，再发一条最小请求

第一步，用同一个令牌请求模型列表。能列出模型，就说明令牌有效：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

第二步，运行方法一或方法二的最小示例。终端打印出模型的回答，且没有抛出 `AuthenticationError`、`NotFoundError`，就算接通。之后再加流式输出、工具调用等功能时，逐个单独验证，不要一次全打开。

排查时可以设置 `ANTHROPIC_LOG=debug`（或 `info`）打开 SDK 的日志。调试日志可能带有请求内容，排查完记得关掉。

## 常见报错对照

| 现象 | 原因 | 改法 |
|---|---|---|
| `AuthenticationError`，401 `Invalid token (request id: ...)` | 令牌错了、没带，或 SDK 用了别的凭据 | 换成 OpenLux 令牌，按上一节查凭据优先级，再用 `/v1/models` 验证 |
| `NotFoundError`，404 `Invalid URL (POST /v1/v1/messages)` | `base_url` 多写了 `/v1` | 只填 `https://api.openlux.ai` |
| 提示模型不存在或不可用 | 模型 ID 写错、已下架，或该模型不支持 anthropic 接口 | 对照价格页的模型 ID 和 `supported_endpoint_types` |
| `APIConnectionError` / `APITimeoutError` | 连不上地址、代理不通，或请求超时 | 检查网络和代理；默认超时 10 分钟，可用 `timeout=` 调整 |
| `TypeError`（传 `http_client` 时） | 传了 `httpx` 包的客户端 | 改用 `DefaultHttpxClient` |
| 非流式请求直接抛 `ValueError` | SDK 估计该请求会超过约 10 分钟（`max_tokens` 很大又没开流式） | 改用 `stream=True` 或 `client.messages.stream(...)`；也可以在客户端或单次请求上显式设置 `timeout` |
| `RateLimitError`（429）、`OverloadedError`（529） | 限流或服务繁忙 | SDK 默认已自动重试 2 次；仍失败就降低并发、稍后重试，可用 `max_retries=` 调整 |

401 的报错原文和 `/v1/v1/messages` 的 404 原文来自 OpenLux 网关；异常类名、默认重试、默认超时和长请求 `ValueError` 的规则来自官方 Python SDK 文档和 Claude API errors 页的「SDK error types」一节。

## 开通 OpenLux

需要一个提供 Anthropic Messages 接口的 Claude 中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=anthropic-python-sdk-relay-api-base-url-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [Claude API 报 403「The account linked to this API key does not have permission for this endpoint」怎么办：工作区角色、Key 归属与 402 billing_error 逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-403-permission-error-402-billing-error-fix/)
- [Claude API 报 400「You have reached your specified API usage limits」怎么办：自设消费限额、工作区限额与 429 月度上限怎么区分](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-specified-api-usage-limits-fix/)
- [为什么 Claude Enterprise Analytics API 的 web_search_count 变高了？历史报表要不要重拉？](https://a37836323.github.io/openlux-api-guides/news/claude-enterprise-analytics-api-counts-changed/)
- [Claude API 开结构化输出或 strict 工具报 400「Schema is too complex for compilation」「Unsupported regex feature in pattern field」怎么办：Schema 限制与改法](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-structured-outputs-schema-too-complex-regex-fix/)
- [Claude API 报 400「"thinking.type.enabled" is not supported for this model」或「adaptive thinking is not supported on this model」怎么办：按模型选 adaptive 还是 enabled，budget_tokens 换成 effort](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-thinking-type-enabled-not-supported-fix/)
- [Claude API 在浏览器里直接调用报 CORS 错误或 401「CORS requests are not allowed for this Organization」怎么办：dangerouslyAllowBrowser、请求头与改走后端](https://a37836323.github.io/openlux-api-guides/news/claude-api-browser-cors-requests-not-allowed-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
