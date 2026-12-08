---
layout: default
title: "Anthropic TypeScript SDK 怎么接入 Claude 中转 API：baseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用官方 npm 包 @anthropic-ai/sdk（Node.js / TypeScript）接 Claude 中转 API：baseURL 或 ANTHROPIC_BASE_URL 填 https://api.openlux.ai（不带 /v1），apiKey 放中转令牌，附凭据读取顺序、代理设置、验证方法和 401、404、Could not resolve authentication method 等报错对照。"
permalink: /news/anthropic-typescript-sdk-relay-api-base-url-setup/
date: 2026-12-07
---

> 更新日期：2026-12-07 · 一手来源：[Anthropic TypeScript SDK 官方文档](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/typescript)

# Anthropic TypeScript SDK 怎么接入 Claude 中转 API：baseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办

用官方 npm 包 `@anthropic-ai/sdk`（Node.js / TypeScript）调 Claude 时，接中转 API 只要改两处：把构造参数 `baseURL`（或环境变量 `ANTHROPIC_BASE_URL`）指到中转地址，**不要带 `/v1`**；把 Key 换成中转平台的令牌（构造参数 `apiKey` 或环境变量 `ANTHROPIC_API_KEY`）。`client.messages.create(...)`、`client.messages.stream(...)` 这些调用都不用改。最常见的坑是地址多写了 `/v1`（报 404），以及 SDK 没读到你以为的那个 Key（报 401 或 `Could not resolve authentication method`）。

本文依据 Anthropic 官方材料：[TypeScript SDK 文档（platform.claude.com）](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/typescript)、官方仓库里的 [客户端源码 src/client.ts](https://github.com/anthropics/anthropic-sdk-typescript/blob/main/src/client.ts)（文档页没有单独写自定义地址，`baseURL` 和凭据读取规则以源码里的 `ClientOptions` 说明为准，核对版本 1.17.0）、[Authentication](https://platform.claude.com/docs/en/manage-claude/authentication) 和 [Claude API errors](https://platform.claude.com/docs/en/api/errors)。

## 先看结论：要改哪几处

| 要改的地方 | 官方提供的写法 | 填什么 |
|---|---|---|
| 地址 | 构造参数 `baseURL`，不传时读环境变量 `ANTHROPIC_BASE_URL` | `https://api.openlux.ai`（不带 `/v1`） |
| Key | 构造参数 `apiKey`，不传时读环境变量 `ANTHROPIC_API_KEY` | 在 OpenLux 控制台「令牌」页创建的令牌 |
| 模型 | `client.messages.create({ model: "..." })` | 价格页在售、且支持 anthropic 接口的模型 ID |
| 代理（可选） | `fetchOptions`（Node.js 用 undici 的 `ProxyAgent`） | 你自己的 HTTP 代理地址 |

为什么不带 `/v1`：源码里 `baseURL` 的默认值是 `https://api.anthropic.com`，Messages 接口在 SDK 里写的是路径 `/v1/messages`，请求地址由 `baseURL` 加路径拼成。所以 `baseURL` 只填到域名，填成 `https://api.openlux.ai/v1` 就会变成 `/v1/v1/messages`。末尾多一个 `/` 没关系，SDK 拼接时会去掉重复的斜杠。

## 准备：运行环境、安装、令牌和模型

1. 运行环境：官方要求 **Node.js 20 LTS 或更高**、TypeScript 5.0 或更高；也支持 Deno 1.28.0+、Bun 1.0+、Cloudflare Workers、Vercel Edge Runtime。React Native 暂不支持。
2. 安装：`npm install @anthropic-ai/sdk`。
3. 令牌：在 OpenLux 控制台令牌页 `https://www.openlux.ai/console/token` 创建，放进环境变量或密钥管理，不要写进前端代码或提交到仓库。
4. 模型：只能填 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里在售的模型 ID，并且该模型的 `supported_endpoint_types` 要包含 `anthropic`，否则不能走 `/v1/messages`。

下面是 2026-12-07 价格接口里的部分 Claude 模型，以价格页实时显示为准：

| 模型 ID | 支持的接口 | 能否用 Anthropic TypeScript SDK |
|---|---|---|
| `claude-opus-5-5` | anthropic、openai | 可以 |
| `claude-sonnet-5-5` | anthropic、openai | 可以 |
| `claude-haiku-5-5` | anthropic、openai | 可以 |
| `claude-fable-5-2` | anthropic、openai | 可以 |

## 方法一：只用环境变量（代码不改）

官方示例里 `new Anthropic()` 不传参数时，Key 默认读 `ANTHROPIC_API_KEY`；源码写明 `baseURL` 默认读 `ANTHROPIC_BASE_URL`。macOS / Linux 下：

```bash
export ANTHROPIC_BASE_URL="https://api.openlux.ai"
export ANTHROPIC_API_KEY="你的 OpenLux 令牌"
```

Windows PowerShell 用 `$env:ANTHROPIC_BASE_URL="https://api.openlux.ai"` 的写法。代码保持官方写法，保存为 `index.mjs`（用到了顶层 `await`，需要 ES 模块）：

```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const message = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "用一句话介绍你自己。" }],
});
for (const block of message.content) {
  if (block.type === "text") console.log(block.text);
}
```

运行 `node index.mjs`。同一份代码在官方地址和中转地址之间切换时，只改环境变量。

## 方法二：在代码里传 baseURL 和 apiKey

一个进程要同时连多个地址，或者不想依赖全局环境变量时，直接传构造参数：

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  baseURL: "https://api.openlux.ai",
  apiKey: process.env["OPENLUX_API_KEY"],
});
```

需要走公司代理时，官方给的 Node.js 写法是通过 `fetchOptions` 传 undici 的 `ProxyAgent`（项目里先 `npm install undici`）：

```typescript
import * as undici from "undici";

