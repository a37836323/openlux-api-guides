---
layout: default
title: "Claude API 加了 cache_control 就报 400 怎么办：断点超过 4 个、自动缓存和显式断点冲突、TTL 不一致的改法"
description: "Claude Messages API 加 cache_control 后报 400：断点超过 4 个（自动缓存占 1 个）、末块 TTL 与顶层不一致、Bedrock 不支持顶层 cache_control、1h 必须排在 5m 前，按官方提示缓存文档逐项改，并用 usage 字段验证。"
permalink: /news/claude-api-cache-control-400-breakpoints-ttl-fix/
date: 2026-12-18
---

> 更新日期：2026-12-18 · 一手来源：[Claude 官方文档](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

# Claude API 加了 cache_control 就报 400 怎么办：断点超过 4 个、自动缓存和显式断点冲突、TTL 不一致的改法

**结论：**给 Claude Messages API 加提示缓存后请求直接返回 `400`，绝大多数是这几种写法踩了官方规则：

1. 一个请求里的缓存断点（`cache_control`）超过 **4 个**。顶层的自动缓存也算 1 个，所以“顶层 `cache_control` + 4 个块级断点”一定报 400。
2. 用了顶层自动缓存，但最后一个块上已经有一个 **TTL 不同**的块级 `cache_control`。
3. 在 **Amazon Bedrock**（`bedrock-runtime`）上用了顶层 `cache_control`，那里不支持自动缓存。
4. 同时用 1 小时和 5 分钟缓存时，把 5 分钟的断点放在了 1 小时断点**前面**。

改法分别是：把断点减到 4 个以内（含自动缓存）、让末块的 TTL 和顶层一致或去掉其中一个、Bedrock 上改用块级断点、把 1 小时断点挪到所有 5 分钟断点之前。下面按报错场景逐个说明，最后给出验证方法。

依据：Claude 官方文档 [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)（自动缓存、显式断点、1 小时缓存、Cache limitations 和 FAQ 各节）。本文只写文档里明确写到的规则，文档没有给出具体报错原文，所以下面不列报错字符串，按你请求体的写法对照排查即可。

## 先分清两种缓存写法

官方把提示缓存分成两种开启方式，排查 400 之前先看你的请求属于哪一种，还是两种混用：

| 写法 | 放在哪里 | 断点落在哪 | 是否占 4 个名额 |
|---|---|---|---|
| 自动缓存 | 请求体顶层一个 `"cache_control": {"type": "ephemeral"}` | 系统自动放在最后一个可缓存的块上，对话变长时自动后移 | 占 1 个 |
| 显式断点 | 某个 tools 定义、system 块或 messages 内容块上的 `cache_control` | 就在你标记的那个块 | 每个占 1 个 |

两种可以混用。官方给的例子是：system 提示上放一个显式断点，再在顶层开自动缓存管理对话历史。混用时，自动缓存的断点**占用 4 个名额中的 1 个**。

缓存类型目前只支持 `ephemeral`，默认 5 分钟；写成 `{"type": "ephemeral", "ttl": "1h"}` 是 1 小时缓存，顶层自动缓存也能这样写。

## 场景一：断点超过 4 个

官方 FAQ 写明：一个提示里最多定义 **4 个**缓存断点（`cache_control` 参数）。自动缓存一节的边界情况里又写了一条：如果已经有 4 个块级显式断点，再开顶层自动缓存，API 返回 400（没有空位给自动缓存）。

可能的超限来源（按请求体自查）：

- 给每个工具定义都加了 `cache_control`。其实只需要加在**最后一个工具**上，官方示例就是这样缓存全部工具定义的。
- system 拆成多个文本块，每块都加了 `cache_control`。
- 对话历史里每一轮都留着上一轮加的 `cache_control`，越积越多。
- 框架或 SDK 封装已经在顶层开了自动缓存，你又手写了 4 个块级断点。

**改法：**数一下请求体里所有 `cache_control` 出现的位置（顶层算 1 个），压到 4 个以内。官方 FAQ 的建议是：多数情况下，在静态内容末尾放 **1 个**断点就够了；只有在不同部分更新频率不同（比如工具很少变、检索资料每天变），或者一轮新增超过 20 个块时，才需要多个断点。官方“四个断点全用上”的示例分配是：最后一个工具、system 里的固定说明、检索资料、最后一条用户消息，各 1 个。

断点本身不额外收费，减少断点不会让费用变多，只影响哪些段能各自独立缓存。

## 场景二：自动缓存和末块 TTL 不一致

自动缓存会把断点放在最后一个可缓存的块上。官方列了这个位置已经有显式断点时的两种结果：

- 末块的显式 `cache_control` 和顶层 **TTL 相同**：自动缓存什么都不做，不报错。
- 末块的显式 `cache_control` 和顶层 **TTL 不同**（比如顶层写了 `"ttl": "1h"`，末块是默认 5 分钟）：API 返回 400。

**改法：**二选一。要么去掉末块上的显式 `cache_control`，只留顶层；要么让两处写同样的 `ttl`。如果末块是每次都会变的用户输入，官方的建议是不要在它上面放断点，而是把显式断点放在最后一个固定不变的块上。

另外，末块如果本身不能当断点（见下一节“哪些块不能加 cache_control”），系统会静默往前找最近一个可以的块，找不到就跳过缓存，这种情况不报错。

## 场景三：Bedrock 上的顶层 cache_control

官方注明：自动缓存在除 Amazon Bedrock（`bedrock-runtime`）以外的所有平台都可用；在 Bedrock 上，请求体顶层的 `cache_control` 会返回 400。

**改法：**在 Bedrock 上不要写顶层 `cache_control`，改成在具体的块上加显式断点。Bedrock 的最低缓存长度和用量字段名也和 Claude API 不同，官方让你看 Bedrock 自己的提示缓存文档。

如果你的代码同时跑在 Claude API 和 Bedrock 上，最省事的做法是统一用块级显式断点，两边都适用。

## 场景四：1 小时和 5 分钟缓存混用的顺序

官方允许在同一个请求里同时用 1 小时和 5 分钟缓存，但有一条硬约束：**TTL 更长的缓存条目必须出现在更短的之前**，也就是任何 1 小时断点都要排在所有 5 分钟断点前面。

请求的拼接顺序是 tools → system → messages。所以合规的典型写法是：工具定义、固定的 system 说明用 `"ttl": "1h"`，后面变化更快的检索资料和对话历史用默认 5 分钟。反过来把 1 小时断点放在对话末尾、5 分钟放在 system 上，就违反了这条顺序。

**改法：**从前往后检查每个 `cache_control` 的 `ttl`，确认出现过 5 分钟断点之后，后面不再有 `"ttl": "1h"`。

## 哪些块不能加 cache_control

官方“What cannot be cached”一节列了三类，加在上面不起作用，排查时一并改掉：

| 块 | 官方说法 | 怎么改 |
|---|---|---|
| thinking 块 | 不能直接用 `cache_control` 缓存；出现在之前 assistant 轮次里时，会随其他内容一起被缓存 | 把断点放在后面的工具结果或文本块上 |
| 引用（citations）等子内容块 | 子内容块本身不能直接缓存 | 缓存顶层的 document 块 |
| 空文本块 | 不能缓存 | 去掉空块，或把断点放在有内容的块上 |

可以加断点的有：`tools` 数组里的工具定义、`system` 数组里的内容块、user 和 assistant 轮次里的文本块、user 轮次里的图片和文档块、工具调用和工具结果块。

## 不报 400 但缓存没生效

改完不报错了，还要确认缓存真的写进去了。官方说明有两种“静默不缓存”：

- **提示太短**：低于模型最低缓存长度的请求，即使标了 `cache_control` 也不缓存，而且不报错。Claude API 上 Claude Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5 系列等是 512 token，Sonnet 5、Opus 4.8 等是 1,024 token，Opus 4.6、Haiku 4.5 是 4,096 token，完整清单以官方文档的 Cache limitations 为准。
- **超出回看窗口**：系统从每个断点往前最多查 20 个位置。对话一轮新增 20 个以上块时，上一轮写入的缓存会落在窗口外，需要在靠近上次写入的位置再加一个断点（注意别因此超过 4 个）。

如果是前后两次请求某处内容变了导致没命中，可以用官方的 cache diagnostics 定位，指南站另一篇 [Claude 提示缓存没命中怎么查](https://a37836323.github.io/openlux-api-guides/news/claude-prompt-cache-miss-diagnostics-fix/) 有逐项说明。

## 怎么确认修好了

1. 同一个请求连续发两次（间隔在缓存有效期内，默认 5 分钟），不再返回 400。
2. 看响应 `usage`（流式响应看 `message_start` 事件）：第一次 `cache_creation_input_tokens` 大于 0，第二次 `cache_read_input_tokens` 大于 0。
3. 用了 1 小时缓存的，看 `usage.cache_creation` 里的 `ephemeral_1h_input_tokens` 和 `ephemeral_5m_input_tokens`，两者之和等于 `cache_creation_input_tokens`，能看出各段分别按哪种 TTL 写入。
4. 如果两个字段都是 0，说明这次没缓存，按上一节检查长度和回看窗口。

总输入 token 的算法是 `cache_read_input_tokens + cache_creation_input_tokens + input_tokens`，其中 `input_tokens` 只是最后一个断点之后的部分，不是全部输入，算成本和限流时别看错。

如果你在找一个可以直接用 Claude Messages 接口调用的服务，可以[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-cache-control-400-breakpoints-ttl-fix&utm_content=footer)，Base URL 和模型以控制台与价格页为准。

## 同专题文章

- [Claude 成本报表如何按 chat 和 session 标签拆分？](https://a37836323.github.io/openlux-api-guides/news/claude-usage-cost-report-chat-session-tags/)
- [Claude Opus 5 关掉思考后工具调用变成文字、回答里冒出 thinking 等 XML 标签怎么办：改回自适应思考配低 effort，或加官方给的一句提示词](https://a37836323.github.io/openlux-api-guides/news/claude-opus-5-thinking-disabled-tool-call-as-text-fix/)
- [Anthropic PHP SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-php-sdk-relay-api-base-url-setup/)
- [Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-ruby-sdk-relay-api-base-url-setup/)
- [Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-csharp-sdk-relay-api-base-url-setup/)
- [Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-refusal-fallback-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
