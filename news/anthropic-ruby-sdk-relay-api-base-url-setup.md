---
layout: default
title: "Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用官方 Anthropic Ruby SDK（gem anthropic，2.x 使用 API 版本 2026-10-21）接 Claude 中转 API：base_url 或 ANTHROPIC_BASE_URL 不带 /v1，api_key / auth_token 设置，模型 ID 直接写字面值，/v1/models 验证，以及 401、404、凭据优先级、超时重试的排查。"
permalink: /news/anthropic-ruby-sdk-relay-api-base-url-setup/
date: 2026-12-16
---

> 更新日期：2026-12-16 · 一手来源：[Anthropic Ruby SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/ruby)

# Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办

用官方 Ruby 库（gem 名 `anthropic`）调 Claude 时，接中转 API 只要改两处：把 `base_url`（环境变量 `ANTHROPIC_BASE_URL`）指到中转地址，**不要带 `/v1`**；把 Key 换成中转平台的令牌（`api_key:` / `ANTHROPIC_API_KEY`，或 `auth_token:` / `ANTHROPIC_AUTH_TOKEN`）。`anthropic.messages.create(...)`、`anthropic.messages.stream(...)` 这些调用都不用改。最常见的坑有三个：地址多写了 `/v1`（报 404）、代码里还残留着官方 Key、模型名只会写 `Anthropic::Model::CLAUDE_OPUS_5_5` 这类常量（中转平台的模型 ID 可以直接写字面值）。

