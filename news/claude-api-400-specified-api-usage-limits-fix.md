---
layout: default
title: "Claude API 报 400「You have reached your specified API usage limits」怎么办：自设消费限额、工作区限额与 429 月度上限怎么区分"
description: "Claude API 返回 400 invalid_request_error，消息为 You have reached your specified API usage limits 或 specified workspace API usage limits 时，说明撞上了自设的组织或工作区月度消费限额。本文按官方文档讲清它和 429 enforced_spend_limit_reached 的区别、如何确认工作区、在 Spend limits 页调高限额，以及代码里如何停止重试。"
permalink: /news/claude-api-400-specified-api-usage-limits-fix/
date: 2026-11-30
---

> 更新日期：2026-11-30 · 一手来源：[Claude API 官方速率与消费限额文档](https://platform.claude.com/docs/en/api/rate-limits)

# Claude API 报 400「You have reached your specified API usage limits」怎么办：自设消费限额、工作区限额与 429 月度上限怎么区分

Claude API 返回 400 `invalid_request_error`，消息以 `You have reached your specified API usage limits` 开头，意思是你的组织用量已经到了**你们自己在 Console 里设的月度消费限额**，不是请求体写错，也不是 Anthropic 的限流。消息里会写明什么时候恢复访问；想提前恢复，只能调高或取消这个限额。如果开头是 `You have reached your specified workspace API usage limits`，说明撞的是某个**工作区**的限额。以上说法来自 [Claude API 官方速率与消费限额文档](https://platform.claude.com/docs/en/api/rate-limits#setting-your-own-spend-limit) 和 [错误码文档](https://platform.claude.com/docs/en/api/errors)。

本文适用于直接调用 Claude Messages API、用官方 SDK 的场景；经中转调用的情况放在最后一节。

## 先分清是哪一种「用量上限」

Claude API 有两类消费上限，返回的状态码不同，处理方法也不同：

| 情况 | 返回 | 消息或标志 | 怎么恢复 |
|---|---|---|---|
| 组织自设的月度消费限额 | 400 `invalid_request_error` | 以 `You have reached your specified API usage limits` 开头，写明恢复时间 | 在 Spend limits 页调高或取消组织限额 |
| 某个工作区的月度消费限额 | 400 `invalid_request_error` | 以 `You have reached your specified workspace API usage limits` 开头 | 在同一页的 Workspace limits 里调高或取消该工作区限额 |
| 使用等级自带的月度消费上限 | 429 `rate_limit_error`，没有 `retry-after` | `error.details.error_code` 为 `enforced_spend_limit_reached` | 等到下月 1 日 00:00 UTC，或申请更高等级 |
| Claude Code 工作区的限额 | 可能是 429，带 `retry-after` | Claude Code 工作区单独计算 | 按 `retry-after` 等待，或由管理员调整该工作区限额 |

要点：**看到 400 而且消息里有 `specified`，就是你们自己设的限额**；429 那两种是等级上限或 Claude Code 工作区，详见本站的 Claude API 429 排查文章。

## 为什么会撞上自设限额

官方文档写明了几条规则，排查时逐条对照：

1. **自设限额不能超过等级上限**。在 Spend limits 页设的组织限额，只能等于或低于当前使用等级的月度上限。
2. **组织级限额一直有效**。即使各工作区的限额加起来超过组织限额，组织限额照样生效；组织限额用完后，各工作区都会受影响。
3. **工作区没单独设限额时，跟组织限额一样**。工作区限额只能把某个工作区压得比组织低，不能抬高组织限额。
4. **默认工作区的限额可能拦不住一部分用量**。官方说明：Console 里的 playground、Claude Managed Agents 会话、成员用 Console 账号登录 Claude Code 或 Claude Desktop 并使用默认工作区产生的用量，默认工作区的限额可能不计入、也不拦截，但都会计入**组织**限额。所以组织限额可能比你预想的早用完。

## 第一步：确认是哪个工作区、哪个 Key

1. **读错误消息**：区分 `specified API usage limits` 和 `specified workspace API usage limits`，同时记下消息里的恢复时间和响应里的 `request_id`。
2. **确认 Key 所属的工作区**：API Key 可以绑定到单个工作区，只能访问该工作区内的资源。可以从响应头 `anthropic-workspace-id` 读出请求实际计入哪个工作区；也可以用 Admin API 查这个 Key，它的 `scope` 字段就是绑定的工作区 ID。不绑定工作区的 Key，要在每个请求里带工作区 ID 头来选择工作区，详见 [官方工作区文档](https://platform.claude.com/docs/en/manage-claude/workspaces)。
3. **用 curl 看响应头**：官方示例用 `curl -sS -i` 打印响应头，`request-id` 和其他响应头都会显示在响应体前面。

## 第二步：调高或取消限额

按 [官方工作区文档](https://platform.claude.com/docs/en/manage-claude/workspaces#setting-workspace-limits) 的设置项操作：

1. 打开 Console 的 **Spend limits** 页（`platform.claude.com/settings/spend-limits`）。
2. **组织限额**：在组织的 **Monthly spend limit** 旁点 **Adjust limit** 或 **Set limit**，输入新值。新值不能超过当前等级的上限。
3. **工作区限额**：在 **Workspace limits** 下拉框里选中工作区，再点 **Monthly spend limit** 旁的 **Set limit** 或 **Adjust limit**。
4. 如果自设限额已经调到等级上限，还不够用，就到 **Rate limits** 页（`platform.claude.com/usage/limits`）点 **Request tier increase** 申请更高等级。
5. 如果组织由 Anthropic 直接计费，可以在工作区限额那里点 **Add notification** 或 **Edit**，设置消费到指定金额时发邮件提醒，下次在停用前就能收到通知。

自己在 Console 里改不了的话，把错误消息原文和 `request_id` 交给组织管理员处理。

## 第三步：代码里别把它当成可重试的错误

按官方错误码文档，SDK 默认最多重试 2 次：响应带 `x-should-retry` 头时按它来；不带时只重试连接错误、超时以及 408、409、429 和 500 以上的状态码。400 不在这个范围内，SDK 会直接抛出 `BadRequestError`（Python、TypeScript 中的类名）。

官方没有给这种 400 单独的 `error_code`，只能按消息开头判断。Python 示例（属性名来自 [官方错误处理文档](https://platform.claude.com/docs/en/api/handle-errors)）：

```python
import anthropic

client = anthropic.Anthropic()
try:
    client.messages.create(model="claude-sonnet-5", max_tokens=1024,
                           messages=[{"role": "user", "content": "Hello"}])
except anthropic.BadRequestError as e:
    msg = e.api_message or ""
    if msg.startswith("You have reached your specified"):
        # 自设消费限额已用完：停任务、告警，不要重试
        print("spend limit reached:", msg, e.request_id)
    else:
        raise
```

自己写 HTTP 客户端时也一样：收到这种 400 应该停下批量任务、发告警，而不是循环重发。只是改一下请求再发，结果不会变。

## 经中转调用时怎么判断

通过 OpenAI 兼容或 Anthropic 兼容的中转平台调用 Claude 时，你用的是中转平台的 Key，Anthropic 组织和工作区的消费限额由中转平台自己管理，你在自己的 Anthropic Console 里改限额，对中转请求不起作用。中转平台自己的余额或令牌额度不足，会以平台自己的错误信息返回，以平台说明为准。如果中转把这条 400 原文透传给了你，把完整错误消息和请求 ID 发给中转平台客服处理。

## 怎么确认已经修好

- 调整限额后，用同一个 Key 发一次最小的 Messages 请求，返回 200 即恢复。
- 用 `curl -i` 看响应头里的 `anthropic-workspace-id`，确认请求落在你调整过的那个工作区。
- 代码里已经把「消息以 `You have reached your specified` 开头的 400」单独处理：停任务、告警、不重试。
- 已经配好消费提醒邮件，或者在 Console 的 Usage 页定期看用量，下次在接近限额前处理。

想用 Anthropic 兼容地址统一调用 Claude 等模型，可以 [注册 OpenLux 获取 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-400-specified-api-usage-limits-fix&utm_content=footer)。

## 同专题文章

- [Claude API 报 403「The account linked to this API key does not have permission for this endpoint」怎么办：工作区角色、Key 归属与 402 billing_error 逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-403-permission-error-402-billing-error-fix/)
- [Anthropic Python SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-python-sdk-relay-api-base-url-setup/)
- [为什么 Claude Enterprise Analytics API 的 web_search_count 变高了？历史报表要不要重拉？](https://a37836323.github.io/openlux-api-guides/news/claude-enterprise-analytics-api-counts-changed/)
- [Claude API 开结构化输出或 strict 工具报 400「Schema is too complex for compilation」「Unsupported regex feature in pattern field」怎么办：Schema 限制与改法](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-structured-outputs-schema-too-complex-regex-fix/)
- [Claude API 报 400「"thinking.type.enabled" is not supported for this model」或「adaptive thinking is not supported on this model」怎么办：按模型选 adaptive 还是 enabled，budget_tokens 换成 effort](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-thinking-type-enabled-not-supported-fix/)
- [Claude API 在浏览器里直接调用报 CORS 错误或 401「CORS requests are not allowed for this Organization」怎么办：dangerouslyAllowBrowser、请求头与改走后端](https://a37836323.github.io/openlux-api-guides/news/claude-api-browser-cors-requests-not-allowed-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
