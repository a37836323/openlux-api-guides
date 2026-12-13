---
layout: default
title: "OpenAI Java SDK 怎么接入 OpenAI 兼容中转 API：baseUrl、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用官方 OpenAI Java SDK（openai-java 5.2.0）接 OpenAI 兼容中转 API：baseUrl、openai.baseUrl 或 OPENAI_BASE_URL 要带 /v1，Key 设置，models().list() 验证，Chat Completions 与 Responses 最小请求，以及 401、404、两个 Key 冲突、超时重试和代理的排查。"
permalink: /news/openai-java-sdk-relay-api-base-url-setup/
date: 2026-12-14
---

> 更新日期：2026-12-14 · 一手来源：[OpenAI Java API Library](https://developers.openai.com/api/reference/java)

# OpenAI Java SDK 怎么接入 OpenAI 兼容中转 API：baseUrl、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办

先说结论：用官方 Java SDK `com.openai:openai-java` 接 OpenAI 兼容中转，只要改两样——Base URL 和 Key。Base URL 用构建器的 `.baseUrl("https://api.openlux.ai/v1")`、系统属性 `openai.baseUrl` 或环境变量 `OPENAI_BASE_URL`，**要带 `/v1`**；Key 用 `.apiKey(...)`、系统属性 `openai.apiKey` 或环境变量 `OPENAI_API_KEY`。`client.chat().completions().create`、`client.responses().create`、`client.models().list()` 这些调用都不用改，只是把模型名换成中转在售的模型 ID。

本文依据是 OpenAI 官方 Java SDK 文档 [OpenAI Java API Library](https://developers.openai.com/api/reference/java)、官方仓库 [openai/openai-java](https://github.com/openai/openai-java) 的 README、示例代码和源码；Python、Node.js、Go 版本见本站另外几篇 SDK 教程。

## 适用版本和前提

| 项目 | 要求 | 出处 |
|---|---|---|
| SDK 版本 | `com.openai:openai-java`，本文按 5.2.0 写（Maven Central 当前最新） | 官方 README、Maven Central |
| Java 版本 | 通用 SDK 构件要求 Java 8 或更高，各构件的具体下限见仓库里的版本支持策略 | 官方 README |
| 只用 Responses 的项目 | 可以改依赖 `com.openai:openai-java-responses`，客户端用 `OpenAIResponsesOkHttpClient.fromEnv()` | 官方 README |
| Spring Boot 2 starter | `openai-java-spring-boot-starter` 已于 2026-07-27 停止支持，最后版本 4.45.0；新项目直接依赖 `openai-java` 并自己提供 `OpenAIClient` Bean | 官方 README |
| 中转地址 | `https://api.openlux.ai/v1` | OpenLux 接入说明 |
| Key | 在 OpenLux 控制台「令牌」页创建：`https://www.openlux.ai/console/token` | OpenLux 控制台 |

Gradle：

```kotlin
implementation("com.openai:openai-java:5.2.0")
```

Maven：

```xml
<dependency>
  <groupId>com.openai</groupId>
  <artifactId>openai-java</artifactId>
  <version>5.2.0</version>
</dependency>
```

项目还停在 4.x 的，构建器写法大体相同，但具体类名和参数以你所用版本的 README 为准；升级前先看官方仓库里的 v5 迁移文档。

## 第一步：设置 Base URL——为什么一定要带 /v1

官方文档的配置表写明，`baseUrl` 的默认值是 `https://api.openai.com/v1`。SDK 源码里，每个接口都是在 `baseUrl` 后面追加路径段，例如 Chat Completions 追加 `chat`、`completions`，模型列表追加 `models`。所以换成中转时，Base URL 要和官方默认值一样带上 `/v1`：

| 你填的 Base URL | SDK 实际请求 | 结果 |
|---|---|---|
| `https://api.openlux.ai/v1` | `https://api.openlux.ai/v1/chat/completions` | 正确 |
| `https://api.openlux.ai` | `https://api.openlux.ai/chat/completions` | 少了 `/v1`，路径对不上，请求失败 |
| `https://api.openlux.ai/v1/v1` | `https://api.openlux.ai/v1/v1/chat/completions` | 多了 `/v1`，返回 404 Invalid URL |
| `https://api.openlux.ai/v1/chat/completions` | 接口路径被拼了两次 | 只填到 `/v1`，接口路径交给 SDK |

## 第二步：配置客户端（三种写法）

**写法一：全部读环境，不改代码。** `OpenAIOkHttpClient.fromEnv()` 会按官方配置表读取下面这些设置，**系统属性优先于环境变量**：

| 构建器方法 | 系统属性 | 环境变量 | 接中转时怎么填 |
|---|---|---|---|
| `baseUrl` | `openai.baseUrl` | `OPENAI_BASE_URL` | `https://api.openlux.ai/v1` |
| `apiKey` | `openai.apiKey` | `OPENAI_API_KEY` | 在 OpenLux 控制台创建的令牌 |
| `organization`、`project` | `openai.orgId`、`openai.projectId` | `OPENAI_ORG_ID`、`OPENAI_PROJECT_ID` | OpenAI 官方账号用的，中转不需要，建议不设 |

```sh
export OPENAI_BASE_URL="https://api.openlux.ai/v1"
export OPENAI_API_KEY="你的令牌"
```

```java
OpenAIClient client = OpenAIOkHttpClient.fromEnv();
```

**写法二：在代码里显式写。**

```java
OpenAIClient client = OpenAIOkHttpClient.builder()
    .baseUrl("https://api.openlux.ai/v1")
    .apiKey(System.getenv("OPENLUX_API_KEY"))
    .build();
```

**写法三：先读环境，再覆盖其中几项。** 官方文档给的组合写法是先调 `.fromEnv()`，再调 `.apiKey(...)` 等方法，后写的覆盖先读到的值。

两个容易踩的点（来自 SDK 源码）：

- 同时设了 `OPENAI_API_KEY` 和 `AZURE_OPENAI_KEY` 时，`fromEnv()` 会直接抛 `IllegalArgumentException`，提示两个 Key 只能设一个。接中转时把 `AZURE_OPENAI_KEY` 去掉。
- `baseUrl` 和 `dataResidency`（按区域选 OpenAI 官方端点）不能在同一个构建器里一起用，会报「baseUrl and dataResidency are mutually exclusive」。接中转只用 `baseUrl`。

官方文档还提醒：同一个应用里不要建多个客户端，每个客户端都有自己的连接池和线程池；临时要换地址或重试次数，用 `client.withOptions(...)`，它复用原来的连接池，也不影响原客户端。

## 第三步：用 /v1/models 和最小请求验证

先列模型，这一步能同时验证地址和 Key。写法来自官方示例 `ModelListExample`：

```java
client.models().list().autoPager()
    .forEach(model -> System.out.println(model.idOrThrow()));
```

能打印出一串模型 ID，说明 Base URL 和 Key 都对。再发一条最小的 Chat Completions 请求（写法来自官方示例 `CompletionsExample`，模型名换成上一步列出来的、或价格页上在售的 ID，例如 `gpt-6.2-sol`）：

```java
ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
    .model("gpt-6.2-sol")
    .addUserMessage("只回复：连接正常")
    .build();

client.chat().completions().create(params).choicesOrThrow().stream()
    .flatMap(choice -> choice.messageOrThrow().content().stream())
    .forEach(System.out::println);
```

`model(...)` 在源码里有接收字符串的重载，可以直接写中转的模型 ID，不必只用 SDK 自带的 `ChatModel.XXX` 常量（常量里的模型不一定在中转在售）。

要用 Responses API，写法同官方示例 `ResponsesExample`，地址同样是 `/v1`：

```java
ResponseCreateParams params = ResponseCreateParams.builder()
    .input("只回复：连接正常")
    .model("gpt-6.2-sol")
    .build();

client.responses().create(params).outputOrThrow().stream()
    .flatMap(item -> item.message().stream())
    .flatMap(message -> message.contentOrThrow().stream())
    .flatMap(content -> content.outputText().stream())
    .forEach(text -> System.out.println(text.textOrThrow()));
```

某个模型能不能走 Responses，看 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里这个模型的 `supported_endpoint_types` 有没有 `openai-response`；只有 `openai` 的模型（例如 Claude、Gemini 系列走 OpenAI 兼容格式时）就只用 Chat Completions。

## 常见报错：401、404 和连不上

官方文档列出了 HTTP 状态码和异常类的对应关系，异常都是非受检异常，基类是 `OpenAIServiceException`：

| 状态码 / 异常 | 常见原因 | 怎么改 |
|---|---|---|
| 401 `UnauthorizedException`，响应里是 `Invalid token` | Key 填错、复制时多了空格、令牌被删或停用；或环境变量没读到 | 打印 `System.getenv("OPENAI_API_KEY")` 的长度确认读到了；到控制台「令牌」页核对，必要时新建一个 |
| 404 `NotFoundException`，路径里出现 `/v1/v1/` | Base URL 写成了 `.../v1/v1`，或代码里自己又拼了一次 `/v1` | Base URL 只写到 `https://api.openlux.ai/v1` |
| 404 或提示模型不存在 | 模型名不是中转在售的 ID | 用 `client.models().list()` 列出的 ID 原样填写 |
| 改了 `OPENAI_BASE_URL` 不生效 | 设了同名系统属性 `openai.baseUrl`（优先级更高），或代码里写死了 `.baseUrl(...)` | 搜一下启动参数里的 `-Dopenai.baseUrl` 和代码里的 `baseUrl(` |
| 启动就抛 `IllegalArgumentException` | `OPENAI_API_KEY` 和 `AZURE_OPENAI_KEY` 同时设置 | 只留 `OPENAI_API_KEY` |
| 429 `RateLimitException` | 请求过快被限流 | SDK 默认已自动重试 2 次，仍失败就降低并发，按响应里的错误说明处理 |
| `OpenAIIoException` | 网络、代理、证书问题 | 见下一节 |

排查时可以从异常里拿状态码和请求 ID：源码里 `OpenAIServiceException` 有 `statusCode()` 和 `requestId()`，响应没有 `x-request-id` 头时 `requestId()` 返回空的 `Optional`。可以这样打出来：

```java
try {
    client.models().list();
} catch (OpenAIServiceException e) {
    System.err.println("status=" + e.statusCode() + " requestId=" + e.requestId().orElse("-"));
    throw e;
}
```

## 超时、重试、代理和日志

- **超时**：官方文档写明默认 10 分钟超时。可以用 `RequestOptions.builder().timeout(Duration.ofSeconds(30)).build()` 给单次请求设，也可以在构建器上 `.timeout(Duration.ofSeconds(30))` 给全部请求设。注意：如果你用 `.okHttpClient(...)` 传入一个普通的 `new okhttp3.OkHttpClient()`，读写超时会从 10 分钟变成 OkHttp 默认的 10 秒，长回答容易中途断开；官方建议同时加 `.timeout(com.openai.core.Timeout.builder().build())` 保留 SDK 的默认值。
- **重试**：默认自动重试 2 次，带短暂的指数退避，只重试连接错误、408、409、429 和 5xx。程序自己已经有重试的，用 `.maxRetries(0)` 关掉 SDK 的，免得请求翻倍。
- **代理**：用构建器的 `.proxy(new Proxy(Proxy.Type.HTTP, new InetSocketAddress("代理主机", 端口)))`；代理要账号密码时，官方文档给的是 `.proxyAuthenticator(...)`。
- **日志**：设 `OPENAI_LOG=info`（更详细用 `debug`），或在构建器上 `.logLevel(LogLevel.INFO)`。把日志发给别人之前，先检查里面有没有 Key。

## 自查清单

1. 依赖是 `com.openai:openai-java`（或只用 Responses 的 `openai-java-responses`），Java 版本满足要求。
2. Base URL 是 `https://api.openlux.ai/v1`，没有多写或少写 `/v1`，也没把接口路径写进去。
3. Key 来自控制台「令牌」页；没有同时设 `AZURE_OPENAI_KEY`；没有被 `-Dopenai.apiKey` 之类的系统属性覆盖。
4. `client.models().list()` 能列出模型；模型名照列表原样填写。
5. 用 Responses 前，确认模型的 `supported_endpoint_types` 含 `openai-response`。

还没有 Key 的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-java-sdk-relay-api-base-url-setup&utm_content=footer)，在控制台「令牌」页创建后按上面的步骤配置。

## 同专题文章

- [OpenAI Go SDK 怎么接入 OpenAI 兼容中转 API：option.WithBaseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-go-sdk-relay-api-base-url-setup/)
- [OpenAI API 流式输出 usage 是 null、拿不到 token 用量怎么办：Chat Completions 加 stream_options.include_usage，Responses 看 response.completed](https://a37836323.github.io/openlux-api-guides/news/openai-api-stream-usage-null-include-usage-fix/)
- [OpenAI Node.js / TypeScript SDK 怎么接入 OpenAI 兼容中转 API：baseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-node-sdk-relay-api-base-url-setup/)
- [OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-python-sdk-relay-api-base-url-setup/)
- [OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求](https://a37836323.github.io/openlux-api-guides/news/openai-image-api-moderation-blocked-fix/)
- [OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-previous-response-not-found-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
