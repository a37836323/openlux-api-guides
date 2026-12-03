---
layout: default
title: "在 Amazon Bedrock 部署 Claude Managed Agents，谁运行、谁计费、谁控制访问？"
description: "Claude Managed Agents 已在 Amazon Bedrock 开放 beta：AWS 负责运行和计费，访问权限由 AWS IAM 控制。"
permalink: /news/amazon-bedrock-claude-managed-agents-iam-billing/
date: 2026-12-03
---

> 更新日期：2026-12-03 · 一手来源：[Claude 平台发版](https://platform.claude.com/docs/en/release-notes/overview#claude-managed-agents-for-amazon-bedrock)

# 在 Amazon Bedrock 部署 Claude Managed Agents，谁运行、谁计费、谁控制访问？

**结论：**按 Claude 官方 2026 年 12 月 1 日的发版说明，Claude Managed Agents 已在 Amazon Bedrock 以 beta 形式上线：**AWS 运行这项服务并按用量计费，访问由 AWS IAM 控制**。但官方专页还写明了一条容易被忽略的边界：**Agent 的内置工具运行在你自己的 AWS 账户里，或你自己的机器上**。所以“服务由 AWS 运行”不等于“所有东西都在 AWS 那边”，工具运行环境、MCP 访问角色和请求凭证仍然要你自己管。

本文适合准备在 AWS 上试用 Claude Managed Agents 的开发、平台和安全团队。下文事实都来自 Claude 官方文档：[发版说明](https://platform.claude.com/docs/en/release-notes/overview#claude-managed-agents-for-amazon-bedrock)、[Claude Managed Agents for Amazon Bedrock](https://platform.claude.com/docs/en/managed-agents/amazon-bedrock) 和 [Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock)。价格、`execution_identity` 和 `model` 的可选值，官方让你查 AWS 文档，本文不替它填。

## 先分清：AWS 上用 Claude 的三条路，责任各不相同

| 方式 | 谁运行 | 谁计费 | 访问与鉴权 |
|---|---|---|---|
| Claude Managed Agents on Amazon Bedrock（beta） | AWS 运行服务；内置工具在你的 AWS 账户或你的机器上运行 | AWS 按用量计费 | AWS IAM；请求用 AWS 凭证签名 |
| Claude in Amazon Bedrock（`bedrock-mantle` 上的 Messages API） | AWS 管理的基础设施，官方写明 Anthropic 人员无法访问推理基础设施 | AWS 计费 | Bedrock 服务角色、IAM 角色，或 Amazon Bedrock API key（bearer token） |
| Claude Platform on AWS | Anthropic 运行 | 经 AWS Marketplace 计费 | 以该产品文档为准 |

最常见的误会，是把第一行和第二行当成同一个东西。官方专页明确说：Managed Agents 用的 SDK 客户端**和 `bedrock-mantle` 不是同一个**，请求地址也不同（见下文）。照着 Messages API 的教程去调 Managed Agents，地址、客户端类名和鉴权方式都会对不上。

## 谁运行：服务归 AWS，工具运行环境归你

官方专页的原话是：AWS 运行并计费；你把请求发给 Amazon Bedrock，并用你的 AWS 凭证签名；**Agent 的内置工具运行在你自己的 AWS 账户里，或你自己的机器上**。

专页还列了它和其他 AWS 服务的配合方式：

- 内置工具跑在你账户里的 **Amazon Bedrock AgentCore Runtime** 上时，每个会话有自己独立的容器。
- Agent 通过 **Amazon Bedrock AgentCore Gateway** 访问 MCP 工具，网关用**你定义的 IAM 角色**控制访问。
- 想按计划定时运行 Agent，可以用 **Amazon EventBridge**。
- 具体集成步骤，官方让你看 [AWS 的 Amazon Bedrock 文档](https://docs.aws.amazon.com/bedrock/)；创建账户、建 Agent、跑会话，以及 Bedrock 版 API 和 Anthropic 自营版的差异，也都写在 AWS 文档里。

这意味着：工具容器、MCP 网关、定时规则都是你账户里的 AWS 资源，它们的权限、日志和费用跟着你的账户走。做架构评审时，不要只写“由 AWS 托管”，要把“工具在哪个账户、哪台机器上执行”单独列出来。

## 谁计费：AWS，单价以 AWS 为准

发版说明只写了“AWS 计费”（AWS bills your usage），Claude 官方页面**没有给出 Managed Agents 在 Bedrock 上的单价或计量单位**。预算和对账以 AWS 官方价格和你的 AWS 账单为准。

有一个容易照搬错的地方：Claude in Amazon Bedrock 页写了“区域端点比全球端点贵 10%”，但官方同时说明那张区域表**讲的是 Messages API**。它是否适用于 Managed Agents，Claude 官方没说，不要直接写进预算。

试点时的成功标准很简单：用一个专门的测试账户跑几次会话，确认相关费用出现在预期的 AWS 账户里，再决定扩大范围。

## 谁控制访问：AWS IAM，加上你给 Agent 的执行身份

官方专页里和权限有关的要点：

1. **请求用 AWS 凭证签名**，SDK 通过 AWS 默认凭证链找凭证。
2. 配置 SDK 时要**取消设置 `AWS_BEARER_TOKEN_BEDROCK`**，让客户端用 AWS 凭证签名，而不是用 bearer token。
3. 创建 Agent 的参数类型 `BedrockAgentCreateParams` **必须带 `execution_identity`**；它和 `model` 能填什么值，官方让你查 AWS 文档。
4. MCP 工具的访问由 AgentCore Gateway 按你定义的 IAM 角色控制。

注意：Claude in Amazon Bedrock 页列出的 `bedrock-mantle:CreateInference`、`bedrock-mantle:CallWithBearerToken` 是 **Messages API 端点**的 IAM 操作，Managed Agents 专页没有说用它们。Managed Agents 要授哪些 IAM 操作，按 AWS 文档里的服务授权说明配置，不要套用 Messages API 的策略。

## SDK 怎么设置：客户端、地址和区域

| 设置项 | Bedrock 上的 Managed Agents 怎么做 |
|---|---|
| SDK 版本 | 装最新版，和 Claude in Amazon Bedrock 同一套包（Python `anthropic[bedrock]`，TypeScript `@anthropic-ai/bedrock-sdk`），已装的要升级 |
| 区域 | `AWS_REGION` 设为 Managed Agents 支持的区域（见下） |
| 凭证 | 取消 `AWS_BEARER_TOKEN_BEDROCK`，走 AWS 默认凭证链 |
| 客户端 | Python、TypeScript 用 `AnthropicBedrock`（不是 Messages API 用的 `AnthropicBedrockMantle`） |
| 请求地址 | `https://bedrock.{region}.amazonaws.com/anthropic` |
| 命令行 | `ant` 里 `AWS_REGION` 不起作用，要设 `ANTHROPIC_BEDROCK_REGION`，再用 `beta:bedrock:*` 命令 |
| 可用资源 | 只有 agents、sessions、memory stores 三种：`client.beta.agents`、`client.beta.sessions`、`client.beta.memory_stores`（TypeScript 是 `memoryStores`） |

Python 创建客户端只需一行（官方示例）：

```python
from anthropic import AnthropicBedrock

client = AnthropicBedrock()
```

官方列出的 Managed Agents 可用区域共 14 个：`ap-northeast-1`、`ap-northeast-2`、`ap-south-1`、`ap-southeast-1`、`ap-southeast-2`、`ca-central-1`、`eu-central-1`、`eu-north-1`、`eu-west-1`、`eu-west-2`、`sa-east-1`、`us-east-1`、`us-east-2`、`us-west-2`。比 Messages API 支持的区域少，选区域时要看这张单独的清单。

## 最容易踩的坑：默认权限策略和 Claude API 不一样

这是从 Claude API 迁过来最可能“行为变了”的地方。官方专页写明：

- 在 Bedrock 上，agent toolset 和 MCP toolset 如果请求里**没写权限策略**，默认得到 `auto`；不支持 `auto` 的地方得到 `always_ask`。发送 toolset 的那次请求，响应里的 `default_config.permission_policy` 会显示实际拿到的是哪一个。
- `always_ask` 下，任何调用都要等你批准；`auto` 下，调用可能停下来等批准，也可能被拒绝。为 Claude API 写的客户端（那边 agent toolset 的调用默认不暂停）搬过来后，**要能处理确认请求**，官方说明见 [Respond to confirmation requests](https://platform.claude.com/docs/en/managed-agents/permission-policies#respond-to-confirmation-requests)。
- `auto` 下，MCP 服务器**以后新增的工具**也会被逐个评估，可能不经你批准就运行。必须由人批准的，把 toolset 的 `default_config.permission_policy` 设为 `always_ask`；读回 Agent 时，凡是 `configs` 条目显示别的策略的，也要逐条设成 `always_ask`，因为条目自己的策略优先于 toolset 的。
- 在 Amazon Bedrock 控制台里创建的 Agent，默认值以 AWS 文档为准。

## 上线前核对清单

| 检查项 | 通过标准 |
|---|---|
| 区域 | `AWS_REGION`（命令行是 `ANTHROPIC_BEDROCK_REGION`）在上面 14 个区域内 |
| 客户端与地址 | 用 `AnthropicBedrock`，请求发往 `bedrock.{region}.amazonaws.com/anthropic`，没有误用 `bedrock-mantle` 地址 |
| 凭证 | 运行环境里没有 `AWS_BEARER_TOKEN_BEDROCK`，请求用 IAM 身份签名 |
| 执行身份 | 创建 Agent 时 `execution_identity` 和 `model` 按 AWS 文档填写，创建请求成功 |
| 权限策略 | 读回 Agent，各 toolset 的 `default_config.permission_policy` 和 `configs` 条目符合你的审批要求 |
| 确认请求 | 客户端能收到并响应确认请求，会话不会一直停在等待批准 |
| 访问控制 | 未授权的 IAM 身份调用被拒绝 |
| 计费 | 试点产生的费用出现在预期的 AWS 账户 |

## 官方没写的，不要自己补

截至发版说明（2026-12-01），Claude 官方页面没有写：Managed Agents 在 Bedrock 上的单价和计量单位、它专用的 IAM 操作名、beta 期间的配额。这些以 AWS 文档和 AWS 账单为准。Bedrock 版和 Anthropic 自营版 API 的具体差异，官方也说列在 AWS 文档里，迁移前先对一遍。

**关于 OpenLux：**OpenLux 当前公开模型目录里没有 Amazon Bedrock 上的 Claude Managed Agents 条目，本文不代表 OpenLux 提供这项服务。如果你只是想用 Anthropic Messages 或 OpenAI 兼容接口调用 Claude 等模型，可以[注册 OpenLux 并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=amazon-bedrock-claude-managed-agents-iam-billing&utm_content=footer)。

## 官方一手来源

- https://platform.claude.com/docs/en/release-notes/overview#claude-managed-agents-for-amazon-bedrock
- https://platform.claude.com/docs/en/managed-agents/amazon-bedrock
- https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock

## 同专题文章

- [LangChain ChatAnthropic 怎么接入 Claude 中转 API：base_url、ANTHROPIC_API_URL、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/langchain-chatanthropic-relay-api-base-url-setup/)
- [Olmicro 2.7B 跑 64K 上下文要多少显存？](https://a37836323.github.io/openlux-api-guides/news/olmicro-2-7b-64k-context-memory/)
- [smolagents 怎么接入 OpenAI 兼容中转 API 调用 GPT、Claude 模型：OpenAIModel 的 api_base、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/smolagents-openaimodel-relay-api-base-url-setup/)
- [Hugging Face Chat UI 怎么接入 OpenAI 兼容中转 API：OPENAI_BASE_URL、Key 与模型设置（npm / Docker）](https://a37836323.github.io/openlux-api-guides/news/huggingface-chat-ui-relay-api-openai-base-url-setup/)
- [LangChain OpenAIEmbeddings 怎么接中转 API 的嵌入模型：base_url、check_embedding_ctx_length、text-embedding-3 与 dimensions 设置](https://a37836323.github.io/openlux-api-guides/news/langchain-openaiembeddings-relay-api-base-url-setup/)
- [LangChain 怎么接入 OpenAI 兼容中转 API：ChatOpenAI、init_chat_model 的 base_url、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/langchain-chatopenai-relay-api-base-url-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
