---
layout: default
title: "Anthropic Java SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用 Anthropic 官方 Java SDK 调 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL 只填到域名不带 /v1，Key 用 ANTHROPIC_API_KEY 或 ANTHROPIC_AUTH_TOKEN，系统属性优先于环境变量；附模型写法、验证步骤和 401、404 等异常对照。"
permalink: /news/anthropic-java-sdk-relay-api-base-url-setup/
date: 2026-12-11
---

> 更新日期：2026-12-11 · 一手来源：[Anthropic Java SDK 文档](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/java)

# Anthropic Java SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办

用官方 Java 库 `com.anthropic:anthropic-java` 调 Claude 时，接中转 API 只要改两处：把地址 `baseUrl`（环境变量 `ANTHROPIC_BASE_URL`，或系统属性 `anthropic.baseUrl`）指到中转地址，**不要带 `/v1`**；把 Key 换成中转平台的令牌（`ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN`）。`client.messages().create(...)`、`createStreaming(...)` 这些调用都不用改。最常见的坑有三个：地址多写了 `/v1`（报 404）、JVM 启动参数里残留的 `-Danthropic.baseUrl` / `-Danthropic.apiKey` 盖过了环境变量（报 401 或请求发到了别处）、模型名不在 SDK 自带的常量里（改用字符串写法）。

