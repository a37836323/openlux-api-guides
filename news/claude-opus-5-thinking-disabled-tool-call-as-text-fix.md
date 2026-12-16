---
layout: default
title: "Claude Opus 5 关掉思考后工具调用变成文字、回答里冒出 thinking 等 XML 标签怎么办：改回自适应思考配低 effort，或加官方给的一句提示词"
description: "Claude Opus 5 设 thinking disabled 后，回答里把工具调用写成文字、工具没执行，或冒出 thinking 等内部 XML 标签：按 Anthropic 官方排错文档，首选改回自适应思考并用 low effort 控成本；必须关思考时加官方给的一句系统提示词、删掉禁止思考的规则。附现象对照、漏出轮次的处理、各模型能否关思考与验证方法。"
permalink: /news/claude-opus-5-thinking-disabled-tool-call-as-text-fix/
date: 2026-12-17
---

> 更新日期：2026-12-17 · 一手来源：[Anthropic 官方文档：Troubleshooting thinking](https://platform.claude.com/docs/en/build-with-claude/thinking-troubleshooting)

# Claude Opus 5 关掉思考后工具调用变成文字、回答里冒出 thinking 等 XML 标签怎么办：改回自适应思考配低 effort，或加官方给的一句提示词

先说结论：在 Claude Opus 5 上把 `thinking` 设成 `{"type": "disabled"}` 以后，偶尔会出现两种现象：**模型把工具调用直接写进了回答正文**（没有生成 `tool_use` 块，工具根本没执行），或者**回答里冒出 `<thinking>` 之类的内部 XML 标签**。这是 Anthropic 官方排错文档里写明的已知现象，原因就是思考被关掉了，不是中转、SDK 或工具定义写错。官方的首选改法是**重新打开思考，用较低的 effort（如 `low`）控制成本**；如果业务上必须关思考，就在系统提示词里加官方给的一句通用指令，并删掉「不要思考」「不要推理」这类规则。

本文依据 Anthropic 官方文档 [Troubleshooting thinking](https://platform.claude.com/docs/en/build-with-claude/thinking-troubleshooting)、[Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) 和 [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) 整理，适用于用 Messages API 直接调用 `claude-opus-5`、并且为了省钱或提速关掉了思考的开发者。

## 先确认：是不是这个问题

关思考相关的问题有好几种，先对照下表看你遇到的是哪一种：

| 现象 | 出现条件 | 原因 | 改法 |
|---|---|---|---|
| 回答正文里写了一段像工具调用的文字，`content` 里没有 `tool_use` 块，工具没执行 | Opus 5，`thinking` 为 `disabled`，多见于搜索这类工具多的任务 | 关思考后的已知现象 | 本文下面两节 |
| 回答里出现 `<thinking>` 或其他内部 XML 标签 | Opus 5，`thinking` 为 `disabled`；系统提示词里写了「不要思考」会更常见 | 关思考后的已知现象 | 本文下面两节 |
| 直接返回 400 | Opus 5 上 `disabled` 配 `xhigh` 或 `max` effort | Opus 5 只在 `high` 及以下允许关思考 | 降到 `high` 及以下，或改回自适应思考 |
| 返回 400：`"thinking.type.disabled" is not supported for this model` | Opus 5.5、Fable 5 / 5.1 / 5.2 等思考始终开启的模型 | 这些模型不能关思考 | 去掉 `thinking` 字段，见 [这篇排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-thinking-type-enabled-not-supported-fix/) |

前两行就是本文要解决的问题。官方原文对它们的描述是：关掉思考后，模型偶尔会把工具调用写进面向用户的文字，而不是生成结构化的 `tool_use` 块；**这一轮会正常结束，但调用从未执行**；在 Agent 循环里，漏出来的文字还会留在对话历史里，后面几轮也会受影响。

## 为什么会这样

官方排错页把这一节标为「Tool calls or XML tags appear in the text output」，写明的出现条件是：

- 模型是 **Claude Opus 5**，并且**关掉了思考**；
- 在**工具调用多的任务**（例如搜索）上最常见；
- 系统提示词里有「不要思考」「不要推理」之类的规则时，**XML 标签漏出会更多**。

所以排查方向很明确：不用去查网关、SDK 版本或工具 JSON Schema，先看请求里是不是带了 `"thinking": {"type": "disabled"}`，系统提示词里有没有禁止思考的句子。

顺带说明 Opus 5 的默认值：官方思考排错页的对照表里，Opus 5 的思考默认是开启的（自适应思考）；[Effort 文档](https://platform.claude.com/docs/en/build-with-claude/effort) 写明 Opus 5 的 API 默认 effort 是 `high`。也就是说，问题通常是代码里**主动**加了 `disabled` 才出现的。

## 首选改法：重新打开思考，用低 effort 控制成本

官方原话的意思是：两种现象的首要缓解办法，都是**保持思考开启，用较低的 effort 控制 token 成本，而不是关掉思考**；对大多数任务来说，思考开启加 `low` effort，效果好于成本相近的关思考。

改法就是删掉 `thinking` 字段（Opus 5 默认就是自适应思考），或者显式写成 `adaptive`，再用 `output_config.effort` 调低档位：

```json
{
  "model": "claude-opus-5",
  "max_tokens": 4096,
  "thinking": { "type": "adaptive" },
  "output_config": { "effort": "low" },
  "messages": [
    { "role": "user", "content": "帮我查一下这个问题" }
  ]
}
```

几点注意：

1. **effort 管的是整轮输出的投入**，包括思考、正文和工具调用参数，不是严格的 token 上限。官方说低 effort 下遇到足够难的问题模型仍会思考，只是想得少一些。
2. Opus 5 的五档 `low`、`medium`、`high`、`xhigh`、`max` 都支持。官方建议在自己的评测集上试几档，质量守得住就多用 `low`、`medium`。
3. 原来关思考只是为了**不想在返回里看到思考内容**，就不用关：在思考配置里加 `"display": "omitted"`，返回的思考块只有签名、没有正文。
4. 同一段对话里不要来回改顶层 effort 或思考设置，官方说明这可能让提示缓存失效。

## 必须关思考时：在系统提示词里加官方给的一句

有的集成确实要关思考（例如严格的延迟要求）。官方给了一句同时缓解两种现象的通用指令，原文如下，建议原样加进系统提示词：

```text
When you use a tool, you may say a brief sentence first. If no tool can express what the user asked for, say so instead of guessing. Do not include internal or system XML tags in your response.
```

这句话做了三件事：允许模型在调用工具前先说一句话；没有合适的工具时让它直说，而不是硬凑一个调用；笼统地禁止输出内部 XML 标签。配合下面两点一起改：

- **删掉系统提示词里「不要思考」「不要推理」之类的规则**，官方明确说这类指令会让标签漏出更多。
- **不要点名写「不要输出 thinking 标签」**。官方说明点名某个标签的写法不如上面这种笼统写法有效。

另外，Opus 5 上只有 effort 为 `high` 及以下才能关思考；`disabled` 配 `xhigh` 或 `max` 会直接返回 400。

## 已经漏出来的那一轮怎么处理

官方说明漏出的工具调用不会执行，而且留在历史里会影响后续轮次。官方没有给出现成的检测代码，下面是基于这条说明的处理建议：

1. **识别**：如果你的任务本应调用工具，但这一轮 `content` 里没有 `tool_use` 块，正文里却出现了工具名、参数 JSON 或尖括号标签，就把这一轮当作「没执行成功」，不要当成最终答案交给用户。
2. **不要把这段文字继续往下传**：Agent 循环里，先别把这一轮原样追加进历史再发下一轮。
3. **重发这一轮**：按上一节改成自适应思考（或加上官方那句提示词）后，重新发送这一轮请求。
4. **记日志**：记下请求的 `request_id`、effort 和是否关了思考，方便确认改完后不再出现。

## 别用「把推理写进回答」来代替思考

有人关掉思考后，改成在提示词里要求模型「把推理过程逐字写出来」。官方的 Opus 5 提示词指南提醒：要求按原文或固定格式写出思考过程的提示词、技能或工具描述，可能被拒绝，拒绝类别是 `reasoning_extraction`。需要推理内容时，官方建议保持思考开启，读取 `display: "summarized"` 返回的思考摘要；只需要解释时，让模型写一段简短说明或操作总结即可。被拒绝时怎么识别和兜底，见 [stop_reason 为 refusal 的排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-refusal-fallback-fix/)。

## 其他模型能不能关思考

如果你打算换模型来绕开这个问题，先看官方思考排错页的对照表（节选）：

| 模型 | 能否关思考 | 说明 |
|---|---|---|
| Claude Opus 5 | 能，`disabled` 只在 effort `high` 及以下 | 本文的问题就出在这里 |
| Claude Haiku 5.5 | 能，`disabled` 只在 effort `high` 及以下 | 关思考时不能在对话中途按消息改 effort |
| Claude Sonnet 5.5 | 不接受 `disabled`，改用 `between_tools` | `between_tools` 只在 effort `high` 及以下 |
| Claude Sonnet 5 | 接受 `disabled` | 默认开启思考 |
| Claude Opus 5.5、Fable 5 / 5.1 / 5.2 | 不能，思考始终开启 | 发 `disabled` 返回 400 |

需要注意的是，官方排错页把「工具调用写成文字、漏出 XML 标签」这一条明确写在 Opus 5 关思考的场景下，其他模型的文档没有给出同样的说明，不要据此推断它们一定不会出现。

## 改完怎么验证

1. 抓一条改动后的请求体，确认 `thinking` 已去掉或为 `adaptive`，`output_config.effort` 是你想要的档位；如果仍关思考，确认系统提示词里已加上官方那句、删掉了禁止思考的规则。
2. 用原来最容易复现的任务（例如带搜索工具的多轮任务）跑一批，检查每一轮：该调用工具的轮次里 `content` 有 `tool_use` 块，工具确实执行了；正文里没有尖括号标签。
3. 对比改动前后的 `usage.output_tokens`，确认低 effort 下的成本在可接受范围内。
4. 成功标准：同一批任务里不再出现「正文写了调用但工具没执行」，也不再出现内部 XML 标签。

## 经中转调用时要核对的地方

通过 Anthropic 兼容的中转 API 调用时，请求体照上面的 Messages 格式写即可。按 OpenLux 的接入说明：Base URL 填 `https://api.openlux.ai`（**不带 `/v1`**，SDK 自己拼 `/v1/messages`），鉴权头用 `x-api-key` 或 `Authorization: Bearer` 都可以；模型 ID 写价格页里在售的 `claude-opus-5`。如果返回 404 且报错里是 `/v1/v1/messages`，就是 Base URL 多写了 `/v1`；返回 401 `Invalid token` 就是 Key 错了或没带上。

需要用一个 Key 调用 Claude Opus 5 等模型，可以 [注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-opus-5-thinking-disabled-tool-call-as-text-fix&utm_content=footer)。

## 同专题文章

- [Anthropic PHP SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-php-sdk-relay-api-base-url-setup/)
- [Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-ruby-sdk-relay-api-base-url-setup/)
- [Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-csharp-sdk-relay-api-base-url-setup/)
- [Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-refusal-fallback-fix/)
- [Claude Compliance API 删除项目会连带删 remote sessions 吗？自动化删除前怎么避免聊天数据丢失](https://a37836323.github.io/openlux-api-guides/news/claude-compliance-api-delete-project-remote-sessions/)
- [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-go-sdk-relay-api-base-url-setup/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