const client = new Anthropic({
  baseURL: "https://api.openlux.ai",
  fetchOptions: { dispatcher: new undici.ProxyAgent("http://你的代理地址:端口") },
});
```

Bun 可以直接写 `fetchOptions: { proxy: "http://..." }`，Deno 用 `Deno.createHttpClient` 建客户端再传入，写法见官方文档「Configuring proxies」一节。

## 设了 Key 还报 401：凭据是怎么选出来的

源码里的读取规则如下（官方 Authentication 页也写明「代码里传的凭据优先于 `ANTHROPIC_API_KEY`」）：

| 情况 | SDK 实际用的凭据 | 对接中转时要注意 |
|---|---|---|
| 构造参数传了 `apiKey` 或 `authToken` | 只用传入的这一个，不再读环境变量 | `apiKey`、`authToken`、`credentials`、`config`、`profile` 只能传一个，传两个会抛 `TypeError: Pass at most one of ...` |
| 没传，环境里有 `ANTHROPIC_API_KEY` | 用 `ANTHROPIC_API_KEY` | 和 `ANTHROPIC_AUTH_TOKEN` 同时存在时，会打印警告 `ANTHROPIC_API_KEY and ANTHROPIC_AUTH_TOKEN are both set. Using ANTHROPIC_API_KEY.` |
| 只有 `ANTHROPIC_AUTH_TOKEN` | 用 `ANTHROPIC_AUTH_TOKEN` | 中转令牌放这里也能用 |
| 两个变量都没有 | 第一次请求时依次找 `ANTHROPIC_PROFILE` 指定的配置、工作负载身份联合变量、本机当前激活的配置（如 `ant auth login` 写入的） | 这些都是 Anthropic 官方账号的凭据，发给中转地址会 401 |

据此排查：

- **环境变量是空字符串等于没设**：SDK 读环境变量时会去掉首尾空格，空值按「不存在」处理。`ANTHROPIC_API_KEY=""` 不会挡住后面的规则，SDK 会继续往下找，可能用上 `ant auth login` 的官方登录凭据。`ANTHROPIC_BASE_URL=""` 同理，会回到默认的 `https://api.anthropic.com`。
- 源码说明 `apiKey` 和 `authToken` 都以 `Authorization: Bearer <令牌>` 请求头发出。OpenLux 的 `/v1/messages` 同时接受 `x-api-key` 和 `Authorization: Bearer`，所以令牌放哪个变量都能鉴权；建议只留一个，免得带上旧的官方 Key。
- 一个凭据都没找到时，请求前就会抛出 `Could not resolve authentication method. Expected one of apiKey, authToken, credentials, config, or profile to be set.`，这时请求根本没发出去，检查进程里有没有读到环境变量（例如 `.env` 没有加载、在 Docker 里没传进去）。

