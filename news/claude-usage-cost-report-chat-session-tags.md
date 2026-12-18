---
layout: default
title: "Claude 成本报表如何按 chat 和 session 标签拆分？"
description: "Claude Usage and Cost Analytics API 已支持按标签拆分用量与成本，覆盖项目内外的 chats 和 sessions；该功能目前处于 beta，仅面向符合条件的 Claude Enterprise 组织。"
permalink: /news/claude-usage-cost-report-chat-session-tags/
date: 2026-12-18
---

> 更新日期：2026-12-18 · 一手来源：[Claude 平台发版](https://platform.claude.com/docs/en/release-notes/overview#usage-cost-reports-by-chat-and-session-tag)

# Claude 成本报表如何按 chat 和 session 标签拆分？

**结论：**把 Usage and Cost Analytics API 的分组参数从 `tags.claude_project[<标签键>]` 换成 `tags.claude_apps[<标签键>]`，报表就会把项目里的用量、项目外 chat 的用量，以及 Claude Code、Cowork 会话（session）的用量按同一个标签值合在一起算。前提是：组织是符合条件的 Claude Enterprise 组织、这个标签在 claude.ai 的标签页里允许用在 chats and sessions 上，并且用带 `read:analytics` 范围的 Analytics API Key 调用。该功能 2026 年 12 月 16 日上线，目前是 beta。

依据：[Claude 平台发版说明（2026-12-16）](https://platform.claude.com/docs/en/release-notes/overview#usage-cost-reports-by-chat-and-session-tag)、官方文档 [Include chat and session tags in a report](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags)。

本文适合已经在用 Usage and Cost Analytics API 做部门分摊、成本中心或客户代码报表的 Claude Enterprise 管理员和开发者。

## 项目标签报表和 chat/session 标签报表差在哪

官方文档的例子：一个项目的标签 `cost_code` 是 `CC-4410`，花了 200 美元；项目外的一个 chat 也打了同一个标签，花了 50 美元。

| 分组方式 | `CC-4410` 的合计 | 项目外那 50 美元去哪了 |
|---|---|---|
| `group_by[]=tags.claude_project[cost_code]`（按项目标签） | 200 美元 | 归到「没有标签值」的那一行，即使 chat 打了标签 |
| `group_by[]=tags.claude_apps[cost_code]`（含 chat 和 session 标签） | 250 美元 | 计入 `CC-4410` |

计数规则：发生在项目里的用量算项目的标签值；发生在项目外的用量算它所在 chat 或 session 的标签值。所以如果你要按部门或客户回收费用、而他们有一部分工作不在项目里，或者想找出哪些人的用量没归到任何部门，就该用 `claude_apps`。只想统计项目标签时，继续用按项目标签的报表即可。

## 开始前要准备什么

官方列出的前提：

1. **项目标签的使用权限、一个标签键和 Analytics API Key**：与按项目标签出报表的前提相同。标签键是 claude.ai「Organization settings」里 [tags 页面](https://claude.ai/admin-settings/tags) 上的标签名，转小写、空格换成下划线，例如 Cost code 写成 `cost_code`。Key 需要 `read:analytics` 范围，由组织的 primary owner 开启 Analytics API 并创建。打了标签的项目是可选的。
2. **允许在 chats and sessions 上使用这个标签**：owner 在 tags 页面把该标签的 **Chats and sessions** 设置为 **Optional** 或 **Required**，成员之后才能给项目外的 chat 或 session 打标签。
3. **SDK 或 `ant` CLI 用最新版**（如果你用它们）。

注意：父组织（parent organization）的 Key 不能按标签分组或过滤，会返回 `400`，要换成各子组织自己的 Analytics API Key。

## 最小请求：一个月按标签看成本

官方示例（取 12 月每个 `cost_code` 值的成本，把 `cost_code` 换成你自己的标签键，`claude_apps` 原样保留）：

```bash
curl -g "https://api.anthropic.com/v1/organizations/analytics/cost?\
starting_at=2026-12-01T00:00:00Z&\
ending_at=2027-01-01T00:00:00Z&\
group_by[]=tags.claude_apps[cost_code]&\
limit=1000" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: analytics-usage-cost-2026-08-24" \
  -H "x-api-key: $ANTHROPIC_API_KEY"
```

要点：

- URL 里有方括号，cURL 要加 `-g`，否则括号会被当成通配。
- 返回里每个有用量或成本的标签值一行，另外还有一行「没有值」。标签值在 `group.tags.claude_apps.cost_code` 里。
- 金额单位是**美分**，是十进制字符串。`amount` 是折扣后、抵扣额度前的成本，官方建议用它做部门分摊，它不一定等于发票金额；`list_amount` 是按目录价算的成本。按席位计费的 Enterprise 方案里，两者都不含席位已覆盖的用量。
- 用 cURL 时要自己翻页：把返回的 `next_page` 填进 `page` 再请求，直到 `has_more` 为 `false`。SDK 和 `ant` CLI 会自动取完所有页。
- 要 token 用量而不是金额，把同样的参数发给 usage 端点 `/v1/organizations/analytics/usage`。

## 常用变体：拆出项目部分、找出没打标签的人

| 想得到 | 怎么改请求 |
|---|---|
| 每个标签值里来自项目的那一部分 | 再加 `group_by[]=claude_project_id`，把有项目 ID 的行加起来 |
| 谁的用量没有标签值 | 用 `group_by[]=actor` 代替标签分组，再加空值过滤 `tags[claude_apps][cost_code][]=` |
| 只看某一个值 | 加过滤 `tags[claude_apps][cost_code][]=CC-4410` |

过滤规则：同一个键的多个值是「或」，不同键之间是「且」；一个请求最多过滤 20 个标签值，超过返回 `400`。值区分大小写，键不区分；返回行里的键按存储时的写法显示，代码里读值要用存储的写法。过滤值会出现在 URL 和请求日志里，不想暴露时改用分组再取对应行。

## 分组范围限制：超了直接 400

`tags.claude_apps[...]` 沿用按项目标签分组的限制，再加两条差异：

| 请求里同时还有 | `time_bucket_width` | 最长时间范围 |
|---|---|---|
| 没有其他维度 | `1d` 或不设 | 31 天 |
| 没有其他维度 | `1h` | 3 天 |
| 没有其他维度 | `1m` | 6 小时 |
| `claude_project_id` | 只能 `1d` 或不设 | 按上表 |
| 其他维度（如 `model`），或另一个标签（含项目标签） | `1d` 或不设 | 3 天 |

两类标签合计最多 5 个，且不占 `group_by` 的 5 个维度名额。设置了 `time_bucket_width` 或带其他维度时，`ending_at` 必填。

**400 报错按这个顺序查：**组织没有项目标签权限；分组用的标签键组织里没建（对照 tags 页面的名字）；超了上面的分组限制（报错信息会写明是哪条）；过滤值超过 20 个；用了父组织的 Key。

## 为什么总有「没有值」的行，和怎么核对总数

官方说明，即使标签设为 Required，没有值的行也是正常的，里面包括：

- 在没有该标签值的项目里的用量（哪怕 chat 或 session 移进项目前有值）；
- 没打值的 chat 或 session，**所有无痕（incognito）聊天**都在这里；
- 成员无法设置标签的应用产生的用量；
- 发生在项目里但没记录到项目的用量；
- 已打标签的 chat 或 session 里，应用没随请求带上标签的那部分；
- 每次 claude.ai Research 运行的部分成本。

如果**每一行**都没有值：确认请求确实按 `tags.claude_apps[<键>]` 分组、代码从 `claude_apps` 下按存储的键名读值，并确认该标签允许用在 chats and sessions 上。

如果出现以 `anthropic:unknown` 开头的值：说明某个成员的 Claude 应用发来的值不在该标签的取值列表里。按这个值过滤、改按 `actor` 分组，就能找到该问谁。

**核对方法：**把同一个请求去掉 `group_by` 再发一次，得到整个时间范围的总额；所有页所有行的 `amount` 相加应与它相等（末几位小数的四舍五入差可忽略）。对不上时，先确认加上了「没有值」的行，再比较两次响应里的 `data_refreshed_at`，不一致说明中间数据刷新过，两次都重发。

## 分摊前要知道的几条规则

- **改标签不搬旧账**：之后改了 chat 或 session 的标签，或把它移进、移出项目，已发生的用量保留原来的值。例外是 2026 年 12 月 15 日（UTC）之前的部分未分配用量，重算后可能换项目。
- **历史月份可能变**：官方说没有固定日期把某个月标为最终，建议每月保存一份报表，过段时间再取一次对比。
- **标签是自报的**：项目和标签由成员自己选，Claude 不核验工作是否真的属于该项目或标签。
- **只限 Enterprise**：这项功能是 beta，只对符合条件的 Claude Enterprise 组织开放；Claude Console 组织按 workspace 拆成本。

## 官方来源

- 发版说明（2026-12-16）：https://platform.claude.com/docs/en/release-notes/overview#usage-cost-reports-by-chat-and-session-tag
- Include chat and session tags in a report：https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags
- Rules and limits：https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits
- Troubleshoot：https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/troubleshooting

如需另行了解 OpenLux 的 API 接入入口，可前往[注册并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-usage-cost-report-chat-session-tags&utm_content=footer)；该注册入口与 Claude Enterprise 的 Analytics API 权限无关，也不代表获得此项 beta 功能的资格。

## 同专题文章

- [Claude API 加了 cache_control 就报 400 怎么办：断点超过 4 个、自动缓存和显式断点冲突、TTL 不一致的改法](https://a37836323.github.io/openlux-api-guides/news/claude-api-cache-control-400-breakpoints-ttl-fix/)
- [Claude Opus 5 关掉思考后工具调用变成文字、回答里冒出 thinking 等 XML 标签怎么办：改回自适应思考配低 effort，或加官方给的一句提示词](https://a37836323.github.io/openlux-api-guides/news/claude-opus-5-thinking-disabled-tool-call-as-text-fix/)
- [Anthropic PHP SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-php-sdk-relay-api-base-url-setup/)
- [Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-ruby-sdk-relay-api-base-url-setup/)
- [Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-csharp-sdk-relay-api-base-url-setup/)
- [Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-refusal-fallback-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
