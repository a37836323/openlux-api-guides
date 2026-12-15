---
layout: default
title: "Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词"
description: "Claude API 返回 stop_reason: refusal、HTTP 200 但 content 为空或流式中途停止的处理：按 stop_details.category 分流，cyber、bio 等类别换备用模型重试（手动重试、服务端 fallbacks beta、SDK 中间件三选一），reasoning_extraction 改提示词；附官方计费规则、流式与续聊处理、常见错误写法与验证方法。"
permalink: /news/claude-api-stop-reason-refusal-fallback-fix/
date: 2026-12-14
---

> 更新日期：2026-12-14 · 一手来源：[Anthropic 官方文档：Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)

# Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词

先说结论：Claude API 返回 `stop_reason: "refusal"`，**不是报错**，而是模型自带的安全分类器拒绝了这次请求。它是一个正常的 HTTP 200 响应，`content` 往往是空数组，或者在流式输出中途停下。官方给的处理办法分两类：大多数类别**换另一个 Claude 模型重发同一个请求**（手动重试、服务端 `fallbacks` 或 SDK 中间件三选一）；`stop_details.category` 是 `reasoning_extraction` 时**不要换模型，改提示词**。

本文依据 Anthropic 官方文档 [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) 和 [Stop reasons and fallback](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons) 整理，适用于直接调用 Messages API（`/v1/messages`）的开发者。官方文档列出会返回这类拒绝的模型有 Claude Fable 5.2、Fable 5.1、Fable 5、Mythos 系列、Opus 5.5、Opus 5、Sonnet 5.5 和 Haiku 5.5。回答因 `max_tokens` 被截断、或服务端工具返回 `pause_turn` 的情况，请看 [stop_reason 是 max_tokens 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-max-tokens-truncated-fix/) 和 [stop_reason 是 pause_turn 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-api-pause-turn-server-tools-continue-fix/)。

## 先确认：你遇到的是不是 refusal

常见现象是：请求没报错、状态码 200，但拿不到回答；或者流式输出写到一半突然结束；监控里错误率、5xx 都正常。这时先看响应里的 `stop_reason`，官方示例的拒绝响应长这样：

```json
{
  "type": "message",
  "role": "assistant",
  "model": "claude-fable-5",
  "content": [],
  "stop_reason": "refusal",
  "stop_details": {
    "type": "refusal",
    "category": "cyber",
    "explanation": "This request was declined because it could enable cyber harm."
  },
  "usage": { "input_tokens": 412, "output_tokens": 0 }
}
```

判断要点：

- 只按 `stop_reason == "refusal"`（或 `stop_details.type == "refusal"`）分支，**不要**按 `content` 是否为空、也不要解析 `explanation` 的文字。官方说明 `explanation` 的文本不稳定，只适合展示。
- `category` 和 `explanation` 都可能是 `null`，表示这次拒绝没有对应到具名类别，这是正常的最终值，不是占位。
- `stop_details` 只在 `refusal` 时有值，其他停止原因下都是 `null`。
- 拒绝可能发生在输出之前，也可能在流式输出中途。无论哪种，官方要求把已经收到的部分输出当作不完整内容丢弃。

## 按 category 决定怎么处理

`stop_details.category` 说明是哪类策略触发的。下表整理自官方类别表，「拒绝前无输出时是否计费」一列是 Anthropic 官方的计费规则：

| category | 官方说明的含义 | 拒绝前无输出时是否计费 | 建议处理 |
|---|---|---|---|
| `cyber` | 可能助长网络危害，正常安全工作也可能触发 | 否 | 换模型重试 |
| `cryptanalysis` | 针对现实中广泛使用的密码体系的破解研究，也可能以 `cyber` 返回 | 否 | 换模型重试，两个值都要处理 |
| `bio` | 可能助长生物危害，正常生命科学工作也可能触发 | 是 | 换模型重试 |
| `frontier_llm` | 可能帮助开发竞争性 AI 模型（受商业条款限制） | 是 | 换模型重试 |
| `reasoning_extraction` | 要求模型把内部推理原样写进回答 | 是 | 改提示词，不要换模型 |
| `general_harms` | 其他使用政策领域 | 否 | 换模型重试 |
| `null` | 没有对应具名类别 | 否 | 换模型重试 |

