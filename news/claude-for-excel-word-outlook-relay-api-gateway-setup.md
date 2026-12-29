---
layout: default
title: "Excel、Word、PPT、Outlook 里的 Claude 加载项怎么接入 Claude 中转 API：Gateway 地址、令牌与模型设置，报 401、404 怎么办"
description: "Excel、Word、PowerPoint、Outlook 里的 Claude 加载项（Claude for Microsoft 365）怎么接 Claude 中转 API：选 Cloud provider or gateway，网关地址不带 /v1，鉴权头保持 x-api-key，Outlook 能用哪些模型，以及 401、404、429、Enter model name 和跨域错误的排查。"
permalink: /news/claude-for-excel-word-outlook-relay-api-gateway-setup/
date: 2026-12-28
---

> 更新日期：2026-12-28 · 一手来源：[Claude for Microsoft 365 官方文档](https://claude.com/docs/office-agents/third-party-platforms)

# Excel、Word、PPT、Outlook 里的 Claude 加载项怎么接入 Claude 中转 API：Gateway 地址、令牌与模型设置，报 401、404 怎么办

Claude 的 Office 加载项（Claude for Microsoft 365）可以不登录 Claude 账号，改接自己的网关。做法是：打开加载项 → 登录界面选 **Cloud provider or gateway** → 选 **Gateway** → 网关地址填 `https://api.openlux.ai`（不带 `/v1`）→ 令牌填 OpenLux 控制台创建的令牌 → 连接。

有两点最容易卡住：

- **鉴权头保持默认的 `x-api-key`**，不要改成 `authorization`，原因见下文的跨域一节。
- **Outlook 能用的模型比 Excel、Word、PPT 少**，只认 Claude Opus 4.7 及以上、Claude Sonnet 5 及以上。

本文依据 Claude 官方文档 [Use Claude for M365 with third-party platforms](https://claude.com/docs/office-agents/third-party-platforms)、[Use Claude for Excel](https://claude.com/docs/office-agents/excel)，以及 Anthropic 官方的[部署插件仓库](https://github.com/anthropics/financial-services/tree/main/claude-for-msft-365-install)，核对日期 2026-12-28。中转在官方文档里叫「LLM gateway」。我们核对了 OpenLux 接口的跨域响应头和报错原文，没有用真实令牌在 Office 里逐项跑过，配置后请按文中步骤自己验证。

## 先确认能不能用

- **Office 版本**：Excel 支持网页版、Microsoft 365 订阅的 Windows 版（build 16.0.13127.20296 及以上）、Mac 版（16.46 及以上，且 macOS 13.3 及以上）。永久授权的 Excel 2016 / 2019、iPad 版和安卓版不能用。
- **Microsoft 365 账号**：官方把「带 Entra ID 的 Microsoft 365」列为所有第三方接入方式的要求。个人微软账号能不能走网关，官方没有说明。
- **安装方式**：自己从 [Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/office/WA200010725?tab=Overview) 安装，或由公司管理员统一部署。
- **Outlook 多一道授权**：需要管理员先同意 Microsoft Graph 的邮件和日历权限，和用哪家模型无关。
- **网络**：接了中转之后，加载项的界面仍从 Anthropic 的域名加载。下面这些域名必须能访问：

| 域名 | 用途 |
|---|---|
| `pivot.claude.ai` | 加载项界面、统计和遥测 |
| `claude.ai/api/` | 读取功能开关，不需要登录 |
| `appsforoffice.microsoft.com`、`ajax.aspnetcdn.com` | 微软的 Office 加载项脚本 |
| `login.microsoftonline.com` | 微软 Entra ID 登录 |
| `graph.microsoft.com` | 只有 Outlook 需要，读写邮件、读取日历 |
| `api.openlux.ai` | 中转接口，模型请求发到这里 |

还要留意数据去向：你在加载项里的提问，以及 Claude 读到的表格、文档、邮件内容，会随请求发给网关，再由网关转给模型。公司文件先确认内部规定允许再用。

## 三项设置怎么填

| 设置 | 填什么 | 说明 |
|---|---|---|
| 连接方式 | **Gateway** | 另外三个选项 Vertex、Bedrock、Azure 是直连云厂商用的 |
| 网关地址 | `https://api.openlux.ai` | 只写到域名，不要带 `/v1` 或 `/v1/messages` |
| 令牌 | OpenLux 令牌 | 在 `https://www.openlux.ai/console/token` 创建，默认放在 `x-api-key` 请求头里发送 |

为什么不带 `/v1`：官方给用户的示例只写到域名，部署插件的检查命令也是在网关地址后面拼 `/v1/messages`。官方有一处部署清单的示例带了 `/v1`，两种写法并存，但没有解释。对接 OpenLux 时按不带的写，可以避免拼成 `/v1/v1/messages`。

模型不用在这里填。加载项会请求 `GET /v1/models`，从返回里挑出 Claude 模型放进菜单。

## 第一步：先在命令行验证令牌

先绕开 Office 测一次，之后出错就能分清是令牌的问题，还是加载项的问题。下面两条命令，第一条列出模型，第二条发一个最小请求。

Windows PowerShell：

```powershell
$headers = @{ "x-api-key" = "你的OpenLux令牌"; "anthropic-version" = "2023-06-01" }

(Invoke-RestMethod -Uri "https://api.openlux.ai/v1/models" -Headers $headers).data.id

Invoke-RestMethod -Method Post -Uri "https://api.openlux.ai/v1/messages" `
  -Headers $headers -ContentType "application/json" `
  -Body '{"model": "claude-sonnet-5-6", "max_tokens": 16, "messages": [{"role": "user", "content": "hi"}]}'
```

macOS 终端：

```bash
curl -sS https://api.openlux.ai/v1/models \
  -H "x-api-key: 你的OpenLux令牌" -H "anthropic-version: 2023-06-01"

curl -sS https://api.openlux.ai/v1/messages \
  -H "x-api-key: 你的OpenLux令牌" -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-5-6", "max_tokens": 16, "messages": [{"role": "user", "content": "hi"}]}'
```

成功的标准有两条：模型列表里能看到以 `claude-` 开头的模型；第二个请求返回带 `content` 的结果。列表里没有 Claude 模型，说明这个令牌的分组或模型限制没有放开 Claude，先去控制台调整。

## 第二步：在加载项里连接

1. 打开 Excel、Word 或 PowerPoint，启动 Claude 加载项。Windows 在「开始 → 加载项」，Mac 在「工具 → 加载项」。Outlook 要先打开一封邮件，再从邮件上方的功能区启动。
2. 在登录界面选 **Cloud provider or gateway**，再选 **Gateway**。
3. 填网关地址 `https://api.openlux.ai` 和令牌，然后连接。
4. 加载项会先发测试请求，通过后进入主界面。
5. 新建一个不含敏感数据的表格，让它「在 A1 写入 hello」。单元格被改动，说明对话和编辑都通了。

令牌保存在加载项自己的浏览器本地存储里，不在系统钥匙串里。建议给 Office 单独建一个令牌，方便随时停用。

## 第三步：选对模型

2026-12-28 查询[价格接口](https://www.openlux.ai/api/pricing_new)，下面几个模型都标注支持 `anthropic` 接口。以价格页实时显示为准，你的令牌能用哪些还取决于它的分组。

| 模型 ID | Excel、Word、PPT | Outlook |
|---|---|---|
| `claude-opus-5-6` | 符合要求 | 符合要求 |
| `claude-sonnet-5-6` | 符合要求 | 符合要求 |
| `claude-opus-4-7` | 符合要求 | 符合要求（最低版本的 Opus） |
| `claude-haiku-5-5` | 官方没有单独说明，以菜单里是否出现为准 | 不符合，Outlook 只认 Opus 和 Sonnet |
| `claude-sonnet-4-6` | 符合要求 | 不符合，版本低于 Sonnet 5 |

所以会出现「Excel 里正常、Outlook 里每条都报错」的情况：连接时只要有一个 Claude 模型能用就算成功，不代表 Outlook 有合适的模型。给令牌设了模型白名单的话，记得加上一个 Outlook 支持的模型。

## 为什么不要把鉴权头改成 authorization

加载项是一个网页，从 `https://pivot.claude.ai` 加载，再跨域请求你的网关。浏览器会先发一个 `OPTIONS` 预检，网关没放行的请求头发不出去。

官方文档特别提醒：预检返回的 `Access-Control-Allow-Headers: *` **不包含** `Authorization`，这个头必须单独列出来。2026-12-28 查询时，OpenLux 的预检返回的正是 `*`。因此：

- 用默认的 `x-api-key`：在放行范围内。
- 在部署清单里设了 `gateway_auth_header=authorization`：按规范，浏览器可能拦下请求，加载项里只会看到网络错误，而 curl 测试一切正常。

想自己核对，运行下面的命令，不需要令牌（Windows 把 `curl` 写成 `curl.exe`，并写成一行）：

```bash
curl -i -X OPTIONS https://api.openlux.ai/v1/messages \
  -H "Origin: https://pivot.claude.ai" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: x-api-key,anthropic-version,content-type"
```

返回里要有 `access-control-allow-origin`，值是 `*` 或 `https://pivot.claude.ai`。

## 公司要统一部署怎么做

逐个手填适合几个人试用。人多时，官方提供了 Claude Code 插件来生成部署清单：

```bash
claude plugin marketplace add anthropics/financial-services
claude plugin install claude-for-msft-365-install@claude-for-financial-services
```

然后在 Claude Code 里运行 `/claude-for-msft-365-install:setup`，选 LLM gateway，接口格式保持默认的 `anthropic`。生成的 `manifest.xml` 在 Microsoft 365 管理中心的「设置 → 集成应用 → 上传自定义应用」里上传；Outlook 用单独的 `manifest-outlook.xml`，要再传一次。

官方提醒了几件事：

- **令牌不要放在清单网址的 `?` 后面**。从 2026-10-19 起，加载项会忽略写在那里的 `gateway_token`，必须放在 `#` 后面。更稳妥的办法是用 bootstrap 接口按人下发，令牌就不会出现在清单里。
- **改完清单要调高 `<Version>`**，否则 Office 可能继续用旧清单。
- **生效可能要等**：加载项最长 72 小时才会出现在用户那里，可能还要重启 Office。先用小范围试点。

## 常见报错对照

出错时先点错误旁边的 **Copy error details**，看 `Raw error` 下面的内容，那是网关返回的原文。

| 现象 | 常见原因 | 处理 |
|---|---|---|
| `Your organization's gateway didn't allow this request (HTTP 401).`，原文是 `Invalid token` | 令牌复制不全、已删除或填错 | 用第一步的命令单独测，再换正确的令牌 |
| 429，原文是 `You have used invalid tokens multiple times, please wait 120 seconds...` | 短时间内用错误令牌试了多次 | 停下来等 2 分钟，换对令牌再连 |
| 404，原文类似 `Invalid URL (GET /v1/v1/models)` | 网关地址多写了 `/v1` | 改成 `https://api.openlux.ai` |
| 停在 **Enter model name** 界面 | 模型列表里没有 Claude，或列出的模型测试都没通过 | 先修令牌的模型权限。官方说明，列表里已有 Claude 模型时，手填 ID 通常没用 |
| `Connection refused` 或网络错误，但 curl 正常 | 域名被防火墙拦了，或鉴权头改成了 `authorization` | 对照上面的域名表；恢复默认的 `x-api-key` |
| 只有 Outlook 报错，或底部没有模型菜单 | 没有 Outlook 支持的模型。这时它通常会把消息发给 `claude-opus-4-7` | 给令牌放开 Opus 4.7 以上或 Sonnet 5 以上，再关掉 Claude 窗格重新打开 |
| 回复一直不出来或中途卡住 | 中间的代理缓冲或截断了流式响应 | 换个网络对比，检查公司代理是否放行 SSE |

**换令牌前先看这条**：手填的令牌不会自动更新，要在 **More options → Logout** 退出后重新登录。官方说明，退出会删除本机保存的 Claude for Outlook 对话和写作风格，而且无法恢复；Excel、Word、PPT 的对话不会删。所以遇到 401 先用命令行查清原因，不要反复退出重登。

## 接网关后少了哪些功能

- **不能用**：语音输入、跨应用协作、PowerPoint 图标搜索。
- **连接器受限**：只能用管理员配置的远程 MCP 服务器，用户不能自己添加。
- **联网搜索和代码执行看情况**：加载项会根据网关返回的响应 ID 判断背后是哪家提供方，符合条件才开放。我们没有验证 OpenLux 是否满足，请以加载项里实际显示的为准。

读写单元格、幻灯片、公式和文档正文，在第三方接入方式下都可以用。

如果你要接的是 Claude 桌面应用，设置项不一样，见 [Claude 桌面版接入中转 API](https://a37836323.github.io/openlux-api-guides/news/claude-desktop-relay-api-third-party-inference-gateway-setup/)。

## 开通 OpenLux

需要一个支持 Anthropic 接口的中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-for-excel-word-outlook-relay-api-gateway-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，先跑通第一步的命令，再到加载项里填写。

## 同专题文章

- [Claude API 代码执行报 execution_time_exceeded、output_file_too_large、unavailable 怎么办：错误码、容器过期与装不了包逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-code-execution-time-exceeded-container-expired-fix/)
- [Claude Analytics API 的 model 变成 null 后，成本报表集成要怎么修？](https://a37836323.github.io/openlux-api-guides/news/claude-analytics-api-null-fields-requery-reports/)
- [Claude API 的 web_search 搜不到结果怎么办：200 响应里的 max_uses_exceeded、too_many_requests、query_too_long 与 400「未启用」逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-web-search-tool-result-error-max-uses-exceeded-fix/)
- [Claude Files API 报 400 怎么办：上传的文件不能下载、file_id 和内容块类型不匹配、文件名不合规、生成的文件拿不到](https://a37836323.github.io/openlux-api-guides/news/claude-files-api-400-not-downloadable-invalid-file-type-fix/)
- [Claude API 不调用工具、选错工具或参数类型不对怎么办：工具描述、strict、tool_choice 与并行调用逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-tool-not-called-wrong-parameters-fix/)
- [Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应](https://a37836323.github.io/openlux-api-guides/news/claude-message-batches-errored-expired-results-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
