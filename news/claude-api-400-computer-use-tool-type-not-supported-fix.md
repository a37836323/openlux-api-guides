---
layout: default
title: "Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本"
description: "Claude API 换到 Opus 5.5、Sonnet 5.5、Haiku 5.5 等模型后电脑使用工具报 400「does not support tool types: computer_20251124」时，按官方文档改用 computer_toolset_20260801：去掉 beta 头、删旧字段、调整代理循环和 tool_result，并附模型与工具版本对照表和验证方法。"
permalink: /news/claude-api-400-computer-use-tool-type-not-supported-fix/
date: 2026-12-11
---

> 更新日期：2026-12-11 · 一手来源：[Claude 官方文档 Claude API errors](https://platform.claude.com/docs/en/api/errors#computer-use-tool-version-not-supported)

# Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本

把电脑使用（computer use）的代理从旧模型换到 Claude Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2 或 Mythos 5.2 后，第一个请求就返回 400 `invalid_request_error`，报错开头类似：

```text
'claude-opus-5-5' does not support tool types: computer_20251124.
```

结论先说：**这几款模型在 Claude API 上不再接受旧的 `computer_20251124`、`computer_20250124`，要改用 `computer_toolset_20260801` 工具集**。改法不只是换一个 `type`：还要去掉 beta 头、删掉几项旧字段，并调整代理循环，否则下一轮还会报 400。本文按 Claude 官方文档 [Claude API errors · Computer use tool version not supported](https://platform.claude.com/docs/en/api/errors#computer-use-tool-version-not-supported) 和 [Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) 整理，适用于直接调用 Messages API 或通过 Anthropic 兼容中转调用的情况。

## 报错原文怎么读

官方错误文档把它列在「常见校验错误」里，要点有三条：

- 报错会写出被拒的工具类型，后面跟着 `Did you mean one of`，列出**这个模型能接受的工具类型**。照这个列表改就行。
- 不只电脑使用工具。请求的模型不支持某个 Anthropic 定义的工具类型时，Claude API 都会返回同样格式的报错。所以看到 `does not support tool types:`，先看冒号后面写的是哪个工具、哪个版本。
- 它属于 400 `invalid_request_error`，重试不会好，只能改请求。

## 先确认：你的模型该用哪个版本

官方文档给出的对应关系如下（以 Claude API 为准）：

| 工具类型 | 是否要 beta 头 | 官方列出的模型 |
|---|---|---|
| `computer_toolset_20260801` | 不需要 | Claude Fable 5.2、Mythos 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 |
| `computer_20251124` | `computer-use-2025-11-24` | Claude Fable 5.1、Mythos 5.1、Fable 5、Mythos 5、Opus 5、Sonnet 5、Opus 4.8、Opus 4.7、Opus 4.6、Sonnet 4.6、Opus 4.5 |
| `computer_20250124` | `computer-use-2025-01-24` | Claude Sonnet 4.5、Haiku 4.5，以及已退役的 Opus 4.1、Sonnet 4、Opus 4 |

两点补充：

- 官方写明，Fable 5.2、Mythos 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 在**任何平台**上都不接受 `computer_20250124`。
- 例外是 Amazon Bedrock：在 Bedrock 上这五款模型仍可用 `computer_20251124` 加 `computer-use-2025-11-24` 头；用 Bedrock 的 InvokeModel 时，这个值放在请求体的 `anthropic_beta` 数组里，而不是请求头。

所以，如果你只是想先让业务跑起来，可以暂时把模型换回上表中支持旧版本的型号（注意官方标注 Sonnet 4.5 已在 Anthropic 自营平台退役、Opus 4.5 已弃用，别换回这两个）；要长期用新模型，就按下一节升级。

## 升级到 computer_toolset_20260801 的步骤

官方迁移说明（Migrate from `computer_20251124`）要求下面几项**一起改**：

1. **去掉 beta 头**：删除 `anthropic-beta: computer-use-2025-11-24`（从 `computer_20250124` 迁移的删 `computer-use-2025-01-24`）。用 SDK 的，去掉 `betas` 参数，改用普通客户端而不是 beta 命名空间调用 Messages API。
2. **改 `tools` 条目**：`type` 改成 `computer_toolset_20260801`，删除 `name`、`display_width_px`、`display_height_px`、`display_number`、`enable_zoom`。工具集会拒绝这几个字段，留着同样报 400。
3. **决定是否保留缩放**：工具集默认开启 `zoom`，旧版 `enable_zoom` 默认是关的。你的环境没实现缩放，就加 `"configs": { "zoom": { "enabled": false } }`。
4. **处理一轮里的所有块**：新工具集可能一轮返回多个 `tool_use`。循环要遍历全部块，按 `toolset_name` 加 `name` 分派，不再读 `input.action`。
5. **按顺序执行，失败即停**：前面某个动作失败，后面的块都要回 `is_error: true`，内容写官方规定的 `Not executed: an earlier computer action in this turn failed.`。循环暂时只能一次跑一个动作的，可以在 `tool_choice` 里设 `disable_parallel_tool_use: true`。
6. **结果里回传 `toolset_name`**：每个回答成员调用的 `tool_result` 都加 `"toolset_name": "computer"`，内容只能是文本和图片。
7. **`key` 支持 `repeat`**：`key` 成员可带 1～100 的 `repeat`，处理函数要照次数按键。
8. **自己缩放截图**：工具集不再替你缩小图片，超过模型图片上限会直接被拒。
9. **把 `defer_loading` 挪进 `configs`**。
10. **换掉细粒度流式头**：工具集和 `fine-grained-tool-streaming-2025-05-14` 头一起发会报 400，改成在需要的自定义工具上写 `eager_input_streaming: true`。

改之前的条目（带 `computer-use-2025-11-24` 头发送）：

```json
{"type": "computer_20251124", "name": "computer",
 "display_width_px": 1024, "display_height_px": 768, "display_number": 1}
```

改之后（不带 beta 头，`configs` 只为保持缩放关闭）：

```json
{
  "type": "computer_toolset_20260801",
  "configs": { "zoom": { "enabled": false } }
}
```

回答成员调用的结果示例（来自官方文档的格式）：

```json
{"type": "tool_result", "tool_use_id": "toolu_01A09q90qw90lq917835lq9", "toolset_name": "computer",
 "content": "Error: Failed to capture screenshot.", "is_error": true}
```

## 改完还报 400：按现象对照

| 现象 | 原因 | 改法 |
|---|---|---|
| 仍是 `does not support tool types` | 代码里还有一处旧 `type`，或模型名没换对 | 搜全部请求构造处；对照报错里 `Did you mean one of` 列出的类型 |
| 报错指向 `name`、`display_width_px` 等字段 | 工具集不接受这些字段 | 从条目里删掉，坐标以你返回的截图像素为准 |
| 带了 fine-grained 流式头就报 400 | 该头不能和工具集同用 | 改用 `eager_input_streaming: true` |
| 第一轮正常，第二轮 400 | 一轮里多个 `tool_use` 只回了第一个 | 每个块都回一个 `tool_result` |
| `tool_result` 被拒 | 缺 `toolset_name`，或写成了别的工具集名 | 写成和对应 `tool_use` 一致的 `"computer"` |
| 截图结果被拒 | 图片超过模型上限，工具集不自动缩小 | 返回前自己缩放，并同步换算坐标 |
| 声明工具时就报错 | 同一请求里同时有 `computer_20251124` 或另一个叫 `computer` 的工具 | 只保留工具集一个条目 |

## 通过中转调用时要注意什么

- Anthropic Messages 协议的 Base URL 一般只写到域名，SDK 会自己拼 `/v1/messages`。以 OpenLux 为例，Base URL 填 `https://api.openlux.ai`（不带 `/v1`），鉴权用 `x-api-key` 或 `Authorization: Bearer` 都可以。多写 `/v1` 会得到 404 `Invalid URL (POST /v1/v1/messages)`，那是地址问题，不是工具版本问题。
- 模型名以中转服务的模型列表为准。例如 OpenLux 价格页在售的 `claude-opus-5-5`、`claude-sonnet-5-5`、`claude-haiku-5-5`，在官方表里都属于要用 `computer_toolset_20260801` 的一组。
- 换了平台（官方 API、Bedrock、中转）后，先对照上一节的版本表再写 `tools`，不要直接沿用旧平台的条目。

## 怎么验证已经改好

1. 用目标模型发一个最小请求：只声明 `{"type": "computer_toolset_20260801"}`，不带任何 computer use 的 beta 头，用户消息让它先截图。
2. 成功标准：HTTP 200；模型发起截图时 `stop_reason` 为 `tool_use`；返回的 `tool_use` 块带 `toolset_name: "computer"`，`name` 是 `screenshot` 这类成员名，`input` 里没有 `action`。
3. 看响应 `usage`：官方说明默认成员的工具集定义约增加 4,500 个输入 token，关掉 `zoom` 约少 410 个；数量级对得上，说明工具集确实生效。
4. 再跑一轮完整循环：把所有块的结果（都带 `toolset_name`）回传，第二轮不再出现 400，才算迁移完成。

想用同一套代码在多个 Claude 模型之间切换，可以在 OpenLux 注册后到控制台「令牌」页创建 Key，用上面的 Base URL 接入：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-400-computer-use-tool-type-not-supported-fix&utm_content=footer)

## 同专题文章

- [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-go-sdk-relay-api-base-url-setup/)
- [Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？](https://a37836323.github.io/openlux-api-guides/news/claude-message-batch-opentelemetry-traceparent-disable-spans/)
- [Anthropic Java SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-java-sdk-relay-api-base-url-setup/)
- [Claude Admin API 密钥如何访问多个组织？创建入口和现有密钥处理方式](https://a37836323.github.io/openlux-api-guides/news/claude-admin-api-key-cross-organization/)
- [Claude API 用 web_search、代码执行时回答没写完、stop_reason 是 pause_turn 怎么办：把 content 原样回传续上，tools、container 不能变](https://a37836323.github.io/openlux-api-guides/news/claude-api-pause-turn-server-tools-continue-fix/)
- [Anthropic TypeScript SDK 怎么接入 Claude 中转 API：baseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-typescript-sdk-relay-api-base-url-setup/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
