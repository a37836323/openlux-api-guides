---
layout: default
title: "Claude Compliance API 删除项目会连带删 remote sessions 吗？自动化删除前怎么避免聊天数据丢失"
description: "12 月 11 日起，Compliance API 可删除新版项目及文件；删项目会同时删除 remote sessions，需先导出保留数据。"
permalink: /news/claude-compliance-api-delete-project-remote-sessions/
date: 2026-12-13
---

> 更新日期：2026-12-13 · 一手来源：[Claude 平台发版](https://platform.claude.com/docs/en/release-notes/overview#compliance-api-delete-new-projects)

# Claude Compliance API 删除项目会连带删 remote sessions 吗？自动化删除前怎么避免聊天数据丢失

结论先说：**会，而且删除是永久的。** Claude Platform 在 2026 年 12 月 11 日的发版说明里写明：Compliance API 现在可以删除 **new projects experience**（新版项目）里的项目及其文件；删除这类项目会同时删除它的 remote sessions，可能影响仍在这些会话里继续的聊天，所以要**先导出需要保留的内容**。官方删除文档进一步说明，Delete project 会删除项目连同它的 remote sessions、附件和 Claude 为它保存的 memory，正在运行的会话会停止；成功的删除没有恢复窗口。

本文只适用于 Claude Enterprise 组织用 Compliance Access Key 调用 Compliance API 的场景，面向写自动清理、保留期删除、离职数据处理脚本的合规和平台工程团队。官方一手来源：[Claude Platform 发版说明（2026-12-11）](https://platform.claude.com/docs/en/release-notes/overview#compliance-api-delete-new-projects)、[Delete a project or file in the new projects experience](https://platform.claude.com/docs/en/manage-claude/compliance-content-data#delete-a-project-or-file-in-the-new-projects-experience)。

## 先判断：要删的是不是新版项目

新旧两种项目在同一个项目列表里返回，删除行为不同：

- **新版项目**：`is_coordinated` 为 `true`，ID 通常以 `chan_` 开头，项目里装的是 remote sessions 而不是聊天。
- **经典项目**：`is_coordinated` 为 `false`，ID 以 `claude_proj_` 开头。经典项目还挂着聊天时删除会返回 409，要先删除或移出这些聊天。

官方要求把项目 ID 当作不透明字符串，**用 `is_coordinated` 判断类型，不要只看前缀**。脚本里如果把两种项目走同一条删除分支，就是最容易出事故的地方。

## 删除新版项目会影响哪些数据

按官方文档整理如下：

| 对象 | 删除新版项目时的结果 | 依据 |
|---|---|---|
| 项目本身 | 删除，之后 API 不再返回 | 删除文档 |
| 项目附件（文件） | 删除，存储内容随后被擦除 | 删除文档 |
| 项目的 remote sessions | 删除；正在运行的会话会停止 | 发版说明、删除文档 |
| Claude 为项目保存的 memory | 删除 | 删除文档 |
| 在这些会话里继续的聊天 | 聊天记录还在，但可能不能再发新消息，只存在会话里的内容会丢失 | 删除文档「Chats the delete can affect」 |
| 部分会话、升级前的会话、已发布的 artifacts、用户本机或自托管 runner 上的文件、部分定时任务 | **可能残留** | 删除文档「Content the delete can leave」 |

两点容易被忽略：第一，删除**没有恢复窗口**，“先导出”不是补救手段而是唯一的保留手段；第二，删除也不保证清干净，需要彻底清除的场景要对照官方的“可能残留”清单单独处理（例如定时任务要由任务所有者在 claude.ai 删除）。

## 删除前要导出哪三类数据

官方给出的删除步骤第一步就是导出，来源有三处：

1. **项目的会话**：用 remote session 列表加 `project_ids[]` 过滤，`GET /v1/compliance/apps/sessions/remote`。一次传 1～10 个新版项目 ID；Key 能读多个组织时，要把项目的 `organization_uuid` 作为唯一的 `organization_ids[]`；不能和 `user_ids[]` 同时用，违反规则返回 400。
2. **项目的附件**：调用 List project attachments，按 `next_page` 翻页直到 `has_more` 为 `false`；新版项目的文件每保存一次就换新 ID，旧 ID 返回 404 不代表文件没了，要重新列附件取当前 ID。
3. **项目所有者的聊天**：调用 List chats，`user_ids[]` 填所有者 ID，**不加** `project_ids[]`。受影响的聊天可能在任何项目里，删除响应也不会列出它们。

注意官方提醒：会话列表**可能漏掉 2026 年 11 月 13 日之前开始的会话**，而删除仍会删掉它们。依赖这批早期会话的项目，不要只凭列表结果判断“没有需要保留的内容”。

## 调用 Delete project 和处理报错

删除接口是 `DELETE /v1/compliance/apps/projects/{project_id}`，Key 需要单独授予的 `delete:compliance_user_data` 权限（只读的 `read:compliance_user_data` 不够）。返回 200 即表示项目已删除。非 200 时按官方说明处理：

| 返回 | 含义 | 怎么办 |
|---|---|---|
| 403，`error_code` 为 `organization_requires_own_api_key` 或 `organization_compliance_restricted` | 组织的合规设置拒绝删除（不是 Key 权限范围问题），本次什么都没删 | 前者改用只覆盖该项目所在组织的 Compliance Access Key 重发；后者不要重试，确需删除联系 Anthropic 对接人 |
| 409「has sessions attached to it that this API cannot delete」 | 项目里有本接口删不了的会话（如连接到所有者电脑的线程、别人发起的线程会话），或会话超过 5,000 个；本次什么都没删 | 重试结果不变；连接电脑的线程要由所有者断开连接、结束或删除该线程后再发；之前请求已删的会话不会回来 |
| 429 | 限流，可能已删掉部分会话 | 至少等 `retry-after` 秒再重试，重复出现就退避 |
| 超时或 5xx | 会话多的项目可能要调用多次 | 带退避重试；响应头 `x-should-retry: false` 时不要重试 |

## 怎么确认删干净了

最后一次删除没拿到 200 时，用有读权限、能覆盖该组织的 Key 调用 Get project details：

- 还返回项目：没删完，继续按上表处理；
- 返回 404，且删除前不久 List projects 还能列出它：通常已删除；
- 返回 403 或其他 404：无法据此判断，需要人工核实。

自动化脚本的成功标准建议写成：导出三类数据完成并落盘 → Delete project 返回 200（或按上面规则确认已删）→ 记录项目 ID、导出位置和删除时间。任何一步没完成就停下转人工，不要把“发现符合删除条件”和“执行删除”放在同一个不可中断的步骤里。

## 已有脚本的迁移清单

- 删除前用 `is_coordinated` 区分新旧项目，分开走删除流程；
- 删除 Key 单独管理，只读审计 Key 不加删除权限；
- 新版项目删除前完成会话、附件、所有者聊天三类导出；
- 对 11 月 13 日前就有会话的项目加人工确认；
- 按 403 / 409 / 429 / 5xx 分别处理，不对 409 和 403 盲目重试；
- 对“可能残留”的内容（定时任务、已发布 artifacts、本机文件等）另行处理，不假定删除已经覆盖。

Compliance API 是 Claude Enterprise 的官方管理接口，要用 claude.ai 创建的 Compliance Access Key 直接调用 Anthropic 官方地址，和模型调用渠道无关。如果你还需要调用 Claude、GPT 等模型的 API Key，可以在这里[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-compliance-api-delete-project-remote-sessions&utm_content=footer)。

## 同专题文章

- [Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-ruby-sdk-relay-api-base-url-setup/)
- [Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-csharp-sdk-relay-api-base-url-setup/)
- [Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-refusal-fallback-fix/)
- [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-go-sdk-relay-api-base-url-setup/)
- [Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？](https://a37836323.github.io/openlux-api-guides/news/claude-message-batch-opentelemetry-traceparent-disable-spans/)
- [Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-computer-use-tool-type-not-supported-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
