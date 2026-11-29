---
layout: default
title: "Open WebUI 图片生成怎么接中转 API：Images & Videos 添加 OpenAI 兼容连接、URL、Key 与 gpt-image 模型设置"
description: "Open WebUI 图片生成接中转 API：在 Images & Videos 打开 Image Generation，添加 OpenAI compatible 连接，填 URL（以一个 /v1 结尾）、Key、gpt-image 模型 ID 与 Access，再在对话 + 菜单打开 Image；附 401、404 Invalid URL、看不到 Image 开关等常见问题改法。"
permalink: /news/open-webui-relay-image-generation-gpt-image-setup/
date: 2026-11-30
---

> 更新日期：2026-11-30 · 一手来源：[Open WebUI 官方文档](https://docs.openwebui.com/features/chat-conversations/image-generation-and-editing/openai)

# Open WebUI 图片生成怎么接中转 API：Images & Videos 添加 OpenAI 兼容连接、URL、Key 与 gpt-image 模型设置

想让 Open WebUI 在对话里出图、改图，又不想直连 OpenAI，可以把图片生成连接指向一个兼容 OpenAI 图像接口的中转 API。做法只有三步：管理员在 **Admin Panel > Settings > Images & Videos** 打开 **Image Generation**（要改图再打开 **Image Edit**），在 **Manage Image Connections** 里新建一个 **OpenAI compatible** 连接，填 URL、Key 和图片模型 ID；然后在对话输入框的 **+** 菜单里打开 **Image** 开关再发提示词。

本文按 Open WebUI 官方文档当前版本的设置项名称来写（图片设置页叫 Images & Videos、用连接管理图片后端）。如果你的版本界面还是旧样式，先升级，或对照自己版本的文档。官方说明见 [Open WebUI：OpenAI 图片生成与编辑](https://docs.openwebui.com/features/chat-conversations/image-generation-and-editing/openai)。

聊天模型怎么接中转，是另一套设置（Admin Panel 里的普通连接），本文只讲图片生成和编辑这一块。

## 适用范围和前提

| 项目 | 要求 | 依据 |
|---|---|---|
| Open WebUI 版本 | 设置里有 Images & Videos 页和 Manage Image Connections | 官方图片生成文档 |
| 账号权限 | 管理员才能建连接；普通用户要被授权连接，并且角色有 Image Generation 权限 | 官方 Usage 文档 |
| 连接类型 | OpenAI compatible（兼容 OpenAI 图像接口的服务都用这个类型） | 官方 OpenAI 页 |
| 中转地址 | OpenLux 填 `https://api.openlux.ai/v1` | OpenLux 接入说明 |
| 图片模型 | 价格接口里 `supported_endpoint_types` 含 `image-generation` 的模型，例如 `gpt-image-2`、`gpt-image-1.5` | OpenLux 价格接口 |
| 改图模型 | 同时含 `OpenAI image edit` 的模型才适合放进支持 Edit 的连接 | OpenLux 价格接口 |

Key 在 OpenLux 控制台的「令牌」页创建：`https://www.openlux.ai/console/token`。模型名请以价格接口 `https://www.openlux.ai/api/pricing_new` 里在售的模型 ID 为准，不要自己改写。

## 第一步：打开图片生成和改图开关

1. 用管理员账号进入 **Admin Panel > Settings > Images & Videos**。
2. 打开 **Image Generation**；需要改图就同时打开 **Image Edit**。
3. 只有打开了这两个开关中的至少一个，页面才会出现 **Manage Image Connections** 和 **Default Models**。官方排错文档专门提到：看不到连接配置、只显示两个开关，就是因为开关没开。

如果你用环境变量部署，官方排错页给出的开关是 `ENABLE_IMAGE_GENERATION=true` 和 `ENABLE_IMAGE_EDIT=true`。

## 第二步：新建 OpenAI compatible 连接

在 **Manage Image Connections** 点 **+**（Add Connection），按下表填写：

| 设置项 | 填什么 | 说明 |
|---|---|---|
| Connection Type | OpenAI compatible | Azure OpenAI、LiteLLM 等兼容服务也都选这个 |
| URL | `https://api.openlux.ai/v1` | 官方示例中 OpenAI 和 LiteLLM 的 URL 都以 `/v1` 结尾 |
| API Key | OpenLux 令牌 | 在控制台令牌页复制完整的 Key |
| Model IDs | 手动填，例如 `gpt-image-2` | 官方说明：留空时，LiteLLM 这类把模型标成图像模型的服务会自动列出；否则只提供默认的 `gpt-image-2` 一个 |
| Capabilities | 只出图开 Generate；要改图再开 Edit | 后端不支持的能力打不开 |
| Advanced > Image Size | 可选 | 官方写明 GPT-Image 模型接受 `auto`、`1024x1024`、`1536x1024`、`1024x1536` |
| Advanced > API Version | 留空 | 这一项主要给 Azure 用 |
| Access | 授权给需要的用户或群组，或设为公开 | 新连接默认只有管理员能用，没授权的用户完全看不到它的模型 |

填完 URL 和 Key 后，点 URL 旁边的验证图标检查服务器，然后 **Save**。

几个容易填错的地方：

- **URL 别多写 `/v1`**。填成 `https://api.openlux.ai/v1/v1` 时，OpenLux 会返回 404 `Invalid URL`。
- **URL 别少写 `/v1`**。官方示例是以 `/v1` 结尾的写法，只填域名时路径对不上，生成会失败。
- **Model IDs 尽量手填**。服务端没有把模型标成图像模型时，留空就只会用 `gpt-image-2` 这一个模型；想提供多个，就逐个加进去。
- **别把对话类图片模型填进来**。OpenLux 价格接口里，`gemini-3.1-flash-image` 这类模型标的是 `gemini`、`openai`（对话接口），不是 `image-generation`，不适合放进 Images & Videos 的图片连接。

## 第三步：设置默认模型和模型能力

1. 回到 **Images & Videos** 页，在 **Default Models** 里选 **Default Generation Model**（以及 **Default Edit Model**）。对话和模型都没指定时，就用这里的默认值。
2. 进入 **Workspace > Models > Edit**，给要用来对话的聊天模型勾选 **Image Generation** 能力。官方说明里这项和 **Builtin Tools** 默认都是开的，被关掉过才需要重新勾。
3. 想让某个模型的每个新对话默认开图，可以在模型编辑器的 **Default Features** 里勾选 **Image Generation**。

## 第四步：在对话里出图和改图

1. 顶部模型选择器**保持选普通聊天模型**。官方把「把图片模型选成聊天模型」称为最常见的配置错误，图片模型从来不在这里选。
2. 点输入框的 **+**，打开 **Image**。有多个图片模型时，点 Image 旁边的箭头切换。
3. 输入提示词，点 Send。
4. 改图：上传图片，再描述要改的地方。前提是管理员开了 **Image Edit**、连接开了 **Edit** 能力，并且所选模型支持改图。

官方文档说明，出图有两种模式，在对话的 **Advanced Params**、个人 **Settings > General**、模型编辑器或管理员 **Model Defaults** 里都能设 Function Calling，都没设时默认是 Native：

| 模式 | 怎么出图 | 要注意 |
|---|---|---|
| Native（默认） | 聊天模型自己调用 `generate_image` 工具 | 工具调用能力弱的模型可能一直不调用，先换更强的聊天模型 |
| Legacy | 打开 Image 后，每条消息都直接发给图片模型 | 先由任务模型改写提示词，可在图片设置的 Legacy 下关掉 Image Prompt Generation |

## 先验证地址和 Key，再排查 Open WebUI

在 Open WebUI 里排查之前，先单独确认中转地址和 Key 是对的。下面这条请求能列出模型，就说明地址和 Key 都没问题：

```bash
curl https://api.openlux.ai/v1/models \
  -H "Authorization: Bearer 你的OpenLux令牌"
```

返回 401 说明 Key 写错或没带上；能列出模型但里面找不到你填的模型 ID，就去价格接口核对名字。这一步通过以后，再回 Open WebUI 点验证图标、发一条测试提示词。

## 常见报错和对应改法

| 现象 | 原因 | 改法 |
|---|---|---|
| **+** 菜单里没有 Image | 全局 Image Generation 没开、当前聊天模型没开该能力，或角色缺权限 | 按第一步、第三步逐项打开；管理员不受权限限制 |
| Image 开关在，但生成失败 | URL 或 Key 不对 | 打开连接核对 URL 和 Key，点验证图标；用上面的 curl 单独验证 |
| 404 `Invalid URL` | URL 多写了一个 `/v1` | URL 只保留一个 `/v1`：`https://api.openlux.ai/v1` |
| 401 | Key 错或没带上 | 到令牌页重新复制完整的 Key，填进连接的 API Key |
| 普通用户看不到图片模型 | 连接的 Access 没授权给他 | 在连接里授权用户或群组，或设为公开 |
| 只能用 `gpt-image-2` 一个模型 | Model IDs 留空 | 在 Model IDs 里手动加 `gpt-image-1.5` 等模型 |
| 保存连接时报 `URL is required` | URL 没填 | 填上 URL 再保存 |
| 报 `Invalid JSON format for Parameters` 或 `Headers must be a valid JSON object` | Additional Parameters 或 Headers 不是合法 JSON | 改正或清空这两项 |
| 打开 Image 后模型只回文字、不出图 | Native 模式下聊天模型没调用工具 | 换工具调用能力更强的聊天模型，或改用 Legacy 模式 |
| 消息里显示 Image unavailable 虚线框 | 浏览器从保存的地址加载不到图片，常见是文件已被删除 | 删掉的文件不能恢复；多副本部署要确认 `/app/backend/data` 在各副本间共享 |

官方完整排错清单见 [Open WebUI 图片生成排错](https://docs.openwebui.com/troubleshooting/image-generation)，对话里怎么用见 [Open WebUI 图片生成使用说明](https://docs.openwebui.com/features/chat-conversations/image-generation-and-editing/usage)。

## 小结

Open WebUI 接中转出图，关键是四处都要对：Images & Videos 的开关、OpenAI compatible 连接（URL 以一个 `/v1` 结尾、Key、手填 Model IDs、Access 授权）、聊天模型的 Image Generation 能力、对话里的 Image 开关。图片模型名以 OpenLux 价格接口里标了 `image-generation` 的为准，改图选同时标了 `OpenAI image edit` 的模型；具体价格以官网价格页为准。

还没有 OpenLux 账号，可以先[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=open-webui-relay-image-generation-gpt-image-setup&utm_content=footer)，再到令牌页创建 Key。

## 同专题文章

- [n8n 知识库（RAG）怎么接中转 API 的嵌入模型：Embeddings OpenAI 节点、Base URL、text-embedding-3 与 Dimensions 设置](https://a37836323.github.io/openlux-api-guides/news/n8n-relay-embeddings-openai-vector-store-setup/)
- [Cherry Studio 知识库怎么接中转 API 的嵌入模型：添加 text-embedding-3、选嵌入模型与重建知识库，资料一直处理中怎么办](https://a37836323.github.io/openlux-api-guides/news/cherry-studio-relay-embedding-knowledge-base-setup/)
- [Dify 知识库怎么接中转 API 的嵌入模型：OpenAI-API-compatible 添加 Text Embedding、API Base URL 与 text-embedding-3 设置](https://a37836323.github.io/openlux-api-guides/news/dify-relay-embedding-knowledge-base-setup/)
- [Continue 接中转 API 后 Tab 自动补全不出来、补得乱或很慢怎么办：autocomplete 角色、FIM 模型与开关逐项排查](https://a37836323.github.io/openlux-api-guides/news/continue-relay-tab-autocomplete-not-working-fix/)
- [Open WebUI 知识库接中转 API 的嵌入模型：RAG_OPENAI_API_BASE_URL、Key 与 text-embedding-3 设置，报 'NoneType' object has no attribute 'encode' 或 429 怎么办](https://a37836323.github.io/openlux-api-guides/news/open-webui-relay-embedding-knowledge-base-rag-setup/)
- [Cherry Studio 智能体接中转 API 选不到模型、提示必须启用 API 网关或一直等待怎么办：Anthropic 端点、运行模式与 API 网关逐项排查](https://a37836323.github.io/openlux-api-guides/news/cherry-studio-agent-relay-anthropic-endpoint-api-gateway-fix/)

[查看「客户端接入：Cline、Codex CLI、Cherry Studio、n8n 等」全部文章](https://a37836323.github.io/openlux-api-guides/topics/clients/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
