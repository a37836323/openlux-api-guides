---
layout: default
title: "OpenAI Batch API 任务 failed、expired 或结果里报 batch_expired 怎么办：输入文件校验、24 小时窗口与错误文件逐项排查"
description: "OpenAI Batch API 批次状态变成 failed、expired，或错误文件里出现 batch_expired 怎么办：按官方文档看 errors 行号改输入文件，取回已完成结果只补跑过期请求，用 custom_id 对结果，并区分 Batch/Background 排队额度。"
permalink: /news/openai-batch-api-failed-expired-batch-expired-fix/
date: 2026-12-01
---

> 更新日期：2026-12-01 · 一手来源：[OpenAI Batch API 官方文档](https://developers.openai.com/api/docs/guides/batch)

# OpenAI Batch API 任务 failed、expired 或结果里报 batch_expired 怎么办：输入文件校验、24 小时窗口与错误文件逐项排查

用 OpenAI Batch API 跑批量任务，常见的失败只有三种：批次状态直接变成 `failed`（输入文件没通过校验，一条都没跑）；批次状态变成 `expired`（24 小时内没跑完，错误文件里出现 `batch_expired`）；批次是 `completed`，但 `request_counts.failed` 不为 0（部分请求自己报错）。三种情况查的地方不一样：`failed` 看批次对象的 `errors`，`expired` 和部分失败看 `error_file_id` 指向的错误文件。

本文的状态、字段、限制和报错原文都来自 OpenAI 官方 [Batch API 指南](https://developers.openai.com/api/docs/guides/batch) 和 [Batch API 参考](https://developers.openai.com/api/reference/resources/batches)，适用于 `/v1/batches` 接口。

## 先看批次状态，判断属于哪一种

用 `client.batches.retrieve(批次ID)` 取批次对象，先看 `status`。官方列出的 8 个状态含义如下：

| 状态 | 官方含义 | 下一步看哪里 |
|---|---|---|
| `validating` | 输入文件正在校验，批次还没开始 | 等待 |
| `failed` | 输入文件没有通过校验 | 批次对象的 `errors` |
| `in_progress` | 校验通过，正在执行 | 等待，可看 `request_counts` |
| `finalizing` | 已执行完，正在准备结果 | 等待 |
| `completed` | 已完成，结果可取 | `output_file_id`，`failed` 不为 0 时再看 `error_file_id` |
| `expired` | 没能在 24 小时窗口内完成 | `output_file_id` 和 `error_file_id` 都要取 |
| `cancelling` | 正在取消（官方说可能要 10 分钟） | 等待 |
| `cancelled` | 已取消 | 已完成部分看输出文件 |

`request_counts` 里有 `total`、`completed`、`failed` 三个数，能直接看出成功了多少、失败了多少。

## 状态是 failed：按 errors 里的行号改输入文件

`failed` 表示输入文件在校验阶段就被拒了，没有请求被执行。官方 API 参考写明，批次对象的 `errors.data` 是一个列表，每一项有：

- `code`：错误类型；
- `line`：出错的输入文件行号（如适用）；
- `message`：可读的错误说明；
- `param`：出错的参数名（如适用）。

```python
from openai import OpenAI

client = OpenAI()
batch = client.batches.retrieve("batch_abc123")
print(batch.status, batch.request_counts)
if batch.status == "failed" and batch.errors:
    for e in batch.errors.data:
        print(e.line, e.code, e.param, e.message)
```

拿到行号后，对照官方写明的输入文件要求逐条检查：

1. 文件是 `.jsonl`，每行一个请求；官方示例每行包含 `custom_id`、`method`（`POST`）、`url` 和 `body`；
2. 每个请求的 `custom_id` 不能重复，重复了要改；
3. 一个输入文件只能请求同一个模型，混了不同 `model` 要拆成多个文件；
4. 一个批次最多 50,000 个请求、文件最大 200 MB；嵌入批次另有限制，所有请求合计最多 50,000 个嵌入输入；
5. 上传文件时 `purpose` 必须是 `batch`；
6. 每行 `body` 里的参数和对应接口本身的参数相同，按该接口的文档写；
7. 创建批次时 `completion_window` 目前只能填 `24h`，`endpoint` 只能是官方列出的 7 个之一：`/v1/responses`、`/v1/chat/completions`、`/v1/embeddings`、`/v1/completions`、`/v1/moderations`、`/v1/images/generations`、`/v1/images/edits`；
8. 审核接口批次不支持 `omni-moderation-csam-latest`，并且会拒绝设置了 `stream=true` 的请求。

改完后重新上传文件、创建新批次。

## 状态是 expired：错误文件里的 batch_expired 怎么处理

24 小时内没跑完，批次会变成 `expired`。官方说明了三件事：

- 没执行完的请求会被取消，写进错误文件，每行的 `error` 是 `{"code": "batch_expired", "message": "This request could not be executed before the completion window expired."}`，`response` 为 `null`；
- 已经完成的请求结果照常写在输出文件里，不会丢；
- 已完成请求消耗的 token 照常计费。

所以不要整批重跑，否则已完成的请求会再付一次钱。正确做法是：

1. 用 `client.files.content(batch.output_file_id)` 取回已完成的结果，先存好；
2. 用 `client.files.content(batch.error_file_id)` 取错误文件，找出 `error.code` 为 `batch_expired` 的行，记下它们的 `custom_id`；
3. 按官方说法，用 `custom_id` 回到原始输入文件找出这些请求，组成一个新的 `.jsonl`，重新上传、创建新批次。

```python
import json

err = client.files.content(batch.error_file_id).text
retry_ids = {
    json.loads(line)["custom_id"]
    for line in err.splitlines()
    if line.strip() and json.loads(line)["error"]["code"] == "batch_expired"
}
```

官方目前只提供 `24h` 一种完成窗口，没完成的部分就会过期。如果同一个模型经常过期，可以把大批次拆小一些分开提交，并留意下面的排队额度。

## 状态是 completed 但有失败：输出顺序和 custom_id

批次完成后，输出文件只包含**成功**的请求，每个成功请求一行；失败的请求写在错误文件里。两边都要读，结果才完整。

官方特别提醒：**输出文件的行顺序可能和输入文件不一致**，必须用每行的 `custom_id` 对回原始请求，不能按行号对。官方示例里，成功行的 `response.status_code` 是 200，`response` 里带着对应接口的返回内容，`error` 为 `null`；失败行看 `error.code` 和 `error.message`。

输出文件和错误文件默认在创建 30 天后过期，可以用 `output_expires_after` 设成 1 小时到 30 天之间。结果文件要尽早下载保存。

## 提交不上去或排队很久：Batch/Background 排队额度

批处理有单独的限额，官方叫 Batch/Background Rate Limit：

- 它限制的是**每个模型排队中的输入 token 总数**，Batch API 任务和使用 `2h`、`8h` 完成窗口的 Background 请求共用这一额度；
- 输入 token 在**提交时**计入，批次完成后释放；
- 每小时最多创建 2,000 个批次；输出 token 目前没有上限；
- 批处理不占用同步接口的每分钟请求数和 token 限额。

所以一次提交太多大批次，会先把同一模型的排队额度占满。官方给出的各模型限额查看位置是控制台 Settings > Organization > Limits。官方页面没有给出超过排队额度时的报错原文，遇到提交失败时以返回的 `error.message` 为准，等前面的批次完成释放额度再提交。

## 验证：怎样算处理完了

- `failed` 批次：新批次状态从 `validating` 进入 `in_progress`，`errors` 为空；
- `expired` 批次：补跑批次 `completed`，补跑的 `custom_id` 加上原输出文件里的 `custom_id`，正好覆盖原始输入的全部请求，没有重复；
- 部分失败：错误文件里每个 `custom_id` 都已经补跑成功或确认放弃。

还在执行的批次不想等了，可以用 `client.batches.cancel(批次ID)` 取消，状态会经过 `cancelling` 变成 `cancelled`。

## 补跑少量请求：改走同步接口

过期或失败的请求只剩几十条时，也可以用同步接口逐条重发，省去再等一个批次；但官方写明 Batch API 比同步接口有 50% 的价格折扣，同步重发没有这个折扣，量大时仍建议新建批次。通过 OpenLux 这类 OpenAI 兼容中转平台重发时，Base URL 填 `https://api.openlux.ai/v1`，Key 在控制台令牌页（`https://www.openlux.ai/console/token`）创建，用 `/v1/models` 能列出模型就说明地址和 Key 都对；Key 错或没带会返回 401。OpenLux 公布的接入路径是 `/v1/chat/completions`、`/v1/responses` 等同步接口，本文的批处理流程以 OpenAI 官方 `/v1/batches` 为准。

需要一个 OpenAI 兼容的 API Key 来补跑请求，可以在这里注册：[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-batch-api-failed-expired-batch-expired-fix&utm_content=footer)

## 同专题文章

- [OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-python-sdk-relay-api-base-url-setup/)
- [OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求](https://a37836323.github.io/openlux-api-guides/news/openai-image-api-moderation-blocked-fix/)
- [OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-previous-response-not-found-fix/)
- [OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API：set_default_openai_client、Base URL、Key 与模型设置，追踪报 401 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-relay-api-base-url-setup/)
- [OpenAI Embeddings 接口报 400、输入太长或数组超限怎么办：单条 8192 token、一次 2048 条、每请求 30 万 token 与空字符串逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-embeddings-400-input-too-long-8192-token-fix/)
- [OpenAI API 开 JSON 模式报 400「'messages' must contain the word 'json'」怎么办：json_object 的提示词要求、Responses 写法与改用 Structured Outputs](https://a37836323.github.io/openlux-api-guides/news/openai-api-400-json-object-must-contain-word-json-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