## 验证：先查模型列表，再发一条最小请求

第一步，用同一个令牌请求模型列表。能列出模型，就说明地址和令牌都对：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

第二步，运行方法一的 `index.mjs`。终端打印出模型的回答，且没有抛出 `AuthenticationError`、`NotFoundError`，就算接通。之后再加流式输出、工具调用等功能时逐个单独验证。

排查时可以设 `ANTHROPIC_LOG=debug`，或在构造参数里传 `logLevel: "debug"`。官方提醒 debug 级别会记录完整的请求和响应（部分鉴权头会打码，但请求体里的内容可能可见），排查完要关掉。

## 常见报错对照

| 现象 | 原因 | 改法 |
|---|---|---|
| `AuthenticationError`，401 `Invalid token (request id: ...)` | 令牌错了、没带，或 SDK 用了别的凭据 | 换成 OpenLux 令牌，按上一节查凭据来源，再用 `/v1/models` 验证 |
| `NotFoundError`，404 `Invalid URL (POST /v1/v1/messages)` | `baseURL` 多写了 `/v1` | 只填 `https://api.openlux.ai` |
| 提示模型不存在或不可用 | 模型 ID 写错、已下架，或该模型不支持 anthropic 接口 | 对照价格页的模型 ID 和 `supported_endpoint_types` |
| `Could not resolve authentication method` | 进程里没有任何可用凭据 | 传 `apiKey`，或确认 `ANTHROPIC_API_KEY` 真的进了运行环境 |
| `TypeError: Pass at most one of ...` | 构造参数里同时传了 `apiKey` 和 `authToken` 等 | 只保留一个 |
| `It looks like you're running in a browser-like environment` | 在浏览器里直接用 SDK，默认禁止 | 改由自己的后端调用；`dangerouslyAllowBrowser: true` 会把令牌暴露给所有访问者，官方认为只有受信任的内部工具、或使用短期令牌的临时调试才可以考虑 |
| `APIConnectionError` / `APIConnectionTimeoutError` | 连不上地址、代理不通，或超时 | 检查网络和代理；默认超时 10 分钟，可用 `timeout`（毫秒）调整 |
| 非流式请求直接抛 `AnthropicError`，提示请求可能超过约 10 分钟 | `max_tokens` 很大又没开流式 | 改用 `stream: true` 或 `client.messages.stream(...)`，或显式设置 `timeout` |
| `RateLimitError`（429）、`OverloadedError`（529） | 限流或服务繁忙 | SDK 默认已重试 2 次；仍失败就降低并发、稍后再试，可用 `maxRetries` 调整 |

401 的报错原文和 `/v1/v1/messages` 的 404 原文来自 OpenLux 网关；异常类名来自官方 Claude API errors 页「SDK error types」的 TypeScript 一栏；默认重试、默认超时、长请求报错和浏览器限制来自官方 TypeScript SDK 文档；凭据读取顺序和报错原文来自官方仓库源码。

## 开通 OpenLux

需要一个提供 Anthropic Messages 接口的 Claude 中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=anthropic-typescript-sdk-relay-api-base-url-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [Claude API 用 web_search、代码执行时回答没写完、stop_reason 是 pause_turn 怎么办：把 content 原样回传续上，tools、container 不能变](https://a37836323.github.io/openlux-api-guides/news/claude-api-pause-turn-server-tools-continue-fix/)
- [Terraform 管理 Claude Platform 时找不到资源怎么办？工作区、服务账号和 Managed Agents 支持范围说明](https://a37836323.github.io/openlux-api-guides/news/claude-terraform-provider-beta-setup/)
- [Claude API 返回的 thinking 是空字符串、看不到思考过程怎么办：display 默认 omitted，改 summarized 或 updates](https://a37836323.github.io/openlux-api-guides/news/claude-api-thinking-empty-display-omitted-fix/)
- [Claude API 报 403「The account linked to this API key does not have permission for this endpoint」怎么办：工作区角色、Key 归属与 402 billing_error 逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-403-permission-error-402-billing-error-fix/)
- [Anthropic Python SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-python-sdk-relay-api-base-url-setup/)
- [Claude API 报 400「You have reached your specified API usage limits」怎么办：自设消费限额、工作区限额与 429 月度上限怎么区分](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-specified-api-usage-limits-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
