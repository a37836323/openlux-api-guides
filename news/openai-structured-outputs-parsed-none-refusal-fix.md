---
layout: default
title: "OpenAI 结构化输出拿不到结果怎么办：parsed 是 None、返回 refusal、报 LengthFinishReasonError 或 JSON 只出一半"
description: "OpenAI 结构化输出 parsed 或 output_parsed 为 None、返回 refusal、Python 报 LengthFinishReasonError 或 JSON 只有半截时，按拒绝、token 截断、内容过滤、phase 解析规则和 JSON 模式逐项排查的方法，字段与报错原文来自 OpenAI 官方文档。"
permalink: /news/openai-structured-outputs-parsed-none-refusal-fix/
date: 2026-12-22
---

> 更新日期：2026-12-22 · 一手来源：[OpenAI Structured Outputs 官方指南](https://developers.openai.com/api/docs/guides/structured-outputs)

# OpenAI 结构化输出拿不到结果怎么办：parsed 是 None、返回 refusal、报 LengthFinishReasonError 或 JSON 只出一半

先说结论：开了结构化输出（`json_schema` + `strict: true`，或者 SDK 的 `parse()`），却拿到 `parsed` / `output_parsed` 为 `None`、Python 报 `LengthFinishReasonError`、或者 JSON 只有半截，**多数不是 schema 写错了**，而是这次生成没有正常完成。OpenAI 官方 [Structured Outputs 指南](https://developers.openai.com/api/docs/guides/structured-outputs) 写得很直接：结构化输出只约束「已完成、且没有拒绝」的输出，应用仍然要自己处理**拒绝（refusal）、不完整响应和 API 错误**，并校验 schema 表达不了的业务规则。

所以排查顺序是：先看模型有没有拒绝，再看生成是不是被 token 上限或内容过滤打断，最后才怀疑 schema 和模型。本文适用于 Responses API 和 Chat Completions，直连 OpenAI 或经 OpenAI 兼容中转调用，判断方法相同。下面的字段、报错原文都来自 OpenAI 官方指南和官方 Python SDK 文档。

## 先对号入座：按现象找原因

| 你看到的现象 | 怎么确认 | 原因 | 改法 |
|---|---|---|---|
| Chat Completions 的 `message.parsed` 是 `None` | `message.refusal` 里有一句话 | 模型出于安全原因拒绝了请求 | 走拒绝分支，别当成解析失败去重试 |
| Responses API 的 `output_parsed` 是 `None` | `output` 里消息的 `content[0].type` 是 `refusal` | 同上 | 同上 |
| Python 报 `LengthFinishReasonError` | `finish_reason` 是 `length` | 撞到 token 上限，JSON 没写完 | 调大输出上限或缩短输入 |
| Python 报 `ContentFilterFinishReasonError` | `finish_reason` 是 `content_filter` | 输出触发内容过滤被中断 | 调整输入，调大上限没用 |
| Responses API 的 JSON 只有半截 | `status` 是 `incomplete`，`incomplete_details.reason` 是 `max_output_tokens` 或 `content_filter` | 同上两行 | 同上两行 |
| `output_parsed` 是 `None`，但 `output_text` 里有内容 | 有内容的消息 `phase` 是 commentary 等非最终答案 | SDK 只解析最终答案消息 | 找 `phase="final_answer"` 的消息 |
| JSON 能解析，但缺字段或字段名不对 | 请求里用的是 `json_object` | JSON 模式只保证是合法 JSON，不保证符合 schema | 改用 `json_schema` 并设 `strict: true` |
| 字段齐全，但内容是编的 | 输入和 schema 根本不相关 | 模型总会尽量填满 schema | 在提示词里写明无法处理时怎么返回 |

## 原因一：模型拒绝了请求（refusal）

官方指南「Refusals with Structured Outputs」一节说明：处理用户输入时，模型偶尔会出于安全原因拒绝。拒绝的内容**不一定符合你提供的 schema**，所以 API 会用一个单独的 `refusal` 字段告诉你「这次被拒绝了」。

两个接口的表现：

- **Chat Completions**：`choices[0].message.refusal` 是拒绝说明，`content` 没有 JSON。要注意，官方给的拒绝响应示例里 `finish_reason` 是 `stop`——**只检查 `finish_reason` 发现不了拒绝**，必须单独判断 `refusal`。
- **Responses API**：响应 `status` 仍是 `completed`，`output` 里那条消息的 `content` 是 `{"type": "refusal", "refusal": "..."}`，不是 `output_text`。

官方 Python SDK 的 `parse()` 在有 `refusal` 或没有正文时不会去解析，`parsed` 直接是 `None`。这就是很多人看到「parsed 为空」却找不到报错的原因。官方 [SDK 说明](https://github.com/openai/openai-python/blob/main/helpers.md) 里的标准写法就是先判断 `parsed`，否则打印 `refusal`：

```python
message = completion.choices[0].message
if message.parsed:
    print(message.parsed.final_answer)
else:
    print(message.refusal)
```

怎么改：在界面上展示拒绝说明，或者在代码里按「被拒绝」处理（记录、提示用户改输入）。同样的输入原样重试，大概率还是被拒，只会多花钱。

## 原因二：输出被 token 上限截断，JSON 不完整

官方指南「Handle edge cases」一节写明：模型可能生成不出符合 schema 的有效响应，一种情况是拒绝，另一种是**到了最大 token 上限、响应不完整**。这时得到的是半截 JSON，自然解析不了。

确认方法：

| 接口 | 判断条件 | SDK 表现 |
|---|---|---|
| Responses API | `status == "incomplete"` 且 `incomplete_details.reason == "max_output_tokens"` | 官方示例直接抛出 Incomplete response |
| Chat Completions | `choices[0].finish_reason == "length"` | Python `chat.completions.parse()` 抛 `LengthFinishReasonError` |

`LengthFinishReasonError` 的报错原文是 `Could not parse response content as the length limit was reached`，后面会附上这次的 `usage`。官方 SDK 说明写明：`parse()` 遇到 `finish_reason` 为 `length` 或 `content_filter` 时，会分别抛出 `LengthFinishReasonError` / `ContentFilterFinishReasonError`，而 `create()` 不会抛，需要你自己判断。

怎么改：把输出上限调大（Responses API 是 `max_output_tokens`，Chat Completions 是 `max_completion_tokens`），或者缩短输入、减少要求模型一次生成的条目数。上限为什么要比看到的回答大得多（推理 token 也算在里面），见本站的 [OpenAI API 回答只出一半、status 是 incomplete 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-api-incomplete-max-output-tokens-truncated-fix/)。

## 原因三：内容过滤中断（content_filter）

官方 JSON 模式的边界处理示例里写明：如果模型输出里出现了受限内容，JSON 的生成会被中断，**拿到的可能是不完整的 JSON**。Responses API 表现为 `status == "incomplete"` 且 `incomplete_details.reason == "content_filter"`；Chat Completions 表现为 `finish_reason == "content_filter"`，Python `parse()` 会抛 `ContentFilterFinishReasonError`，报错原文是 `Could not parse response content as the request was rejected by the content filter`。

这种情况调大 token 上限没有用，要检查输入内容。它和原因一的区别是：拒绝是模型给了一段说明，`status` 正常完成；内容过滤是生成被半路打断。

## 原因四：Responses API 只解析最终答案消息

官方 Python SDK 说明里，`client.responses.parse(..., text_format=...)` 的解析规则是：

- `phase="final_answer"` 的消息会被解析；没有 `phase` 或 `phase` 为空的消息保持旧行为，也会被解析。
- commentary 等其他 `phase` 的消息保留原文，`parsed=None`，**即使文本刚好符合 schema 也不解析**。
- `output_parsed` 返回第一个解析结果，没有就是 `None`；发生拒绝时也不会拿 commentary 顶替答案。
- `output_text` 会把所有输出文本拼起来，包括 commentary。

所以「`output_text` 有内容、`output_parsed` 却是 `None`」时，先检查 `output` 里每条消息的 `phase`。官方建议取结构化结果用 `output_parsed`，回放多轮对话时保留原始 `output`，让 `phase` 不丢。另外，消息里的 JSON 不合法或不符合 schema 时，SDK 会直接抛校验错误，不会返回 `None`。

## 原因五：用的是 JSON 模式，或者模型不支持结构化输出

官方指南区分得很清楚：

| 对比项 | Structured Outputs（`json_schema`） | JSON 模式（`json_object`） |
|---|---|---|
| 输出是合法 JSON | 是 | 是（个别边界情况除外） |
| 符合你的 schema | 是（限支持的 schema 子集） | 否 |
| 支持的模型 | `gpt-4o-mini`、`gpt-4o-2024-08-06` 及之后的模型 | 更早的模型也能用 |

如果请求里写的是 `{"type": "json_object"}`，模型只保证输出能被解析，**字段缺失、字段名不对都是正常现象**，官方建议换成 Structured Outputs，做不到就自己用校验库校验并重试。JSON 模式还要求上下文里出现 “JSON” 这个词，否则会报 400，见 [开 JSON 模式报 must contain the word json](https://a37836323.github.io/openlux-api-guides/news/openai-api-400-json-object-must-contain-word-json-fix/)。

开了 `strict: true` 但 schema 用了不支持的写法，会直接报错而不是返回 `None`，这类问题见 [additionalProperties 必须为 false](https://a37836323.github.io/openlux-api-guides/news/structured-outputs-additionalproperties-false-fix/)。另外官方提醒，每个新 schema 第一次请求会因为处理 schema 多一些延迟，同一 schema 之后的请求不会，第一次慢不代表出错。

## 能解析但内容不对：模型在照着 schema 编

结构化输出保证的是格式，不保证内容。官方「Tips and best practices」写明两点：

1. 处理用户输入时，模型**总会尽量遵守 schema**，输入和任务完全不相关时可能编造内容。官方建议在提示词里说明这种情况该返回空字段或某句固定的话。
2. 结构化输出**仍可能有错**。出现错误时，调整指令、在系统提示里给示例，或把任务拆成更简单的子任务。

金额、日期、编号这类业务规则，schema 表达不了，入库前要自己再校验一遍。

## 推荐的检查顺序和成功标准

按官方边界处理示例整理成一个顺序，每次调用都走一遍：

1. **调用本身报错**（网络、401、429 等）：先处理 API 错误，和结构化输出无关。
2. **是否被截断**：Responses 看 `status` 和 `incomplete_details.reason`，Chat Completions 看 `finish_reason`。是 `max_output_tokens` / `length` 就调大上限，是 `content_filter` 就改输入。
3. **是否拒绝**：Responses 看 `content[0].type == "refusal"`，Chat Completions 看 `message.refusal`。
4. **取结果**：Responses 用 `output_parsed`（注意 `phase`），Chat Completions 用 `message.parsed`；两者都为空且前面都排除了，再查 schema 和模型。
5. **业务校验**：字段值是否合理。

Python 用 `chat.completions.parse()` 时，前两步可以用 SDK 抛出的异常来接：

```python
from openai import OpenAI, LengthFinishReasonError, ContentFilterFinishReasonError

client = OpenAI()
try:
    completion = client.chat.completions.parse(model=..., messages=..., response_format=MyModel)
except LengthFinishReasonError:
    ...  # 调大 max_completion_tokens 或缩短输入后再试
except ContentFilterFinishReasonError:
    ...  # 检查输入内容
```

成功标准：Responses API 返回 `status: "completed"` 且 `output_parsed` 不是 `None`；Chat Completions 返回 `finish_reason: "stop"`、`refusal` 为空且 `parsed` 不是 `None`。

## 经中转调用时怎么查

通过 OpenAI 兼容中转调用时，上面的判断字段不变，只是 Base URL 和 Key 换成中转平台的。以 OpenLux 为例：Base URL 填 `https://api.openlux.ai/v1`（Chat Completions 和 Responses 都是这个地址），Key 在控制台「令牌」页创建；先请求 `/v1/models` 能列出模型，说明地址和 Key 都对。某个模型能不能走 Responses，看价格页或价格接口里的 `supported_endpoint_types` 是否有 `openai-response`。

排查时先用一次最小请求把**原始响应**打印出来，看 `status`、`incomplete_details`、`finish_reason`、`refusal` 这几个字段，确定是上面哪一种情况再改，不要一上来就改 schema。

## 来源

- OpenAI 官方文档：[Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs)（Handle edge cases、Refusals with Structured Outputs、Tips and best practices、JSON mode）
- OpenAI 官方 Python SDK：[Structured Outputs Parsing Helpers](https://github.com/openai/openai-python/blob/main/helpers.md)（`parse()` 的解析规则与 `LengthFinishReasonError` / `ContentFilterFinishReasonError`）

想用一个 Key 调用 GPT、Claude、Gemini 等多家模型，可以[注册 OpenLux 获取 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-structured-outputs-parsed-none-refusal-fix&utm_content=footer)，创建 Key 后先用 `/v1/models` 核对模型名再调用。

## 同专题文章

- [OpenAI Ruby SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-ruby-sdk-relay-api-base-url-setup/)
- [换成 GPT-6.2 Astra / Sol 后调用失败怎么改：工具调用要走 Responses，reasoning_effort 不能填 none，temperature、top_p、logprobs、flex 要去掉](https://a37836323.github.io/openlux-api-guides/news/gpt-6-2-astra-sol-migration-tools-responses-fix/)
- [OpenAI API 报 403 misalignment_policy_violation 怎么办：Agent 对话被安全监控停止，不要自动重试，先核对已执行的操作](https://a37836323.github.io/openlux-api-guides/news/openai-api-403-misalignment-policy-violation-fix/)
- [OpenAI Java SDK 怎么接入 OpenAI 兼容中转 API：baseUrl、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-java-sdk-relay-api-base-url-setup/)
- [OpenAI Go SDK 怎么接入 OpenAI 兼容中转 API：option.WithBaseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-go-sdk-relay-api-base-url-setup/)
- [OpenAI API 流式输出 usage 是 null、拿不到 token 用量怎么办：Chat Completions 加 stream_options.include_usage，Responses 看 response.completed](https://a37836323.github.io/openlux-api-guides/news/openai-api-stream-usage-null-include-usage-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
