---
layout: default
title: "Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用 Anthropic 官方 Go SDK（anthropic-sdk-go/v2）调 Claude 中转 API：option.WithBaseURL 或 ANTHROPIC_BASE_URL 只填到域名不带 /v1，Key 用 WithAPIKey 或 ANTHROPIC_API_KEY；附凭据优先级（ant 登录凭据会顶上）、模型写法、验证步骤和 401、404 等报错对照。"
permalink: /news/anthropic-go-sdk-relay-api-base-url-setup/
date: 2026-12-12
---

> 更新日期：2026-12-12 · 一手来源：[Anthropic Go SDK 官方文档](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/go)

# Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办

用官方 Go 库 `github.com/anthropics/anthropic-sdk-go/v2` 调 Claude 时，接中转 API 只要改两处：地址用 `option.WithBaseURL(...)` 或环境变量 `ANTHROPIC_BASE_URL` 指到中转域名，**不要带 `/v1`**；Key 用 `option.WithAPIKey(...)` 或环境变量 `ANTHROPIC_API_KEY` 换成中转平台的令牌。`client.Messages.New`、`client.Messages.NewStreaming` 的写法都不用改。Go 版最容易踩的坑有三个：地址多写 `/v1`（报 404）；没设 Key 时 SDK 会接着去找 `ant` 命令行登录留下的官方凭据，把它发给中转地址（报 401）；在代码里同时传了 `WithAPIKey` 和 `WithAuthToken`（每个请求都失败）。

