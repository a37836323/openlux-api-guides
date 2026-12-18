---
layout: default
title: "Gemini API 缓存不命中、cachedContentTokenCount 一直是 0 怎么办：4096 token 下限、thinking_level 与工具顺序、Gemini 4 不能用显式缓存"
description: "Gemini API 缓存一直不命中、cachedContentTokenCount 或 total_cached_tokens 为 0：按官方上下文缓存文档查 4096 token 下限、thinking_level 与结构化输出、工具和系统提示变动、续聊参数和 2050 token 尾窗，Gemini 4 只支持隐式缓存，附 2027-01-12 缓存写入计费变化与 cache_control 关闭写入。"
permalink: /news/gemini-api-implicit-cache-miss-cached-tokens-zero-fix/
date: 2026-12-19
---

> 更新日期：2026-12-19 · 一手来源：[Google Gemini API 官方文档](https://ai.google.dev/gemini-api/docs/caching)

# Gemini API 缓存不命中、cachedContentTokenCount 一直是 0 怎么办：4096 token 下限、thinking_level 与工具顺序、Gemini 4 不能用显式缓存

如果你调用 Gemini API 时发现缓存从来没命中，响应里 `usageMetadata.cachedContentTokenCount`（Interactions API 里是 `usage.total_cached_tokens`）一直是 0 或很低，最常见的原因有五个：输入不到 4,096 token 的下限；中途改了 `thinking_level` 或结构化输出模式；工具列表或 `system_instruction` 每次都在变；多轮对话的后续请求没带回相同的参数；后续每轮新增内容太少，或者请求间隔太长，缓存已被清掉。另外，Gemini 4 系列只支持隐式缓存，原来那套 `caches.create` + `cached_content` 的显式缓存写法只适用于 Gemini 3 和 2.5。

本文的数字和规则全部来自 Google 官方 [Gemini API 上下文缓存文档](https://ai.google.dev/gemini-api/docs/caching)（该地址现已跳转到 aistudio.google.com/docs/caching），适用于 Gemini API 的 `generateContent` 和 Interactions API。Vertex AI 上的规则请以 Google Cloud 文档为准。

## 先看清楚：隐式缓存和显式缓存是两回事

| 项目 | 隐式缓存 | 显式缓存 |
|---|---|---|
| 怎么开启 | 默认开启，Gemini 2.5 及更新的模型都有 | 自己调 `caches.create` 建缓存，再在请求里传 `cached_content` |
| Gemini 4 | 支持，而且只支持这一种 | 不支持（Interactions API 也不支持） |
| Gemini 3 / 2.5 | 支持 | 在 `generateContent` 上支持，可自定义 TTL |
| 保留时间 | 尽力而为，内存中最长约 24 小时；Gemini 4 被挤出内存的前缀可能在 SSD 上再留最长 12 小时 | 按你设置的 TTL |
| 命中看哪个字段 | `generateContent`：`usageMetadata.cachedContentTokenCount`；Interactions：`usage.total_cached_tokens` | 同左 |

官方明确写了隐式缓存是"尽力而为"，没有保证的保留时间，发"保活"请求也不能保证前缀一直在缓存里。所以偶尔不命中是正常的，长期为 0 才需要排查。

## 第一步：量一下输入有没有到最低门槛

官方给的最低输入长度：

| 模型 | 触发缓存的最少输入 token |
|---|---|
| Gemini 4 系列（如 `gemini-4-neon`、`gemini-4-carbon`、`gemini-4-hydrogen`） | 4,096 |
| Gemini 3 系列（如 `gemini-3.8-flash`、`gemini-3.6-flash`、`gemini-3.1-pro-preview`） | 4,096 |
| Gemini 2.5 系列 | 2,048 |

检查方法：看响应里的输入 token 数（Interactions API 是 `usage.total_input_tokens`），或者先调 `count_tokens`。短提示词、一问一答的小请求本来就不会进缓存，不必再往下查。

## 第二步：检查是不是你自己把前缀改了

缓存按 token 从头开始逐个比对前缀，前面任何一处不同，后面全部算不命中。Gemini 4 把请求固定按四段顺序拼接：模型配置和内置工具（`thinking_level` 排在最前）→ 工具和函数声明 → `system_instruction` → 历史对话和本轮输入。官方列出的六种常见"破坏缓存"的写法：

| 写法 | 失效范围 | 改法 |
|---|---|---|
| 同一会话中途改 `thinking_level` | 整个前缀全部失效 | 一个会话固定一个级别，不同级别分开走 |
| 增删或调整非延迟加载的 `tools` 顺序 | 工具、`system_instruction` 和全部历史 | 工具数组固定内容和顺序，或改用 `tool_search` + `defer_loading: true` |
| 在 `system_instruction` 里放时间戳、UUID、会话 ID | `system_instruction` 和全部历史 | 系统提示保持不变，这类信息放进最后一条用户消息 |
| 每次 JSON 键顺序或文件数组顺序不同 | 从第一处不同开始往后全部失效 | 键按固定顺序序列化，文件固定顺序、放在问题前面 |
| 用 `previous_interaction_id` 续聊时没再传 `tools`、`system_instruction`、`generation_config` | 每一轮前缀都在变 | 每一轮都重新传一模一样的值 |
| 不存服务端状态（`store=False`）时删掉了 `thought` 或工具 `signature` 字段 | 回放出错，前缀对不上 | 把 `interaction.steps` 里的每一步原样追加回去 |

结构化输出也要留意：切换 JSON 模式（有没有 schema）会让前缀从第一段开始失效；只改 schema 内容，则是在最后一轮用户输入前面断开。

最稳的结构是"从不变到常变"：`thinking_level`、工具、系统提示、共享资料放前面并保持不变，请求 ID、时间、用户问题放在最后。

## 第三步：多轮对话为什么"看起来"命中率低

Gemini 4 每次请求都会把末尾至少 2,050 个 token 按标准输入价重新计算。只有当新一轮新增的内容（模型输出、思考 token、工具调用和结果、新的用户消息都算）不少于 2,050 token 时，上一轮的完整请求才会整体命中。

官方举的例子：上一轮前缀 10,000 token，如果只是闲聊追问、新增 400 token，这一轮缓存 7,950 token，按标准价计算 2,450 token；如果是一轮带工具调用的 Agent 回合、新增 3,200 token，则 10,000 token 全部命中。所以短回合聊天的命中比例天然偏低，这不是故障。请求之间隔太久也可能赶上缓存被清，官方建议共享前缀的请求尽量集中在一段时间内发。

## 第四步：从显式缓存迁到 Gemini 4 要改什么

如果你原来在 Gemini 3 或 2.5 上用显式缓存，换成 Gemini 4 时，官方迁移清单要求：

1. 删掉 `caches.create`、`caches.update`、`caches.list`、`caches.delete` 和续期 TTL 的代码；
2. 把原来放进缓存对象里的系统提示、工具和文件引用直接放进请求，固定内容在前、变化的问题在后；
3. 模型 ID 换成 Gemini 4（如 `gemini-4-neon`），去掉 `cached_content=cache.name`；
4. 读取命中量改看 `interaction.usage.total_cached_tokens`，不再看 `usage_metadata.cached_content_token_count`。

需要自定义 TTL 的显式缓存，官方的说法是只能继续用 Gemini 3 或 2.5 的 `generateContent`。

## 2027 年 1 月 12 日起的计费变化

官方公告：从 2027-01-12 起，所有 Gemini 4 模型写入缓存的 token 按所在服务档基础输入价的 1.25 倍计费，换来默认至少 5 分钟的缓存时间；读缓存仍是基础输入价的 0.05 倍。Gemini 3 及更早的模型不变，Batch 暂不受影响。单轮、提示词基本不重复的场景，可以在请求里加 `"cache_control": {"mode": "off"}` 关掉新的缓存写入，按 1.0 倍计费，已经存在的缓存仍可读取。这个参数现在就能加，到 1 月 12 日才生效；在 Interactions API 里它不会跟着 `previous_interaction_id` 继承，每一轮都要传。官方示例只给了 Interactions API 的写法。

## 改完怎么验证

1. 用同一个超过 4,096 token 的固定前缀，连续发两次只换最后问题的请求；
2. 第二次响应里 `cachedContentTokenCount`（或 `total_cached_tokens`）应大于 0；
3. 生产环境每一轮都记录"缓存 token ÷ 输入 token"，命中率突然下降时，回头查最近有没有改系统提示、工具或 `thinking_level`。

通过中转平台调用 Gemini 原生接口时，先确认响应里带不带上面这些用量字段，再按本文顺序排查；字段的取值和计费以平台的说明和价格页为准。

如果你在找一个能直接调用 Gemini 原生接口的服务，可以[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=gemini-api-implicit-cache-miss-cached-tokens-zero-fix&utm_content=footer)，Base URL 和模型以控制台与价格页为准。

## 同专题文章

- [Gemini API 上传视频、PDF 后引用失败或读不到文件怎么办：PROCESSING 没变 ACTIVE、FAILED、48 小时自动删除与 2 GB 上限](https://a37836323.github.io/openlux-api-guides/news/gemini-api-files-processing-active-48h-fix/)
- [Gemini Live API WebSocket 断开、报 1008 / 1011 怎么办：120 秒无消息超时、GoAway、会话时长上限与会话恢复](https://a37836323.github.io/openlux-api-guides/news/gemini-live-api-websocket-1008-1011-disconnect-fix/)
- [Gemini API 如何在不中断提示缓存的情况下更新系统指令和工具？](https://a37836323.github.io/openlux-api-guides/news/gemini-api-mid-conversation-system-input-tools/)
- [Gemini API 回答被截断、text 为空、finishReason 是 MAX_TOKENS 怎么办：思考 token 也算进输出上限，调高上限或降低 thinking_level](https://a37836323.github.io/openlux-api-guides/news/gemini-api-max-tokens-truncated-empty-response-fix/)
- [Gemini API 用工具检索报 400「tool_search tool must be specified when using defer_loading」怎么办：defer_loading、tool_search 与无状态回传逐项排查](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-tool-search-defer-loading-fix/)
- [Gemini API 函数调用报 400「content block is missing a thought_signature」怎么办：思维签名的回传规则与改法](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-missing-thought-signature-function-call-fix/)

[查看「Gemini API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/gemini-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
