---
layout: default
title: "OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查"
description: "OpenAI Responses API 用 previous_response_id 续接时报 400「Previous response with id not found」（previous_response_not_found）的原因与改法：store=false 与 ZDR 不保存响应、30 天保存期、WebSocket 连接缓存与 60 分钟上限，按官方文档改为保存响应或手动回传含加密推理项的完整历史。"
permalink: /news/openai-responses-previous-response-not-found-fix/
date: 2026-12-02
---

> 更新日期：2026-12-02 · 一手来源：[OpenAI 官方文档（WebSocket 模式、对话状态、Responses API 参考）](https://developers.openai.com/api/docs/guides/websocket-mode)

# OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查

用 Responses API 做多轮对话时，第二轮带上 `previous_response_id` 却收到 400，报错是 `Previous response with id 'resp_xxx' not found.`，意思是服务端找不到你要续接的那条响应。最常见的原因是第一轮请求设了 `store: false`（或组织开了零数据保留 ZDR），响应根本没被保存；其次是 WebSocket 模式下连接内缓存已经没有这条响应。解决办法只有两条路：要么让响应被保存（`store` 保持默认的 `true`），要么不再依赖 `previous_response_id`，把完整历史自己回传。本文适用于直接调 `/v1/responses` 的 HTTP 和 WebSocket 两种方式，依据是 OpenAI 官方的 [WebSocket 模式文档](https://developers.openai.com/api/docs/guides/websocket-mode)、[对话状态指南](https://developers.openai.com/api/docs/guides/conversation-state) 和 Responses API 参考。

## 报错长什么样，说明了什么

官方 WebSocket 模式文档在「Errors to handle」里给出的错误示例如下（其中 `stream_id` 是 WebSocket 模式才有的字段）：

```json
{
  "type": "error",
  "status": 400,
  "stream_id": "main",
  "error": {
    "type": "invalid_request_error",
    "code": "previous_response_not_found",
    "message": "Previous response with id 'resp_abc' not found.",
    "param": "previous_response_id"
  }
}
```

几个要点：

- `param` 是 `previous_response_id`，说明请求的其他部分没问题，问题出在「续接哪条响应」上。
- 错误码是 `previous_response_not_found`，代码里按这个 code 判断，比匹配 message 文本更稳。
- 这是 400，不是 5xx，原样重试通常不会好，要先找到原因再改请求。

## 先按场景定位原因

| 你的情况 | 为什么找不到 | 对应改法 |
|---|---|---|
| 第一轮请求写了 `store: false` | 官方：设 `store` 为 `false` 就不保存响应对象；没有保存，HTTP 续接就没有可取的上下文 | 改法一或改法二 |
| 组织开了零数据保留（ZDR） | 官方数据说明：ZDR 下 `/v1/responses` 的 `store` 一律按 `false` 处理，即使请求里写了 `true` | 只能用改法二 |
| WebSocket 模式，`store=false`，ID 已不在连接缓存 | 官方：`store=false`（含 ZDR）没有持久化兜底，缓存里没有就返回 `previous_response_not_found` | 改法三 |
| WebSocket 连接断开或到了 60 分钟上限 | 官方：连接关闭后，所有 lane 的连接内缓存都会消失 | 改法三的恢复步骤 |
| WebSocket 同一 lane 上一次续接返回了 4xx/5xx | 官方：同 lane 续接出错后，会把引用的 `previous_response_id` 从缓存里清掉 | 改法三 |
| 隔了很久才续接 | 官方：响应对象默认保存 30 天（API 参考写「至少 30 天」），超过保存期后可能取不到 | 改法二，或改用 Conversations API |
| ID 抄错、拿了别的环境产生的 ID | 服务端按 ID 查找，对不上自然找不到 | 用上一轮返回的 `response.id` 原样传入 |

排查顺序建议：先看第一轮请求有没有 `store: false`，再确认组织是否是 ZDR，最后才看 WebSocket 缓存相关的情况。

## 改法一：要用 previous_response_id，就让响应被保存

Responses API 参考写明 `store` 默认是 `true`：不传时会保存响应，供之后通过 API 取回。所以最简单的修复是**删掉第一轮的 `store: false`**（或显式写 `store: true`），再按官方示例续接：

```python
first = client.responses.create(
    model="gpt-6.2-astra",
    input="Tell me a joke.",
)
second = client.responses.create(
    model="gpt-6.2-astra",
    previous_response_id=first.id,
    input="Explain why this is funny.",
)
```

用这种方式前要知道官方写明的三件事：

1. 链上所有之前的输入 token，在续接时**仍然按输入 token 计费**，并不会因为用了 `previous_response_id` 就省掉。
2. 顶层 `instructions` 只对当次请求生效，不会被带到下一轮；放在首轮 `input` 里的 `developer` 消息才会留在链上的历史里。下一轮需要同样的指令，就要再传一次 `instructions`。
3. `previous_response_id` 不能和 `conversation` 参数同时使用。

## 改法二：store=false 或 ZDR，自己回传完整历史

如果因为合规要求不能保存（包括 ZDR 组织，`store` 会被强制按 `false` 处理），就不要再传 `previous_response_id`，改成每轮把完整历史放进 `input`。官方对话状态指南给出的写法是把上一轮 `response.output` 里的**所有项**原样追加进历史：

```python
history = [{"role": "user", "content": "tell me a joke"}]
response = client.responses.create(model="gpt-6.2-astra", input=history, store=False)

history += response.output   # 包括加密的推理项
history.append({"role": "user", "content": "tell me another"})
second = client.responses.create(model="gpt-6.2-astra", input=history, store=False)
```

要点：

- **不要只挑文本**。官方要求无状态的推理模型请求保留 `output` 数组里的每一项，推理项带有加密内容（`encrypted_content`），回传后模型才能接上之前的推理；迁移指南写明创建响应时推理项默认就带 `encrypted_content`。
- API 参考里 `include` 的 `reasoning.encrypted_content` 选项，说明的正是这种用法：在 `store=false` 或 ZDR 下让推理项能用于多轮对话。如果你的 SDK 或旧代码拿到的推理项里没有加密内容，就在请求里加上 `include=["reasoning.encrypted_content"]`。
- 回传推理项时要连同产生它的那段历史一起保留，不要删改中间的消息。
- 历史越来越长时，注意上下文窗口；官方另有 Compaction（压缩）指南处理这个问题。

如果你需要长期保存一段对话、跨设备或跨任务继续，官方还提供 Conversations API：把 `conversation` 传给后续请求，对话对象和其中的项不受 30 天保存期限制。它和 `previous_response_id` 二选一，不能同时传。

## 改法三：WebSocket 模式下的 previous_response_not_found

WebSocket 模式的续接语义和 HTTP 一样，但服务端会把最近的响应放在**连接内的内存缓存**里，这部分只在内存中、不落盘。官方写明的规则：

- `store=true` 时，缓存里没有的旧 ID 可能从已保存的数据里恢复，续接仍能成功，只是没有缓存的低延迟。
- `store=false`（含 ZDR）时没有持久化兜底，ID 不在缓存里就返回 `previous_response_not_found`。
- 同一 lane 的续接返回 4xx/5xx 后，被引用的 `previous_response_id` 会被清出缓存。
- 连接最长 60 分钟，连接关闭后缓存全部消失。
- 用 `stream_id` 从另一条 lane 分叉时，如果分叉请求还在排队、源 lane 已经继续或失败，父响应可能被清掉，分叉就会报这个错。官方建议等分叉 lane 发出 `response.in_progress` 后再推进源 lane。

官方给出的恢复做法：

1. 用 `store=true` 且 ID 有效：新连接里继续用 `previous_response_id` 加新的输入项。
2. 用 `store=false`/ZDR，或已经收到 `previous_response_not_found`：把 `previous_response_id` 设为 `null`（或不传），在 `input` 里带上这条 lane 的完整上下文，开一条新链。
3. 用过 `/responses/compact` 压缩：把压缩返回的窗口原样当作 `input` 的基础，再追加最新的用户或工具项。

所以 WebSocket 客户端要在本地自己保存一份完整历史，收到这个错误码时才有东西可以重放。

## 通过中转或网关调用时

`previous_response_id` 续接依赖服务端保存的那条响应。经过任何中转或网关时，能否取回上一条响应取决于该平台的转发和保存方式，客户端无法自己确认；如果遇到这个报错，最稳妥的是改用改法二，每轮自己回传完整历史，这种方式不依赖服务端保存。

在 OpenLux 这类 OpenAI 兼容平台上调用 Responses API 时，Base URL 填 `https://api.openlux.ai/v1`，请求路径是 `/v1/responses`；Key 在控制台令牌页（`https://www.openlux.ai/console/token`）创建，先用 `/v1/models` 能列出模型确认地址和 Key 都对，Key 错或没带会返回 401。哪些模型支持 Responses 接口，以价格页或价格接口里 `supported_endpoint_types` 是否含 `openai-response` 为准。

## 验证：怎样算改好了

- 用改法一：第二轮请求返回 200，`previous_response_id` 字段等于第一轮的 ID，回答能引用第一轮的内容（例如问「刚才那个笑话为什么好笑」能答上来）。
- 用改法二：请求里不再出现 `previous_response_id`，`input` 里能看到上一轮的推理项和消息，多轮下来不再出现 400。
- WebSocket：主动断开连接后按恢复步骤重连，第一轮续接不报 `previous_response_not_found`。
- 代码里按 `error.code == "previous_response_not_found"` 单独处理：不要原样重试，直接走「清空 `previous_response_id` + 重放完整历史」的分支。

需要一个支持 Responses 接口的 OpenAI 兼容 API Key 来测试多轮对话，可以在这里注册：[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-responses-previous-response-not-found-fix&utm_content=footer)

## 同专题文章

- [OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-python-sdk-relay-api-base-url-setup/)
- [OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求](https://a37836323.github.io/openlux-api-guides/news/openai-image-api-moderation-blocked-fix/)
- [OpenAI Batch API 任务 failed、expired 或结果里报 batch_expired 怎么办：输入文件校验、24 小时窗口与错误文件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-batch-api-failed-expired-batch-expired-fix/)
- [OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API：set_default_openai_client、Base URL、Key 与模型设置，追踪报 401 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-relay-api-base-url-setup/)
- [OpenAI Embeddings 接口报 400、输入太长或数组超限怎么办：单条 8192 token、一次 2048 条、每请求 30 万 token 与空字符串逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-embeddings-400-input-too-long-8192-token-fix/)
- [OpenAI API 开 JSON 模式报 400「'messages' must contain the word 'json'」怎么办：json_object 的提示词要求、Responses 写法与改用 Structured Outputs](https://a37836323.github.io/openlux-api-guides/news/openai-api-400-json-object-must-contain-word-json-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