另外几条计费规则：流式中途拒绝，会按正常价格计输入 token 和已经流出的输出；被拒的请求仍然计入速率限制。以上是 Anthropic 官方规则，通过第三方平台调用时，以该平台的计费说明为准。

## 方法一：自己写重试（任何接入方式都能用）

官方文档里的手动重试只有三步：

1. 检测到 `stop_reason == "refusal"`。
2. 把**同一个请求**的 `model` 换成备用模型再发一次。如果原请求写了 `thinking: {"type": "between_tools"}`，先去掉 `thinking` 或改成备用模型接受的值，官方说明只有 Claude Sonnet 5.5 接受这个值；`speed` 是 `"fast"` 时也要删掉。
3. 多轮对话后续都留在备用模型上，不要切回原模型。

Python 示例（按官方步骤写的最小版本，模型名请换成你账号可用的型号）：

```python
import anthropic

client = anthropic.Anthropic()
request = {
    "model": "claude-fable-5",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "请解释这段日志里的报错"}],
}
resp = client.messages.create(**request)

if resp.stop_reason == "refusal":
    category = resp.stop_details.category
    if category == "reasoning_extraction":
        print("改提示词，不要换模型重试")
    else:
        resp = client.messages.create(**{**request, "model": "claude-opus-4-8"})
```