本文依据 Anthropic 官方材料：[Ruby SDK 文档（platform.claude.com）](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/ruby)、[Claude API errors](https://platform.claude.com/docs/en/api/errors)（「SDK error types」的 Ruby 一栏）、[WIF reference](https://platform.claude.com/docs/en/manage-claude/wif-reference)（凭据优先级），以及官方仓库 [anthropic-sdk-ruby](https://github.com/anthropics/anthropic-sdk-ruby) 里 `Anthropic::Client` 构造方法的参数说明（`base_url` 一项只写在源码注释里，官方文档页没有单列）。核对时 RubyGems 上最新版本是 2.21.0（2026-12-14 发布）。

## 先看结论：要改哪几处

| 配置项 | 构造参数 | 环境变量 | 官方默认值 | 对接 OpenLux 填什么 |
|---|---|---|---|---|
| 地址 | `base_url:` | `ANTHROPIC_BASE_URL` | `https://api.anthropic.com` | `https://api.openlux.ai`（不带 `/v1`） |
| Key | `api_key:` | `ANTHROPIC_API_KEY` | 无 | 在 OpenLux 控制台「令牌」页创建的令牌 |
| 令牌（二选一） | `auth_token:` | `ANTHROPIC_AUTH_TOKEN` | 无 | 同上，和 `api_key:` 只留一个 |
| 模型 | `model:` | — | — | 价格页在售、且支持 anthropic 接口的模型 ID |

为什么不带 `/v1`：`base_url` 的默认值 `https://api.anthropic.com` 只到域名，源码里 Messages 的请求路径写的是 `v1/messages`、模型列表是 `v1/models`，由 SDK 自己拼上。所以中转地址也只填到域名；填成 `https://api.openlux.ai/v1`，请求就变成 `/v1/v1/messages`，OpenLux 网关会返回 404 `Invalid URL (POST /v1/v1/messages)`。

`base_url` 的取值顺序（源码注释原意）：构造参数 > `ANTHROPIC_BASE_URL` > 配置档（profile）里的 `base_url` > 默认的 `https://api.anthropic.com`。也就是说，代码里写死了地址，环境变量就不起作用。

## 准备：Ruby 版本、安装、令牌和模型

1. **Ruby 版本**：官方要求 Ruby 3.2.0 或更高。
2. **安装**：官方写法是 `bundle add anthropic`。
3. **API 版本**：官方说明每个大版本固定使用发布时的 API 版本，2.0.0 起使用 `2026-10-21`。还在用 1.x 的项目，升级前先看官方的迁移说明。
4. **令牌**：在 OpenLux 控制台令牌页 `https://www.openlux.ai/console/token` 创建，放进环境变量或 Rails credentials 这类密钥管理里，不要写进代码或提交到仓库。
5. **模型**：只能填 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里在售的模型 ID，并且该模型的 `supported_endpoint_types` 要包含 `anthropic`，否则不能走 `/v1/messages`。

下面是 2026-12-16 价格接口里的部分 Claude 模型，以价格页实时显示为准：

| 模型 ID | 支持的接口 | 能否用 Anthropic Ruby SDK |
|---|---|---|
| `claude-opus-5-5` | anthropic、openai、gemini | 可以 |
| `claude-sonnet-5-5` | anthropic、openai、gemini | 可以 |
| `claude-haiku-5-5` | anthropic、openai | 可以 |
| `claude-fable-5-2` | anthropic、openai | 可以 |

## 方法一：只用环境变量，代码写 Anthropic::Client.new

不传参数的 `Anthropic::Client.new` 会读取 `ANTHROPIC_API_KEY`（没有时读 `ANTHROPIC_AUTH_TOKEN`）和 `ANTHROPIC_BASE_URL`。macOS / Linux 下：

```bash
export ANTHROPIC_BASE_URL="https://api.openlux.ai"
export ANTHROPIC_API_KEY="你的 OpenLux 令牌"
```

代码保持官方写法，只把模型换成价格页上的 ID：

```ruby
require "anthropic"

anthropic = Anthropic::Client.new

message = anthropic.messages.create(
  max_tokens: 1024,
  messages: [{role: "user", content: "用一句话介绍你自己。"}],
  model: :"claude-sonnet-5-5"
)

message.content.each do |block|
  puts block.text if block.type == :text
end
```

**模型名为什么能写字面值**：官方文档的 Enums 一节写明枚举参数是「宽松」类型，既可以传常量，也可以传字面值，并给了 `model: :"claude-opus-5-5"` 的写法；源码里 `model` 的类型标注是 `Symbol, String, Anthropic::Models::Model`。中转平台的模型 ID 不一定都有对应常量，照抄价格页上的 ID 更省事。

## 方法二：在代码里传 base_url 和 api_key

一个进程要同时连多个地址，或者不想依赖全局环境变量时，在构造客户端时传参数：

```ruby
anthropic = Anthropic::Client.new(
  base_url: "https://api.openlux.ai",
  api_key: ENV["OPENLUX_API_KEY"]
)
```

几条官方说明值得注意：

- **凭据参数只能传一个**：源码注释写明 `api_key:`、`auth_token:`、`credentials:`、`config:` 同时传两个以上会抛 `ArgumentError`。
- **客户端建一次就够**：官方说明每个 `Anthropic::Client` 自带一个默认 99 个连接的连接池，线程安全，建议整个应用只建一次（例如放进 Rails 的初始化文件），不要每次请求都 `new`。
- **超时和重试**：`timeout:` 默认 10 分钟（单位秒），`max_retries:` 默认 2，都可以在构造时或用 `request_options:` 按单次请求改。

## 设了 Key 还报 401：先查凭据从哪来

官方 WIF reference 给出的凭据优先级是：**代码里传的凭据 > `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` > `ANTHROPIC_PROFILE` > 联合身份环境变量 > 当前激活的配置档**，第一个能拿到凭据的来源生效。Ruby 源码注释补充了两点：`ANTHROPIC_API_KEY` 和 `ANTHROPIC_AUTH_TOKEN` 同时设置时用前者并警告一次；空字符串的变量按未设置处理。排查时按下面的顺序看：

| 检查项 | 怎么看 | 对接中转时要注意 |
|---|---|---|
| 代码里是否又传了 `api_key:`、`auth_token:`、`base_url:` | 搜索代码和初始化文件里的这三个参数 | 代码里的值优先于环境变量，残留的官方 Key 或地址是常见原因 |
| 环境变量有没有进到进程 | 在代码里打印 `ENV["ANTHROPIC_BASE_URL"]` 是否为空（不要打印 Key 本身） | Puma、Sidekiq、systemd、Docker 启动的进程不一定继承你终端里设的变量 |
| 同时设了两种令牌变量 | 看启动日志里有没有 `ANTHROPIC_API_KEY and ANTHROPIC_AUTH_TOKEN are both set` 警告 | 实际用的是 `ANTHROPIC_API_KEY`，建议只留一个 |
| 本机登录过 `ant` CLI 或配过 profile | 看有没有 `ANTHROPIC_PROFILE`、`~/.config/anthropic` | 没设 Key 时 SDK 会去用这些官方凭据；对接中转时明确设置 Key |

OpenLux 的 `/v1/messages` 同时接受 `x-api-key` 和 `Authorization: Bearer` 两种鉴权头，所以令牌放 `api_key:` 还是 `auth_token:` 都能鉴权，关键是确保实际生效的是 OpenLux 的令牌。

## 验证：先查模型列表，再发一条最小请求

第一步，用同一个令牌请求模型列表。能列出模型，就说明地址和令牌都对：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

也可以直接用 SDK 列出来（列表接口是分页的，`auto_paging_each` 会自动翻页）：

```ruby
anthropic.models.list.auto_paging_each { |model| puts model.id }
```

第二步，运行方法一的代码。终端打印出模型的回答，且没有抛出 `AuthenticationError`、`NotFoundError`，就算接通。之后再加流式输出（`anthropic.messages.stream(...)`，用 `stream.text.each` 逐段读）、工具调用等功能时逐个单独验证。

要看请求 ID 等响应头，官方说明 Ruby SDK 没有 `with_raw_response`，要用单次请求的中间件读取：在 `request_options: {middleware: [...]}` 里传一个 `lambda do |request, call_next| ... end`，从 `response.headers["request-id"]` 取值。

## 常见报错对照

异常类在 `Anthropic::Errors` 模块里，按 HTTP 状态码分。子类会被父类捕获，所以 `rescue` 时把窄的写在前面：

| 现象 | 原因 | 改法 |
|---|---|---|
| `AuthenticationError`，401 `Invalid token (request id: ...)` | 令牌错了、没带，或生效的是别处的旧 Key | 换成 OpenLux 令牌，按上一节查凭据来源，再用 `/v1/models` 验证 |
| `NotFoundError`，404 `Invalid URL (POST /v1/v1/messages)` | `base_url` 多写了 `/v1` | 只填 `https://api.openlux.ai` |
| 提示模型不存在或不可用 | 模型 ID 写错、已下架，或该模型不支持 anthropic 接口 | 对照价格页的模型 ID 和 `supported_endpoint_types` |
| `PermissionDeniedError`（403） | Key 没有使用指定资源的权限 | 看报错信息里提到的资源或模型，换一个有权限的令牌或模型再试 |
| `RateLimitError`（429）、`OverloadedError`（529）、`InternalServerError`（5xx） | 限流、服务繁忙或服务端错误 | SDK 默认对连接错误、超时、408、409、429、5xx 重试 2 次（共 3 次尝试）；仍失败就降低并发、稍后再试 |
| `APIConnectionError` | 连不上：地址写错、DNS 或代理不通 | 检查 `base_url` 拼写；看 `e.cause` 里的底层异常；要走代理可传 `proxy:`，不传时 `net/http` 读 `https_proxy` 等环境变量 |
| `APITimeoutError` | 客户端超时，SDK 不再等待（超时的请求默认也会重试） | 用 `timeout:` 调大；长输出改用流式 |

想统一处理，可以 `rescue Anthropic::Errors::APIStatusError`（所有错误响应和流里的错误事件），再看它的 `status`；没有单独类的状态码（例如 402），官方建议也这样处理。

超时规则：官方说明非流式请求默认 10 分钟超时；流式请求开始后 5 分钟收不到数据就失败，可用 `stream_idle_timeout` 调整（秒，`nil` 为不限）。`max_tokens` 设得大、又走网络较长的中转链路时，优先用流式。

401 的报错原文和 `/v1/v1/messages` 的 404 原文来自 OpenLux 网关；异常类名来自官方 Claude API errors 页「SDK error types」的 Ruby 一栏；安装、版本、重试、超时、连接池和中间件来自官方 Ruby SDK 文档；`base_url` 的默认值和取值顺序、凭据参数互斥、`proxy:` 来自官方仓库源码注释；凭据优先级来自官方 WIF reference。

## 开通 OpenLux

需要一个提供 Anthropic Messages 接口的 Claude 中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=anthropic-ruby-sdk-relay-api-base-url-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-csharp-sdk-relay-api-base-url-setup/)
- [Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-refusal-fallback-fix/)
- [Claude Compliance API 删除项目会连带删 remote sessions 吗？自动化删除前怎么避免聊天数据丢失](https://a37836323.github.io/openlux-api-guides/news/claude-compliance-api-delete-project-remote-sessions/)
- [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-go-sdk-relay-api-base-url-setup/)
- [Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？](https://a37836323.github.io/openlux-api-guides/news/claude-message-batch-opentelemetry-traceparent-disable-spans/)
- [Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-computer-use-tool-type-not-supported-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
