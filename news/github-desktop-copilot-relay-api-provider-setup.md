---
layout: default
title: "GitHub Desktop 的 Copilot 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Format、Key 与模型设置，报 401、404 怎么办"
description: "GitHub Desktop 的 Copilot（提交信息生成、冲突解决）接 OpenAI 兼容或 Claude 中转 API：Copilot → Providers → Add Provider，Base URL 带不带 /v1、API Format 选 Chat completions 还是 Responses、API key 与 Model Identifier 怎么填，curl 验证，以及 401、404、模型不存在、HTTPS 限制和超时的排查。"
permalink: /news/github-desktop-copilot-relay-api-provider-setup/
date: 2026-12-19
---

> 更新日期：2026-12-19 · 一手来源：[GitHub Docs: Configuring Copilot in GitHub Desktop](https://docs.github.com/en/desktop/configuring-and-customizing-github-desktop/configuring-copilot-in-github-desktop)

# GitHub Desktop 的 Copilot 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Format、Key 与模型设置，报 401、404 怎么办

先说结论：GitHub Desktop 里的 Copilot（生成提交信息、给合并冲突出解决建议）可以不用 GitHub 托管的模型，改用你自己的模型提供方（BYOK）。在设置里的 **Copilot → Providers → Add Provider** 新建一个提供方：**Type** 选 OpenAI / OpenAI 兼容，**Base URL** 填 `https://api.openlux.ai/v1`，**API Format** 按模型选，**Authentication** 选 API key 并粘贴令牌，再在 **Models** 里按中转在售的模型 ID 添加模型，最后在 Copilot 的模型选择器里选它。

本文依据是 GitHub 官方文档 [Configuring Copilot in GitHub Desktop](https://docs.github.com/en/desktop/configuring-and-customizing-github-desktop/configuring-copilot-in-github-desktop)，Base URL 要不要带 `/v1` 参考了 GitHub 官方的 [Copilot SDK BYOK 文档](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/byok)。设置项名称按官方英文界面写。Copilot CLI、VS Code 的接法见本站另外两篇。

## 适用前提和要准备的东西

| 项目 | 要求 | 出处 |
|---|---|---|
| GitHub 账号 | 已登录，且有 Copilot in GitHub Desktop 的使用权限；由组织或企业管理的账号，要管理员先开启 | 官方文档 Prerequisites |
| 提供方凭据 | 一个 API key 或 bearer token | 官方文档 Prerequisites |
| Base URL | OpenAI 兼容填 `https://api.openlux.ai/v1`；Anthropic 类型填 `https://api.openlux.ai` | OpenLux 接入说明 |
| 模型 | 至少一个模型标识（Model Identifier），要和提供方要求的名字完全一致 | 官方文档 Prerequisites |
| 令牌 | 在 OpenLux 控制台「令牌」页创建：`https://www.openlux.ai/console/token` | OpenLux 控制台 |

官方文档写明，用自己的提供方后，GitHub Desktop 会把**提示词和仓库上下文**发给这个提供方，而不是发给 GitHub；添加凭据前先看清提供方的数据处理和保留政策。公司代码仓库要先确认合规要求再配置。

## 第一步：先用命令行确认地址和令牌可用

在 GitHub Desktop 里出错时界面信息有限，建议先在终端里把地址和令牌验证一遍。用模型列表接口，能同时确认 Base URL 和 Key 都对：

```sh
curl https://api.openlux.ai/v1/models \
  -H "Authorization: Bearer $OPENLUX_API_KEY"
```

返回一串模型 ID 就说明可以继续；返回 401 `Invalid token` 就是令牌不对，先到控制台「令牌」页核对，不用往下配。

## 第二步：添加提供方（Providers）

按官方文档的步骤（Mac 和 Windows 相同，只是设置入口不同）：

1. 打开设置：Mac 是 **GitHub Desktop → Settings**，Windows 是 **File → Options**。
2. 左侧点 **Copilot**，再点 **Providers** 标签页，点 **Add Provider**。
3. **Name** 随便起，例如 `OpenLux`；**Type** 选 OpenAI / OpenAI 兼容。
4. **Base URL** 填下表里的地址。官方要求必须是 HTTPS 地址，HTTP 只允许指向本机。
5. **API Format** 选接口格式（见下一节）。
6. **Request Timeout (seconds)** 可选，填 GitHub Desktop 等待提供方响应的秒数。
7. **Authentication** 选 **API key**，粘贴令牌。
8. 至少添加一个模型后，点 **Add** 保存。

Base URL 怎么填：GitHub Desktop 的页面没给示例地址，但 GitHub 官方 Copilot SDK 的 BYOK 文档对 OpenAI 类型写明 `baseUrl` 要带完整路径（示例是 `https://api.openai.com/v1`），Anthropic 类型的示例则是不带 `/v1` 的 `https://api.anthropic.com`。照这个规则填：

| Type | Base URL 填法 | 说明 |
|---|---|---|
| OpenAI / OpenAI 兼容 | `https://api.openlux.ai/v1` | 带 `/v1`，接口路径交给客户端拼 |
| Anthropic | `https://api.openlux.ai` | 不带 `/v1`，与 BYOK 文档里 Anthropic 示例的写法一致 |
| 任意类型 | `http://` 开头的远程地址 | 官方规定只接受 HTTPS（本机地址除外），会被拒 |

## 第三步：选 API Format，添加模型

**API Format** 只对 OpenAI 兼容类型有，官方给了两个选项：**Chat completions (default)** 和 **Responses (GPT-5 series)**。怎么选取决于模型在中转上支持哪种接口，看 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里该模型的 `supported_endpoint_types`：

| 模型示例（价格页在售 ID） | supported_endpoint_types | API Format 选什么 |
|---|---|---|
| `gpt-6.2-sol`、`gpt-6.3-astra` | openai、openai-response | 两种都行；要用 Responses 就选 Responses |
| `claude-sonnet-5-5`、`claude-haiku-5-5` | anthropic、openai（等） | Chat completions；或改用 Anthropic 类型 |
| `deepseek-v4.1-flash` | anthropic、openai | Chat completions |
| `gemini-3.8-flash` | gemini、openai | Chat completions |

拿不准就用默认的 Chat completions，兼容面最广。

然后在 **Models** 下点 **Add Model**：

- **Display Name**：模型选择器里显示的名字，随便写，例如「OpenLux Claude Sonnet」。
- **Model Identifier**：提供方要求的确切模型名。这里要原样填 `/v1/models` 列出来的 ID，例如 `claude-sonnet-5-5`，不要写成官网的展示名。
- **Reasoning Effort**：非推理模型、或想让提供方自己决定时，保持 **Default (provider's choice)**。

一个提供方下可以添加多个模型，添加后它们会和 GitHub 托管的模型一起出现在 Copilot 的模型选择器里。官方文档说可以按功能（提交信息生成、冲突解决）分别选用哪个模型。

## 第四步：在 GitHub Desktop 里验证

1. 在一个测试仓库里改一行文件，让 GitHub Desktop 出现待提交的改动。
2. 在 Copilot 的模型选择器里选刚添加的模型。
3. 用 Copilot 生成提交信息；能生成出与改动相关的内容，说明整条链路通了。

成功标准是生成结果正常返回、没有报错。官方提醒：生成的提交信息和冲突解决建议，提交前都要自己看一遍。

## 常见报错和排查

GitHub Desktop 的官方页面没有列错误信息，下表的原因按 OpenLux 网关返回的报错和 GitHub BYOK 文档里的排查建议整理：

| 现象 | 常见原因 | 怎么改 |
|---|---|---|
| 401，或提示 `Invalid token` | 令牌填错、多了空格、已删除或停用 | 先用第一步的 curl 验证令牌；重新复制粘贴，必要时新建令牌 |
| 选 API key 仍鉴权失败，但 curl 能通 | 官方页没说明 API key 选项用哪个请求头 | OpenLux 的 OpenAI 兼容接口接受 `Authorization: Bearer`，可把 **Authentication** 改成 **Bearer token** 再试，填同一个令牌 |
| 404，路径里出现 `/v1/v1/` | OpenAI 类型 Base URL 写成 `.../v1/v1`，或 Anthropic 类型多写了 `/v1` | OpenAI 兼容只写到 `/v1`；Anthropic 类型不带 `/v1` |
| 请求失败、路径对不上 | OpenAI 类型 Base URL 少了 `/v1`，或把 `/chat/completions` 也写进去了 | 只填 `https://api.openlux.ai/v1` |
| 提示模型不存在 | Model Identifier 不是在售 ID，或大小写、连字符不一致 | 照 `/v1/models` 的输出原样填 |
| 选 Responses 后某些模型报错 | 该模型的 `supported_endpoint_types` 没有 `openai-response` | 改回 Chat completions |
| 一直转圈或超时 | 网络、代理问题，或模型输出慢 | 先确认 curl 能通；适当调大 **Request Timeout (seconds)** |
| 设置里看不到 Copilot 或改不了 | 组织 / 企业没给你开 Copilot in GitHub Desktop | 联系管理员开启 |

## 不想用了怎么关

- 只是暂时不用：在 Copilot 的模型选择器里换回 GitHub 托管的模型即可。
- 整个关掉：官方文档写明，在 GitHub.com 的 Copilot 功能设置里关闭 **Copilot in GitHub Desktop**，不影响其他 Copilot 功能；如果这个设置由组织管理，要找管理员。

## 自查清单

1. 已登录有 Copilot in GitHub Desktop 权限的 GitHub 账号。
2. curl 调 `https://api.openlux.ai/v1/models` 能列出模型。
3. Type 选 OpenAI 兼容时 Base URL 是 `https://api.openlux.ai/v1`；选 Anthropic 时是 `https://api.openlux.ai`。
4. API Format 和模型支持的接口一致，拿不准用 Chat completions。
5. Model Identifier 与 `/v1/models` 输出一致，模型选择器里选的是新加的模型。
6. 已确认公司代码发给第三方提供方符合你们的合规要求。

还没有令牌的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=github-desktop-copilot-relay-api-provider-setup&utm_content=footer)，在控制台「令牌」页创建后按上面的步骤配置。

## 同专题文章

- [GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-app-byok-relay-api-provider-setup/)
- [GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-sdk-byok-relay-api-provider-setup/)
- [Qwen Code 怎么接入 OpenAI 兼容中转 API：settings.json 的 modelProviders、baseUrl、envKey 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/qwen-code-relay-api-model-providers-setup/)
- [LangChain.js ChatAnthropic 怎么接入 Claude 中转 API：anthropicApiUrl、ANTHROPIC_API_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatanthropic-relay-api-baseurl-setup/)
- [LangChain.js 怎么接入 OpenAI 兼容中转 API：ChatOpenAI 的 configuration.baseURL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatopenai-relay-api-baseurl-setup/)
- [Qwen4 工具调用不生效：如何用 vLLM 部署 Qwen4-35B-A3B 的 OpenAI 兼容 API 并设置 `reasoning_effort`？](https://a37836323.github.io/openlux-api-guides/news/qwen4-vllm-tool-calling-reasoning/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
