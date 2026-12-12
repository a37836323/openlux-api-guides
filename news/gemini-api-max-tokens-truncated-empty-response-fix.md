---
layout: default
title: "Gemini API 回答被截断、text 为空、finishReason 是 MAX_TOKENS 怎么办：思考 token 也算进输出上限，调高上限或降低 thinking_level"
description: "Gemini API 回答被截断或 text 为空、finishReason 为 MAX_TOKENS 时，按官方文档确认思考 token 是否占满 maxOutputTokens，再调高上限或降低 thinking_level。"
permalink: /news/gemini-api-max-tokens-truncated-empty-response-fix/
date: 2026-12-05
---

> 更新日期：2026-12-05 · 一手来源：[Google Gemini API 官方文档](https://ai.google.dev/gemini-api/docs/thinking)

# Gemini API 回答被截断、text 为空、finishReason 是 MAX_TOKENS 怎么办：思考 token 也算进输出上限，调高上限或降低 thinking_level

Gemini 返回的回答只有半截，或者 `text` 干脆是空的，而结束原因是 `MAX_TOKENS`（Interactions API 里是 `status: "incomplete"`），基本就是撞到了输出 token 上限。Gemini 官方 [Thinking 指南](https://ai.google.dev/gemini-api/docs/thinking)写明：`max_output_tokens` 限制的是**思考 token 和输出 token 的合计**，是一道硬截断，不会改变模型分配思考的方式。所以模型想得多、上限又设得小时，额度可能在思考阶段就用完，正文一个字也没写出来。

处理办法有两个：调高输出上限，或者调低 `thinking_level`，官方更推荐后者。本文适用于用 Google AI Studio 的 Key 调用 Gemini 原生接口（`generateContent` 或 Interactions API），也适用于经中转平台走 Gemini 原生协议的调用。被安全过滤拦截、Gemini 4 长输出续写这两种情况，本文只指个方向，不展开讲。

## 第一步：先确认结束原因

不要只看 `text` 空不空，先看结束原因字段。两套接口的字段名不一样：

| 你看到的 | 接口 | 官方含义 | 本文是否适用 |
|---|---|---|---|
| `finishReason: "MAX_TOKENS"` | generateContent | 达到请求里设置的最大 token 数 | 适用 |
| `status: "incomplete"` | Interactions API | 交互已结束，但结果不完整（例如撞到 max_tokens） | 适用 |
| `finishReason: "CONTINUATION"` 或 `status: "requires_continuation"` | 两者 | 达到单次请求的 token 上限，但生成还没结束，可用返回的 `continuation_token` 续写 | 不适用，见 [gemini-4-argon 截断续写](https://a37836323.github.io/openlux-api-guides/news/gemini-4-argon-output-truncated-continuation-token-fix/) |
| `finishReason: "SAFETY"`、`"RECITATION"` 等 | generateContent | 内容被安全或复述规则拦截 | 不适用，见 [Gemini 返回空、SAFETY / RECITATION 排查](https://a37836323.github.io/openlux-api-guides/news/gemini-api-safety-recitation-blocked-empty-response-fix/) |
| `finishReason: "STOP"` 但回答偏短 | generateContent | 模型自然结束或命中了停止序列 | 不适用，检查提示词和 `stopSequences` |

以上含义都来自官方 [generateContent API 参考](https://ai.google.dev/api/generate-content)里的 FinishReason 说明和 [Interactions API 参考](https://ai.google.dev/api/interactions-api)里的 status 说明。

## 为什么 text 会是空的

官方 Thinking 指南写明，Gemini 模型默认开启动态思考（表中只有 `gemini-2.5-flash-lite` 默认关闭）。默认档位举例：`gemini-4-neon`、`gemini-4-hydrogen` 默认 `high`，`gemini-4-carbon`、`gemini-4-argon`、`gemini-3.8-flash`、`gemini-3.6-flash` 默认 `medium`，几款 lite 模型默认 `minimal`。

思考产生的 token 和正文共用同一个 `max_output_tokens`。指南说明，推理过程中撞到上限时，模型会停止生成，返回截断的或空的输出，**已经生成的思考 token 照样计费**。这就是常见的「花了钱、没拿到字」：上限被思考用光，正文还没开始写。

指南还提到，`xhigh` 档位在简单问题上也可能过度思考、把 `max_output_tokens` 用完。

## 第二步：用 usage 字段确认是思考占满了额度

判断依据在 usage 里，不用猜：

- generateContent：`usageMetadata.thoughtsTokenCount` 是思考 token 数，`candidatesTokenCount` 是正文 token 数（官方参考定义）。
- Interactions API：`usage.total_thought_tokens` 是思考 token 数，`usage.total_output_tokens` 是输出 token 数。

如果结束原因是 `MAX_TOKENS`，而思考 token 数接近你设的上限、正文 token 很少或为 0，就是思考把额度吃掉了，按下面「改法二」处理。如果正文 token 已经很多、只是回答太长，就按「改法一」调高上限。

## 改法一：调高输出上限

1. 先查模型允许的最大值。官方 [Models API 参考](https://ai.google.dev/api/models)写明：`GET /v1beta/models/{model}` 返回的 `outputTokenLimit` 是该模型可用的最大输出 token 数。generateContent 的 `maxOutputTokens` 不设时，默认值随模型而定，以这个属性为准。
2. 把上限设到够用为止，不要超过 `outputTokenLimit`。generateContent 写在 `generationConfig.maxOutputTokens`，Interactions API 写在 `generation_config.max_output_tokens`。
3. Gemini 4 还有单次请求上限：Thinking 指南写明，同步调用默认单次最多 65,536 个 token；carbon 和 argon 的非流式调用是 32,768；更长的输出要用 `background=True` 或客户端续写。如果结束原因变成 `CONTINUATION` / `requires_continuation`，说明碰到的是这道单次上限，按上表链接的续写方法处理。

## 改法二：降低思考档位（官方推荐）

官方 Thinking 指南的建议是：想省成本或降低延迟，**调低 `thinking_level`（如 `low` 或 `medium`），而不是把 `max_output_tokens` 设得很小**。做法：

1. 先用一个较大的输出上限，把各个档位都试一遍，再选能达到质量要求的最低档（指南原意）。
2. 档位取值按模型不同：`minimal` 不支持 Gemini 4 和 `gemini-3.8-flash`；`xhigh` 只有 neon、hydrogen 支持。具体以 Thinking 指南里的模型表为准。
3. 要长篇输出时，也可以在提示里要求模型少想一点（指南「最佳实践」部分的建议）。
4. Gemini 2.5 等更早的模型：generateContent 参考写明 `thinkingLevel` 推荐用于 Gemini 3 及以后，用在更早的模型上会报错；这些模型改用 `thinkingConfig.thinkingBudget`（「模型应生成的思考 token 数」）来控制。

## 两种接口的写法对照

generateContent（REST 请求体片段，字段名来自 generateContent API 参考，`thinkingLevel` 取值按参考里的枚举）：

```json
{
  "contents": [{"parts": [{"text": "你的问题"}]}],
  "generationConfig": {
    "maxOutputTokens": 8192,
    "thinkingConfig": {"thinkingLevel": "LOW"}
  }
}
```

Interactions API（`POST /v1beta/interactions` 请求体片段，写法同官方文本生成指南）：

```json
{
  "model": "<模型 ID>",
  "input": "你的问题",
  "generation_config": {
    "max_output_tokens": 8192,
    "thinking_level": "low"
  }
}
```

8192 只是示例数字，按「改法一」查到的 `outputTokenLimit` 和实际需要来设。

## 通过中转调用时怎么查

经 OpenLux 这类中转走 Gemini 原生协议时，Base URL 填 `https://api.openlux.ai`，请求路径是 `/v1beta/models/<模型>:generateContent`，Key 放在 `x-goog-api-key` 请求头或查询参数 `?key=` 里（Key 在控制台「令牌」页创建）。模型 ID 用价格页里在售、且接口类型含 `gemini` 的模型。

截断问题和走不走中转无关：同样看响应里的 `finishReason` 和 `usageMetadata.thoughtsTokenCount`。如果代码或客户端设置里把 `maxOutputTokens` 写成了很小的值，先把它改大。

## 第三步：怎么确认修好了

1. 用同一个问题重发，结束原因应变成 `STOP`（Interactions API 是 `completed`）。
2. 正文 token 数（`candidatesTokenCount` 或 `total_output_tokens`）大于 0，回答完整。
3. 降档后对比 `thoughtsTokenCount` 是否明显下降，并检查回答质量是否仍然达标；不达标就升一档或再调高上限。
4. 线上代码里加一条判断：结束原因是 `MAX_TOKENS` / `incomplete` 时记录日志或提示用户，别把半截回答当成完整结果。

## 官方依据

- Google 官方文档：[Gemini thinking 指南](https://ai.google.dev/gemini-api/docs/thinking)（思考 token 计入 `max_output_tokens`、截断或空输出照样计费、各模型默认档位、Gemini 4 单次上限）
- Google 官方文档：[generateContent API 参考](https://ai.google.dev/api/generate-content)（FinishReason、`maxOutputTokens`、`thinkingConfig`、`thoughtsTokenCount`）
- Google 官方文档：[Interactions API 参考](https://ai.google.dev/api/interactions-api)（`incomplete` 状态、`total_thought_tokens`）
- Google 官方文档：[Models API 参考](https://ai.google.dev/api/models)（`outputTokenLimit`）

想经中转调用 Gemini 原生接口，可以[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=gemini-api-max-tokens-truncated-empty-response-fix&utm_content=footer)。

## 同专题文章

- [Gemini Live API WebSocket 断开、报 1008 / 1011 怎么办：120 秒无消息超时、GoAway、会话时长上限与会话恢复](https://a37836323.github.io/openlux-api-guides/news/gemini-live-api-websocket-1008-1011-disconnect-fix/)
- [Gemini API 如何在不中断提示缓存的情况下更新系统指令和工具？](https://a37836323.github.io/openlux-api-guides/news/gemini-api-mid-conversation-system-input-tools/)
- [Gemini API 用工具检索报 400「tool_search tool must be specified when using defer_loading」怎么办：defer_loading、tool_search 与无状态回传逐项排查](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-tool-search-defer-loading-fix/)
- [Gemini API 函数调用报 400「content block is missing a thought_signature」怎么办：思维签名的回传规则与改法](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-missing-thought-signature-function-call-fix/)
- [Gemini API 回答一直重复、表格横线刷屏或 JSON 里一串换行怎么办：按官方排错指南改提示词、Schema 与工具调用](https://a37836323.github.io/openlux-api-guides/news/gemini-api-repetitive-output-table-loop-fix/)
- [Gemini API 返回空、finishReason 是 SAFETY 或 RECITATION、报「Request blocked due to safety violations」怎么办：提示被拦、回答被拦与安全设置逐项排查](https://a37836323.github.io/openlux-api-guides/news/gemini-api-safety-recitation-blocked-empty-response-fix/)

[查看「Gemini API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/gemini-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
