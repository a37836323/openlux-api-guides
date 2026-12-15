---
layout: default
title: "Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用官方 Anthropic C# SDK（NuGet 包 Anthropic，v10 起为官方版）接 Claude 中转 API：BaseUrl 或 ANTHROPIC_BASE_URL 不带 /v1，ApiKey / AuthToken 设置，模型 ID 直接写字符串，/v1/models 验证，以及 401、404、凭据优先级、超时重试的排查。"
permalink: /news/anthropic-csharp-sdk-relay-api-base-url-setup/
date: 2026-12-15
---

> 更新日期：2026-12-15 · 一手来源：[Anthropic C# SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/csharp)

# Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办

用官方 .NET 库（NuGet 包 `Anthropic`）调 Claude 时，接中转 API 只要改两处：把 `BaseUrl`（环境变量 `ANTHROPIC_BASE_URL`）指到中转地址，**不要带 `/v1`**；把 Key 换成中转平台的令牌（`ApiKey` / `ANTHROPIC_API_KEY`，或 `AuthToken` / `ANTHROPIC_AUTH_TOKEN`）。`client.Messages.Create(...)`、`CreateStreaming(...)` 这些调用都不用改。最常见的坑有三个：地址多写了 `/v1`（报 404）、装错了包（3.x 及以下的 `Anthropic` 包是社区 SDK，不是官方 SDK）、模型名只会写 `Model.ClaudeOpus5_5` 这类常量（其实可以直接写字符串）。

本文依据 Anthropic 官方材料：[C# SDK 文档（platform.claude.com）](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/csharp)、[Claude API errors](https://platform.claude.com/docs/en/api/errors)（「SDK error types」的 C# 一栏）和 [WIF reference](https://platform.claude.com/docs/en/manage-claude/wif-reference)（凭据优先级）。核对时 GitHub 上最新发布是 v13.20.0（2026-12-10）。

## 先看结论：要改哪几处

官方文档「Client configuration」一节的表格只有三行，正好对应接中转要改的地方：

| 配置项 | 客户端属性 | 环境变量 | 官方默认值 | 对接 OpenLux 填什么 |
|---|---|---|---|---|
| 地址 | `BaseUrl` | `ANTHROPIC_BASE_URL` | `https://api.anthropic.com` | `https://api.openlux.ai`（不带 `/v1`） |
| Key | `ApiKey` | `ANTHROPIC_API_KEY` | 无 | 在 OpenLux 控制台「令牌」页创建的令牌 |
| 令牌（二选一） | `AuthToken` | `ANTHROPIC_AUTH_TOKEN` | 无 | 同上，和 `ApiKey` 只留一个 |
| 模型 | `MessageCreateParams.Model` | — | — | 价格页在售、且支持 anthropic 接口的模型 ID |

为什么不带 `/v1`：`BaseUrl` 的默认值 `https://api.anthropic.com` 只到域名，Messages 接口的 `/v1/messages` 路径由 SDK 自己拼上。所以中转地址也只填到域名；填成 `https://api.openlux.ai/v1`，请求就变成 `/v1/v1/messages`，OpenLux 网关会返回 404 `Invalid URL (POST /v1/v1/messages)`。

## 准备：包名、.NET 版本、令牌和模型

1. **装对包**：`dotnet add package Anthropic`。官方文档特别提醒，从 10 版起 `Anthropic` 包才是官方 SDK，3.X 及以下是社区 SDK（已改名 `tryAGI.Anthropic`）。项目里如果锁着 3.x 的版本号，本文的属性名和写法都对不上，先升级。
2. **.NET 版本**：官方要求 .NET Standard 2.0 或更高。
3. **API 版本**：官方说明每个大版本固定使用发布时的 API 版本，13.0.0 起使用 `2026-10-21`。
4. **令牌**：在 OpenLux 控制台令牌页 `https://www.openlux.ai/console/token` 创建，放进环境变量或密钥管理，不要写进代码或提交到仓库。
5. **模型**：只能填 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里在售的模型 ID，并且该模型的 `supported_endpoint_types` 要包含 `anthropic`，否则不能走 `/v1/messages`。

下面是 2026-12-15 价格接口里的部分 Claude 模型，以价格页实时显示为准：

| 模型 ID | 支持的接口 | 能否用 Anthropic C# SDK |
|---|---|---|
| `claude-opus-5-5` | anthropic、openai、gemini | 可以 |
| `claude-sonnet-5-5` | anthropic、openai、gemini | 可以 |
| `claude-haiku-5-5` | anthropic、openai | 可以 |
| `claude-fable-5-2` | anthropic、openai | 可以 |

## 方法一：只用环境变量，代码写 new AnthropicClient()

官方示例里的 `AnthropicClient client = new();` 会读取 `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、`ANTHROPIC_BASE_URL` 三个环境变量。macOS / Linux 下：

```bash
export ANTHROPIC_BASE_URL="https://api.openlux.ai"
export ANTHROPIC_API_KEY="你的 OpenLux 令牌"
```

Windows PowerShell 用 `$env:ANTHROPIC_BASE_URL="https://api.openlux.ai"` 的写法。代码保持官方写法，只把模型换成字符串：

```csharp
using System;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

MessageCreateParams parameters = new()
{
    MaxTokens = 1024,
    Messages = [new UserMessageParam { Content = "用一句话介绍你自己。" }],
    Model = "claude-sonnet-5-5",
};

var message = await client.Messages.Create(parameters);

foreach (var block in message.Content)
{
    if (block.TryPickText(out var textBlock))
    {
        Console.WriteLine(textBlock.Text);
    }
}
```

**模型名为什么能写字符串**：SDK 源码里 `MessageCreateParams.Model` 的类型是 `ApiEnum<string, Model>`，这个包装类型带有从 `string` 隐式转换的运算符，注释写明它用来处理「已知枚举成员以外的值」（见 [MessageCreateParams.cs](https://github.com/anthropics/anthropic-sdk-csharp/blob/main/src/Anthropic/Models/Messages/MessageCreateParams.cs) 和 [ApiEnum.cs](https://github.com/anthropics/anthropic-sdk-csharp/blob/main/src/Anthropic/Core/ApiEnum.cs)）。写 `Model.ClaudeSonnet5_5` 这类常量也行，但中转平台的模型 ID 不一定都有对应常量，直接照抄价格页上的 ID 更省事。

## 方法二：在代码里设 BaseUrl 和 ApiKey

一个进程要同时连多个地址，或者不想依赖全局环境变量时，在创建客户端时设置属性：

```csharp
using System;
using Anthropic;

AnthropicClient client = new()
{
    BaseUrl = "https://api.openlux.ai",
    ApiKey = Environment.GetEnvironmentVariable("OPENLUX_API_KEY"),
};
```

官方说明可以把两种方式混用：没在代码里设的项，仍从环境变量读。另外两种相关写法：

- **临时换地址或超时**：在任意客户端或服务上调用 `WithOptions`，用 C# 的 `with` 表达式改 `BaseUrl`、`Timeout`、`MaxRetries` 等选项。官方写明它复用原来的连接池和线程池，**不影响原客户端**。
- **接 Microsoft.Extensions.AI**：官方提供 `client.AsIChatClient("claude-sonnet-5-5")`，把 `AnthropicClient` 当 `IChatClient` 用，模型 ID 直接传字符串，地址和 Key 仍按上面的方式设置。

## 设了 Key 还报 401：先查凭据从哪来

官方 WIF reference 给出的凭据优先级是：**代码里传的凭据 > `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` > `ANTHROPIC_PROFILE` > 联合身份环境变量 > 当前激活的配置档**，第一个能拿到凭据的来源生效。排查时按下面的顺序看：

| 检查项 | 怎么看 | 对接中转时要注意 |
|---|---|---|
| 代码里是否又写了 `ApiKey`、`AuthToken`、`BaseUrl` | 搜索代码和配置绑定里的这三个属性 | 代码里的值优先于环境变量，残留的官方 Key 或地址是常见原因 |
| 环境变量有没有进到进程 | 在代码里打印 `ANTHROPIC_BASE_URL` 是否为空（不要打印 Key 本身） | IIS、Windows 服务、Docker、IDE 调试配置启动的进程不一定继承你终端里设的变量 |
| 变量被设成了空字符串 | 看启动脚本里有没有 `ANTHROPIC_API_KEY=""` 这类写法 | 官方提醒：空字符串也会占住优先级位置，不用的变量要删掉，不要置空 |
| 同时有 `ApiKey` 和 `AuthToken` | 看两种凭据是否都有值 | 建议只留一个，免得带上旧的官方 Key |
| 本机登录过 `ant` CLI 或配过 profile | 看有没有 `ANTHROPIC_PROFILE`、`~/.config/anthropic`（Windows 为 `%APPDATA%\Anthropic`） | 没设 Key 时 SDK 会去用这些官方凭据；对接中转时明确设置 `ApiKey` |

OpenLux 的 `/v1/messages` 同时接受 `x-api-key` 和 `Authorization: Bearer` 两种鉴权头，所以令牌放 `ApiKey` 还是 `AuthToken` 都能鉴权，关键是确保实际生效的是 OpenLux 的令牌。

## 验证：先查模型列表，再发一条最小请求

第一步，用同一个令牌请求模型列表。能列出模型，就说明地址和令牌都对：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

第二步，运行方法一的代码。控制台打印出模型的回答，且没有抛出 `AnthropicUnauthorizedException`、`AnthropicNotFoundException`，就算接通。之后再加流式输出（`client.Messages.CreateStreaming(parameters)`，返回 `IAsyncEnumerable`，用 `await foreach` 读）、工具调用等功能时逐个单独验证。

要看响应头排查问题，官方给的是在调用前加 `WithRawResponse`，例如 `client.WithRawResponse.Messages.Create(parameters)`，再读 `StatusCode` 和 `Headers`。官方说明这个 SDK 没有内置日志开关，需要记录请求时要自己写中间件；日志里可能带请求内容，不要原样贴到公开的地方。

## 常见报错对照

异常类在 `Anthropic.Exceptions` 命名空间里，按 HTTP 状态码分。子类会被父类捕获，所以 `catch` 时把窄的写在前面：

| 现象 | 原因 | 改法 |
|---|---|---|
| `AnthropicUnauthorizedException`，401 `Invalid token (request id: ...)` | 令牌错了、没带，或生效的是别处的旧 Key | 换成 OpenLux 令牌，按上一节查凭据来源，再用 `/v1/models` 验证 |
| `AnthropicNotFoundException`，404 `Invalid URL (POST /v1/v1/messages)` | `BaseUrl` 多写了 `/v1` | 只填 `https://api.openlux.ai` |
| 提示模型不存在或不可用 | 模型 ID 写错、已下架，或该模型不支持 anthropic 接口 | 对照价格页的模型 ID 和 `supported_endpoint_types`，用字符串写法 |
| `AnthropicForbiddenException`（403） | Key 没有使用指定资源的权限 | 看报错信息里提到的资源或模型，换一个有权限的令牌或模型再试 |
| `AnthropicRateLimitException`（429）、`AnthropicOverloadedException`（529）、`Anthropic5xxException` | 限流、服务繁忙或服务端错误 | SDK 默认对 408、409、429、5xx 和连接错误重试 2 次（共 3 次尝试）；仍失败就降低并发、稍后再试，可用 `MaxRetries` 调整 |
| `AnthropicIOException` | 响应到达前就连不上：地址写错、DNS 或代理不通 | 检查 `BaseUrl` 拼写和网络出口 |
| `TaskCanceledException`（.NET 自带） | 客户端超时，SDK 不再等待 | 用 `Timeout` 调大；长输出改用流式 |
| `IOException`（.NET 自带）、`AnthropicSseException` | 流式输出中途断开，或流里收到错误事件 | 在 `await foreach` 外层捕获后自行重发 |

想统一处理，可以捕获 `AnthropicServiceException`（所有错误响应和流式错误事件）；没有单独类的状态码（例如 402），官方建议捕获 `Anthropic4xxException` 再看 `StatusCode`。

超时规则：官方说明非流式请求默认 10 分钟超时，`MaxTokens` 低于 20,000 时会更短，最短 30 秒；流式请求开始后 5 分钟收不到数据就失败，可用 `StreamIdleTimeout` 调整。`MaxTokens` 设得大、又走网络较长的中转链路时，优先用 `CreateStreaming`。

401 的报错原文和 `/v1/v1/messages` 的 404 原文来自 OpenLux 网关；异常类名来自官方 Claude API errors 页「SDK error types」的 C# 一栏；配置项、重试、超时和 `WithOptions` 来自官方 C# SDK 文档；凭据优先级来自官方 WIF reference。

## 开通 OpenLux

需要一个提供 Anthropic Messages 接口的 Claude 中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=anthropic-csharp-sdk-relay-api-base-url-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-ruby-sdk-relay-api-base-url-setup/)
- [Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-refusal-fallback-fix/)
- [Claude Compliance API 删除项目会连带删 remote sessions 吗？自动化删除前怎么避免聊天数据丢失](https://a37836323.github.io/openlux-api-guides/news/claude-compliance-api-delete-project-remote-sessions/)
- [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-go-sdk-relay-api-base-url-setup/)
- [Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？](https://a37836323.github.io/openlux-api-guides/news/claude-message-batch-opentelemetry-traceparent-disable-spans/)
- [Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-computer-use-tool-type-not-supported-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
