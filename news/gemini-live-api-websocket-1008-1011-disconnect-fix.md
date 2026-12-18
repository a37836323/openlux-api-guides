---
layout: default
title: "Gemini Live API WebSocket 断开、报 1008 / 1011 怎么办：120 秒无消息超时、GoAway、会话时长上限与会话恢复"
description: "Gemini Live API 的 WebSocket 被关闭、报 1008 或 1011 时，按 Google 官方错误码页和会话管理文档区分 120 秒无消息超时、GoAway 截止、15 分钟/2 分钟会话上限与约 10 分钟连接上限、临时令牌过期和恢复句柄冲突，给出静音保活、上下文压缩和会话恢复的改法与验证步骤。"
permalink: /news/gemini-live-api-websocket-1008-1011-disconnect-fix/
date: 2026-12-12
---

> 更新日期：2026-12-12 · 一手来源：[Google Gemini API 官方文档：API errors、Live API session management](https://ai.google.dev/gemini-api/docs/api-errors)

# Gemini Live API WebSocket 断开、报 1008 / 1011 怎么办：120 秒无消息超时、GoAway、会话时长上限与会话恢复

Gemini Live API（`BidiGenerateContent`）的 WebSocket 连接被服务端关掉时，先看关闭码 `code` 和关闭原因 `reason`，不要一律当作网络问题重连。按 Google 官方 [API 错误码页](https://ai.google.dev/gemini-api/docs/api-errors)的说明，最常见的是这几类：`1008` 加上 `Session closed due to client inactivity.` 表示连上以后 120 秒没有收到客户端消息；`1008` 加上鉴权、模型或地区相关的原因是配置问题；`1011` 多半是会话超过最长时长、收到 GoAway 后没处理、撞了速率或配额限制，或者服务端临时出错；`1007` 是发过去的数据格式或参数不对。

本文按官方错误码页和 [Live API 会话管理文档](https://ai.google.dev/gemini-api/docs/live-session)整理，适用于直接用 WebSocket 或官方 SDK（Python `google-genai`、JS `@google/genai`）调用 Live API 的场景。各模型的具体限制以官方文档当前版本为准。

## 先按关闭码对号入座

官方把后端状态映射成 RFC 6455 的 WebSocket 关闭码。处理 `onclose` / `onerror`（Python 里是 `APIError`）时，`code` 和 `reason` 两个都要记下来。

| 关闭码 | 对应的后端状态 | 常见原因（官方） | 怎么处理 |
|---|---|---|---|
| 1000 Normal Closure | 200 OK、499 CANCELLED | 客户端正常关闭，或服务端流正常结束 | 不用处理，需要时再开新会话 |
| 1006 Abnormal Closure | 传输层断开，没有关闭帧 | 网络掉线、代理断开、TCP 被直接关掉 | 退避后重连；开了会话恢复就带上最新的恢复令牌 |
| 1007 Invalid Frame Payload Data | 400 INVALID_ARGUMENT、400 FAILED_PRECONDITION | JSON 格式错、参数不支持（如错误的 BCP-47 `targetLanguageCode`、不支持的音色 ID、给只收音频的模型发文本） | 改请求内容或输入模态，不要原样重发 |
| 1008 Policy Violation | 401、403、404、409 ABORTED、409 ALREADY_EXISTS、412、501 | 120 秒无消息超时；GoAway 后超过截止时间没断开（部分模型）；Key 或临时令牌错误、过期；模型或地区不支持；同一个恢复句柄被两个连接同时使用 | 读 `reason` 区分：超时就改发送逻辑，鉴权和配置问题就查凭据和模型权限 |
| 1011 Internal Error | 429 RESOURCE_EXHAUSTED、500、503、504 DEADLINE_EXCEEDED | 会话超过最长时长；GoAway 后超过截止时间（如 `gemini-4-live`）；速率或配额限制；服务端临时错误 | 退避重连，查速率限制，在到时之前处理 GoAway |

同样是 1008，原因可以完全不同，所以**关键是看 `reason` 文本**。

## 1008「Session closed due to client inactivity.」：120 秒没发消息

会话管理文档写明，Live API 会话有 **120 秒的客户端无活动超时**：

- 计时从 setup 完成后立刻开始。所以不要提前建好一批空闲连接等着用（预热连接池），连上 2 分钟没用就会被关。
- 超时关闭的码是 `1008`（POLICY_VIOLATION），原因是 `Session closed due to client inactivity.`，服务端日志里记为 HTTP `409 ABORTED`。
- **关之前不会发 GoAway**，客户端收不到预告。
- WebSocket 的 Ping/Pong 帧**不会**重置这个计时器，只靠心跳保活没有用。
- 发了 `audioStreamEnd: true` 之后再闲置超过 120 秒，照样会被 1008 关掉。

官方给的两种做法：

1. **要暂停就干净地关掉，之后再连**：Python 调 `session.close()`，原生 WebSocket 用 `websocket.close(1000)`。需要接着之前的上下文时，配合下文的会话恢复。
2. **持续发 16kHz PCM 静音**保持会话。注意静音按标准音频输入价格计费，长时间挂着会产生费用。

如果你自己写了一层代理（浏览器 → 你的服务 → Gemini），官方建议**下游客户端一断开就立刻关掉上游会话**，不要让上游连接空挂到 120 秒被服务端踢掉。

## 1011 或连接到点就断：会话时长和连接时长上限

会话管理文档里有两个独立的上限，经常被混在一起：

| 限制 | 官方数值 | 超过后 |
|---|---|---|
| 纯音频会话（如 `gemini-4-live`），未开上下文压缩 | 15 分钟 | 会话和连接一起结束 |
| 音频 + 视频会话，未开上下文压缩 | 2 分钟 | 会话和连接一起结束 |
| 对话类 Live 模型的单条 WebSocket 连接 | 约 10 分钟 | 连接结束；没开会话恢复的话会话也一起结束 |
| `gemini-4-live-translate` 连续流式 | 最长 60 分钟 | 服务端自行刷新连接，不需要手动配会话恢复和上下文压缩 |

对应的处理：

- **会话时长**：在 setup 配置里打开 `contextWindowCompression`（滑动窗口），官方说法是开启后会话时长可以不受上面的限制。JS 写法是 `contextWindowCompression: { slidingWindow: {} }`，Python 是 `context_window_compression=types.ContextWindowCompressionConfig(sliding_window=types.SlidingWindow())`。
- **连接时长**：约 10 分钟一条连接是固定的，要靠**会话恢复**换一条新连接接着聊，见下一节。

## 收到 GoAway 要提前换连接，不要等到被关

服务端在计划断开之前（到达最长时长、维护等）会发一条 GoAway 消息，里面的 `timeLeft` 是距离连接关闭还剩多久。Python 读 `response.go_away.time_left`，JS 读 `turn.goAway.timeLeft`。`gemini-4-live-translate` 的 GoAway 通常在到点前约 50 秒到达。

官方错误码页写明，收到 GoAway 后超过 `timeLeft` 还不断开，`gemini-4-live` 会以 `504 DEADLINE_EXCEEDED`（关闭码 1011）结束，`gemini-4-live-translate` 则是 `409 ABORTED`（关闭码 1008）。所以正确做法是：收到 GoAway 就停止往旧连接发新内容，在 `timeLeft` 用完之前主动关闭旧连接，再用手上最新的恢复句柄建新连接（顺序见下一节关于同一句柄不能同时使用的说明）。

## 打开会话恢复：断了也能接着上下文

在 setup 配置里加 `sessionResumption` 字段，服务端会不断发 `SessionResumptionUpdate` 消息：

1. 每次收到更新时，如果 `resumable` 为真且带了 `newHandle`（Python 是 `update.resumable and update.new_handle`），就把这个新句柄存下来，只保留最新的一个。
2. 重连时把它填进 `SessionResumptionConfig.handle`，JS 写成 `sessionResumption: { handle: previousSessionHandle }`。
3. 要开全新的会话，句柄传 `null`（Python 传 `None`）。

两个注意点：

- 官方说明恢复令牌在**上一次会话结束后 2 小时内有效**，过期就只能开新会话。
- 同一个恢复句柄**不能同时被两个连接用**。官方错误码页写明，第二个连接去用一个仍处于活动状态的恢复句柄，会触发 `409 ALREADY_EXISTS`，也就是关闭码 1008。换连接时先关掉旧连接，再用这个句柄重连。

## 鉴权、临时令牌和模型问题导致的 1008

`reason` 里提到 Key、token、模型或地区时，按配置问题排查：

- **API Key**：确认 Key 有效、所在项目没有被限制，排查方法同普通 Gemini API 的 401 / 403。
- **临时令牌（ephemeral token）**：按 [官方临时令牌文档](https://ai.google.dev/gemini-api/docs/ephemeral-tokens)，默认 `expireTime` 是 30 分钟，`newSessionExpireTime` 是 1 分钟（要在 1 分钟内用它开会话），`uses` 默认 1 次；临时令牌目前只能用于 Live API，且只配合 `v1beta` 版本。令牌过期要重新申请；在 `expireTime` 之内，每约 10 分钟换连接时用会话恢复，即使 `uses: 1` 也能用同一个令牌重连。
- **模型或地区不支持**：确认模型名是官方模型页上列出的、支持 Live API 的模型，并且所用地区在支持范围内。

## 改完怎么验证

- 连接后故意闲置超过 120 秒，确认你的程序能识别 `1008` + `client inactivity`，并按设计关闭或重连，而不是无限重试。
- 开着 `sessionResumption` 跑过 10 分钟，确认收到 GoAway 后能用最新句柄换到新连接，对话上下文还在。
- 纯音频会话跑过 15 分钟，确认开了 `contextWindowCompression` 后不再在 15 分钟时被关闭。
- 日志里每次断开都记录 `code`、`reason`、发生时间和会话时长，下次再断能直接对照上面的表格。

## 通过中转或自建网关调用时

本文说的关闭码和时长规则都是 Google Live API 本身的行为。如果中间隔了一层代理，断开也可能来自代理本身：官方把「代理断开」列为 1006（没有关闭帧）的原因之一，而 Live API 主动关闭时会带 1008 / 1011 这类关闭码和 `reason`，可以据此先判断是哪一层断的。OpenLux 目前对外说明的 Gemini 原生入口是 `https://api.openlux.ai` 下的 `/v1beta/models/<模型>:generateContent`（普通 HTTP 请求，用 `x-goog-api-key` 或 `?key=` 鉴权）；Live API 的 WebSocket 接口不在这份说明里，打算经中转使用 Live API 前，先确认服务商是否支持。

如果你主要用的是 HTTP 方式的 Gemini、Claude、GPT 接口，可以 [注册 OpenLux 获取 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=gemini-live-api-websocket-1008-1011-disconnect-fix&utm_content=footer)。

## 同专题文章

- [Gemini API 缓存不命中、cachedContentTokenCount 一直是 0 怎么办：4096 token 下限、thinking_level 与工具顺序、Gemini 4 不能用显式缓存](https://a37836323.github.io/openlux-api-guides/news/gemini-api-implicit-cache-miss-cached-tokens-zero-fix/)
- [Gemini API 上传视频、PDF 后引用失败或读不到文件怎么办：PROCESSING 没变 ACTIVE、FAILED、48 小时自动删除与 2 GB 上限](https://a37836323.github.io/openlux-api-guides/news/gemini-api-files-processing-active-48h-fix/)
- [Gemini API 如何在不中断提示缓存的情况下更新系统指令和工具？](https://a37836323.github.io/openlux-api-guides/news/gemini-api-mid-conversation-system-input-tools/)
- [Gemini API 回答被截断、text 为空、finishReason 是 MAX_TOKENS 怎么办：思考 token 也算进输出上限，调高上限或降低 thinking_level](https://a37836323.github.io/openlux-api-guides/news/gemini-api-max-tokens-truncated-empty-response-fix/)
- [Gemini API 用工具检索报 400「tool_search tool must be specified when using defer_loading」怎么办：defer_loading、tool_search 与无状态回传逐项排查](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-tool-search-defer-loading-fix/)
- [Gemini API 函数调用报 400「content block is missing a thought_signature」怎么办：思维签名的回传规则与改法](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-missing-thought-signature-function-call-fix/)

[查看「Gemini API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/gemini-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
