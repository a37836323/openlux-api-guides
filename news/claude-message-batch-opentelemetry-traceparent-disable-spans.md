---
layout: default
title: "Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？"
description: "Claude 批处理会为每个请求生成 OpenTelemetry span；Full content 还可能带上 prompt 和回复，可用 traceparent 关闭采样。"
permalink: /news/claude-message-batch-opentelemetry-traceparent-disable-spans/
date: 2026-12-12
---

> 更新日期：2026-12-12 · 一手来源：[Claude 平台发版](https://platform.claude.com/docs/en/release-notes/overview#opentelemetry-message-batch-spans)

# Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？

如果你在 Claude Console 里配置了 OpenTelemetry 目标（destination），又在用 Message Batch，最近可能会发现遥测平台里多了一大批 `anthropic.messages.create` spans。这不是应用在重复调用：Claude Platform 在 2026 年 12 月 10 日的发版说明里写明，**API 处理 Message Batch 时，会为 batch 里的请求发出 `anthropic.messages.create` spans，大 batch 会发出很多 spans**；如果目标设成 Full content，这些 spans 还会带上请求的 prompt 和回复。

官方给的关闭办法是：**创建这个 batch 时，在 create 请求里带一个 sampled flag 关闭的 `traceparent` header**，例如 `traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00`。这样这个 batch 就不再发出这些 spans。

官方发版说明：https://platform.claude.com/docs/en/release-notes/overview#opentelemetry-message-batch-spans

本文适用于 Anthropic 官方 Claude API（以及 Claude Platform on AWS）里已经添加了 OpenTelemetry 目标的组织。请求所在的工作区没有被任何已启用的目标覆盖时，API 侧不会把这些 spans 发给你。

## 先确认：这些 spans 是不是 batch 发的

按官方 span 参考文档（https://platform.claude.com/docs/en/api/opentelemetry/spans#anthropic-messages-create-in-a-message-batch），batch 里每个请求被处理时，API 会发出一个 `anthropic.messages.create` span，它和普通请求的 API span 基本一样，但有几处区别，正好可以用来辨认：

| 特征 | 普通 Messages 请求的 API span | Message Batch 里请求的 span |
|---|---|---|
| `service.name` | `claude-platform` | `claude-platform` |
| 父 span | 请求里 `traceparent` 指向的 span，没带就没有父 span | 没有父 span |
| 专属属性 | 无 | `anthropic.message.batch.id`（所属 batch 的 ID） |
| 请求类属性和 `user.id` | 有 | 没有 |
| `anthropic.request.service_tier` | 有 | 没有（batch 不看请求里的 `service_tier`） |

所以最直接的判断方法：在遥测平台里按 `service.name = claude-platform` 过滤，再看这些 span 有没有 `anthropic.message.batch.id`。有，就是 batch 发出来的；按这个属性分组，就能看出是哪个 batch 带来的量。

## span 数量为什么可能比请求数还多

官方文档说明了两点，排查时容易误判：

1. **一个请求可能有多个 span。** API 可能把同一个请求处理不止一次，每次处理都有自己的 span，而且各自在单独的 trace 里。
2. **出现 `ERROR` 不等于请求失败。** 某次尝试失败后 API 会重试，那次尝试的 span 状态可能是 `ERROR`，但请求最后可能成功。每个请求的最终结果要以 batch 的结果（results）为准，不要拿 span 状态去统计成败。

另外，用 Full content 时，只有产生最终结果的那次尝试所在的 trace 里有回复内容。

还有一条和量有关：**如果你的目标接收不过来，API 会先丢掉这些 batch spans，再丢其他请求的 spans。** 也就是说，batch 太大时，普通请求的 spans 会被优先保住，但 batch 自己的 spans 可能不全。

## Full content 下要多看一眼数据

官方 OpenTelemetry 文档（https://platform.claude.com/docs/en/manage-claude/opentelemetry#choose-a-content-mode）把内容模式分成两种，在每个目标上单独设置：

- **Metadata only**（默认）：只有标识、耗时、状态、token 数等元数据；
- **Full content**：在元数据之外还包含模型的 prompt 和回复。

如果目标是 Full content，batch 里每个请求的 prompt 和回复都会随 span 写进你的观测平台，并按那个平台自己的权限和保留期保存。批量任务往往量大、内容也可能比较敏感，所以建议顺手核对：谁能读这个观测平台、保存多久、batch 里的内容适不适合进去。

如果你的组织和 Anthropic 有 HIPAA、FERPA 或 K-12 数据限制，官方说明目标只会导出元数据，不管内容模式怎么设。

## 关掉某个 batch 的 spans：带 sampled flag 关闭的 traceparent

官方做法只有一步：**在这个 batch 的 create 请求里带 `traceparent` header，并把 sampled flag 关掉。**

`traceparent` 是 W3C Trace Context 标准的头，格式是 `版本-trace-id-parent-id-trace-flags`，最后一段 `trace-flags` 为 `00` 就是不采样，`01` 是采样。官方给的示例：

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00
```

按你用的客户端分两种情况：

| 你怎么调 API | 怎么让 batch 的 traceparent 不采样 |
|---|---|
| Anthropic 官方 SDK，且开了 SDK 追踪 | SDK 用你应用的 propagator 写 `traceparent`，sampled flag 跟着你的 sampler 走。要让某个 batch 不采样，就让创建它的那次调用不被你的 sampler 采样 |
| 自己发 HTTP 请求或用其他客户端 | 在 `POST /v1/messages/batches` 的请求头里加上最后一段为 `00` 的 `traceparent` |

要点有两个：

- 控制点在**创建 batch 的那一次请求**上，官方没有给出 batch 创建之后再关闭的办法，所以要在创建时就带上；
- 只影响带了这个头的那个 batch，其他 batch 和普通请求照常发 spans。

官方 API 设置文档（https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#connect-api-spans-to-your-own-traces）也写明：请求的 `traceparent` 里 sampled flag 关闭时，API 不会发出这个请求的 span，也不会发出它下面的 spans。

## 不想逐个 batch 处理时的其他官方选项

如果问题不在某一个 batch，而是整体太多或内容不该外发，可以在目标层面调整（需要 Console 管理员角色）：

- 把目标的 **Span content** 从 Full content 改成 **Metadata only**，所有 spans 都不再带 prompt 和回复；
- 用目标的 **Workspaces** 设置（All / Selected / All except），把跑批量任务的工作区排除在外，这个工作区的 spans 就不再发给这个目标。

这两种都会影响范围内的所有请求，不只是 batch。只想屏蔽个别 batch，还是用上面的 `traceparent` 办法。

## 改完怎么验证

1. 先找一个改之前的 batch，在观测平台里按 `anthropic.message.batch.id` 过滤，确认能看到它的 spans；
2. 新建一个测试 batch，create 请求里带上 sampled flag 为 `00` 的 `traceparent`，记下返回的 batch ID；
3. 等这个 batch 处理完，再按它的 batch ID 过滤：查不到 `anthropic.messages.create` spans，就说明生效了；
4. 同时到 batch 的 results 里确认请求正常完成——关掉的只是遥测，不影响处理结果。

注意按 batch ID 验证，不要只看全局 span 总量下降，因为同一时间可能还有别的请求在发 spans。

还要知道一点：官方说明，spans 不是完整的用量记录（投递是尽力而为，调用方也可以用 sampled flag 关掉）。关掉 batch 的 spans 后，如果要统计用量，用官方的 Usage and Cost Analytics API，不要靠 span 计数。

## 用 OpenAI 兼容接口或中转服务时

官方文档说明，API 不会为 OpenAI 兼容接口 `POST /v1/chat/completions` 的请求发 span。这篇讲的都是在你自己的 Claude Console 组织里配置的遥测目标。官方说明，API 把 spans 发给覆盖「请求所在工作区」的已启用目标，所以只有用这个组织里被覆盖的工作区的 Key 直接调用 Claude API 的请求，才会出现在这里。

如果你需要一个同时支持 Anthropic Messages 和 OpenAI 兼容格式的 API 账号，可以在 OpenLux 注册后创建令牌：[注册并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-message-batch-opentelemetry-traceparent-disable-spans&utm_content=footer)。

## 同专题文章

- [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-go-sdk-relay-api-base-url-setup/)
- [Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-computer-use-tool-type-not-supported-fix/)
- [Anthropic Java SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-java-sdk-relay-api-base-url-setup/)
- [Claude Admin API 密钥如何访问多个组织？创建入口和现有密钥处理方式](https://a37836323.github.io/openlux-api-guides/news/claude-admin-api-key-cross-organization/)
- [Claude API 用 web_search、代码执行时回答没写完、stop_reason 是 pause_turn 怎么办：把 content 原样回传续上，tools、container 不能变](https://a37836323.github.io/openlux-api-guides/news/claude-api-pause-turn-server-tools-continue-fix/)
- [Anthropic TypeScript SDK 怎么接入 Claude 中转 API：baseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-typescript-sdk-relay-api-base-url-setup/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
