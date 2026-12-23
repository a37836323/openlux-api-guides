---
layout: default
title: "GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办"
description: "GitHub Copilot 应用（桌面 app）用 BYOK 接 OpenAI 兼容或 Claude 中转 API：设置 → Model providers → Add provider，Base URL 带不带 /v1、API key 怎么填、模型选择器怎么选，curl 验证，以及 401、404、模型不存在、看不到模型和企业策略的排查。"
permalink: /news/github-copilot-app-byok-relay-api-provider-setup/
date: 2026-12-21
---

> 更新日期：2026-12-21 · 一手来源：[GitHub Docs: Adding LLM models to the GitHub Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/add-llm-models)

# GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办

先说结论：GitHub Copilot 应用（桌面版 GitHub Copilot app）支持自带模型提供方（BYOK，目前是公开预览）。打开设置里的 **Model providers**，点 **Add provider**，提供方选「OpenAI 兼容」（官方原文是 any OpenAI-compatible HTTP endpoint），Base URL 填 `https://api.openlux.ai/v1`，API key 粘贴 OpenLux 令牌，保存后提供方的模型会出现在模型选择器里，和 GitHub 托管的模型并列，每个会话自己选。只用自己的提供方时，不需要 Copilot 订阅，但仍要登录 GitHub 账号。

本文的设置项名称和步骤来自 GitHub 官方文档 [Adding LLM models to the GitHub Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/add-llm-models) 和 [Getting started with the GitHub Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/getting-started)。应用的页面没有写 Base URL 要不要带 `/v1`，这一点参考了 GitHub 官方的 [Copilot SDK BYOK 文档](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/byok) 和 [Copilot CLI 添加模型文档](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-llm-models)，文中会标明出处。Copilot CLI、GitHub Desktop 的接法见本站另外两篇。

## 适用范围和要准备的东西

| 项目 | 要求 | 出处 |
|---|---|---|
| 应用 | GitHub Copilot app，官方提供 macOS、Windows、Linux 安装包；本机要装好 Git | 官方 Getting started |
| GitHub 账号 | 必须登录；只用自己的提供方时不需要 Copilot 订阅，有订阅也可以两种模型一起用 | 官方 Adding LLM models |
| 企业或组织账号 | 「GitHub Copilot app」策略要保持开启（默认开启），它和 Copilot CLI 策略是分开的 | 官方 Getting started |
| 提供方凭据 | 需要鉴权的提供方要有 API key | 官方 Adding LLM models |
| Base URL | OpenAI 兼容填 `https://api.openlux.ai/v1` | OpenLux 接入说明 |
| 令牌 | 在 OpenLux 控制台「令牌」页创建：`https://www.openlux.ai/console/token` | OpenLux 控制台 |

官方文档里应用支持的 BYOK 提供方有：OpenAI、Azure OpenAI、Microsoft Foundry、Anthropic、Ollama、Foundry Local、LM Studio，以及任何 OpenAI 兼容的 HTTP 接口。中转属于最后一种。

