---
layout: default
title: "Claude Plugins API：Git 同步出新版本后，为什么成员仍在用旧版？"
description: "组织自有插件的 Git 同步更新可等待内容扫描，期间成员继续使用原版本。检查 Plugins API 代码，别再将最新版本直接视为实际提供版本。"
permalink: /news/claude-plugins-api-git-sync-served-version/
date: 2026-12-20
---

> 更新日期：2026-12-20 · 一手来源：[Claude 平台发版](https://platform.claude.com/docs/en/release-notes/overview#plugins-api-synced-updates-wait-for-scan)

# Claude Plugins API：Git 同步出新版本后，为什么成员仍在用旧版？

**先看插件的两个指针：`latest_version_id` 是最新版本，`served_version_id` 才是成员实际拿到的版本。** 根据 Claude 官方 2026 年 12 月 18 日的发版说明，组织自有插件通过 Git 同步产生的新版本，现在可以先等待内容扫描，等待期间成员继续使用原来的版本；官方要求修改那些「把最新版本当作已提供版本」的 Plugins API 代码。所以同步出了新版本、成员却还在用旧版，在扫描完成前是官方说明的正常行为，不是同步失败。

本文适合维护组织插件同步流水线、管理后台、版本看板和发布告警的开发者。Plugins API 只对 Claude Enterprise 组织开放，需要 Enterprise Admin API Key，请求直接发到 `https://api.anthropic.com`。

## 一、官方改了什么

发版说明原文（2026 年 12 月 18 日）：Git 同步对组织自有插件的更新，现在可以等待内容扫描，成员保留当前版本；这一变化逐步覆盖各组织；请更新把最新版本视为已提供版本的 Plugins API 代码。来源：

https://platform.claude.com/docs/en/release-notes/overview#plugins-api-synced-updates-wait-for-scan

Plugins API 文档「Versions and the served version」一节给出了细节（https://platform.claude.com/docs/en/manage-claude/plugins-api#versions-and-the-served-version）：

- 每次上传都会生成一个新的、不可修改的版本，不论来自 API、claude.ai 还是 Git 同步。
- 插件有两个指针：`latest_version_id`（最新版本）和 `served_version_id`（成员实际拿到的版本），都以 `pluginver_` 开头。
- 默认 `served_version_pinned` 为 `false`，提供版本通常跟着最新版本走；开启内容扫描时，按新版本的来源处理。

## 二、新版本按来源会怎样被提供

下表整理自官方文档，适用于组织自有插件、内容扫描已开启的情况：

| 新版本来源 | 未固定（pinned 为 false）时 | 已固定（pinned 为 true）时 |
|---|---|---|
| 通过 Plugins API 上传 | 通常立即成为提供版本，不等待扫描 | 只存储并推进 `latest_version_id`，有人选择它之前不提供 |
| Git 同步存储 | 可能等待扫描：已存储，但提供版本不变 | 只存储并推进 `latest_version_id`，有人选择它之前不提供 |
| 在 claude.ai 保存 | 可能等待扫描 | 视固定是在哪里设置的而定（见官方文档的表格） |
| 成员或管理员发布进插件 | 发布通过后立即提供并固定 | 同左 |

等待中的版本有几条规则需要特别注意：

- 扫描开启时，它只有在自己的 `content_scan` 显示 `status` 为 `completed`、`assessment` 为 `pass` 或 `warn` 后才会被提供，届时通常不需要有人去选择。
- 它也可能永远不被提供，例如扫描失败，或者有一次 API 上传取消了等待。
- 插件对象上的 `content_scan` 描述的是**提供版本**，不是等待中的版本；存储新版本也可能不改变插件的 `updated_at`。

另外，成员个人拥有的插件，提供版本由所有者在 claude.ai 里控制，不适用上面的规则。

## 三、代码里要找哪几处假设

要找的不是某个变量名，而是这个隐含假设：「最新版本就是成员正在用的版本」。按官方字段逐处检查：

1. **把版本列表第一项当成当前版本。** `GET /v1/organizations/plugins/{plugin_id}/versions` 按 `created_at` 倒序返回，第一项就是 `latest_version_id` 指向的版本，不一定是提供版本。当前版本应改读插件对象的 `served_version_id`。
2. **同步回调里直接发「成员已更新」。** Git 同步产生新版本只代表 `latest_version_id` 前进了，应以 `served_version_id` 是否变化为准。
3. **用插件对象的 `content_scan` 判断新版本的扫描结果。** 插件对象只显示提供版本的扫描；要看等待中版本的扫描，读 `GET /v1/organizations/plugins/{plugin_id}/versions/{version}`。
4. **用 `updated_at` 判断有没有新版本。** 官方说明存储等待中的版本可能不改变插件的 `updated_at`，应比较 `latest_version_id`。
5. **轮询等两个指针相等。** 官方明确写了不要轮询指针是否一致，因为等待中的版本可能永远不被提供。

## 四、怎么改：读法和请求示例

只读请求需要 `read:plugins` 权限范围。不用 SDK 时，请求带 `x-api-key` 和 `anthropic-version: 2026-10-21` 两个请求头，例如读取单个插件：

```bash
curl "https://api.anthropic.com/v1/organizations/plugins/$PLUGIN_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"
```

建议按下面的顺序改判断逻辑：

1. 从插件对象同时读 `served_version_id`、`latest_version_id`、`served_version_pinned`，界面上分别显示「最新版本」和「成员当前版本」。
2. 两个指针不同时，再读最新版本本身的 `content_scan`：`status` 为 `processing` 表示扫描中；`completed` 加 `pass` 或 `warn` 表示可以被提供；`fail`、`unknown` 或 `errored` 时，这个版本可能一直不会被提供，需要人去处理，而不是继续等。
3. 如果插件已固定（`served_version_pinned` 为 `true`），Git 同步的新版本不会自动提供，等待扫描的说法不适用，需要有人选择版本。
4. 如果希望由流水线决定成员拿到哪个版本，官方建议每次运行都通过 `POST /v1/organizations/plugins/{plugin_id}` 设置 `served_version_id`（需要 `write:plugins`）。这会固定插件且**不能取消固定**，也会取消正在进行的等待，改之前要和插件管理员确认。

设置提供版本时，如果目标版本 `content_scan` 还在 `processing`，接口返回 `409 scan_pending`；扫描结论是 `fail` 或 `unknown` 时返回 `400 scan_failed`。这两个错误码可以直接写进流水线的分支处理。

## 五、验证场景和通过标准

| 验证场景 | 通过标准 |
|---|---|
| 两个指针相同 | 界面只显示一个版本，没有「待生效」提示 |
| Git 同步出新版本、扫描中 | 显示最新版本和成员当前版本两个值，不发「成员已更新」通知 |
| 新版本扫描通过后被提供 | 以 `served_version_id` 变化为准更新状态，而不是以同步完成为准 |
| 新版本扫描失败 | 告警写明需要处理扫描结果，不无限等待指针一致 |
| 插件已固定 | 不显示「等待扫描」，提示需要选择版本 |
| 不同组织表现不同 | 不当作故障：官方说明这一变化逐步覆盖各组织 |

扫描时长方面，官方在发布流水线一节写的是：每 30 秒读一次版本，多数扫描约 1～2 分钟完成，API 不设时间上限，建议自己设一个上限，例如 15 分钟。这里说的是读取版本的扫描状态，不是等两个指针相等。

## 六、上线前检查清单

- 当前版本读的是 `served_version_id`，不是版本列表第一项或 `latest_version_id`。
- 新版本的扫描结果从版本接口读取，不从插件对象的 `content_scan` 读取。
- 判断有无新版本用 `latest_version_id`，不依赖 `updated_at`。
- 没有「等两个指针相等」的无限轮询。
- 区分了已固定和未固定两种情况。
- 告警和通知不再把「最新版本和当前版本不同」直接判为失败。

## 七、来源与说明

- Claude Platform 发版说明，2026 年 12 月 18 日条目：https://platform.claude.com/docs/en/release-notes/overview#plugins-api-synced-updates-wait-for-scan
- Plugins API 文档「Versions and the served version」「Content scanning」：https://platform.claude.com/docs/en/manage-claude/plugins-api

Plugins API 属于 Claude Enterprise 的组织管理接口，要用 Anthropic 官方的 Enterprise Admin API Key 直接调用，本文内容与模型调用中转无关。如果你还需要调用 Claude 等模型的 API，可以在 OpenLux [注册并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-plugins-api-git-sync-served-version&utm_content=footer)。

## 同专题文章

- [Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应](https://a37836323.github.io/openlux-api-guides/news/claude-message-batches-errored-expired-results-fix/)
- [Claude API 发送 PDF 被拒或读不全怎么办：超过 100 / 600 页、加密 PDF、organization_media_urls_disabled 与 docx 不支持](https://a37836323.github.io/openlux-api-guides/news/claude-api-pdf-page-limit-encrypted-url-disabled-fix/)
- [Claude API 加了 cache_control 就报 400 怎么办：断点超过 4 个、自动缓存和显式断点冲突、TTL 不一致的改法](https://a37836323.github.io/openlux-api-guides/news/claude-api-cache-control-400-breakpoints-ttl-fix/)
- [Claude 成本报表如何按 chat 和 session 标签拆分？](https://a37836323.github.io/openlux-api-guides/news/claude-usage-cost-report-chat-session-tags/)
- [Claude Opus 5 关掉思考后工具调用变成文字、回答里冒出 thinking 等 XML 标签怎么办：改回自适应思考配低 effort，或加官方给的一句提示词](https://a37836323.github.io/openlux-api-guides/news/claude-opus-5-thinking-disabled-tool-call-as-text-fix/)
- [Anthropic PHP SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-php-sdk-relay-api-base-url-setup/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
