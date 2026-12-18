---
layout: default
title: "Gemini API 上传视频、PDF 后引用失败或读不到文件怎么办：PROCESSING 没变 ACTIVE、FAILED、48 小时自动删除与 2 GB 上限"
description: "Gemini API 用 Files API 上传视频、音频、PDF 后引用失败或模型读不到文件：按官方文档排查文件还在 PROCESSING 没变 ACTIVE、处理失败 FAILED、上传超过 48 小时被自动删除、单文件 2 GB 与项目 20 GB 上限，以及内联数据、GCS 注册、外部 URL 三种替代方式的上限。"
permalink: /news/gemini-api-files-processing-active-48h-fix/
date: 2026-12-13
---

> 更新日期：2026-12-13 · 一手来源：[Google AI for Developers：Gemini API Files API 文档](https://ai.google.dev/gemini-api/docs/files)

# Gemini API 上传视频、PDF 后引用失败或读不到文件怎么办：PROCESSING 没变 ACTIVE、FAILED、48 小时自动删除与 2 GB 上限

用 Gemini 的 Files API 上传视频、音频或 PDF，拿到 `uri` 马上放进请求，结果报错、或者模型说看不到文件，最常见的原因有四个：**文件还在 `PROCESSING`，没等到 `ACTIVE` 就引用了**；文件处理失败变成 `FAILED`；文件**上传超过 48 小时已被自动删除**；或者文件、项目存储**超出大小上限**。本文按 Google 官方 [Files API 文档](https://ai.google.dev/gemini-api/docs/files)、[文件输入方式](https://ai.google.dev/gemini-api/docs/file-input-methods)和[文档处理](https://ai.google.dev/gemini-api/docs/document-processing)说明，给出逐项排查和改法。

适用范围：直接调用 Gemini API（`generateContent` 或 Interactions），通过 Files API 上传本地文件再引用的场景。图片、音频、视频、PDF 的上传流程相同。

## 先对照：四种情况的表现和改法

| 情况 | 官方依据 | 怎么确认 | 怎么改 |
|---|---|---|---|
| 文件还在处理中 | 上传后文件先是 `PROCESSING`，要等变成 `ACTIVE` 再在请求里引用 | `files.get` 返回的 `state` 是 `PROCESSING` | 轮询 `files.get`，等到 `ACTIVE` 再发请求 |
| 处理失败 | 官方示例把 `FAILED` 当作处理失败直接报错退出 | `state` 是 `FAILED` | 检查文件格式和 MIME 类型后重新上传 |
| 超过 48 小时 | 上传的文件保存 48 小时，之后自动删除 | 记录的上传时间已超过 48 小时 | 重新上传；长期复用改用 GCS 注册方式 |
| 超出大小上限 | 单个文件最大 2 GB，每个项目最多存 20 GB | 看文件大小，用 `files.list` 统计已存文件 | 压缩或切分文件；删除不用的旧文件 |

## 第一种：没等 PROCESSING 变成 ACTIVE 就引用

官方文档处理页写得很明确：用 Files API 上传的文件，**最初处于 `PROCESSING` 状态，要等状态变成 `ACTIVE` 之后，才能在模型请求里引用它**。视频、长 PDF 处理时间更长，上传接口返回成功不等于文件已经可用。

官方视频和文档示例都用同一种写法：上传后循环调用 `files.get`，状态还是 `PROCESSING` 就等几秒再查。Python 示例的核心是：

```python
myfile = client.files.upload(file="path/to/sample.mp4")
while myfile.state.name == "PROCESSING":
    time.sleep(5)
    myfile = client.files.get(name=myfile.name)
if myfile.state.name != "ACTIVE":
    raise Exception(f"File processing failed: {myfile.state.name}")
```

用 REST 时，对上传返回的文件名（形如 `files/xxxx`）发 GET 请求，读返回 JSON 里的 `state` 字段：

```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/${file_name}" \
  -H "x-goog-api-key: $GEMINI_API_KEY" | jq -r ".state"
```

改法要点：

1. 上传和发请求之间一定要加状态检查，不要只靠固定 `sleep`，文件越大要等越久。
2. 轮询要设上限（比如最多等几分钟），避免文件一直卡住时程序永远不退出。
3. 批量任务里，把「上传完成」和「`ACTIVE` 可用」分成两步记录，失败重试时只重跑没变成 `ACTIVE` 的文件。

## 第二种：状态变成 FAILED

官方示例里，状态既不是 `PROCESSING` 也不是 `ACTIVE`（比如 `FAILED`）时直接抛出「File processing failed」，说明这类文件不能再用于请求，要重新上传。重新上传前先检查两件事：

- **MIME 类型**：官方最佳实践要求「始终为文件数据提供正确的 MIME 类型」。用 JavaScript、Java 等 SDK 上传时，示例都显式传了 `mimeType`（如 `video/mp4`、`audio/mpeg`、`application/pdf`），扩展名和实际编码不一致时容易出问题。
- **文件类型是否受支持**：官方文件输入方式页（外部 URL 一节）列出了支持的文本、PDF、图片、音频、视频类型（视频如 `video/mp4`、`video/quicktime`、`video/webm` 等），同时说明这份列表只是初步参考，实际支持范围会因模型和分词器版本不同而变化，不受支持的类型会返回错误。

如果同一个文件反复变成 `FAILED`，先换成常见格式（如 MP4、标准 PDF）再试。

## 第三种：文件超过 48 小时被自动删除

Files API 上传的文件**只保存 48 小时**，之后自动删除；官方限制一节也写明 File API 上传是临时的，48 小时后过期。常见出错场景是：把 `uri` 存进数据库，隔天甚至几天后再拿来用。

另外，官方说明上传的文件**不能下载回来**（只有模型生成的文件，如视频，可以用 `files.download` 下载），所以不能把 Files API 当存储用，原文件要自己保留。

改法：

1. 保存 `uri` 时同时记下上传时间，超过 48 小时就重新上传，不要直接复用旧 `uri`。
2. 需要长期反复使用的大文件，官方给的另一个办法是 **GCS URI 注册**：文件已在 Google Cloud Storage 时，用 `files.register_files` 注册，单个文件同样最大 2 GB，没有总存储上限，一次注册最长可以访问 30 天。官方示例用的是 OAuth 凭据（服务账号或 gcloud 访问令牌），不是只用 API Key。
3. 用完的文件可以调用 `files.delete` 主动删除。

## 第四种：超过大小上限，或者其实不需要 Files API

官方给出的各输入方式上限如下（官方注明实际上限还会因文件类型、模型或分词器不同而变化）：

| 输入方式 | 适合场景 | 单文件上限 | 保存时长 |
|---|---|---|---|
| 内联数据（base64） | 快速测试、小文件 | 每个请求 100 MB（PDF 为 50 MB） | 不保存，每次随请求发送 |
| Files API 上传 | 大文件、多次使用 | 每个文件 2 GB，每个项目最多 20 GB | 48 小时 |
| GCS URI 注册 | 已在 GCS 的大文件 | 每个文件 2 GB，无总存储上限 | 一次注册最长 30 天 |
| 外部 HTTPS / 签名 URL | 已在线托管的数据 | 每个文件 15 MB | 不保存，每次请求时抓取 |

按这张表排查：

- **单个文件超过 2 GB**：Files API 收不了，要压缩或切分。
- **项目已存满 20 GB**：用 `files.list` 列出已上传文件，删掉不再需要的再上传。
- **请求总大小超过 100 MB（PDF 超过 50 MB）**：官方要求这种情况必须用 Files API，不能内联。反过来，小文件直接内联就不用处理上传和 48 小时过期的问题。视频理解页另外建议，内联方式只适合总请求小于 20 MB 的短视频。
- **用外部 URL**：每个文件最大 15 MB，必须能公开访问，不能是需要登录或付费墙后面的页面；URL 没通过安全审核时会返回 `URL_RETRIEVAL_STATUS_UNSAFE`。官方注明 Gemini 2.0 系列模型不支持这种方式。

## 验证：怎么确认已经修好

1. 上传后打印 `files.get` 的结果，确认 `state` 为 `ACTIVE`，并记下 `name`、`uri`、`mime_type`。
2. 用这个 `uri` 和正确的 `mime_type` 发一个最小请求（例如「用一句话概括这个文件」），能得到和文件内容相关的回答，就说明文件已被正确读取。
3. 官方文档还说明，`files.upload` 和 `files.get` 返回的文件 URI 在 `v1` 和 `v1beta` 请求之间可以互换使用，所以不用因为版本路径不同重新上传。

## 走中转 API 时要注意什么

Files API 上传的文件存放在上传时所用的项目里（官方按项目计算 20 GB 存储）。官方文档没有说明一个项目上传的文件 URI 能否在别的项目或别的服务里引用，所以**不要假设「在官方上传、再通过中转发请求」能混用**。通过 OpenAI 兼容或 Gemini 原生中转入口调用时，小文件优先用内联数据，文件内容随请求一起发送，不依赖文件存储状态；中转服务是否提供 Files API 上传接口，以服务商的说明为准。

如果想用同一套 Key 调用 Gemini、Claude、GPT 等模型，可以[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=gemini-api-files-processing-active-48h-fix&utm_content=footer)，在控制台创建令牌后，用 `/v1/models` 先确认地址和 Key 可用。

## 同专题文章

- [Gemini API 缓存不命中、cachedContentTokenCount 一直是 0 怎么办：4096 token 下限、thinking_level 与工具顺序、Gemini 4 不能用显式缓存](https://a37836323.github.io/openlux-api-guides/news/gemini-api-implicit-cache-miss-cached-tokens-zero-fix/)
- [Gemini Live API WebSocket 断开、报 1008 / 1011 怎么办：120 秒无消息超时、GoAway、会话时长上限与会话恢复](https://a37836323.github.io/openlux-api-guides/news/gemini-live-api-websocket-1008-1011-disconnect-fix/)
- [Gemini API 如何在不中断提示缓存的情况下更新系统指令和工具？](https://a37836323.github.io/openlux-api-guides/news/gemini-api-mid-conversation-system-input-tools/)
- [Gemini API 回答被截断、text 为空、finishReason 是 MAX_TOKENS 怎么办：思考 token 也算进输出上限，调高上限或降低 thinking_level](https://a37836323.github.io/openlux-api-guides/news/gemini-api-max-tokens-truncated-empty-response-fix/)
- [Gemini API 用工具检索报 400「tool_search tool must be specified when using defer_loading」怎么办：defer_loading、tool_search 与无状态回传逐项排查](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-tool-search-defer-loading-fix/)
- [Gemini API 函数调用报 400「content block is missing a thought_signature」怎么办：思维签名的回传规则与改法](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-missing-thought-signature-function-call-fix/)

[查看「Gemini API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/gemini-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
