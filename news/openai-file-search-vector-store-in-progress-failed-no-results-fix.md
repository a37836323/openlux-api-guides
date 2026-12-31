---
layout: default
title: "OpenAI file_search 检索不到内容、向量库文件卡在 in_progress 或 failed 怎么办：状态、last_error、过滤条件逐项排查"
description: "OpenAI file_search 检索不到内容怎么办：先看向量库文件 status 是 completed、failed 还是 in_progress，按 last_error 处理，再用 vector_stores.search 直接搜，最后检查 filters、score_threshold 和 file_search_call。"
permalink: /news/openai-file-search-vector-store-in-progress-failed-no-results-fix/
date: 2026-12-30
---

> 更新日期：2026-12-30 · 一手来源：[OpenAI File search 官方文档](https://developers.openai.com/api/docs/guides/tools-file-search)

# OpenAI file_search 检索不到内容、向量库文件卡在 in_progress 或 failed 怎么办：状态、last_error、过滤条件逐项排查

用 OpenAI 的 `file_search` 问资料，模型却说找不到，先别急着改提示词。按顺序查三件事：

1. **文件有没有索引完。** 向量库里这个文件的 `status` 必须是 `completed`。`failed` 要看 `last_error`，一直 `in_progress` 要设等待上限。
2. **不经过模型，直接搜能不能搜到。** 用 `vector_stores.search` 查同一句话，搜不到就是文件、过滤条件或分数门槛的问题。
3. **模型有没有真的去搜。** 看响应里有没有 `file_search_call`，再用 `include` 把检索结果带出来。

本文适用于直接调用 OpenAI Responses API 和 Vector Stores API 的程序，不涉及 ChatGPT 网页版上传文件。规则来自 OpenAI 的 [File search 指南](https://developers.openai.com/api/docs/guides/tools-file-search)、[Retrieval 指南](https://developers.openai.com/api/docs/guides/retrieval)和接口参考；来自用户报告的内容会注明。示例代码用 Python SDK 3.76.1 对着本地模拟响应跑过，没有调用真实的 OpenAI 接口。

## 先按现象定位

| 现象 | 可能原因 | 先做什么 |
|---|---|---|
| 文件 `status` 是 `failed` | 格式不支持、文件有问题，或服务端出错 | 看 `last_error.code` 和 `message` |
| 文件一直是 `in_progress`，程序不返回 | 索引没有完成，轮询又没设上限 | 加 `max_wait_seconds`，超时后另行处理 |
| 批量上传「完成」了，却少几份资料 | 批次里有文件失败 | 看 `file_counts.failed`，列出失败的文件 |
| 刚建好的库搜不到，过一会儿又正常 | 新库可见有延迟（用户报告） | 先试搜，搜得到再开放 |
| 直接搜索有结果，模型却说没有 | 模型没调用工具，或结果太少 | 查 `file_search_call` 和 `max_num_results` |
| 加了 `filters` 之后结果变空 | 属性没设置，或值对不上 | 去掉过滤再搜一次作对比 |
| 以前能用，现在整个库都空了 | 向量库设了过期时间 | 看库的 `status` 是不是 `expired` |

## 第一步：确认文件真的索引完成

上传成功只说明文件进了 `/v1/files`。加进向量库之后，还要切块、生成向量、建索引，这一步是异步的。

SDK 的 `upload_and_poll()` 会等它结束，但有两点容易忽略：

- **不设上限就会一直等。** 有用户在 [openai-python 的 issue](https://github.com/openai/openai-python/issues/3097) 里报告，文件卡在 `in_progress`，函数一直不返回。Python SDK 从 3.14.0 起可以传 `max_wait_seconds`。
- **处理失败时也会正常返回，不抛异常。** 必须自己检查 `status` 和 `last_error`。

```python
from openai import OpenAI

client = OpenAI()

def add_file(client, store_id, path, wait=300):
    with open(path, "rb") as f:
        file_id = client.files.create(file=f, purpose="assistants").id
    try:
        vf = client.vector_stores.files.create_and_poll(
            file_id, vector_store_id=store_id, max_wait_seconds=wait
        )
    except TimeoutError:
        return file_id, "timeout", "等待超时，服务端可能仍在处理"
    if vf.status != "completed":
        err = vf.last_error
        return file_id, vf.status, f"{err.code}: {err.message}" if err else "无错误信息"
    return file_id, "completed", ""
```

超时只是本地不再等，不会取消服务端的处理。所以要把 `file_id` 存下来，稍后用 `client.vector_stores.files.retrieve(file_id, vector_store_id=...)` 再查，不要马上重复上传同一份文件。

### failed：按 last_error 处理

接口参考列出的错误码有三个。官方没有逐个解释原因，下面的处理办法是按官方的文件限制整理的：

| `last_error.code` | 怎么处理 |
|---|---|
| `unsupported_file` | 对照支持的格式转换文件。官方列表有 PDF、DOC、DOCX、PPTX、HTML、MD、JSON、TXT 和常见代码文件，没有 CSV 和 XLSX |
| `invalid_file` | 先在本地确认文件能打开、不是空的；文本文件确认编码是 UTF-8、UTF-16 或 ASCII，GBK 要先转成 UTF-8 |
| `server_error` | 隔一段时间重新添加一次；反复出现，就带上文件 ID 联系 OpenAI 支持 |

另外核对大小：单个文件不能超过 512 MB，也不能超过 500 万 token。

### in_progress 一直不动：先判断是不是服务端问题

拿一个只有一行字的 TXT，放进新建的测试库：

- **小文件也卡住**，多半不是你的文件有问题。社区里在 [2025 年 11 月](https://community.openai.com/t/vector-stores-not-processing-staying-in-progress/1365948)和 [2026 年 4 月](https://community.openai.com/t/vector-store-indexing-is-currently-not-completing-hanging/1379058)都有多位用户同时遇到，后一次有人说等了 30 多分钟，文件才陆续出现。这时能做的是等待和反馈，反复重传帮不上忙。
- **小文件正常，只有某一份卡住**，就检查那份文件的大小和格式，试着拆小或另存后再传。

SDK 维护者在上面那个 issue 里也说明，`max_wait_seconds` 只是限制等待时间，索引停住仍要由服务端排查。

### 批量上传：数一下失败了几个

`file_batches` 的轮询函数在没有文件处于处理中时就会返回，返回了不等于全部成功。Python SDK 3.76.1 的批次轮询也还没有 `max_wait_seconds`。用下面的函数列出一个库里没成功的文件：

```python
def check_store(client, store_id):
    store = client.vector_stores.retrieve(store_id)
    print(store.status, store.file_counts)
    problems = []
    for state in ("failed", "cancelled", "in_progress"):
        for f in client.vector_stores.files.list(store_id, filter=state):
            reason = f.last_error.message if f.last_error else ""
            problems.append((f.id, state, reason))
    return problems
```

往同一个向量库添加文件，单个添加和批量添加合计每分钟最多 300 次请求。文件多时，官方建议用批次，一次最多 500 个。

## 第二步：绕过模型，直接搜一次

这一步能把「库里没有」和「模型没用好」分开：

```python
def direct_search(client, store_id, query, **options):
    page = client.vector_stores.search(store_id, query=query, **options)
    for r in page.data:
        text = r.content[0].text if r.content else ""
        print(round(r.score, 3), r.filename, text[:80])
    return page.data
```

先不加任何过滤和门槛，用文档里的一句原话去搜。

**原话都搜不到**，就看文件被解析成了什么：

```python
for part in client.vector_stores.files.content(file_id, vector_store_id=store_id):
    print((part.text or "")[:200])
```

如果打印出来是空的或乱码，问题多半在文件本身，例如 PDF 是扫描图片，里面没有可选中的文字。换成带文字的版本再传。

**原话能搜到、换个问法就搜不到**，依次试这几项：

1. **放宽数量。** 直接搜索默认最多返回 10 条，`max_num_results` 可以设到 50。
2. **去掉分数门槛。** `score_threshold` 越高，越可能把有用的结果排除掉。先设回 0，看真实分数再定。
3. **打开查询改写。** 传 `rewrite_query=True`，改写后的查询会出现在结果的 `search_query` 里。
4. **调整切块。** 默认每块 800 token、重叠 400。`max_chunk_size_tokens` 可设 100 到 4096，重叠不能超过它的一半。换切块参数要重新添加文件。

**刚建的库搜不到、稍后正常**，是另一回事。社区里有[用户报告](https://community.openai.com/t/bug-vector-store-status-completed-does-not-guarantee-searchability-file-search-returns-empty-results-silently/1374471)，新库显示 `completed` 后马上检索会返回空，也不报错；社区管理人员的回复是先等一两秒再用。官方示例也提到，文件列表的显示可能晚于索引完成。稳妥的做法是用一句确定存在的话试搜，搜到了再开放给用户：

```python
import time

def wait_searchable(client, store_id, probe, timeout=30):
    deadline = time.monotonic() + timeout
    while time.monotonic() < deadline:
        if client.vector_stores.search(store_id, query=probe).data:
            return True
        time.sleep(1)
    return False
```

这个函数只适合新库。库里已有别的文件时，搜到的可能是旧内容，要再核对结果里的 `file_id`。

同一个讨论里，也有人反映用了很久的库偶尔返回空结果，原因官方没有说明。遇到这种情况，可以在结果为空时隔一两秒重试一次，并记下时间和查询内容，方便向 OpenAI 反馈。

## 第三步：过滤条件为什么会把结果滤空

`filters` 比对的是你给向量库文件设置的 `attributes`，不是文件自带的信息。常见的三种错法：

- **按文件名过滤，却没设过 `filename` 属性。** 官方指南特别说明，过滤条件里的 `filename` 不会自动对应上传时的文件名，要自己写进 `attributes`。
- **值对不上。** 例如存的是 `US`，过滤写的是 `us`；或者日期存成了字符串，过滤用的是数字时间戳。官方没有说明是否区分大小写、是否转换类型，存和查用同一种写法最稳妥。
- **旧文件没有这个属性。** 后来才加的属性，要给以前的文件补上。

补属性不用重新上传：

```python
client.vector_stores.files.update(
    file_id,
    vector_store_id=store_id,
    attributes={"filename": "refund-policy.pdf", "region": "us"},
)
```

官方没有写明更新时是合并还是整体替换，所以要把原有的属性一起带上，更新后再查一次确认。每个文件最多 16 个属性，键最长 64 个字符，字符串值最长 512 个字符。

## 第四步：直接搜得到，模型却说没有

`file_search` 是由模型决定要不要调用的，检索结果默认也不会出现在响应里。用下面的写法把过程打出来：

```python
def ask(client, store_id, question, model="gpt-6.3-astra"):
    resp = client.responses.create(
        model=model,
        input=question,
        tools=[{
            "type": "file_search",
            "vector_store_ids": [store_id],
            "max_num_results": 20,
        }],
        tool_choice={"type": "file_search"},
        include=["file_search_call.results"],
    )
    calls = [i for i in resp.output if i.type == "file_search_call"]
    for c in calls:
        print(c.status, c.queries, len(c.results or []))
    return resp, calls
```

对照输出判断：

- **没有 `file_search_call`**：模型没去搜。`tool_choice` 像上面这样写，就是指定它使用文件检索。
- **有调用，结果是 0 条**：看 `queries` 里模型实际搜的是什么，拿它回到第二步直接搜；同时检查工具里的 `filters` 和 `ranking_options.score_threshold`。
- **结果里有答案，回答却没用上**：这才轮到改提示词，例如要求只根据检索到的资料回答。
- **编号、型号这类精确词搜不准**：在工具的 `ranking_options.hybrid_search` 里调高 `text_weight`，让关键词匹配占更大比重，`embedding_weight` 也要一起填。这个设置只能用在 `file_search` 工具上，直接搜索接口不接受。

`file_search` 只支持 Responses API，不能放进 Chat Completions 的 `tools`。

## 以前能搜到，现在突然没了

先看 `client.vector_stores.retrieve(store_id).status`。如果是 `expired`，说明这个库设置过 `expires_after`，例如闲置 7 天就过期。官方规则是，过期后库里关联的文件条目会全部删除，需要新建向量库重新添加。长期使用的知识库，建库时不要照抄带过期时间的示例。

反过来，刚删掉的文件还能被搜到，也是正常现象：官方说明移除操作不是立即生效，短时间内结果里可能仍有旧内容。

## 怎么确认修好了

1. `check_store()` 返回空列表，`file_counts.completed` 等于你添加的文件数。
2. 每份重要文件挑一句原话，用 `direct_search()` 都能搜到对应的文件名。
3. 用 `ask()` 提三到五个有标准答案的问题，每次都有 `file_search_call`，结果条数大于 0。
4. 回答的 `annotations` 里有 `file_citation`，指向的文件是对的。

把第 2、3 步存成一个小脚本，每次更新资料后跑一遍，就能及时发现漏掉的文件。

## 常见疑问

**直接把 PDF 放进请求里报 400，是同一个问题吗？** 不是。那是 `input_file` 的格式问题，不经过向量库，看[这一篇](../openai-pdf-input-file-400-invalid-file-fix/)。

**自己调 Embeddings 接口建知识库，也按这篇查吗？** 不适用。自建时切块和存储都在你这边，输入超长的报错看[这一篇](../openai-embeddings-400-input-too-long-8192-token-fix/)。

本文说的向量库和文件都存放在 OpenAI 官方平台，需要用 OpenAI 官方的地址和 Key。OpenLux 目前没有 `/v1/vector_stores` 接口（2026 年 12 月 30 日请求返回 404），不能用来代替上面的步骤。如果你只是想给普通的模型请求多备一个 OpenAI 兼容入口，可以[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-file-search-vector-store-in-progress-failed-no-results-fix&utm_content=footer)，在控制台「令牌」页创建 Key，Base URL 填 `https://api.openlux.ai/v1`。

## 同专题文章

- [OpenAI 推理摘要拿不到怎么办：summary 是空数组、报 400「must be verified to generate reasoning summaries」逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-reasoning-summary-empty-not-verified-fix/)
- [Responses API 报 400「was provided without its required 'reasoning' item」怎么办：推理项丢失、历史截断、流式中断逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-item-without-required-reasoning-item-fix/)
- [OpenAI Agents SDK TypeScript 版怎么接入 OpenAI 兼容 / Claude 中转 API：baseURL、setOpenAIAPI、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-typescript-relay-api-baseurl-setup/)
- [OpenAI Code Interpreter 报 400「Container is expired.」、cfile_ 文件下载不到怎么办：20 分钟过期、重建容器与及时取回文件](https://a37836323.github.io/openlux-api-guides/news/openai-code-interpreter-container-expired-cfile-download-fix/)
- [OpenAI Webhook 验签失败、报 InvalidWebhookSignatureError 怎么办：原始请求体、签名密钥与时间戳逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-webhook-invalid-signature-error-fix/)
- [OpenAI 结构化输出拿不到结果怎么办：parsed 是 None、返回 refusal、报 LengthFinishReasonError 或 JSON 只出一半](https://a37836323.github.io/openlux-api-guides/news/openai-structured-outputs-parsed-none-refusal-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
