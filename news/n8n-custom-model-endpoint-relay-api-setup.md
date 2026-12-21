---
layout: default
title: "n8n 的 Custom Model Endpoint 怎么接入 OpenAI 兼容中转 API：Base URL、Bearer Token 与模型设置，报 404、拉不到模型列表怎么办"
description: "n8n 新的 Custom Model Endpoint 凭据和 Custom Endpoint Chat Model 节点接 OpenAI 兼容中转 API：Base URL 带 /v1、选 Bearer Token、按 ID 填模型、Chat Completions 与 Responses 怎么选，以及 404、拉不到模型列表、401 的改法。"
permalink: /news/n8n-custom-model-endpoint-relay-api-setup/
date: 2026-12-22
---

> 更新日期：2026-12-22 · 一手来源：[n8n Docs](https://docs.n8n.io/integrations/builtin/credentials/custommodelendpoint/)

# n8n 的 Custom Model Endpoint 怎么接入 OpenAI 兼容中转 API：Base URL、Bearer Token 与模型设置，报 404、拉不到模型列表怎么办

直接回答：在 n8n 里新建一个 **Custom Model Endpoint** 凭据，**Base URL** 填 `https://api.openlux.ai/v1`（带一次 `/v1`），**Authentication** 选 **Bearer Token**，**API Key** 填 OpenLux 令牌；然后给 AI Agent 挂 **Custom Endpoint Chat Model** 子节点（单次调用就用 **Custom Model Endpoint** 节点），选这个凭据，**Model** 按 ID 填价格页里的模型名，**API Format** 先用默认的 **Chat Completions**。

这是 n8n 新加的“任意 OpenAI 兼容端点”专用凭据和节点，和旧写法“OpenAI 凭据改 Base URL”不是一回事。旧写法见本站的 [n8n 接入 OpenAI 兼容中转 API](https://a37836323.github.io/openlux-api-guides/news/n8n-relay-api-openai-compatible-setup/)；官方文档没有要求旧工作流迁移。

## 适用版本与依据

本文的字段名、默认值和报错原文都来自 n8n 官方文档，界面以你安装的版本为准：

- 凭据说明：[Custom Model Endpoint credentials](https://docs.n8n.io/integrations/builtin/credentials/custommodelendpoint/)
- 给 AI Agent 用的子节点：[Custom Endpoint Chat Model](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.lmchatcustomendpoint/)
- 单次调用的节点：[Custom Model Endpoint](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain.custommodelendpoint/)

官方文档写的最低版本如下，版本不够时在节点列表里搜不到它们：

| 组件 | 最低版本（官方文档） | 用途 |
|---|---|---|
| Custom Model Endpoint 凭据 | n8n 2.47.0 / 3.1.0 | 存地址、鉴权方式和每次都要带的请求头 |
| Custom Endpoint Chat Model 子节点 | n8n 2.50.0 / 3.4.0 | 给 AI Agent 当模型，支持流式输出 |
| Custom Model Endpoint 节点 | n8n 3.5.0（2.x 没有） | 工作流里单次发提示词，不流式 |
| 该节点的 API Format / Responses | n8n 3.6.0 | 改走 `/responses` |

前提：已在 OpenLux 控制台「令牌」页（`https://www.openlux.ai/console/token`）创建好 Key。

## 第一步：新建 Custom Model Endpoint 凭据

在 n8n 的 Credentials 里新建，类型选 **Custom Model Endpoint**，按下表填写：

| 字段 | 填什么 | 说明 |
|---|---|---|
| Base URL | `https://api.openlux.ai/v1` | 官方要求填到版本段为止，节点自己在后面拼 `/chat/completions`、`/responses`、`/models` |
| Authentication | Bearer Token | n8n 会发 `Authorization: Bearer` 请求头，OpenLux 的 OpenAI 兼容接口就用这个头 |
| API Key | OpenLux 令牌 | 不要带 `Bearer ` 前缀 |
| Gateway Headers | 留空 | 只在网关要求每次都带固定请求头时才填 |

不要选 **API Key in Header**：官方说明这种方式不发 `Authorization` 头，而 OpenLux 的 OpenAI 兼容接口按 `Authorization: Bearer` 鉴权，这样会鉴权失败（401）。**Basic Auth**、**OAuth2 Client Credentials**、**None** 也都不适用。

官方建议按网关给凭据起名，例如 `OpenLux`，因为节点上只显示凭据名、不显示地址，别人看工作流时才知道请求发去了哪里。

## 第二步：在节点里选模型和 API Format

**给 AI Agent 用**：在 AI Agent 的 Chat Model 位置挂 **Custom Endpoint Chat Model**，Authentication 里选刚建的凭据。

**单次调用**：添加 **Custom Model Endpoint** 节点（官方说明它只做“给模型发消息”这一件事，没有 Operation 可选），选同一个凭据，在 **Messages** 里填 System / User 消息。

**Model** 两种填法：

- **By ID**（默认）：直接填模型 ID。只用 OpenLux 价格页在售的 ID，大小写、点和连字符都要一致。
- **From List**：节点请求 `GET {Base URL}/models`，从网关返回的列表里选。OpenLux 的模型列表在 `/v1/models`，所以 Base URL 带了 `/v1` 才拉得到。

**API Format** 选哪个，看模型在价格页标的接口（价格接口里的 `supported_endpoint_types`）。下表是 2026-12-22 查到的情况：

| 模型 ID（示例） | 价格页标注的 OpenAI 协议接口 | API Format |
|---|---|---|
| `gpt-6.3-astra` | Chat Completions、Responses | 两种都可以选 |
| `claude-opus-5-5`、`claude-sonnet-5-5` | Chat Completions | Chat Completions |
| `gemini-4-carbon` | Chat Completions | Chat Completions |
| `qwen4-max` | 只有 Chat Completions | Chat Completions |

官方文档还写了两点：OpenAI 内置工具（如网页搜索）在两种格式下都不可用；自己写在 **Extra Body** 里的工具定义要按所选格式的结构写，Chat Completions 的函数信息放在嵌套的 `function` 对象里，Responses 是平铺结构。

## 第三步：按需调整的几个选项

- **Send n8n Context Headers**：默认开，每次请求都会带 `x-n8n-workflow-id`、`x-n8n-workflow-name`、`x-n8n-execution-id`。不想把工作流名发给网关就关掉。
- **Maximum Number of Tokens**：在 Custom Endpoint Chat Model 里，n8n 对推理模型发 `max_completion_tokens`，其他模型发 `max_tokens`；Custom Model Endpoint 节点则把 **Max Completion Tokens** 和 **Maximum Number of Tokens** 分成两个选项，网关只认其中一个时选对应那个。
- **Max Retries**（Custom Endpoint Chat Model）：遇到超时、限流或网关报错（408、429、5xx）时会自动重试，日志里同一请求出现多次时先考虑这一点。
- **Timeout**：单位是毫秒，长回答被提前中断时调大。

## 怎么验证配置成功

1. 先在终端用同一个 Key 列模型（先把令牌放进环境变量 `OPENLUX_API_KEY`）：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $OPENLUX_API_KEY"
```

返回模型列表，说明地址和 Key 都对；返回 401 先查 Key。

2. 回到 n8n，把 Model 切到 **From List**，能列出模型说明凭据的 Base URL 和鉴权都对。
3. 用 Custom Model Endpoint 节点发一句简单的 User 消息。成功时输出里 `text` 是模型的回答，Chat Completions 下还会有 `finishReason`；`response` 字段是网关返回的完整原文，排错时看它。

## 常见报错与改法

| 现象（报错原文） | 原因 | 改法 |
|---|---|---|
| 404 Not Found | Base URL 少了 `/v1`，请求发到了 `https://api.openlux.ai/chat/completions` | 改成 `https://api.openlux.ai/v1` |
| 404，报错里是 `Invalid URL`，路径出现 `/v1/v1` | Base URL 多写了一个 `/v1` | 只保留一个 `/v1` |
| 只有选 Responses 时报错（官方列出的是 404 或 `The gateway did not answer with a response`） | 网关没提供 `/responses`，或这个模型在价格页没标 Responses | API Format 改回 Chat Completions |
| 401，`Invalid token` | Key 填错，或鉴权方式选成了 API Key in Header | 选 Bearer Token，重新粘贴令牌 |
| `This gateway does not publish a model list` | Base URL 路径不对，拉不到 `/v1/models` | 先按上面核对 Base URL；仍不行就把 Model 切回 By ID 手填 |
| `The credential has no usable Base URL` | Base URL 为空，或不是完整的 `https://` 地址 | 填完整地址 |
| `Node does not have any credentials set` | 节点没选凭据 | 选 Custom Model Endpoint 凭据，或已有的 OpenAI 凭据 |
| 网关不认模型名 | ID 拼错、带了别家网关的前缀（如 `openai/`），或该模型不在售 | 按 OpenLux 价格页复制准确 ID |
| `This node has no message to send` | Messages 每一行的 Content 都是空的 | 至少填一条有内容的消息 |
| 工具调用报错 | 网关后面的模型不支持工具调用，返回的是它自己的报错 | 换支持工具调用的模型，或去掉工具定义 |

官方特别提醒：**HTTP Request 节点不能复用 Custom Model Endpoint 凭据**，这个凭据被其他节点使用时不会发任何鉴权信息。要用 HTTP Request 调其他接口，得另建一个凭据。

## 从 OpenAI 节点迁过来要改什么

如果你现在用的是 OpenAI 凭据加 Base URL 改写，官方给的迁移方法是只换节点、凭据可以晚点再换：Custom Endpoint Chat Model 和 Custom Model Endpoint 都接受已有的 OpenAI 凭据。需要的话再新建 Custom Model Endpoint 凭据，Base URL 填和原来一样的地址；原凭据里的 **Add Custom Header** 挪到 **Gateway Headers**。官方列出的必须新建凭据的情况是：Key 要放在自定义名字的请求头里且不能带 `Authorization`、要用 OAuth2、要带多个固定请求头、要用 Basic Auth 或不鉴权。接 OpenLux 用 Bearer Token，一般用不到这几种，继续用已有的 OpenAI 凭据也可以。

## 注册与获取 Key

还没有账号可以先[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=n8n-custom-model-endpoint-relay-api-setup&utm_content=footer)，在控制台「令牌」页创建 Key，再按上面的步骤填进 n8n。

## 同专题文章

- [LobeHub 知识库怎么接中转 API 的嵌入模型：DEFAULT_FILES_CONFIG、OPENAI_PROXY_URL 与 text-embedding-3 设置](https://a37836323.github.io/openlux-api-guides/news/lobehub-relay-embedding-knowledge-base-setup/)
- [Open WebUI 图片生成怎么接中转 API：Images & Videos 添加 OpenAI 兼容连接、URL、Key 与 gpt-image 模型设置](https://a37836323.github.io/openlux-api-guides/news/open-webui-relay-image-generation-gpt-image-setup/)
- [n8n 知识库（RAG）怎么接中转 API 的嵌入模型：Embeddings OpenAI 节点、Base URL、text-embedding-3 与 Dimensions 设置](https://a37836323.github.io/openlux-api-guides/news/n8n-relay-embeddings-openai-vector-store-setup/)
- [Cherry Studio 知识库怎么接中转 API 的嵌入模型：添加 text-embedding-3、选嵌入模型与重建知识库，资料一直处理中怎么办](https://a37836323.github.io/openlux-api-guides/news/cherry-studio-relay-embedding-knowledge-base-setup/)
- [Dify 知识库怎么接中转 API 的嵌入模型：OpenAI-API-compatible 添加 Text Embedding、API Base URL 与 text-embedding-3 设置](https://a37836323.github.io/openlux-api-guides/news/dify-relay-embedding-knowledge-base-setup/)
- [Continue 接中转 API 后 Tab 自动补全不出来、补得乱或很慢怎么办：autocomplete 角色、FIM 模型与开关逐项排查](https://a37836323.github.io/openlux-api-guides/news/continue-relay-tab-autocomplete-not-working-fix/)

[查看「客户端接入：Cline、Codex CLI、Cherry Studio、n8n 等」全部文章](https://a37836323.github.io/openlux-api-guides/topics/clients/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
