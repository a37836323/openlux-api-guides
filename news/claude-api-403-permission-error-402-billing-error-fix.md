---
layout: default
title: "Claude API 报 403「The account linked to this API key does not have permission for this endpoint」怎么办：工作区角色、Key 归属与 402 billing_error 逐项排查"
description: "Claude API 报 403 permission_error「The account linked to this API key does not have permission for this endpoint」怎么办：按官方文档区分 401/402/403/404，检查工作区角色、Key 类型与范围、Admin API 凭据、Google Cloud 上的 403，402 billing_error 查付款信息，并用 anthropic-workspace-id 响应头验证。"
permalink: /news/claude-api-403-permission-error-402-billing-error-fix/
date: 2026-12-03
---

> 更新日期：2026-12-03 · 一手来源：[Claude API errors（Anthropic 官方文档）](https://platform.claude.com/docs/en/api/errors)

# Claude API 报 403「The account linked to this API key does not have permission for this endpoint」怎么办：工作区角色、Key 归属与 402 billing_error 逐项排查

Claude API 返回 403、错误类型是 `permission_error`，意思是**这把 Key 能通过鉴权，但没有权限做这次请求**。按 Anthropic 官方[错误说明页](https://platform.claude.com/docs/en/api/errors)，403 的原因是「Your API key does not have permission to use the specified resource」，处理方向是去 Claude Console 检查组织的访问权限和工作区设置。最常见的一种，官方在 [Developer API keys 文档](https://platform.claude.com/docs/en/manage-claude/api-keys)里给了报错原文：`The account linked to this API key does not have permission for this endpoint.`——Key 所属账号在这个工作区里的角色不允许发这类请求，例如 Workspace User 和 Workspace Billing 角色不能发 Messages 请求。

402 `billing_error` 则是账单或付款信息的问题，和权限无关。两者经常被混在一起搜，本文一并讲清楚。

本文适用于直接调用 Claude API（`https://api.anthropic.com`）时遇到的 403 / 402，以及在 Google Cloud 上用 Anthropic 托管的 Claude 时遇到的 403。经 Anthropic 兼容中转地址调用的情况，最后一节单独说明。以下内容按 2026 年 12 月的官方文档整理。

## 先分清：401、402、403、404 各是什么问题

官方说明，出错时响应一定是 JSON，顶层 `error` 对象里有 `type` 和 `message`，响应里还带 `request_id`。先看 `error.type`，再决定往哪查：

| HTTP 状态 | error.type | 官方说明的原因 | 先查哪里 |
|---|---|---|---|
| 401 | authentication_error | Key 格式不对、已撤销或已过期 | Key 本身、请求头 |
| 402 | billing_error | 账单或付款信息有问题 | Console 里的付款信息 |
| 403 | permission_error | Key 没有使用所请求资源的权限 | 组织访问权限、工作区角色 |
| 404 | not_found_error | 请求的资源不存在 | 接口路径、资源 ID、工作区 ID |
| 400 | invalid_request_error | 请求格式或内容有问题 | 请求体、请求头 |

要点：

- **Key 过期是 401，不是 403。** 官方写明 Key 过期后请求返回 401 `authentication_error`，过期的 Key 只能删除、不能重新启用，要新建一把。
- **工作区 ID 填错多半是 400 或 404。** 用组织级 Key 却不带 `anthropic-workspace-id` 请求头是 400；请求头里的值不是合法工作区 ID 也是 400；指向 Key 够不着的工作区是 404 `Workspace <uuid> not found.`。只有「工作区找得到、但 Key 所属账号在里面的角色不允许这个请求」才是 403。

## 原因一：Key 所属账号在这个工作区的角色不够

按官方 [Key types](https://platform.claude.com/docs/en/manage-claude/api-keys#key-types) 说明，**个人 Key（personal key）代表你本人，带着你的角色**；服务账号 Key 带着服务账号的角色；旧式工作区 Key（legacy workspace key）不代表任何人，只在创建它的工作区里生效。

所以个人 Key 能做什么，取决于你在目标工作区里的角色。官方[工作区文档](https://platform.claude.com/docs/en/manage-claude/workspaces#workspace-roles-and-permissions)列出的工作区角色：

| 工作区角色 | 官方写明的权限 | 能否用 API 发 Messages |
|---|---|---|
| Workspace User | 只能用 Playground | 不能 |
| Workspace Limited Developer | 创建、管理 Key，使用 API（部分限制只在 Console 界面上） | 能 |
| Workspace Developer | 创建、管理 Key，使用 API | 能 |
| Workspace Admin | 管理工作区设置和成员 | 表中未单列；官方写明它可在该工作区创建 Key |
| Workspace Billing | 查看工作区账单（从组织 billing 角色继承） | 不能 |

注意两点：

- Workspace Limited Developer 的限制**只作用于 Console 界面**（例如不能在 Console 里打开 Managed Agents 会话、不能在 Files 页下载或删除文件）。官方说明用 API Key 调用时它和 Workspace Developer 权限相同，所以 403 一般不是这个角色造成的。
- 组织里的 user、developer 角色**必须被逐个加进工作区**，不会自动拥有工作区权限；组织 admin 自动是所有工作区的 Workspace Admin，组织 billing 成员自动是所有工作区的 Workspace Billing。

**怎么改：**

1. 在 Console 的 Workspaces 页面找到目标工作区，看你（或服务账号）在里面是什么角色。
2. 如果是 Workspace User，请 Workspace Admin 或组织 admin 把你改成 Workspace Developer 或 Workspace Limited Developer。
3. 如果你是组织 billing 成员，官方 FAQ 说明 billing 成员可以被升为该工作区的 Workspace Admin；或者请组织 admin 调整你的组织角色。
4. 共享或无人值守的程序，官方建议改用服务账号 Key，它不会因为某个人离职而失效；服务账号由组织 admin 在 Service accounts 页面创建并加进工作区。

## 原因二：用普通 Key 调了需要更高权限的接口

如果你调的是 `/v1/organizations/...` 这类 Admin API（管理成员、工作区、Key），官方 [Admin API 文档](https://platform.claude.com/docs/en/manage-claude/admin-api#authentication)写明它只接受三种凭据：

- 以 `sk-ant-admin` 开头的 Admin API Key（只有组织 admin 能创建）；
- 带 `org:admin` 范围的 OAuth 令牌；
- **范围是整个组织**的个人 Key 或服务账号 Key，权限等于其关联账号的权限。

只绑定单个工作区的 Key（包括旧式工作区 Key）不能用于 Admin API。另外，服务账号、federation issuer、federation rule 这几组接口只接受 `org:admin` OAuth 令牌。拿开发用的 Key 去调这些接口被拒，要换对凭据，而不是反复重试。

## 原因三：在 Google Cloud 上用 Anthropic 托管的 Claude

官方错误说明页写明，在 Claude Models on Google Cloud（Anthropic managed）上，Google Cloud 会先检查每个请求再转给 Anthropic。遇到 403 按官方给的三步查：

1. 确认项目里已启用 `claude.googleapis.com`。
2. 确认调用方的 IAM 角色允许这个请求。
3. 如果 403 的内容是 `Permission 'UNKNOWN' denied`，检查请求路径——Google Cloud 不提供这个路由，改 IAM 角色解决不了。

## 402 billing_error：去查付款信息

402 的官方说明只有一句：账单或付款信息有问题，去 Claude Console 检查付款详情；用 Claude Platform on AWS 的去 AWS Marketplace 查。它不是权限问题，改工作区角色没有用。

还要分清两种相近的报错，它们不是 402：

- 组织或工作区达到**你自己设置的消费上限**，官方写明返回的是 400 `invalid_request_error`。
- 达到用量等级的**月度消费上限**，返回 429 `rate_limit_error`，Messages API 上会带 `error.details.error_code: enforced_spend_limit_reached`。

## 在代码里区分 403 和 402，并记下 request ID

官方 Python SDK 里，403 对应 `PermissionDeniedError`；402 没有单独的异常类，官方建议捕获 `APIStatusError` 再比较 `status_code`。错误对象上的 `request_id` 就是响应头 `request-id` 的值，联系支持时带上它：

```python
import anthropic

client = anthropic.Anthropic()
try:
    client.messages.create(
        model="claude-opus-5-5",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Hello, Claude"}],
    )
except anthropic.PermissionDeniedError as e:
    print("403 权限不足", e.request_id)
except anthropic.APIStatusError as e:
    if e.status_code == 402:
        print("402 账单问题", e.request_id)
    else:
        raise
```

这两类错误都不是临时故障，**不要做自动重试**，重试只会得到同样的结果。官方 SDK 默认也只重试连接错误、超时和 408、409、429、500 及以上的状态码，不会重试 402、403。

## 怎么确认已经改好

1. 改完角色或换完 Key 后，用 `curl -i` 发一个最小的 Messages 请求（官方 Key 文档里的示例即可），`-i` 会打印响应头。
2. 返回 200，并且响应头 `anthropic-workspace-id` 是你想用的那个工作区的 `wrkspc_` ID，说明 Key 落在了正确的工作区、权限也够了。
3. 用组织级 Key 的，确认每个请求都带了 `anthropic-workspace-id`；用单工作区 Key 的，可以不带，带了就必须是它自己的工作区。

## 经 Anthropic 兼容中转地址调用时

上面的工作区角色、Admin API 凭据、Google Cloud IAM 都是 Anthropic 账号侧的设置。经中转地址调用时，你拿的是中转平台的 Key，不涉及这些设置，排查顺序改成：

- 以 OpenLux 为例，Anthropic 兼容地址填 `https://api.openlux.ai`（不带 `/v1`，客户端自己拼 `/v1/messages`），Key 在控制台「令牌」页（`https://www.openlux.ai/console/token`）创建，`x-api-key` 或 `Authorization: Bearer` 都可以。
- Key 无效时返回的是 401 `Invalid token`；地址多写了 `/v1` 时返回 404 `Invalid URL (POST /v1/v1/messages)`。
- 用 `GET https://api.openlux.ai/v1/models` 带上 Key 请求一次，能列出模型就说明地址和 Key 都对；模型名以列表和价格页里在售的 ID 为准。

如果想先绕开 Console 里工作区、角色这些配置，直接用一把 Key 调 Claude，可以[注册 OpenLux 创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-403-permission-error-402-billing-error-fix&utm_content=footer)。

## 同专题文章

- [Anthropic Python SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-python-sdk-relay-api-base-url-setup/)
- [Claude API 报 400「You have reached your specified API usage limits」怎么办：自设消费限额、工作区限额与 429 月度上限怎么区分](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-specified-api-usage-limits-fix/)
- [为什么 Claude Enterprise Analytics API 的 web_search_count 变高了？历史报表要不要重拉？](https://a37836323.github.io/openlux-api-guides/news/claude-enterprise-analytics-api-counts-changed/)
- [Claude API 开结构化输出或 strict 工具报 400「Schema is too complex for compilation」「Unsupported regex feature in pattern field」怎么办：Schema 限制与改法](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-structured-outputs-schema-too-complex-regex-fix/)
- [Claude API 报 400「"thinking.type.enabled" is not supported for this model」或「adaptive thinking is not supported on this model」怎么办：按模型选 adaptive 还是 enabled，budget_tokens 换成 effort](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-thinking-type-enabled-not-supported-fix/)
- [Claude API 在浏览器里直接调用报 CORS 错误或 401「CORS requests are not allowed for this Organization」怎么办：dangerouslyAllowBrowser、请求头与改走后端](https://a37836323.github.io/openlux-api-guides/news/claude-api-browser-cors-requests-not-allowed-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
