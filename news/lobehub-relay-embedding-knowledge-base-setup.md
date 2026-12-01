---
layout: default
title: "LobeHub 知识库怎么接中转 API 的嵌入模型：DEFAULT_FILES_CONFIG、OPENAI_PROXY_URL 与 text-embedding-3 设置"
description: "自部署 LobeHub 知识库怎么把向量化改走 OpenAI 兼容中转 API：OPENAI_PROXY_URL 或 AI 服务商代理地址填 /v1，DEFAULT_FILES_CONFIG 与「文件与知识库向量化」指定 text-embedding-3 模型，附取值顺序、验证命令和 401、404、模型不存在等报错处理。"
permalink: /news/lobehub-relay-embedding-knowledge-base-setup/
date: 2026-12-02
---

> 更新日期：2026-12-02 · 一手来源：[LobeHub 官方文档](https://lobehub.com/zh/docs/self-hosting/advanced/knowledge-base)

# LobeHub 知识库怎么接中转 API 的嵌入模型：DEFAULT_FILES_CONFIG、OPENAI_PROXY_URL 与 text-embedding-3 设置

自部署的 LobeHub 要把知识库的向量化（Embedding）改走中转 API，需要做两件事：一是让 **OpenAI 服务商**的请求发到中转地址，可以在「AI 服务商 → OpenAI」里填代理地址，也可以用环境变量 `OPENAI_API_KEY` + `OPENAI_PROXY_URL`；二是指定嵌入模型，用环境变量 `DEFAULT_FILES_CONFIG=embedding_model=openai/text-embedding-3-small`，或者在 **设置 → 服务模型 → 文件与知识库向量化** 里选。接 OpenLux 时代理地址填 `https://api.openlux.ai/v1`，模型用价格接口里在售的 `text-embedding-3-small` 或 `text-embedding-3-large`。

本文依据 LobeHub 官方文档 [知识库 / 文件上传](https://lobehub.com/zh/docs/self-hosting/advanced/knowledge-base)、[模型服务商环境变量](https://lobehub.com/zh/docs/self-hosting/environment-variables/model-provider)，以及官方仓库 `lobehub/lobehub` v2.3.6 的源码整理。对话模型怎么接中转，见本站的 LobeHub 接入篇，这里只讲知识库。

## 适用版本和前提

- **自部署、服务端数据库版**：官方文档写明知识库依赖 PostgreSQL + PGVector（存结构化数据和向量索引）、S3 兼容对象存储（存原始文件）和 OpenAI Embedding（把文本转成向量）。这三样没配好，知识库本身就用不了，和中转无关。
- **版本**：下面的设置项名称和代码行为以 2026-11-24 发布的 v2.3.6 为准，旧版本界面可能不同。本文只讲自部署，不涉及 LobeHub Cloud。
- **中转 Key**：在 OpenLux 控制台「令牌」页（`https://www.openlux.ai/console/token`）创建。
- **模型 ID**：OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里，`text-embedding-3-small`、`text-embedding-3-large`、`text-embedding-ada-002` 的接口类型都是 `Embedding`。下面会说明为什么不要选 `text-embedding-ada-002`。

## 知识库向量化用哪个模型、走哪个地址

先弄清 LobeHub 的取值顺序，排错时就知道该改哪一处。以下按 v2.3.6 源码整理（`apps/server/src/services/knowledgeBase/fileEmbeddingModel.ts`、`apps/server/src/modules/ModelRuntime/index.ts`）：

| 要决定的事 | 优先用 | 其次 | 最后 |
|---|---|---|---|
| 用哪个嵌入模型（个人空间） | 设置 → 服务模型 → 文件与知识库向量化里选的模型 | 环境变量 `DEFAULT_FILES_CONFIG` | 内置默认 `openai/text-embedding-3-small` |
| 用哪个嵌入模型（团队空间） | 环境变量 `DEFAULT_FILES_CONFIG` | 内置默认 `openai/text-embedding-3-small` | — |
| OpenAI 服务商的 Key | 「AI 服务商 → OpenAI」里填的 API Key | 环境变量 `OPENAI_API_KEY` | — |
| OpenAI 服务商的请求地址 | 「AI 服务商 → OpenAI」里填的代理地址 | 环境变量 `OPENAI_PROXY_URL` | 官方默认 `https://api.openai.com/v1` |

设置页的中文说明也写了这条规则：「个人空间优先使用此处选择的模型。『系统推荐』使用 DEFAULT_FILES_CONFIG 中的模型，未配置时使用内置默认模型」；「团队空间使用部署默认模型进行文件向量化和知识库检索」。

所以最常见的坑是：环境变量已经改成中转，但某个用户在界面里给 OpenAI 服务商填过别的代理地址，他上传的文件就会按界面里的地址向量化。

## 第一步：让 OpenAI 服务商走中转地址

两种方式选一种。

**方式 A：环境变量（整个部署统一生效）**。官方环境变量文档写明 `OPENAI_PROXY_URL` 用来覆盖 OpenAI 的默认请求基础地址 `https://api.openai.com/v1`，所以中转地址也要写到 `/v1` 这一层：

```bash
OPENAI_API_KEY=你的OpenLux Key
OPENAI_PROXY_URL=https://api.openlux.ai/v1
```

环境变量在服务启动时读取，改完后要重启 LobeHub 容器。Key 不要提交到公开仓库。

**方式 B：界面设置（只影响当前用户）**。打开 **应用设置 → AI 服务商 → OpenAI**，填 API Key，在 **代理地址** 填 `https://api.openlux.ai/v1`，点 **检查** 测试连接。

## 第二步：指定嵌入模型

**部署默认模型**用 `DEFAULT_FILES_CONFIG`。官方文档给的格式是 `embedding_model=<服务商>/<模型>`，支持的服务商写的是 zhipu、github、openai、bedrock、ollama。接中转时服务商写 `openai`：

```bash
DEFAULT_FILES_CONFIG=embedding_model=openai/text-embedding-3-small
```

想用大模型就把模型换成 `text-embedding-3-large`。不配这个变量时，LobeHub 默认就是 `openai/text-embedding-3-small`；只要第一步配好了，不写也能用。

**个人空间单独换模型**：打开 **设置 → 服务模型 → 文件与知识库向量化**，选 OpenAI 下的嵌入模型。v2.3.6 内置的 OpenAI 服务商列有 Text Embedding 3 Large 和 Text Embedding 3 Small 两个嵌入模型。

**为什么不要用 `text-embedding-ada-002`**：v2.3.6 源码里，文件向量化请求固定带 `dimensions: 1024`；而 OpenAI 官方 [Embeddings API 参考](https://developers.openai.com/api/reference/resources/embeddings/methods/create) 写明 `dimensions` 参数「Only supported in text-embedding-3 and later models」。所以请选 text-embedding-3 系列。

## 第三步：验证地址、Key 和模型

先在终端单独验证，排除 LobeHub 设置的干扰。`/v1/models` 能列出模型，说明地址和 Key 都对：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer 你的Key"
```

再按 OpenAI 官方接口格式发一条最小的嵌入请求，参数和 LobeHub 发的一样带上 `dimensions`：

```bash
curl https://api.openlux.ai/v1/embeddings \
  -H "Authorization: Bearer 你的Key" \
  -H "Content-Type: application/json" \
  -d '{"model":"text-embedding-3-small","input":"测试","dimensions":1024}'
```

成功的标准：返回里 `data[0].embedding` 是一串数字，长度是 1024。

最后回到 LobeHub：新建一个知识库，上传一份小的文本文件，等它向量化完成，再在对话里关联这个知识库，问一个只有文件里才有答案的问题。能引用到文件内容，就算接通了。

## 常见报错和处理

| 现象 | 可能原因 | 处理 |
|---|---|---|
| 文件向量化失败，日志里是 401 `Invalid token` | Key 填错、复制不完整，或界面里 OpenAI 服务商填的是另一个 Key | 用上面的 curl 单独验证 Key；记得界面里填的 Key 优先于 `OPENAI_API_KEY` |
| 配了中转，向量化却仍用官方地址或旧 Key | 环境变量没生效（没重启），或用户在界面里填了别的代理地址 | 重启容器；检查该用户「AI 服务商 → OpenAI」的代理地址 |
| 返回 404 或内容为空 | 代理地址少了 `/v1` | 官方文档提醒：返回空消息时，试试加上 `/v1` 再重试；填 `https://api.openlux.ai/v1` |
| 提示模型不存在 | 模型 ID 写错，或用了显示名 | 只用 `text-embedding-3-small`、`text-embedding-3-large` 这样的 ID |
| 照抄 `.env.example` 后提示模型不存在 | 官方 `.env.example` 的示例写的是 `embedding-text-3-small`，词序和真实 ID 不同 | 改成 `text-embedding-3-small` |
| 选 `text-embedding-ada-002` 后向量化可能失败 | LobeHub 固定发 `dimensions`，这个参数只有 text-embedding-3 及之后的模型支持 | 换成 text-embedding-3 系列 |
| 报 `Invalid environment variable format` | `DEFAULT_FILES_CONFIG` 少了 `openai/` 前缀，或写成了 `key=value` 以外的格式 | 按 `embedding_model=openai/text-embedding-3-small` 的格式写 |
| 换了嵌入模型后，旧文件检索不准 | 旧文件还是旧模型的向量 | 设置页原文：「切换后，只有之后向量化的文件使用新模型……如需改用新模型，请删除后重新上传」 |
| 团队空间里改个人设置没用 | 团队空间固定用部署默认模型 | 改 `DEFAULT_FILES_CONFIG` 后重启 |

另外，单个文本块过长或一次请求太多也会被嵌入接口拒绝，OpenAI 官方限制是单条不超过 8192 token、数组最多 2048 条、单请求合计不超过 30 万 token。LobeHub 有 `EMBEDDING_BATCH_SIZE`（默认 50）控制每批条数，官方 `.env.example` 里有说明。

## 参考资料

- LobeHub 官方文档：[知识库 / 文件上传](https://lobehub.com/zh/docs/self-hosting/advanced/knowledge-base)（核心组件、自定义 Embedding、`DEFAULT_FILES_CONFIG`）
- LobeHub 官方文档：[模型服务商环境变量](https://lobehub.com/zh/docs/self-hosting/environment-variables/model-provider)（`OPENAI_API_KEY`、`OPENAI_PROXY_URL` 与 `/v1` 说明）
- LobeHub 官方仓库 v2.3.6：[文件向量化任务源码](https://github.com/lobehub/lobehub/blob/v2.3.6/apps/server/src/routers/async/file.ts)、[嵌入模型取值逻辑](https://github.com/lobehub/lobehub/blob/v2.3.6/apps/server/src/services/knowledgeBase/fileEmbeddingModel.ts)、[.env.example](https://github.com/lobehub/lobehub/blob/v2.3.6/.env.example)
- OpenAI 官方：[Embeddings API 参考](https://developers.openai.com/api/reference/resources/embeddings/methods/create)（`dimensions`、`input` 限制）

还没有 Key 的话，可以先[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=lobehub-relay-embedding-knowledge-base-setup&utm_content=footer)，在「令牌」页创建 Key 后按上面的步骤配置 LobeHub 知识库。

## 同专题文章

- [Open WebUI 图片生成怎么接中转 API：Images & Videos 添加 OpenAI 兼容连接、URL、Key 与 gpt-image 模型设置](https://a37836323.github.io/openlux-api-guides/news/open-webui-relay-image-generation-gpt-image-setup/)
- [n8n 知识库（RAG）怎么接中转 API 的嵌入模型：Embeddings OpenAI 节点、Base URL、text-embedding-3 与 Dimensions 设置](https://a37836323.github.io/openlux-api-guides/news/n8n-relay-embeddings-openai-vector-store-setup/)
- [Cherry Studio 知识库怎么接中转 API 的嵌入模型：添加 text-embedding-3、选嵌入模型与重建知识库，资料一直处理中怎么办](https://a37836323.github.io/openlux-api-guides/news/cherry-studio-relay-embedding-knowledge-base-setup/)
- [Dify 知识库怎么接中转 API 的嵌入模型：OpenAI-API-compatible 添加 Text Embedding、API Base URL 与 text-embedding-3 设置](https://a37836323.github.io/openlux-api-guides/news/dify-relay-embedding-knowledge-base-setup/)
- [Continue 接中转 API 后 Tab 自动补全不出来、补得乱或很慢怎么办：autocomplete 角色、FIM 模型与开关逐项排查](https://a37836323.github.io/openlux-api-guides/news/continue-relay-tab-autocomplete-not-working-fix/)
- [Open WebUI 知识库接中转 API 的嵌入模型：RAG_OPENAI_API_BASE_URL、Key 与 text-embedding-3 设置，报 'NoneType' object has no attribute 'encode' 或 429 怎么办](https://a37836323.github.io/openlux-api-guides/news/open-webui-relay-embedding-knowledge-base-rag-setup/)

[查看「客户端接入：Cline、Codex CLI、Cherry Studio、n8n 等」全部文章](https://a37836323.github.io/openlux-api-guides/topics/clients/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