需要注意：按官方 [BYOK 概念说明](https://docs.github.com/en/copilot/concepts/models/bring-your-own-key)，用户自己配置的 BYOK 请求会直接发到你配置的提供方，而不是经过 GitHub 的 Copilot API。公司代码仓库要先确认把代码上下文发给第三方提供方符合你们的合规要求。

## 第一步：先用命令行确认地址和令牌可用

应用里出错时能看到的信息有限，建议先在终端验证一遍。模型列表接口能同时确认 Base URL 和令牌都对：

```sh
curl https://api.openlux.ai/v1/models \
  -H "Authorization: Bearer $OPENLUX_API_KEY"
```

返回一串模型 ID 就可以继续；返回 401 `Invalid token` 说明令牌不对，先去控制台「令牌」页核对，不用往下配。

想再确认某个模型能正常回答，可以发一个最小请求（模型 ID 换成你要用的在售 ID）：

```sh
curl https://api.openlux.ai/v1/chat/completions \
  -H "Authorization: Bearer $OPENLUX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "claude-sonnet-5-5", "messages": [{"role": "user", "content": "hi"}]}'
```

## 第二步：在 Model providers 里添加提供方

可以在第一次打开应用时配置，也可以之后在设置里加。

**第一次打开时**：按官方 Getting started，没有 Copilot 订阅的账号可以选择继续使用自己的提供方，选择提供方、填好凭据后点 **Save and continue**。

**之后在设置里加**，按官方 Adding LLM models 的步骤：

1. 点齿轮图标打开设置。
2. 左侧栏选 **Model providers**。
3. 点 **Add provider**。
4. 选择提供方类型。接中转选 OpenAI 兼容那一项。
5. 填写详细信息。官方说明这些字段因提供方而异，可能包括显示名称（display name）、Base URL 和 API key：显示名称随便起，例如 `OpenLux`；Base URL 见下表；API key 粘贴 OpenLux 令牌。
6. 再点一次 **Add provider** 保存。

官方说明凭据保存在系统的凭据存储里，界面上不会再显示出来。所以令牌填错时直接删掉重填，别指望在界面上回看。

## Base URL 怎么填：带不带 /v1

应用的官方页面没给示例地址。GitHub 同一套 BYOK 的另外两份官方文档写法一致：Copilot SDK BYOK 文档说 OpenAI 类型的 `baseUrl` 要带完整路径（示例 `https://api.openai.com/v1`），Anthropic 类型的示例是不带 `/v1` 的 `https://api.anthropic.com`；Copilot CLI 文档的 OpenAI 示例同样是 `https://api.openai.com/v1`，远程 Ollama 也要求带 `/v1`。照这个规则填：

| 提供方类型 | Base URL 填法 | 说明 |
|---|---|---|
| OpenAI 兼容 | `https://api.openlux.ai/v1` | 只写到 `/v1`，后面的 `/chat/completions` 交给应用拼 |
| Anthropic（仅当表单里有 Base URL 字段） | `https://api.openlux.ai` | 不带 `/v1`，与 SDK 文档里 Anthropic 示例的写法一致 |

官方没有说明应用里的 Anthropic 选项能不能改地址。如果 Anthropic 表单里没有 Base URL 字段，说明这个选项不能改地址，改用 OpenAI 兼容类型接中转即可：OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里，Claude、GPT、Gemini、DeepSeek 等在售模型的 `supported_endpoint_types` 都包含 `openai`，都能走 OpenAI 兼容地址。

## 第三步：在模型选择器里选中转模型

官方说明添加提供方后，它的模型会出现在模型选择器里，和 GitHub 托管的模型并列。选法按官方 [Choosing a model in the Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model)：

1. 点输入框下方显示的当前模型。
2. 在弹出的列表里选中转的模型。官方写的是关闭 Fusion（应用的自动选模型功能）后在列表里点选单个模型，所以开着 Fusion 时先把它关掉。
3. 如果当前空闲，新选择立即生效；正在回答时，等这一轮结束后生效。这个选择会成为之后新会话的默认模型。

选哪个模型：应用里跑的是能读写代码、执行命令的智能体会话。应用的页面没有列模型要求，Copilot CLI 文档写明 BYOK 模型需要支持**工具调用**和**流式输出**，建议同样按这个标准选，例如价格接口里在售的 `claude-sonnet-5-5`、`claude-opus-5-5`、`gpt-6.2-astra`。官方页面没有说明是否需要手动填模型 ID；如果界面让你填，照 `/v1/models` 输出的 ID 原样填，不要写成官网展示名。模型价格以官网价格页为准。

另外两点官方说明：BYOK 模型的用量由你的提供方计量，受提供方的限流约束，不计入 Copilot 的高级请求额度（见 SDK BYOK 文档 Limitations）。

## 常见报错和排查

应用的官方页面没有列错误信息，下表按 OpenLux 网关的报错原文和 GitHub CLI 文档里的排查建议（检查地址、凭据、模型名和接口选择）整理：

| 现象 | 常见原因 | 怎么改 |
|---|---|---|
| 401，或提示 `Invalid token` | 令牌填错、多了空格、已删除或停用 | 先用第一步的 curl 验证；删掉提供方重新添加，粘贴新令牌 |
| 404，提示 `Invalid URL (POST /v1/v1/...)` | OpenAI 兼容地址写成了 `.../v1/v1`，或 Anthropic 类型多写了 `/v1` | OpenAI 兼容只写到 `/v1`；Anthropic 类型不带 `/v1` |
| 报错看不懂、像是收到了网页 | OpenAI 兼容地址少了 `/v1`，请求打到了网站页面而不是接口（OpenLux 此时返回 HTML 页面，报错里不一定提到地址） | 改成 `https://api.openlux.ai/v1` |
| 选择器里看不到中转模型 | 提供方没保存成功，或地址、令牌有误导致拿不到模型列表 | 先确认 curl `/v1/models` 能列出模型，再检查 Model providers 里是否已有这个提供方 |
| 提示模型不存在 | 模型 ID 不是在售 ID，或大小写、连字符不一致 | 照 `/v1/models` 输出原样填 |
| 能聊天但改代码、执行命令失败 | 选的模型不支持工具调用或流式输出 | 换成支持工具调用的模型 |
| 找不到 Model providers 或添加不了 | 企业或组织账号的应用策略被关；概念说明提到企业或组织可以用策略关闭用户自配的 BYOK | 联系管理员确认策略 |

## 和 Copilot CLI、GitHub Desktop 的区别

GitHub 有几个能用 BYOK 的客户端，配置位置各不相同，别混着填：

| 客户端 | 在哪里配 | 本站教程 |
|---|---|---|
| GitHub Copilot app | 设置 → Model providers → Add provider | 本文 |
| Copilot CLI | 配置目录下的 `providers.json` | [Copilot CLI 接入篇](https://a37836323.github.io/openlux-api-guides/news/github-copilot-cli-relay-api-providers-json-setup/) |
| GitHub Desktop | Copilot → Providers → Add Provider | [GitHub Desktop 接入篇](https://a37836323.github.io/openlux-api-guides/news/github-desktop-copilot-relay-api-provider-setup/) |
| Copilot SDK | 代码里的 `provider` 配置 | [Copilot SDK 接入篇](https://a37836323.github.io/openlux-api-guides/news/github-copilot-sdk-byok-relay-api-provider-setup/) |

官方文档没有说应用和 CLI 共用同一份提供方配置，在 CLI 里配好不代表应用里也能用，需要各配一次。

## 自查清单

1. 已登录 GitHub 账号；企业或组织账号已确认应用策略开启。
2. curl 调 `https://api.openlux.ai/v1/models` 能列出模型。
3. Model providers 里提供方类型是 OpenAI 兼容，Base URL 是 `https://api.openlux.ai/v1`。
4. 模型选择器里选的是中转模型，且是支持工具调用的模型。
5. 发一条消息能正常回复，让它改一个小文件也能完成。

按上面的步骤配好、发消息能正常回复，就说明接入成功。还没有令牌的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=github-copilot-app-byok-relay-api-provider-setup&utm_content=footer)，在控制台「令牌」页创建后按上面的步骤配置。

## 同专题文章

- [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)
- [Gemini 编码 Agent 总生成过时 API 代码？接入 Docs MCP 和 Agent Skills 的处理方法](https://a37836323.github.io/openlux-api-guides/news/fix-outdated-gemini-api-code-with-docs-mcp/)
- [GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-sdk-byok-relay-api-provider-setup/)
- [GitHub Desktop 的 Copilot 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Format、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-desktop-copilot-relay-api-provider-setup/)
- [Qwen Code 怎么接入 OpenAI 兼容中转 API：settings.json 的 modelProviders、baseUrl、envKey 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/qwen-code-relay-api-model-providers-setup/)
- [LangChain.js ChatAnthropic 怎么接入 Claude 中转 API：anthropicApiUrl、ANTHROPIC_API_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatanthropic-relay-api-baseurl-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
