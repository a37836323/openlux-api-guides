---
layout: default
title: "OpenAI Go SDK 怎么接入 OpenAI 兼容中转 API：option.WithBaseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用官方 OpenAI Go SDK（openai-go v4）接 OpenAI 兼容中转 API：option.WithBaseURL 或 OPENAI_BASE_URL 要带 /v1、Key 设置、Models.List 验证、Chat Completions 与 Responses 最小请求，以及 401、404、HTTP 被拒、超时重试的排查。"
permalink: /news/openai-go-sdk-relay-api-base-url-setup/
date: 2026-12-13
---

> 更新日期：2026-12-13 · 一手来源：[OpenAI Go API reference](https://developers.openai.com/api/reference/go)

# OpenAI Go SDK 怎么接入 OpenAI 兼容中转 API：option.WithBaseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办

先说结论：用官方 Go SDK `github.com/openai/openai-go/v4` 接 OpenAI 兼容中转，只要改两样——Base URL 和 Key。Base URL 用 `option.WithBaseURL("https://api.openlux.ai/v1")` 或环境变量 `OPENAI_BASE_URL`，**要带 `/v1`**；Key 用 `option.WithAPIKey(...)` 或环境变量 `OPENAI_API_KEY`。代码里的 `client.Chat.Completions.New`、`client.Responses.New`、`client.Models.List` 都不用改，只是把模型名换成中转在售的模型 ID。

本文依据是 OpenAI 官方 Go SDK 文档 [OpenAI Go API reference](https://developers.openai.com/api/reference/go) 和官方仓库 [openai/openai-go](https://github.com/openai/openai-go) 的源码；Python、Node.js 版本见本站另外两篇 SDK 教程。

## 适用版本和前提

| 项目 | 要求 | 出处 |
|---|---|---|
| SDK 版本 | v4（import 路径 `github.com/openai/openai-go/v4`），本文按 v4.7.0 写 | 官方 README |
| Go 版本 | v4 需要 Go 1.26 或更高；官方建议用 1.26.9 / 1.27.2 及以后的补丁版本（含 HTTP/2 安全修复） | 官方 README |
| 只能停在 Go 1.25 | 固定 SDK v3.74.0 | 官方 README |
| Go 1.22～1.24 | 固定 SDK v3.44.0 | 官方 README |
| 中转地址 | `https://api.openlux.ai/v1`（必须 HTTPS） | OpenLux 接入说明 |
| Key | 在 OpenLux 控制台「令牌」页创建：`https://www.openlux.ai/console/token` | OpenLux 控制台 |

安装（固定版本）：

```sh
go get -u 'github.com/openai/openai-go/v4@v4.7.0'
```

如果项目还停在 v3，import 路径、可用参数以你所用那个版本的 README 为准；从 v3 升级先看官方仓库里的 v4 迁移指南。

## 第一步：设置 Base URL——为什么一定要带 /v1

SDK 源码里，默认地址是 `option.WithEnvironmentProduction()` 设的 `https://api.openai.com/v1/`，所有接口都按相对路径拼在它后面，例如 Chat Completions 是 `chat/completions`、模型列表是 `models`。所以你换成中转时，Base URL 要和官方默认地址一样带上 `/v1`：

| 你填的 Base URL | SDK 实际请求 | 结果 |
|---|---|---|
| `https://api.openlux.ai/v1` | `https://api.openlux.ai/v1/chat/completions` | 正确 |
| `https://api.openlux.ai/v1/` | 同上（末尾斜杠可有可无，SDK 会自动补） | 正确 |
| `https://api.openlux.ai` | `https://api.openlux.ai/chat/completions` | 少了 `/v1`，路径对不上，请求失败 |
| `https://api.openlux.ai/v1/v1` | `https://api.openlux.ai/v1/v1/chat/completions` | 多了 `/v1`，返回 404 Invalid URL |
| `http://api.openlux.ai/v1` | 不会发出带 Key 的请求 | SDK 拒绝远程 HTTP，直接报错 |

`option.WithBaseURL` 的源码会在路径末尾自动补 `/`，所以写不写末尾斜杠都可以。官方文档还写明：带鉴权的请求必须走 HTTPS，`OPENAI_BASE_URL` 或 `option.WithBaseURL` 指向远程 HTTP 地址时，SDK 在附上 Key 之前就会报错；`option.WithUnsafeAllowHTTP()` 只放行 localhost 和本机回环地址，不能用来连远程中转。

## 第二步：在代码里配置客户端

最直接的写法，把地址和 Key 都显式传进去：

```go
client := openai.NewClient(
	option.WithBaseURL("https://api.openlux.ai/v1"),
	option.WithAPIKey(os.Getenv("OPENLUX_API_KEY")),
)
```

也可以完全不改代码，只设环境变量。`openai.NewClient` 会先调用 `DefaultClientOptions()`，按源码读取这些变量：

| 环境变量 | 作用 | 接中转时怎么填 |
|---|---|---|
| `OPENAI_BASE_URL` | 等同 `option.WithBaseURL` | `https://api.openlux.ai/v1` |
| `OPENAI_API_KEY` | 等同 `option.WithAPIKey` | 在 OpenLux 控制台创建的令牌 |
| `OPENAI_ORG_ID`、`OPENAI_PROJECT_ID` | OpenAI 官方账号的组织、项目 | 中转用不到，建议不设 |
| `OPENAI_CUSTOM_HEADERS` | 每行一个「名称: 值」，加到所有请求上 | 一般不需要 |

优先级：环境变量先读，`openai.NewClient(...)` 里传的选项排在后面，所以**代码里显式写的 `option.WithBaseURL` 会覆盖 `OPENAI_BASE_URL`**（官方文档在 mTLS 一节也写明了这一点）。排错时如果改了环境变量不生效，先搜一下代码里有没有写死的 `WithBaseURL`。另外，选项既可以给客户端，也可以给单次请求，单次请求里的设置只影响那一次。

## 第三步：用 /v1/models 和最小请求验证

先列模型，这一步能同时验证地址和 Key：

```go
page, err := client.Models.List(context.Background())
if err != nil {
	panic(err)
}
for _, m := range page.Data {
	fmt.Println(m.ID)
}
```

能打印出一串模型 ID，说明 Base URL 和 Key 都对。再发一条最小的 Chat Completions 请求（模型名用上一步列出来的、或价格页上在售的 ID，例如 `gpt-6.2-sol`）：

```go
completion, err := client.Chat.Completions.New(context.Background(), openai.ChatCompletionNewParams{
	Model: "gpt-6.2-sol",
	Messages: []openai.ChatCompletionMessageParamUnion{
		openai.UserMessage("只回复：连接正常"),
	},
})
if err != nil {
	panic(err)
}
fmt.Println(completion.Choices[0].Message.Content)
```

`Model` 字段的类型 `ChatModel` 在 SDK 里就是 `string` 的别名，可以直接写字符串，不必只用 SDK 自带的 `openai.ChatModelXxx` 常量。

要用 Responses API，写法和官方 README 一致，地址同样是 `/v1`：

```go
resp, err := client.Responses.New(context.Background(), responses.ResponseNewParams{
	Input: responses.ResponseNewParamsInputUnion{OfString: openai.String("只回复：连接正常")},
	Model: "gpt-6.2-sol",
})
if err != nil {
	panic(err)
}
fmt.Println(resp.OutputText())
```

某个模型能不能走 Responses，看 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里这个模型的 `supported_endpoint_types` 有没有 `openai-response`；只有 `openai` 的模型就只用 Chat Completions。

## 常见报错：401、404 和连不上

SDK 遇到非 2xx 响应时返回 `*openai.Error`。官方文档提醒：`Error.Error()` 只给出状态码和标准描述，要按状态码判断请用 `errors.As`：

```go
var apierr *openai.Error
if errors.As(err, &apierr) {
	fmt.Println("status:", apierr.StatusCode)
}
```

`apierr.DumpRequest`、`apierr.DumpResponse`、`RawJSON` 能看到完整的请求和响应，但官方文档明确说这些内容可能带 Authorization 头和密钥，**打日志、发给别人之前先删掉 Key**。

| 现象 | 常见原因 | 怎么改 |
|---|---|---|
| 401，响应里是 `Invalid token` | Key 填错、复制时多了空格、令牌被删或停用；或环境变量没读到 | 打印 `os.Getenv("OPENAI_API_KEY")` 的长度确认读到了；到控制台「令牌」页核对，必要时新建一个 |
| 404，路径里出现 `/v1/v1/` | Base URL 写成了 `.../v1/v1`，或代码里自己又拼了一次 `/v1` | Base URL 只写到 `https://api.openlux.ai/v1` |
| 请求失败，地址里缺 `/v1` | Base URL 写成了 `https://api.openlux.ai` | 补上 `/v1` |
| 404 或提示模型不存在 | 模型名不是中转在售的 ID（SDK 自带的 `openai.ChatModelXxx` 常量不一定在售） | 用 `client.Models.List` 列出的 ID 原样填写 |
| 改了 `OPENAI_BASE_URL` 还是请求官方地址 | 代码里写死了 `option.WithBaseURL`，它会覆盖环境变量 | 删掉写死的那行，或直接改它 |
| 报错说不允许 HTTP | Base URL 用了 `http://` | 改成 `https://` |
| 连接错误、超时 | 网络、代理问题 | 见下一节 |

## 超时、重试和代理

- **超时**：官方文档写明 SDK 默认不设超时，要用 `context.WithTimeout` 控制整个请求的生命周期；重试时 context 的计时不会重新开始。要给每次尝试单独限时，用 `option.WithRequestTimeout(20*time.Second)`。
- **重试**：默认自动重试 2 次，带短暂的指数退避，重试范围是连接错误、408、409、429 和 500 以上。你的程序已经自己做了重试的话，用 `option.WithMaxRetries(0)` 关掉 SDK 的重试，免得请求翻倍；想多试几次可以给单次请求传 `option.WithMaxRetries(5)`。
- **代理**：需要走 HTTP 代理时，用 `option.WithHTTPClient` 传一个自己配好 Transport 的 `*http.Client`。官方文档提醒：换了 HTTP 客户端之后，重定向、代理和超时策略都由你自己负责；只接受一个 HTTP 客户端，后传的会覆盖先传的。
- **调试**：官方 README 提到调试时可以加 `option.WithDebugLog(nil)`；把调试输出贴给别人之前，同样先检查里面有没有 Key。

## 自查清单

1. `go.mod` 里是 `github.com/openai/openai-go/v4`，Go 版本不低于 1.26（或按上表固定旧版 SDK）。
2. Base URL 是 `https://api.openlux.ai/v1`，没有多写或少写 `/v1`，是 HTTPS。
3. Key 来自控制台「令牌」页，环境变量或 `option.WithAPIKey` 至少有一处生效。
4. `client.Models.List` 能列出模型；模型名照列表原样填写。
5. 用 Responses 前，确认模型的 `supported_endpoint_types` 含 `openai-response`。

还没有 Key 的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-go-sdk-relay-api-base-url-setup&utm_content=footer)，在控制台「令牌」页创建后按上面的步骤配置。

## 同专题文章

- [OpenAI API 流式输出 usage 是 null、拿不到 token 用量怎么办：Chat Completions 加 stream_options.include_usage，Responses 看 response.completed](https://a37836323.github.io/openlux-api-guides/news/openai-api-stream-usage-null-include-usage-fix/)
- [OpenAI Node.js / TypeScript SDK 怎么接入 OpenAI 兼容中转 API：baseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-node-sdk-relay-api-base-url-setup/)
- [OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-python-sdk-relay-api-base-url-setup/)
- [OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求](https://a37836323.github.io/openlux-api-guides/news/openai-image-api-moderation-blocked-fix/)
- [OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-previous-response-not-found-fix/)
- [OpenAI Batch API 任务 failed、expired 或结果里报 batch_expired 怎么办：输入文件校验、24 小时窗口与错误文件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-batch-api-failed-expired-batch-expired-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