本文依据 Anthropic 官方材料：[Go SDK 文档（platform.claude.com）](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/go)、[WIF reference 的 Credential precedence 一节](https://platform.claude.com/docs/en/manage-claude/wif-reference)、[SDK middleware](https://platform.claude.com/docs/en/cli-sdks-libraries/middleware)，以及官方仓库 [anthropic-sdk-go](https://github.com/anthropics/anthropic-sdk-go) 中 `client.go`、`option/requestoption.go` 的源码注释。核对时 Go 模块最新版本是 v2.21.0（2026-12-10 发布）。

## 先看结论：要改哪几处

| 配置项 | 代码里的写法 | 环境变量 | 对接 OpenLux 填什么 |
|---|---|---|---|
| 地址 | `option.WithBaseURL("…")` | `ANTHROPIC_BASE_URL` | `https://api.openlux.ai`（不带 `/v1`） |
| Key | `option.WithAPIKey("…")` | `ANTHROPIC_API_KEY` | 在 OpenLux 控制台「令牌」页创建的令牌 |
| 令牌（二选一） | `option.WithAuthToken("…")` | `ANTHROPIC_AUTH_TOKEN` | 同上，和 Key 只留一个 |
| 模型 | `MessageNewParams` 的 `Model` 字段 | — | 价格页在售、且支持 anthropic 接口的模型 ID |

为什么不带 `/v1`：官方源码里默认地址是 `https://api.anthropic.com/`，只到域名；Messages 接口的路径 `v1/messages`、模型列表的 `v1/models` 都由 SDK 自己拼在后面。`WithBaseURL` 还会自动给路径补上结尾的 `/`。所以填 `https://api.openlux.ai/v1` 时，实际请求会变成 `/v1/v1/messages`，OpenLux 网关返回 404 `Invalid URL (POST /v1/v1/messages)`。

## 准备：Go 版本、依赖、令牌和模型

1. Go 版本：官方要求 **Go 1.25 及以上**。
2. 依赖：`go get github.com/anthropics/anthropic-sdk-go/v2`。注意模块路径带 `/v2`，官方说明 2.0.0 起改用 API 版本 `2026-10-21`；老项目里的 `github.com/anthropics/anthropic-sdk-go`（不带 `/v2`）是旧主版本，升级要按官方迁移说明改。
3. 令牌：在 OpenLux 控制台令牌页 `https://www.openlux.ai/console/token` 创建，放进环境变量或密钥管理，不要写死在代码里、不要提交到仓库。
4. 模型：只能填 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里在售、并且 `supported_endpoint_types` 包含 `anthropic` 的模型 ID，否则不能走 `/v1/messages`。

下面是 2026-12-12 价格接口里的部分 Claude 模型，以价格页实时显示为准：

| 模型 ID | 支持的接口 | 能否用 Anthropic Go SDK |
|---|---|---|
| `claude-opus-5-5` | anthropic、openai、gemini | 可以 |
| `claude-sonnet-5-5` | anthropic、openai、gemini | 可以 |
| `claude-haiku-5-5` | anthropic、openai | 可以 |
| `claude-fable-5-2` | anthropic、openai | 可以 |

**模型名直接写字符串**：Go SDK 里 `anthropic.Model` 是 `string` 的别名，`anthropic.ModelClaudeSonnet5_5` 这类常量本身就是字符串 `"claude-sonnet-5-5"`。中转平台的模型 ID 不一定都有对应常量，直接写 `Model: "claude-sonnet-5-5"` 即可，不用等 SDK 加常量。

## 方法一：只用环境变量，代码里 NewClient() 不传参数

官方源码注释写明，不传凭据参数时，`anthropic.NewClient()` 会读取 `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN` 和 `ANTHROPIC_BASE_URL`。macOS / Linux 下：

```bash
export ANTHROPIC_BASE_URL="https://api.openlux.ai"
export ANTHROPIC_API_KEY="你的 OpenLux 令牌"
```

Windows PowerShell 写成 `$env:ANTHROPIC_BASE_URL="https://api.openlux.ai"`。代码沿用官方示例，只把模型换成字符串：

```go
client := anthropic.NewClient()
message, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
	Model:     "claude-sonnet-5-5",
	MaxTokens: 1024,
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("用一句话介绍你自己。")),
	},
})
if err != nil {
	panic(err.Error())
}
for _, block := range message.Content {
	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
		fmt.Println(textBlock.Text)
	}
}
```

import 写 `context`、`fmt` 和 `github.com/anthropics/anthropic-sdk-go/v2`。同一份代码在官方地址和中转地址之间切换，只改环境变量。

**`MaxTokens` 一定要写**：官方文档特别提醒，SDK 不检查必填字段，没设的 `MaxTokens` 会按 `0` 发出去，接口可能接受这个值并且不返回任何内容。看到「请求成功但没有文字」，先查这一项。

## 方法二：在 NewClient 里传 WithBaseURL 和 WithAPIKey

一个进程要同时连多个地址，或者不想依赖全局环境变量时，在构造时传选项：

```go
client := anthropic.NewClient(
	option.WithBaseURL("https://api.openlux.ai"),
	option.WithAPIKey(os.Getenv("OPENLUX_API_KEY")),
)
```

需要额外 import `os` 和 `github.com/anthropics/anthropic-sdk-go/v2/option`。官方源码对凭据选项的规则是：

- 代码里传了一个凭据选项（`WithAPIKey`、`WithAuthToken` 等），客户端就只用它，**不再从环境变量或本机配置文件读取凭据**；`ANTHROPIC_BASE_URL` 仍然会读，但后面写的 `WithBaseURL` 会覆盖它。
- 同时传了两个**不同**的凭据选项（比如 `WithAPIKey` 和 `WithAuthToken`），每个请求都会报错并点名这两个选项。只留一个。
- 选项也可以在单次请求时传，比如 `client.Messages.New(ctx, params, option.WithMaxRetries(5))`，只对这一次生效。

要走公司代理或自定义 TLS 时，官方的做法是用 `option.WithHTTPClient(...)` 换掉默认的 `http.Client`；每个 SDK 客户端只用一个 HTTP 客户端，设置后替换默认值。

## 设了地址还报 401：查清实际生效的是哪个凭据

官方文档的 Credential precedence 表给出了 SDK 找凭据的顺序，**第一个找到的就用，后面的不再看**：

| 顺序 | 来源 | 对接中转时要注意 |
|---|---|---|
| 1 | 代码里传的凭据选项 | 盖过下面所有来源；确认传的是 OpenLux 令牌 |
| 2 | `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN` | 两个都设了时，Go SDK 用 `ANTHROPIC_API_KEY`，并在日志里打一次警告 |
| 3 | `ANTHROPIC_PROFILE` 指定的配置 | 读 `~/.config/anthropic/configs/<名字>.json` |
| 4 | 联合身份环境变量 | `ANTHROPIC_FEDERATION_RULE_ID` 等三项都设了才生效 |
| 5 | 当前激活的配置 | `~/.config/anthropic/active_config`，没有就找名为 `default` 的配置 |

第 3、5 两项是最隐蔽的坑：官方说明，用 `ant auth login` 在本机登录过之后，**不传参数创建的客户端会自己找到这份登录凭据**。如果你只设了 `ANTHROPIC_BASE_URL`，忘了设 `ANTHROPIC_API_KEY`（或者设在了另一个终端里），SDK 就会拿 Anthropic 官方的登录令牌去请求 OpenLux，结果是 401。排查时按这个顺序看：

1. 在代码里打印 `os.Getenv("ANTHROPIC_BASE_URL")` 和 `os.Getenv("ANTHROPIC_API_KEY") != ""`（只打印是否为空，不要打印 Key 本身）。用 IDE、systemd、Docker 启动的进程不一定继承你终端里 `export` 的变量。
2. 搜代码里有没有 `option.WithAPIKey(`、`option.WithAuthToken(`、`option.WithBaseURL(`，确认传进去的值来自哪里。
3. 机器上有 `~/.config/anthropic/` 目录、或者设过 `ANTHROPIC_PROFILE` / `ANTHROPIC_CONFIG_DIR` 的，最稳妥的办法是在代码里显式传 `option.WithAPIKey(...)`，让配置文件不参与。

OpenLux 的 `/v1/messages` 同时接受 `x-api-key` 和 `Authorization: Bearer` 两种鉴权头，所以令牌放在 `ANTHROPIC_API_KEY` 还是 `ANTHROPIC_AUTH_TOKEN` 都能鉴权，关键是确保实际生效的是 OpenLux 的令牌。

## 验证：先查模型列表，再发一条最小请求

第一步，用同一个令牌请求模型列表，能列出模型就说明地址和令牌都对：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

第二步，`go run` 方法一的代码。终端打印出模型的回答、`err` 为 `nil`，就算接通。之后再逐个验证流式输出（`client.Messages.NewStreaming`，循环 `stream.Next()` 后检查 `stream.Err()`）、工具调用等功能。

想看 SDK 实际发出的地址，有两个官方办法：调试时给客户端或单次请求加 `option.WithDebugLog(nil)`；或者用 `option.WithMiddleware` 写一个中间件，在 `next(req)` 前后打印 `req.URL` 和响应状态码。看到地址里出现 `/v1/v1/` 就是 Base URL 多写了 `/v1`。调试日志可能带上请求内容，排查完关掉，也不要原样贴到公开的地方。

## 常见报错对照

接口返回非成功状态码时，Go SDK 返回 `*anthropic.Error`，官方建议用 `errors.As` 取出来，看 `StatusCode`、`RequestID`，必要时用 `DumpRequest(true)`、`DumpResponse(true)` 打印完整请求和响应（内容可能涉及请求正文，不要原样贴到公开的地方）。连不上地址这类不是接口返回的错误，类型是 `*url.Error`。

| 现象 | 原因 | 改法 |
|---|---|---|
| 401 `Invalid token (request id: ...)` | 令牌错了、没带，或生效的是本机 `ant` 登录凭据 / 旧 Key | 按上一节查凭据顺序，显式传 OpenLux 令牌，再用 `/v1/models` 验证 |
| 404 `Invalid URL (POST /v1/v1/messages)` | Base URL 多写了 `/v1` | 只填 `https://api.openlux.ai` |
| 提示模型不存在或不可用 | 模型 ID 写错、已下架，或该模型不支持 anthropic 接口 | 对照价格页的模型 ID 和 `supported_endpoint_types`，`Model` 直接写字符串 |
| 每个请求都报错，提示两个凭据选项冲突 | 同时传了 `WithAPIKey` 和 `WithAuthToken` 等不同凭据选项 | 只保留一个 |
| 请求成功但没有文字输出 | `MaxTokens` 没设，按 0 发出 | 在 `MessageNewParams` 里写上 `MaxTokens` |
| `streaming is required for operations that may take longer than 10 minutes` | 不开流式又把 `MaxTokens` 设得很大，SDK 估算会超过 10 分钟 | 官方推荐改用 `NewStreaming`；或传 `option.WithRequestTimeout(...)` |
| 429、5xx、超时 | 限流、服务繁忙或网络问题 | SDK 默认已重试 2 次（共 3 次尝试）；仍失败就降低并发、稍后再试，`option.WithMaxRetries(n)` 可调整 |
| `*url.Error`，连接被拒或超时 | 地址写错、代理不通 | 检查 Base URL 拼写和网络；需要代理时用 `option.WithHTTPClient` 换成配好代理的 `http.Client` |

超时方面，官方说明默认每次尝试的非流式请求 10 分钟超时；流式开始后 5 分钟没有数据会失败，可用 `option.WithStreamIdleTimeout()` 调整。要限制整个调用（含重试）的总时长，用带超时的 `context`。

401 的报错原文和 `/v1/v1/messages` 的 404 原文来自 OpenLux 网关；凭据顺序、配置目录来自官方 WIF reference；`MaxTokens`、错误类型、重试、超时来自官方 Go SDK 文档；环境变量读取、默认地址、凭据选项冲突的规则来自官方仓库源码注释。

## 开通 OpenLux

需要一个提供 Anthropic Messages 接口的 Claude 中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=anthropic-go-sdk-relay-api-base-url-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-csharp-sdk-relay-api-base-url-setup/)
- [Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-refusal-fallback-fix/)
- [Claude Compliance API 删除项目会连带删 remote sessions 吗？自动化删除前怎么避免聊天数据丢失](https://a37836323.github.io/openlux-api-guides/news/claude-compliance-api-delete-project-remote-sessions/)
- [Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？](https://a37836323.github.io/openlux-api-guides/news/claude-message-batch-opentelemetry-traceparent-disable-spans/)
- [Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-computer-use-tool-type-not-supported-fix/)
- [Anthropic Java SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-java-sdk-relay-api-base-url-setup/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