手动重试会在备用模型上重新写入提示缓存。官方提供了 [Fallback credit](https://platform.claude.com/docs/en/build-with-claude/fallback-credit) 用来抵扣这部分费用；Claude Haiku 5.5 的拒绝不带这个额度。

## 方法二：服务端 fallbacks（beta）

在 Claude API 上，可以让 API 在一次请求里自动换模型：请求体加 `"fallbacks": "default"`，并带请求头 `anthropic-beta: server-side-fallback-2026-07-01`。`default` 会按拒绝类别选 Anthropic 推荐的备用模型；也可以写成最多 3 个模型的列表，例如 `"fallbacks": [{"model": "claude-opus-4-8"}]`。

使用时注意：

- 只有安全分类器的拒绝会触发；限流、过载、服务端错误照常返回给你。
- 响应顶层的 `model` 是实际回答的模型，`content` 里会有一个 `fallback` 块标出交接点；`usage.iterations` 里出现 `fallback_message` 且 `stop_reason` 不是 `refusal`，才说明这次由备用模型答完。
- Claude Haiku 5.5 没有服务端 fallback：写 `"default"` 时照样拒绝，写模型列表会返回 400。
- Message Batches 不支持 `fallbacks`，带了这个参数的批处理条目会以 errored 结果返回。
- beta 头的日期必须是 `2026-07-01`（支持 `default` 和列表两种写法）或 `2026-06-01`（只支持列表），其他值会让 `fallbacks` 报 400。
- 通过中转或网关调用时，是否转发 `anthropic-beta` 头和 `fallbacks` 字段由网关决定；拿不准就用方法一，它只是普通的第二次请求。

## 方法三：SDK 中间件

官方 SDK 自带拒绝回退中间件：Python 是 `BetaRefusalFallbackMiddleware`，TypeScript 是 `betaRefusalFallbackMiddleware()`，Go 是 `betafallback.BetaRefusalFallbackMiddleware()`。在创建客户端时传入备用模型列表，并在同一段对话的请求之间共用一个 `BetaFallbackState`，之后经 `client.beta.messages` 发出的请求被拒时会按列表顺序自动重试；所有模型都拒绝时，返回最后一个模型的拒绝响应，不抛异常。

官方特别说明：中间件和服务端 `fallbacks` **只能二选一**，不要在同一个请求上同时配置。

## 流式中途被拒和续聊怎么处理

- **自己处理时**：丢弃已经流出的半截内容，按方法一换模型重发整个请求。
- **用服务端 fallbacks 时**：重试发生在同一条流里。输出前被拒，`message_start` 直接给出备用模型；输出中途被拒，当前内容块关闭，出现一个 `fallback` 块，备用模型接着已输出的文本继续写，实际模型要从 `fallback` 块的 `to.model` 读。非流式请求中途被拒时，响应会省略原模型的半截输出。
- **下一轮续聊**：把 assistant 内容原样回传；`fallback` 块要保留在原位置，最后一个 `fallback` 块之前的 `thinking`、`redacted_thinking` 和客户端 `tool_use` 块要去掉。
- 流式请求在某个工具调用块还没结束时被拒，官方说明这种情况不会自动重试，拒绝会直接返回。

## reasoning_extraction：改提示词，不要换模型

这一类通常是提示词要求模型把思考过程写进输出，例如让模型先填 `<thinking>`、`<reasoning>` 或草稿区，在 JSON 或工具参数里要一个 `reasoning`、`thinking`、`trace` 字段，或要求「完整、逐字写出推理」。这些要求可能藏在 system 提示、技能或工具描述里，也可能来自前几轮里带 `<thinking>` 标签的示例。

官方建议：改成要求「简短解释」「结果依据」或「做了哪些操作的摘要」；要看推理摘要，就设置 `thinking: {"type": "adaptive", "display": "summarized"}` 并读取 `thinking` 块。这一类没有推荐的备用模型。改写后仍被拒，官方建议带上请求 ID 联系支持。

## 常见错误写法

| 错误写法 | 后果 | 改法 |
|---|---|---|
| 被拒后用同一个模型原样重试 | 通常会再次被拒 | 重试时换成备用模型 |
| 只按 5xx、错误率做监控 | refusal 是 HTTP 200，监控看不到 | 单独记录 refusal 和备用模型答完两类事件，对比数量 |
| 按 `content` 为空或 `explanation` 文字判断 | 中途拒绝、文案变化时判断失效 | 只看 `stop_reason` 或 `stop_details.type` |
| 只在主请求路径配回退 | 重试分支、后台任务、子代理的请求没有保护 | 每条请求路径都配置；`fallbacks` 不会传给工具内部发起的模型调用 |
| 用全局开关决定是否回退 | 配置漂移后请求悄悄失去保护 | 把回退写在每个请求上 |

## 验证方法

1. 在日志里按 `stop_reason` 统计 `refusal` 的次数和 `stop_details.category` 分布，确认问题确实是拒绝而不是截断或超时。
2. 上线重试后，被拒请求的最终响应应满足：`stop_reason` 不是 `refusal`，`model` 是备用模型；用服务端 fallbacks 时，`usage.iterations` 里有 `fallback_message` 条目。
3. `reasoning_extraction` 类按上面的方法改完提示词后，同一请求再发应不再出现这个类别。

需要通过 Claude 中转 API 调用 Messages 接口时，可以在这里注册 OpenLux：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-stop-reason-refusal-fallback-fix&utm_content=footer)

## 同专题文章

- [Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-ruby-sdk-relay-api-base-url-setup/)
- [Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-csharp-sdk-relay-api-base-url-setup/)
- [Claude Compliance API 删除项目会连带删 remote sessions 吗？自动化删除前怎么避免聊天数据丢失](https://a37836323.github.io/openlux-api-guides/news/claude-compliance-api-delete-project-remote-sessions/)
- [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-go-sdk-relay-api-base-url-setup/)
- [Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？](https://a37836323.github.io/openlux-api-guides/news/claude-message-batch-opentelemetry-traceparent-disable-spans/)
- [Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-computer-use-tool-type-not-supported-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
