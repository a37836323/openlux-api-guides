---
layout: default
title: "OpenAI Ruby SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用官方 OpenAI Ruby SDK（gem openai 1.15.0，Ruby 3.3+）接 OpenAI 兼容中转 API：base_url 或 OPENAI_BASE_URL 要带 /v1，Key 设置，models.list 验证，Responses 与 Chat Completions 最小请求、stream_raw 流式，以及 401、404、Missing credentials、超时重试和代理的排查。"
permalink: /news/openai-ruby-sdk-relay-api-base-url-setup/
date: 2026-12-18
---

> 更新日期：2026-12-18 · 一手来源：[OpenAI Ruby API Library](https://developers.openai.com/api/reference/ruby)

# OpenAI Ruby SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办

先说结论：用官方 Ruby SDK（gem `openai`）接 OpenAI 兼容中转，只要改两样——Base URL 和 Key。Base URL 用 `OpenAI::Client.new(base_url: "https://api.openlux.ai/v1")` 或环境变量 `OPENAI_BASE_URL`，**要带 `/v1`**；Key 用 `api_key:` 或环境变量 `OPENAI_API_KEY`。`openai.responses.create`、`openai.chat.completions.create`、`openai.models.list` 这些调用都不用改，只是把模型名换成中转在售的模型 ID。

本文依据是 OpenAI 官方 Ruby SDK 文档 [OpenAI Ruby API Library](https://developers.openai.com/api/reference/ruby)、官方仓库 [openai/openai-ruby](https://github.com/openai/openai-ruby) 的 README 和源码（按 v1.15.0 核对）；Python、Node.js、Go、Java 版本见本站另外几篇 SDK 教程。

## 适用版本和前提

| 项目 | 要求 | 出处 |
|---|---|---|
| SDK | gem `openai`，本文按 1.15.0 写（官方仓库当前最新版） | 官方 README、Releases |
| Ruby 版本 | 3.3.0 或更高；Ruby 3.2 只能停在 0.75.x，这条线不再单独维护 | 官方 README「Requirements」 |
| HTTP 实现 | 标准库 `net/http`，连接池用 `connection_pool` gem | 官方 README |
| 中转地址 | `https://api.openlux.ai/v1` | OpenLux 接入说明 |
| Key | 在 OpenLux 控制台「令牌」页创建：`https://www.openlux.ai/console/token` | OpenLux 控制台 |

用 Bundler 安装，在 `Gemfile` 里加一行（官方文档写法）：

```ruby
gem "openai", "~> 1.15.0"
```

项目还在 0.x 的，构造参数大体相同，但具体方法以你所用版本的文档为准；升级前先看官方的 Ruby SDK 1.0 迁移说明。

## 第一步：设置 Base URL——为什么一定要带 /v1

SDK 源码里，`base_url` 没传、`OPENAI_BASE_URL` 也没设时，默认值是 `https://api.openai.com/v1`。每个接口都是在 `base_url` 后面接一段相对路径：Responses 接 `responses`，Chat Completions 接 `chat/completions`，模型列表接 `models`。所以换成中转时，Base URL 要和官方默认值一样带上 `/v1`：

| 你填的 Base URL | SDK 实际请求 | 结果 |
|---|---|---|
| `https://api.openlux.ai/v1` | `https://api.openlux.ai/v1/chat/completions` | 正确 |
| `https://api.openlux.ai` | `https://api.openlux.ai/chat/completions` | 少了 `/v1`，路径对不上，请求失败 |
| `https://api.openlux.ai/v1/v1` | `https://api.openlux.ai/v1/v1/chat/completions` | 多了 `/v1`，返回 404 Invalid URL |
| `https://api.openlux.ai/v1/chat/completions` | 接口路径被拼了两次 | 只填到 `/v1`，接口路径交给 SDK |

## 第二步：配置客户端（两种写法）

**写法一：读环境变量，不改代码。** 源码里各参数没传时会读下面这些环境变量：

| 构造参数 | 环境变量 | 接中转时怎么填 |
|---|---|---|
| `base_url` | `OPENAI_BASE_URL` | `https://api.openlux.ai/v1` |
| `api_key` | `OPENAI_API_KEY` | 在 OpenLux 控制台创建的令牌 |
| `organization`、`project` | `OPENAI_ORG_ID`、`OPENAI_PROJECT_ID` | OpenAI 官方账号用的，中转不需要，建议不设 |

```sh
export OPENAI_BASE_URL="https://api.openlux.ai/v1"
export OPENAI_API_KEY="你的令牌"
```

```ruby
require "openai"

openai = OpenAI::Client.new
```

**写法二：在代码里显式写。** 显式传入的参数优先于环境变量：

```ruby
openai = OpenAI::Client.new(
  base_url: "https://api.openlux.ai/v1",
  api_key: ENV["OPENLUX_API_KEY"]
)
```

几个容易踩的点（来自 SDK 源码和 README）：

- `api_key` 没传、`OPENAI_API_KEY` 也读不到时，创建客户端就会抛 `ArgumentError`，提示「Missing credentials」。在 Rails、systemd、cron 里跑时，先确认进程真的拿到了这个环境变量。
- `base_url` 不能和 `data_residency`（按区域选 OpenAI 官方端点）、`provider`（Azure、Bedrock、Vertex）一起用：`provider` 和顶层 `base_url`、`api_key` 同时传会直接报 `ArgumentError`。接中转只用 `base_url` 和 `api_key`。
- README 写明：显式传入的 `base_url` 总会被保留，SDK 不会自动改写它。

## 第三步：用 /v1/models 和最小请求验证

先列模型，这一步能同时验证地址和 Key：

```ruby
page = openai.models.list
page.auto_paging_each do |model|
  puts(model.id)
end
```

能打印出一串模型 ID，说明 Base URL 和 Key 都对。再发一条最小的 Responses 请求（写法同官方文档，模型名换成上一步列出来的、或价格页上在售的 ID，例如 `gpt-6.2-sol`）：

```ruby
response = openai.responses.create(model: "gpt-6.2-sol", input: "只回复：连接正常")
puts(response.output_text)
```

某个模型能不能走 Responses，看 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里这个模型的 `supported_endpoint_types` 有没有 `openai-response`。只有 `openai` 的模型（例如 Claude、Gemini 系列走 OpenAI 兼容格式时）就用 Chat Completions：

```ruby
completion = openai.chat.completions.create(
  model: "claude-sonnet-5-5",
  messages: [{role: "user", content: "只回复：连接正常"}]
)
puts(completion.choices.first.message.content)
```

Chat Completions 要流式输出时注意：源码里 `chat.completions.create` 遇到 `stream: true` 会直接抛 `ArgumentError`，提示改用 `#stream_raw`。流式要这样写：

```ruby
stream = openai.chat.completions.stream_raw(
  model: "claude-sonnet-5-5",
  messages: [{role: "user", content: "写一句问候"}]
)
stream.each do |chunk|
  print(chunk.choices.first&.delta&.content)
end
```

Responses 的流式用官方文档里的 `openai.responses.stream(...)`。

## 常见报错：401、404 和连不上

官方文档列出了状态码和异常类的对应关系，异常都是 `OpenAI::Errors::APIError` 的子类：

| 状态码 / 异常 | 常见原因 | 怎么改 |
|---|---|---|
| 401 `AuthenticationError`，响应里是 `Invalid token` | Key 填错、复制时多了空格、令牌被删或停用；或环境变量没读到 | 打印 `ENV["OPENAI_API_KEY"].to_s.length` 确认读到了；到控制台「令牌」页核对，必要时新建一个 |
| 404 `NotFoundError`，路径里出现 `/v1/v1/` | Base URL 写成了 `.../v1/v1`，或代码里自己又拼了一次 `/v1` | Base URL 只写到 `https://api.openlux.ai/v1` |
| 404 或提示模型不存在 | 模型名不是中转在售的 ID | 用 `openai.models.list` 列出的 ID 原样填写 |
| 改了 `OPENAI_BASE_URL` 不生效 | 代码里写死了 `base_url:`（显式参数优先） | 搜一下代码和初始化文件里的 `base_url:` |
| 创建客户端就抛 `ArgumentError` | 没有任何凭据，或 `provider` 和 `base_url`、`api_key` 混用 | 只传 `base_url` 和 `api_key` |
| 429 `RateLimitError` | 请求过快被限流 | SDK 默认已自动重试 2 次，仍失败就降低并发，按响应里的错误说明处理 |
| `APIConnectionError`、`APITimeoutError` | 网络、代理、证书问题或超时 | 见下一节 |

排查时把状态码和请求 ID 打出来，写法来自官方 README：

```ruby
begin
  openai.models.list
rescue OpenAI::Errors::APIStatusError => e
  warn("status=#{e.status} request_id=#{e.request_id}")
  raise
end
```

## 超时、重试、代理和日志

- **超时**：官方文档写明默认 600 秒超时，超时抛 `OpenAI::Errors::APITimeoutError`。全部请求在 `OpenAI::Client.new(timeout: 30)` 里设，单次请求用 `request_options: {timeout: 30}`。
- **重试**：默认自动重试 2 次，带短暂的指数退避；408、409、429 和 5xx 会重试。程序自己已经有重试的，用 `OpenAI::Client.new(max_retries: 0)` 关掉 SDK 的，免得请求翻倍。另外，请求体不能重放时（比如直接传入的原始 `IO` 上传）不会自动重试。
- **代理**：官方 README 提到 Ruby 的 `Net::HTTP` 会使用进程的代理设置。连不上时先确认 `https_proxy`、`no_proxy` 这类环境变量是不是你想要的值。
- **日志**：设 `OPENAI_LOG=info`（更详细用 `debug`），或在构造时传 `log_level:`，显式参数优先于环境变量。日志里能看到每次请求的路径和状态码，最适合用来确认请求有没有打到 `/v1/...`。把日志发给别人之前，先检查里面有没有 Key。

## 自查清单

1. Ruby 是 3.3.0 或更高，`Gemfile` 里是 `gem "openai"`，`bundle install` 之后版本对得上。
2. Base URL 是 `https://api.openlux.ai/v1`，没有多写或少写 `/v1`，也没把接口路径写进去。
3. Key 来自控制台「令牌」页，进程里确实能读到；没有同时传 `provider` 或 `data_residency`。
4. `openai.models.list` 能列出模型；模型名照列表原样填写。
5. 用 Responses 前，确认模型的 `supported_endpoint_types` 含 `openai-response`；Chat Completions 流式用 `stream_raw`。

还没有 Key 的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-ruby-sdk-relay-api-base-url-setup&utm_content=footer)，在控制台「令牌」页创建后按上面的步骤配置。

## 同专题文章

- [换成 GPT-6.2 Astra / Sol 后调用失败怎么改：工具调用要走 Responses，reasoning_effort 不能填 none，temperature、top_p、logprobs、flex 要去掉](https://a37836323.github.io/openlux-api-guides/news/gpt-6-2-astra-sol-migration-tools-responses-fix/)
- [OpenAI API 报 403 misalignment_policy_violation 怎么办：Agent 对话被安全监控停止，不要自动重试，先核对已执行的操作](https://a37836323.github.io/openlux-api-guides/news/openai-api-403-misalignment-policy-violation-fix/)
- [OpenAI Java SDK 怎么接入 OpenAI 兼容中转 API：baseUrl、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-java-sdk-relay-api-base-url-setup/)
- [OpenAI Go SDK 怎么接入 OpenAI 兼容中转 API：option.WithBaseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-go-sdk-relay-api-base-url-setup/)
- [OpenAI API 流式输出 usage 是 null、拿不到 token 用量怎么办：Chat Completions 加 stream_options.include_usage，Responses 看 response.completed](https://a37836323.github.io/openlux-api-guides/news/openai-api-stream-usage-null-include-usage-fix/)
- [OpenAI Node.js / TypeScript SDK 怎么接入 OpenAI 兼容中转 API：baseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-node-sdk-relay-api-base-url-setup/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
