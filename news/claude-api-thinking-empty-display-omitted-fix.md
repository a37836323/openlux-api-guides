---
layout: default
title: "Claude API 返回的 thinking 是空字符串、看不到思考过程怎么办：display 默认 omitted，改 summarized 或 updates"
description: "Claude API 返回的 thinking 块里 thinking 是空字符串、只有 signature，或整轮没有思考块怎么办：按官方排错页说明，新模型 display 默认 omitted，改 summarized 看思考摘要、用 updates 看工具调用间进度，附各模型默认值、流式事件、计费与回传注意事项。"
permalink: /news/claude-api-thinking-empty-display-omitted-fix/
date: 2026-12-06
---

> 更新日期：2026-12-06 · 一手来源：[Anthropic 官方文档 Troubleshooting thinking](https://platform.claude.com/docs/en/build-with-claude/thinking-troubleshooting)

# Claude API 返回的 thinking 是空字符串、看不到思考过程怎么办：display 默认 omitted，改 summarized 或 updates

**直接结论**：响应里有 `"type": "thinking"` 的块，但 `thinking` 字段是 `""`、只有 `signature` 有内容，这不是报错，也不是中转把内容吞了。按 Anthropic 官方排错页 [Troubleshooting thinking](https://platform.claude.com/docs/en/build-with-claude/thinking-troubleshooting) 的说法，原因是部分模型的 `display` 默认是 `"omitted"`，只返回签名、不返回思考文字。想看思考摘要，在 `thinking` 配置里加 `"display": "summarized"` 即可。

本文适用于用 Anthropic Messages 接口（`/v1/messages`）调用 Claude 的场景，包括直连官方和走 Claude 中转。用 OpenAI 兼容接口（`/v1/chat/completions`）调用 Claude 时请求体结构不同，本文的字段写法不适用。

## 先分清是哪一种「看不到思考」

| 你看到的现象 | 官方给的原因 | 改法 |
|---|---|---|
| 有 `thinking` 块，`thinking` 是空字符串，`signature` 有值 | 该模型 `display` 默认 `"omitted"` | 加 `"display": "summarized"` |
| 整个响应没有 `thinking` 块，只有 `text` | 自适应思考下，模型判断问题够简单，这一轮直接回答 | 正常现象；想多思考就调高 `effort` |
| Opus 4.8、4.7、4.6、Sonnet 4.6 等不传 `thinking` 时没有思考块 | 这些模型不传 `thinking` 时思考是关闭的 | 显式传 `{"type": "adaptive"}` |
| 设了强制 `tool_choice`（`any` 或指定工具），响应直接是工具调用 | 强制工具调用时响应从工具调用开始，没有 `thinking` 块 | 改用 `{"type": "auto"}`，在提示词里说明何时用工具 |
| 流式输出开头一段时间什么文字都没有 | `omitted` 时思考文字不流式返回，只发空的 `thinking_delta` 和 `signature_delta` | 要边想边显示就设 `summarized` |

注意：Opus 5.5、Sonnet 5.5 等新模型上强制 `tool_choice` 本身会返回 400，不会走到「没有思考块」这一步；上表第 4 行只适用于仍接受强制工具调用的模型。

## 各模型的思考开关和 display 默认值

下表按官方 [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) 文档的「Configuring thinking」和「Controlling thinking display」两节整理，模型 ID 只列 OpenLux 价格接口里在售的：

| 模型 ID | 不传 `thinking` 时 | `display` 默认 | 想看思考摘要怎么写 |
|---|---|---|---|
| `claude-opus-5-5`、`claude-fable-5-2`、`claude-fable-5-1`、`claude-fable-5` | 自适应思考，始终开启 | `omitted` | `{"type": "adaptive", "display": "summarized"}` |
| `claude-opus-5`、`claude-sonnet-5`、`claude-haiku-5-5` | 自适应思考，默认开 | `omitted` | 同上 |
| `claude-sonnet-5-5` | 自适应思考，默认开 | `omitted` | 同上；用 `between_tools` 时不能带 `display` |
| `claude-opus-4-8`、`claude-opus-4-7` | 思考关闭 | `omitted` | 同上（要先开 adaptive） |
| `claude-opus-4-6`、`claude-sonnet-4-6` | 思考关闭 | `summarized` | `{"type": "adaptive"}` 即可看到摘要 |
| `claude-opus-4-5-20251101`、`claude-haiku-4-5-20251001` | 思考关闭 | `summarized` | 只支持 `{"type": "enabled", "budget_tokens": N}`，传 adaptive 会 400 |

官方原话是：在 Claude 5 及以后的模型上思考已经默认开启，`display` 默认 `"omitted"`，「thinking text is hidden until you opt in」，也就是要你主动开。

## 改法一：加 display: "summarized" 看思考摘要

官方示例就是在 `thinking` 里同时写 `type` 和 `display`。走中转时只把地址和 Key 换掉：Anthropic Messages 协议的 Base URL 填 `https://api.openlux.ai`（**不带** `/v1`，请求路径是 `/v1/messages`），Key 放在 `x-api-key` 头里。

```bash
curl https://api.openlux.ai/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-5",
    "max_tokens": 16000,
    "thinking": {"type": "adaptive", "display": "summarized"},
    "messages": [{"role": "user", "content": "What is the greatest common divisor of 1071 and 462?"}]
  }'
```

**成功标准**：返回的 `content` 里，`type` 为 `thinking` 的块 `thinking` 字段不再是空字符串，后面跟着 `text` 块。如果仍然没有 `thinking` 块，先换一个更需要推理的问题再试（见下一节），不要急着判断配置没生效。

几条容易踩的限制，官方文档都写明了：

- `display` 在 `adaptive` 和 `enabled` 两种模式下都能用；
- `thinking: {"type": "disabled"}` 时不能带 `display`，因为没有思考可显示；
- Sonnet 5.5 的 `{"type": "between_tools"}` 不接受任何其他字段，带上 `display`、`budget_tokens` 或 `block_binding` 都会返回 400；
- 拿到的文字是思考过程的**摘要**，不是原始思维链，官方说明任何 `display` 设置都不会返回原始思维链，摘要由另一个模型生成。

## 改法二：只想显示工具调用之间的进度，用 display: "updates"

做智能体界面时，很多人其实不想展示推理，只想在每一步显示一句「刚查到什么、接下来做什么」。官方为此提供了 `"updates"`（beta）：推理块依然为空，Fable 5.2、Fable 5.1、Fable 5、Opus 5.5、Sonnet 5.5 等模型在工具调用之间写的进度说明会以可读文字返回。

- 必须带 beta 请求头 `anthropic-beta: thinking-display-updates-2026-08-18`，不带会返回 400 `invalid_request_error`，和传了未知 `display` 值一样；
- 写法：`"thinking": {"type": "adaptive", "display": "updates"}`；
- 在 `updates` 下，`thinking` 字段非空的块就是进度说明，只渲染这些，空块什么都不显示；
- Sonnet 5.5 用 `between_tools` 时，进度说明本来就会带文字返回，效果同 `updates`；
- 官方提醒：effort 越高、工具链越长，模型写的进度说明越少；流式时进度块出现前可能停顿几秒。

## 有些轮次干脆没有 thinking 块

加了 `summarized` 之后，偶尔还是整轮没有思考块，官方排错页「No thinking block appears on some turns」说明这是自适应模式的正常行为：Claude 判断请求足够简单时会直接回答，此时不管 `display` 设什么都不会产生思考块。

想让它更常思考或想得更深，官方给的办法是调高 `effort`（`low`、`medium`、`high`、`xhigh`、`max`，各模型支持的档位不同，以 Effort 文档为准），或在提示词里引导。另外两个常见原因已在第一节表格列出：模型本身默认不开思考，或用了强制 `tool_choice`。

## 不显示思考也照样计费，空块要原样传回

这两点最容易被误解：

1. **省延迟，不省钱。** 官方原文：「You're still charged for the full thinking tokens. Omitting reduces latency, not cost.」`omitted` 的好处是流式时服务端跳过思考文字，正文更早开始输出。即使设了 `summarized`，计费也按完整思考 token 算，账单上的输出 token 数和你看到的摘要长度对不上是正常的。
2. **空块不能删。** `thinking` 为空的块仍然是完整的，`signature` 里是加密的完整思考。多轮对话和工具调用时要和其他块一起原样传回；往空块的 `thinking` 字段里填文字会被忽略。官方错误文档在「Thinking blocks cannot be modified」一条里特别提醒：带工具调用回传时，要把 `thinking` 字段为空的块也原样带上；如果代码按类型过滤内容块，要同时保留 `thinking` 和 `redacted_thinking`，否则可能收到这条 400。
3. **可以随时切换。** 官方说明 `signature` 与 `display` 取值无关，同一段对话里每轮换不同的 `display` 是支持的。

## 流式输出时怎么判断

官方「Streaming thinking」一节描述的事件顺序是：思考块以 `content_block_delta` 里的 `thinking_delta` 流出，块结束前有一个 `signature_delta`，之后才是正文的 `text_delta`。

| `display` | `thinking_delta` 里的内容 | 界面表现 |
|---|---|---|
| `omitted` | 每个思考块一个空字符串，随后 `signature_delta` | 思考阶段无文字，正文更早开始 |
| `summarized` | 思考摘要文字，边生成边到 | 先看到思考摘要，再看到正文 |
| `updates`（beta） | 只有进度说明块带文字 | 工具调用之间出现一两句状态说明 |

如果你的前端只处理 `text_delta`，那么设了 `summarized` 也看不到思考，需要在事件循环里额外处理 `thinking_delta`。官方 Python 示例就是按 `delta.type` 分别打印 `thinking_delta.thinking` 和 `text_delta.text`。

## 排查清单

1. 看响应里有没有 `"type": "thinking"` 的块：有但为空 → 加 `display: "summarized"`；没有 → 看第一节表格的另外几种原因。
2. 对照第二节表格确认模型的默认值：Opus 4.8、4.7 要先开 `adaptive`；Opus 4.5、Haiku 4.5 只能用 `enabled` + `budget_tokens`。
3. Sonnet 5.5 用 `between_tools` 时不要带 `display`，否则 400。
4. 用 `updates` 必须带 `thinking-display-updates-2026-08-18` 请求头。
5. 前端流式要处理 `thinking_delta`；多轮回传时空思考块原样保留。
6. 走中转先用上面的最小请求验证：地址 `https://api.openlux.ai`（不带 `/v1`），返回 401 说明 Key 不对，返回 404 `Invalid URL (POST /v1/v1/messages)` 说明 Base URL 多写了 `/v1`。

需要用 Anthropic Messages 协议调用上面这些 Claude 模型，可以在 [OpenLux 注册](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-thinking-empty-display-omitted-fix&utm_content=footer)，在控制台「令牌」页创建 Key 后按本文的最小请求验证。

## 同专题文章

- [Claude API 报 403「The account linked to this API key does not have permission for this endpoint」怎么办：工作区角色、Key 归属与 402 billing_error 逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-403-permission-error-402-billing-error-fix/)
- [Anthropic Python SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-python-sdk-relay-api-base-url-setup/)
- [Claude API 报 400「You have reached your specified API usage limits」怎么办：自设消费限额、工作区限额与 429 月度上限怎么区分](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-specified-api-usage-limits-fix/)
- [为什么 Claude Enterprise Analytics API 的 web_search_count 变高了？历史报表要不要重拉？](https://a37836323.github.io/openlux-api-guides/news/claude-enterprise-analytics-api-counts-changed/)
- [Claude API 开结构化输出或 strict 工具报 400「Schema is too complex for compilation」「Unsupported regex feature in pattern field」怎么办：Schema 限制与改法](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-structured-outputs-schema-too-complex-regex-fix/)
- [Claude API 报 400「"thinking.type.enabled" is not supported for this model」或「adaptive thinking is not supported on this model」怎么办：按模型选 adaptive 还是 enabled，budget_tokens 换成 effort](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-thinking-type-enabled-not-supported-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
