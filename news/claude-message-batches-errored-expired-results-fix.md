---
layout: default
title: "Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应"
description: "Claude Message Batches API 结果里出现 errored、expired、canceled 或下载不到结果怎么办：按官方文档区分 invalid_request_error 和服务器错误，批处理不支持的参数（stream、speed、fallbacks、max_tokens 0），24 小时过期、29 天保留、工作区隔离、custom_id 对应与补跑代码。"
permalink: /news/claude-message-batches-errored-expired-results-fix/
date: 2026-12-21
---

> 更新日期：2026-12-21 · 一手来源：[Anthropic Docs: Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)

# Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应

用 Claude 的 Message Batches API 批量跑请求，批处理状态变成 `ended` 以后，结果文件里有一部分是 `errored` 或 `expired`，或者干脆下载不到结果，先看每条结果的 `result.type`。按 Anthropic 官方 [Batch processing 文档](https://platform.claude.com/docs/en/build-with-claude/batch-processing)：`errored` 里错误类型是 `invalid_request_error` 的，说明这条请求体有问题，**要先改再发**；其他错误（服务器错误）可以**原样重发**；`expired` 是批处理到了 24 小时还没处理到这条，重新提交即可；`canceled` 是批处理被取消时这条还没发给模型。这三类结果官方都写明**不计费**。下载不到结果，多半是已经超过批处理创建后 29 天，或者用的 Key 不在创建批处理的那个工作区。

本文适用于直接调用 Anthropic `/v1/messages/batches` 接口、或用官方 SDK 的 `client.messages.batches` 的情况，内容只来自官方文档。

## 先看四种结果类型

批处理的 `processing_status` 从 `in_progress` 开始，所有请求处理完后变成 `ended`，这时每条请求都有一个结果。`request_counts` 会统计还在处理的数量和每种结果的数量。官方定义的四种结果如下：

| result.type | 官方含义 | 是否计费 | 怎么处理 |
|---|---|---|---|
| `succeeded` | 请求成功，结果里带 message | 计费（批处理按标准价的 50% 计） | 正常取用；`stop_reason` 是 `pause_turn` 时这一轮还没完成，要续写 |
| `errored` | 出错，没有生成消息；可能是无效请求，也可能是内部服务器错误 | 不计费 | 按错误类型分两种处理，见下一节 |
| `canceled` | 你取消批处理时，这条还没发给模型 | 不计费 | 需要的话放进新批处理重新提交 |
| `expired` | 批处理到 24 小时还没处理到这条 | 不计费 | 放进新批处理重新提交，数据量大就拆小 |

官方还特别说明：批处理里一条请求失败，不影响其他请求的处理。所以看到 `errored` 不用整批重跑，只处理出问题的那几条。

## errored：先分清 invalid_request_error 和服务器错误

官方示例代码对 `errored` 的处理分两支：错误类型是 `invalid_request_error` 的，注释写的是请求体必须先修好再重新发送；其他错误类型，注释写的是可以直接重试。

这里最容易踩的坑是**校验是异步的**。官方原话的意思是：API 对每条请求的 `params` 做异步校验，要等整个批处理处理完才返回校验错误。也就是说，创建批处理时接口正常返回，并不代表里面每条请求都写对了，可能要等很久才在结果里看到一批 `invalid_request_error`。官方的建议是：先拿同样的请求形状在普通 Messages API 上跑通一条，再放进批处理。

批处理里有几项参数官方明确**不支持**，带上就会得到校验错误：

| 参数 | 官方给的原因 |
|---|---|
| `stream: true` | 批处理结果以文件返回，不是流 |
| `speed`（快速模式） | 快速模式针对同步延迟，异步批处理用不上 |
| `fallbacks`（服务端回退） | 服务端回退不适用于批处理 |
| `max_tokens: 0`（缓存预热） | 每条请求的 `max_tokens` 至少要是 1 |
| `tool_result` 块上的 `status`、`wait_20261101` 工具 | 异步工具在批处理里不可用 |

另外，官方排错清单要求确认批处理里每条请求用的模型都在支持范围内（文档写的是所有在售模型都支持批处理）。如果同一份请求代码以前用同步接口跑，后来改成批处理，最常见的就是把 `stream: true` 或 `fallbacks` 原样带了进来。

## expired：24 小时内没处理完

官方说明：大多数批处理 1 小时内完成；所有请求处理完、或者满 24 小时，两者先到就可以取结果；24 小时内没处理完的批处理会过期，没轮到的请求就是 `expired`。官方也提醒，处理速度会受当时的整体需求和你自己的请求量影响，变慢时会看到更多请求在 24 小时后过期；排队等待处理的请求数量本身也有限额。

处理办法：

1. 用 `custom_id` 把 `expired` 的那几条挑出来，组成新的批处理重新提交，不要整批重跑。
2. 数据量很大时，按官方最佳实践拆成多个批处理，便于管理。
3. 批处理提交后**不能修改**。发现请求写错了，只能先取消再重新提交；官方说明取消不一定立刻生效，取消后状态先是 `canceling`，最后变成 `ended`，里面可能有取消前已处理完的部分结果。

## 下载不到结果：29 天、工作区和 results_url

- **超过 29 天**：结果在批处理创建后 29 天内可以下载。官方排错清单特别注明，是从 `created_at` 算，**不是**从处理结束的 `ended_at` 算。超过以后还能看到这个批处理，但结果已经不能下载。
- **工作区不对**：批处理按 Claude Console 的工作区隔离，只有同一工作区里的 API 请求能访问。换了另一个工作区的 Key，就看不到之前建的批处理和结果。
- **还没处理完**：刚创建时 `results_url` 是 `null`，要等 `processing_status` 变成 `ended`。
- **结果文件太大**：结果是 `.jsonl`，每行一条。官方建议用 results 接口流式读取，不要一次性全部下载；在 Console 里下载结果还可能被组织或工作区设置禁用。

## 结果顺序对不上：一定用 custom_id 对应

官方明确说，批处理结果可能以**任意顺序**返回，不一定和提交时的顺序一致，必须用 `custom_id` 去对应原请求。`custom_id` 的规则：

- 长度 1 到 64 个字符，只能包含字母、数字、横线和下划线（正则 `^[a-zA-Z0-9_-]{1,64}$`）；
- 同一个批处理里不能重复，官方排错清单把它列为必查项；
- 最好用有业务含义的值（比如数据行号或订单号），方便事后核对和补跑。

如果你是按行号顺序把结果写回表格的，结果错位就是这个原因。

## 创建批处理时就失败：大小上限与限流

- 单个批处理最多 100,000 条请求或 256 MB，先到哪个算哪个。官方排错清单提到，总大小超过 256 MB 可能收到 413 `request_too_large`，这时拆成多个批处理即可。
- Batches API 的 HTTP 请求有自己的限流，排队待处理的请求数也有限额，具体数值看官方限流页的 Message Batches 部分。官方说明批处理的用量**不影响** Messages API 的限流。

## 按官方示例改的处理代码

下面是在官方 Python 示例基础上改的：等批处理结束后流式读取结果，把需要先改请求体的和可以原样重发的分开收集。

```python
import anthropic

client = anthropic.Anthropic()

fix_first = []  # invalid_request_error：先改请求体
resend = []     # 服务器错误、expired、canceled：可重新提交

for result in client.messages.batches.results("msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d"):
    outcome = result.result
    if outcome.type == "succeeded":
        continue
    if outcome.type == "errored" and outcome.error.error.type == "invalid_request_error":
        fix_first.append(result.custom_id)
    else:
        resend.append(result.custom_id)
```

`fix_first` 里的请求，先挑一条到 Messages API 上复现错误、改好，再和 `resend` 一起组成新批处理提交。

## 排查顺序和成功标准

1. 先确认 `processing_status` 已经是 `ended`，再取结果。
2. 看 `request_counts`，确定 `errored`、`expired`、`canceled` 各有多少条。
3. `errored` 按错误类型分开：`invalid_request_error` 先查是否带了 `stream`、`speed`、`fallbacks`、`max_tokens: 0`、异步工具，再拿一条到 Messages API 上复现；其他错误直接重新提交。
4. `expired` 挑出来重新提交，数据量大就拆批。
5. 下载不到结果：核对是否超过创建后 29 天、Key 是否属于同一工作区。
6. 一律用 `custom_id` 对应结果，不要按顺序对。

成功标准：补跑的批处理结束后，`request_counts` 里 `errored` 和 `expired` 为 0，每个原始 `custom_id` 都能找到一条 `succeeded` 结果。

如果你需要一个同时能调用 Claude、GPT、Gemini 等模型的 API 入口，可以[注册 OpenLux API](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-message-batches-errored-expired-results-fix&utm_content=footer)。

## 同专题文章

- [Claude API 的 web_search 搜不到结果怎么办：200 响应里的 max_uses_exceeded、too_many_requests、query_too_long 与 400「未启用」逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-web-search-tool-result-error-max-uses-exceeded-fix/)
- [Claude Files API 报 400 怎么办：上传的文件不能下载、file_id 和内容块类型不匹配、文件名不合规、生成的文件拿不到](https://a37836323.github.io/openlux-api-guides/news/claude-files-api-400-not-downloadable-invalid-file-type-fix/)
- [Claude API 不调用工具、选错工具或参数类型不对怎么办：工具描述、strict、tool_choice 与并行调用逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-tool-not-called-wrong-parameters-fix/)
- [Claude API 发送 PDF 被拒或读不全怎么办：超过 100 / 600 页、加密 PDF、organization_media_urls_disabled 与 docx 不支持](https://a37836323.github.io/openlux-api-guides/news/claude-api-pdf-page-limit-encrypted-url-disabled-fix/)
- [Claude Plugins API：Git 同步出新版本后，为什么成员仍在用旧版？](https://a37836323.github.io/openlux-api-guides/news/claude-plugins-api-git-sync-served-version/)
- [Claude API 加了 cache_control 就报 400 怎么办：断点超过 4 个、自动缓存和显式断点冲突、TTL 不一致的改法](https://a37836323.github.io/openlux-api-guides/news/claude-api-cache-control-400-breakpoints-ttl-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
