---
layout: default
title: "OpenAI API 流式输出 usage 是 null、拿不到 token 用量怎么办：Chat Completions 加 stream_options.include_usage，Responses 看 response.completed"
description: "OpenAI API 开了 stream 以后 usage 为 null、拿不到 token 用量：Chat Completions 要加 stream_options.include_usage，用量在 [DONE] 前 choices 为空的最后一块；Responses 看 response.completed 的 response.usage。附 IndexError、提前 break、流中断和中转地址的排查方法。"
permalink: /news/openai-api-stream-usage-null-include-usage-fix/
date: 2026-12-07
---

> 更新日期：2026-12-07 · 一手来源：[OpenAI API 参考文档](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)

# OpenAI API 流式输出 usage 是 null、拿不到 token 用量怎么办：Chat Completions 加 stream_options.include_usage，Responses 看 response.completed

用 OpenAI API 开了 `stream: true` 之后，经常发现每一块数据里的 `usage` 都是 `null`，或者干脆没有这个字段，算不出这次请求用了多少 token。这不是服务端出错，而是流式接口的规定：**Chat Completions 必须在请求里加 `stream_options: {"include_usage": true}`，用量只出现在 `data: [DONE]` 之前多出来的最后一块；Responses API 不用加参数，用量在 `response.completed` 事件的 `response.usage` 里。** 本文按官方 [Chat Completions 创建接口参考](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)、[Chat Completions 流式数据块参考](https://developers.openai.com/api/reference/resources/chat/subresources/completions/streaming-events) 和 [Responses 流式事件参考](https://developers.openai.com/api/reference/resources/responses/streaming-events) 整理，适用于直连 OpenAI 和使用 OpenAI 兼容地址的情况。

## 先对照：两种接口，用量分别在哪里

| 接口 | 要不要额外参数 | 用量出现在哪一块 | 主要字段 |
|---|---|---|---|
| Chat Completions（`/v1/chat/completions`） | 要：`stream_options: {"include_usage": true}` | `data: [DONE]` 之前多出的一块，这块的 `choices` 是空数组 | `prompt_tokens`、`completion_tokens`、`total_tokens`；细分在 `prompt_tokens_details.cached_tokens`、`completion_tokens_details.reasoning_tokens` |
| Responses（`/v1/responses`） | 不要；它的 `stream_options` 只有 `include_obfuscation`，没有 `include_usage` | `response.completed` 事件里的 `response.usage`；没写完时看 `response.incomplete` | `input_tokens`、`output_tokens`、`total_tokens`；细分在 `input_tokens_details.cached_tokens`、`output_tokens_details.reasoning_tokens` |

先确认自己用的是哪个接口，再看下面对应的小节。两种接口的字段名不同，从 Chat Completions 迁到 Responses 时，统计代码里的 `prompt_tokens` / `completion_tokens` 要改成 `input_tokens` / `output_tokens`。

## 原因一：Chat Completions 没开 include_usage

官方对流式数据块里 `usage` 字段的说明是：这个字段只有在请求里设置了 `stream_options: {"include_usage": true}` 时才会出现；出现时，除最后一块以外都是 `null`，最后一块才是整次请求的用量统计。官方对 `include_usage` 的说明也一样：设置后会在 `data: [DONE]` 之前多发一块，这块的 `usage` 是整次请求的用量，`choices` 一定是空数组。

所以只写 `stream: true` 是拿不到用量的。另外 `stream_options` 官方说明「只在 `stream: true` 时设置」，非流式请求不要带它。Python 写法：

```python
from openai import OpenAI

client = OpenAI()
stream = client.chat.completions.create(
    model="gpt-6.2-astra",
    messages=[{"role": "user", "content": "用一句话介绍你自己"}],
    stream=True,
    stream_options={"include_usage": True},
)
usage = None
for chunk in stream:
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="")
    if chunk.usage:
        usage = chunk.usage
print("\n用量：", usage)
```

Node.js / TypeScript 里参数名相同，写成 `stream_options: { include_usage: true }`。

## 原因二：开了以后代码报错，取不到 choices[0]

很多人加上 `include_usage` 之后，原来能跑的循环反而报错了。原因就是官方写明的那一点：最后那块用量数据的 `choices` 是空数组。循环里如果直接写 `chunk.choices[0].delta.content`，Python 会在最后一块抛 `IndexError`，JavaScript 读 `undefined` 的属性会抛 `TypeError`。

改法：先判断 `choices` 非空再取内容，`usage` 单独判断，像上面的示例那样分两个 `if`。如果请求里 `n` 大于 1，`choices` 会有多个元素，要按 `index` 分开拼接内容，但用量仍然只看最后一块。

## 原因三：每一块都读 usage，读到的全是 null

开了 `include_usage` 以后，官方说明「其他数据块也会带 `usage` 字段，但值是 `null`」。常见的错误写法有两种：

- 只读第一块或收到第一段文字时就记录用量，这时读到的必然是 `null`；
- 收到 `data: [DONE]` 之前就提前退出循环（例如检测到 `finish_reason` 就 `break`），最后那块用量数据还没到。

改法：循环要一直读到流结束，只在 `usage` 不为空时记录。`finish_reason` 出现在内容块里，用量块在它之后，不能把 `finish_reason` 当成流已经结束的信号。

## 原因四：流被中断或主动取消，最后一块没收到

官方在两处都写了同一条提醒：如果流被中断或取消，可能收不到最后那块用量数据。用户点了「停止生成」、网络断开、客户端超时，都会遇到这种情况。

这时程序里拿不到这次请求的用量，应记为「用量未知」而不是 0，事后以服务商后台的用量或账单记录为准核对。需要精确对账的场景，可以把每次请求的 ID 和时间一起记下来，方便后台按请求查。

## Responses API：用量在 response.completed 事件里

Responses API 的流式返回是一个个带类型的事件，文字增量在 `response.output_text.delta`，整次请求结束时发 `response.completed`。官方事件参考里，`response.completed` 带着完整的 `response` 对象，其中 `usage` 字段说明为「输入 token、输出 token、输出 token 细分和总 token 数」。

```python
stream = client.responses.create(
    model="gpt-6.2-astra",
    input="用一句话介绍你自己",
    stream=True,
)
for event in stream:
    if event.type == "response.output_text.delta":
        print(event.delta, end="")
    elif event.type in ("response.completed", "response.incomplete"):
        print("\n用量：", event.response.usage)
```

注意两点：

- 回答因为 `max_output_tokens` 等原因没写完时，最后到的是 `response.incomplete` 而不是 `response.completed`；生成失败时是 `response.failed`。这些事件同样带 `response` 对象，官方把其中的 `usage` 标为「可能为 null」，代码里要判断空值。
- Responses 的 `stream_options` 只有 `include_obfuscation` 一个选项，不要把 Chat Completions 的 `include_usage` 照搬过来。

## 通过 OpenAI 兼容中转地址调用时怎么查

如果用的是中转服务的 OpenAI 兼容地址（例如 Base URL 填 `https://api.openlux.ai/v1`），先排除自己代码的问题，直接用 curl 看原始数据流：

```bash
curl -N https://api.openlux.ai/v1/chat/completions \
  -H "Authorization: Bearer $OPENLUX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-6.2-astra","stream":true,"stream_options":{"include_usage":true},"messages":[{"role":"user","content":"hi"}]}'
```

看 `data: [DONE]` 前面是否有一块 `"choices":[]` 且 `usage` 有数字的数据：

- 有：说明接口正常返回了用量，问题在你的解析代码，回到上面原因二、三检查；
- 没有：把请求时间和返回内容发给服务商，确认这个模型的流式返回是否带用量；
- 返回 401：Key 错了或没带上，先用 `GET /v1/models` 确认 Key 和地址都对。

模型名以服务商价格页或模型列表里在售的 ID 为准，示例里的 `gpt-6.2-astra` 只是举例。

## 怎么确认已经修好

- Chat Completions：流的最后一块（`[DONE]` 之前）`choices` 为空、`usage.total_tokens` 是正数，其余块的 `usage` 是 `null`，循环没有再报 `IndexError` / `TypeError`；
- Responses：在 `response.completed`（或 `response.incomplete`）事件里能打印出 `input_tokens`、`output_tokens`；
- 主动中断的请求在你的统计里记为「未知」，而不是 0。

需要一个 OpenAI 兼容 API Key 来测试流式用量统计，可以在这里注册：[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-api-stream-usage-null-include-usage-fix&utm_content=footer)

## 同专题文章

- [OpenAI Node.js / TypeScript SDK 怎么接入 OpenAI 兼容中转 API：baseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-node-sdk-relay-api-base-url-setup/)
- [OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-python-sdk-relay-api-base-url-setup/)
- [OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求](https://a37836323.github.io/openlux-api-guides/news/openai-image-api-moderation-blocked-fix/)
- [OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-previous-response-not-found-fix/)
- [OpenAI Batch API 任务 failed、expired 或结果里报 batch_expired 怎么办：输入文件校验、24 小时窗口与错误文件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-batch-api-failed-expired-batch-expired-fix/)
- [OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API：set_default_openai_client、Base URL、Key 与模型设置，追踪报 401 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-relay-api-base-url-setup/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