本文依据 Anthropic 官方材料：[Java SDK 文档（platform.claude.com）](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/java) 和 [Claude API errors](https://platform.claude.com/docs/en/api/errors)（「SDK error types」的 Java 一栏）。文档核对时的 SDK 版本是 3.19.0。

## 先看结论：要改哪几处

官方文档的「Configuration options」表给出了三种设置方式，下面一行一个配置项：

| 配置项 | 构造器方法 | 系统属性 | 环境变量 | 对接 OpenLux 填什么 |
|---|---|---|---|---|
| 地址 | `baseUrl` | `anthropic.baseUrl` | `ANTHROPIC_BASE_URL` | `https://api.openlux.ai`（不带 `/v1`） |
| Key | `apiKey` | `anthropic.apiKey` | `ANTHROPIC_API_KEY` | 在 OpenLux 控制台「令牌」页创建的令牌 |
| 令牌（二选一） | `authToken` | `anthropic.authToken` | `ANTHROPIC_AUTH_TOKEN` | 同上，和 `apiKey` 只留一个 |
| 模型 | `MessageCreateParams.builder().model(...)` | — | — | 价格页在售、且支持 anthropic 接口的模型 ID |

为什么不带 `/v1`：官方表格里 `baseUrl` 的默认值是 `https://api.anthropic.com`，只到域名，Messages 接口的 `/v1/messages` 路径由 SDK 自己拼上。所以中转地址也只填到域名；填成 `https://api.openlux.ai/v1`，请求就会变成 `/v1/v1/messages`，OpenLux 网关会返回 404 `Invalid URL (POST /v1/v1/messages)`。

## 准备：Java 版本、依赖、令牌和模型

1. Java 版本：官方要求 **Java 8 或更高**。文档里的示例按 JDK 25 的精简源文件写（`void main()`、`IO.println()`），在更早的 JDK 上把 `IO.println(...)` 换成 `System.out.println(...)`，并放进类的 `public static void main(String[] args)` 里即可。
2. 依赖：Gradle 写 `implementation("com.anthropic:anthropic-java:3.19.0")`；Maven 写 `groupId` 为 `com.anthropic`、`artifactId` 为 `anthropic-java` 的依赖。版本号以官方文档当前写的为准。
3. 令牌：在 OpenLux 控制台令牌页 `https://www.openlux.ai/console/token` 创建，放进环境变量或密钥管理，不要写进代码或提交到仓库。
4. 模型：只能填 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里在售的模型 ID，并且该模型的 `supported_endpoint_types` 要包含 `anthropic`，否则不能走 `/v1/messages`。

下面是 2026-12-11 价格接口里的部分 Claude 模型，以价格页实时显示为准：

| 模型 ID | 支持的接口 | 能否用 Anthropic Java SDK |
|---|---|---|
| `claude-opus-5-5` | anthropic、openai、gemini | 可以 |
| `claude-sonnet-5-5` | anthropic、openai、gemini | 可以 |
| `claude-haiku-5-5` | anthropic、openai | 可以 |
| `claude-fable-5-2` | anthropic、openai | 可以 |

## 方法一：只用环境变量，代码用 fromEnv()

官方示例的 `AnthropicOkHttpClient.fromEnv()` 会读取 `ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、`ANTHROPIC_BASE_URL` 三个环境变量（以及对应的系统属性）。macOS / Linux 下：

```bash
export ANTHROPIC_BASE_URL="https://api.openlux.ai"
export ANTHROPIC_API_KEY="你的 OpenLux 令牌"
```

Windows PowerShell 用 `$env:ANTHROPIC_BASE_URL="https://api.openlux.ai"` 的写法。代码保持官方写法，只把模型换成字符串：

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();
MessageCreateParams params = MessageCreateParams.builder()
    .model("claude-sonnet-5-5")
    .maxTokens(1024L)
    .addUserMessage("用一句话介绍你自己。")
    .build();
Message message = client.messages().create(params);
message.content().stream()
    .flatMap(block -> block.text().stream())
    .forEach(textBlock -> System.out.println(textBlock.text()));
```

需要的 import 是 `com.anthropic.client.AnthropicClient`、`com.anthropic.client.okhttp.AnthropicOkHttpClient`、`com.anthropic.models.messages.Message`、`com.anthropic.models.messages.MessageCreateParams`。同一份代码在官方地址和中转地址之间切换时，只改环境变量。

**模型名为什么写字符串**：官方文档说明 `Model` 不是封闭的 Java 枚举，`Model.of("...")` 可以接受任意字符串，构造器的 `.model("...")` 字符串重载等同于 `Model.of(...)`。用 `Model.CLAUDE_OPUS_5_5` 这类常量也可以，但中转平台的模型 ID 不一定都有对应常量，直接照抄价格页上的 ID，不用等 SDK 加常量。

## 方法二：在构造器里传 baseUrl 和 apiKey

一个进程要同时连多个地址，或者不想依赖全局环境变量时，用构造器：

```java
AnthropicClient client = AnthropicOkHttpClient.builder()
    .baseUrl("https://api.openlux.ai")
    .apiKey(System.getenv("OPENLUX_API_KEY"))
    .build();
```

官方还给了两种相关写法：

- **先读环境再覆盖**：`AnthropicOkHttpClient.builder().fromEnv().apiKey("...").build()`，后面写的设置覆盖从环境读到的值。
- **临时换地址**：`client.withOptions(optionsBuilder -> { optionsBuilder.baseUrl("..."); })` 返回一个新客户端，复用原来的连接池和线程池，不影响原客户端。

官方建议同一个应用里**不要创建多个客户端**：每个客户端都有自己的连接池和线程池，共用一个效率更高。Spring 等框架里把它注册成单例即可。

需要走公司代理时，官方给的是构造器的 `proxy(...)` 方法（另需 import `java.net.Proxy`、`java.net.InetSocketAddress`）：

```java
AnthropicClient client = AnthropicOkHttpClient.builder()
    .fromEnv()
    .proxy(new Proxy(Proxy.Type.HTTP, new InetSocketAddress("你的代理主机", 8080)))
    .build();
```

## 设了 Key 还报 401 或 404：先查系统属性

Java SDK 和其他语言的 SDK 有一点不同：除了环境变量，还会读 JVM 系统属性，而且官方写明 **系统属性优先于环境变量**。排查时按下面的顺序看：

| 检查项 | 怎么看 | 对接中转时要注意 |
|---|---|---|
| 启动参数里的 `-Danthropic.baseUrl`、`-Danthropic.apiKey`、`-Danthropic.authToken` | 看启动脚本、`JAVA_TOOL_OPTIONS`、IDE 运行配置、容器的启动命令 | 它们会盖过 `ANTHROPIC_BASE_URL` 等环境变量；残留的官方地址或旧 Key 是常见原因 |
| 环境变量有没有进到 JVM | 在代码里打印 `System.getenv("ANTHROPIC_BASE_URL")` 是否为空（不要打印 Key 本身） | IDE、systemd、Docker 启动的进程不一定继承你终端里 `export` 的变量 |
| 构造器里是否又写了 `baseUrl`、`apiKey` | 搜索代码里的 `.baseUrl(`、`.apiKey(` | `fromEnv()` 之后再写的设置会覆盖环境变量 |
| 同时设了 `apiKey` 和 `authToken` | 看三处来源里两种凭据是否都有值 | 建议只留一个，免得带上旧的官方 Key |

OpenLux 的 `/v1/messages` 同时接受 `x-api-key` 和 `Authorization: Bearer` 两种鉴权头，所以令牌放 `ANTHROPIC_API_KEY` 还是 `ANTHROPIC_AUTH_TOKEN` 都能鉴权，关键是确保实际生效的是 OpenLux 的令牌。

## 验证：先查模型列表，再发一条最小请求

第一步，用同一个令牌请求模型列表。能列出模型，就说明地址和令牌都对：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

第二步，运行方法一的代码。终端打印出模型的回答，且没有抛出 `UnauthorizedException`、`NotFoundException`，就算接通。之后再加流式输出（`client.messages().createStreaming(params)`，返回的 `StreamResponse` 要放进 try-with-resources 关闭）、工具调用等功能时逐个单独验证。

排查时可以设环境变量 `ANTHROPIC_LOG=info`，需要更详细时设 `ANTHROPIC_LOG=debug`。官方文档说明 SDK 用的是 OkHttp 标准日志拦截器；debug 日志可能包含请求内容，排查完记得关掉，也不要把日志原样贴到公开的地方。

## 常见报错对照

异常类都在 `com.anthropic.errors` 包里，按 HTTP 状态码分：

| 现象 | 原因 | 改法 |
|---|---|---|
| `UnauthorizedException`，401 `Invalid token (request id: ...)` | 令牌错了、没带，或生效的是系统属性里的旧 Key | 换成 OpenLux 令牌，按上一节查系统属性和环境变量，再用 `/v1/models` 验证 |
| `NotFoundException`，404 `Invalid URL (POST /v1/v1/messages)` | `baseUrl` 多写了 `/v1` | 只填 `https://api.openlux.ai` |
| 提示模型不存在或不可用 | 模型 ID 写错、已下架，或该模型不支持 anthropic 接口 | 对照价格页的模型 ID 和 `supported_endpoint_types`，用 `.model("…")` 字符串写法 |
| `PermissionDeniedException`（403） | 官方说明是 Key 没有使用指定资源的权限 | 看报错信息里提到的是哪个资源或模型，换一个有权限的令牌或模型再试 |
| `RateLimitException`（429）、`OverloadedException`（529）、`InternalServerException`（5xx） | 限流、服务繁忙或服务端错误 | SDK 默认已重试 2 次（共 3 次尝试）；仍失败就降低并发、稍后再试，可用构造器的 `maxRetries(...)` 调整 |
| `AnthropicIoException` | 连不上地址、代理不通、客户端超时，或流式输出中途断开 | 检查网络和 `proxy(...)` 设置；超时可用构造器的 `timeout(Duration...)` 调整 |
| `SseException` | 流式输出过程中收到了错误事件 | 流式错误不会被 SDK 自动重试，需要在代码里捕获后自行处理 |

想统一处理，可以捕获 `AnthropicServiceException`（所有错误响应和流式错误事件），用 `statusCode()` 看状态码，用 `headers()` 读响应头，例如 `e.headers().values("retry-after")`。

超时和长请求：官方说明默认超时 10 分钟；流式请求在 `maxTokens` 很大时会按公式自动放宽，最长 60 分钟。`maxTokens` 设得很大又不开流式时，有的网络会掐掉长时间空闲的连接，官方建议长请求改用流式。

401 的报错原文和 `/v1/v1/messages` 的 404 原文来自 OpenLux 网关；异常类名来自官方 Claude API errors 页「SDK error types」的 Java 一栏；配置项、系统属性优先级、默认重试、超时、代理和日志来自官方 Java SDK 文档。

## 开通 OpenLux

需要一个提供 Anthropic Messages 接口的 Claude 中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=anthropic-java-sdk-relay-api-base-url-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-go-sdk-relay-api-base-url-setup/)
- [Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？](https://a37836323.github.io/openlux-api-guides/news/claude-message-batch-opentelemetry-traceparent-disable-spans/)
- [Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-computer-use-tool-type-not-supported-fix/)
- [Claude Admin API 密钥如何访问多个组织？创建入口和现有密钥处理方式](https://a37836323.github.io/openlux-api-guides/news/claude-admin-api-key-cross-organization/)
- [Claude API 用 web_search、代码执行时回答没写完、stop_reason 是 pause_turn 怎么办：把 content 原样回传续上，tools、container 不能变](https://a37836323.github.io/openlux-api-guides/news/claude-api-pause-turn-server-tools-continue-fix/)
- [Anthropic TypeScript SDK 怎么接入 Claude 中转 API：baseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-typescript-sdk-relay-api-base-url-setup/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
