---
layout: default
title: "OpenAI Code Interpreter 报 400「Container is expired.」、cfile_ 文件下载不到怎么办：20 分钟过期、重建容器与及时取回文件"
description: "OpenAI Responses API 的 Code Interpreter 报 400「Container is expired.」怎么办：容器闲置 20 分钟就过期且无法恢复，要新建容器、重新放入文件，并处理旧的 previous_response_id；cfile_ 文件要用容器接口下载，annotations 为空时改为列出容器文件。"
permalink: /news/openai-code-interpreter-container-expired-cfile-download-fix/
date: 2026-12-28
---

> 更新日期：2026-12-28 · 一手来源：[OpenAI Code Interpreter 官方文档](https://developers.openai.com/api/docs/guides/tools-code-interpreter)

# OpenAI Code Interpreter 报 400「Container is expired.」、cfile_ 文件下载不到怎么办：20 分钟过期、重建容器与及时取回文件

用 Responses API 的 Code Interpreter，隔一阵再接着聊就报 `Container is expired.`，原因是容器闲置超过 20 分钟，已经过期。先记住三件事：

- **过期的容器救不回来。** 只能新建一个，再把原始文件重新放进去。
- **只换新容器、仍带着旧的 `previous_response_id`，可能还会报错。** 要连历史一起处理，做法见下文。
- **`cfile_` 开头的文件要从容器接口下载**，不是 `/v1/files`，而且必须赶在容器过期之前。

本文适用于直接调用 OpenAI Responses API 的程序，不涉及 ChatGPT 网页版。规则来自 OpenAI 的 [Code Interpreter 指南](https://developers.openai.com/api/docs/guides/tools-code-interpreter)和接口参考；官方没有写明的报错原文，来自开发者社区的用户报告，文中会注明。示例代码用 Python SDK 3.76.1 对着本地模拟服务跑过，没有调用真实的 OpenAI 接口。

## 先按现象定位

| 现象 | 原因 | 先做什么 |
|---|---|---|
| 400 `Container is expired.` | 容器闲置超过 20 分钟 | 新建容器，重新放入文件 |
| `Multiple mismatching container_ids found`（用户报告） | 新容器和历史里的旧容器对不上 | 不再带旧的 `previous_response_id` |
| 拿 `cfile_…` 去请求 `/v1/files/{id}/content` 失败 | 接口用错了 | 改用 `/v1/containers/{container_id}/files/{file_id}/content` |
| 接口没用错，仍然取不到文件 | 容器已过期，或 `container_id` 和 `file_id` 不是一对 | 核对两个 ID；已过期就重新生成 |
| 正文里有 `sandbox:/mnt/data/...`，`annotations` 却是空的 | 这次回答没有附带文件引用 | 列出容器里的文件，按路径找 |

## 容器什么时候过期，过期后还剩什么

官方指南的规则：

- 20 分钟没有使用就过期，之后在 `/v1/responses` 里再用它会失败。
- 过期后只能看到容器的元数据快照，里面的数据全部丢弃，无法恢复。
- 过期状态不能改回可用。Python 变量这类内存状态也会一起丢失。
- 查询容器、添加或删除文件等操作，都会刷新 `last_active_at`，重新计时。

容易误解的是 `"container": {"type": "auto"}`。它会新建容器，或者复用上下文里**仍然可用**的容器。但社区里有多位用户反映，历史里的容器过期之后，即使用 `auto` 继续对话，也会收到 `Container is expired.`（见[这个讨论](https://community.openai.com/t/container-is-expired-error-in-openai-responses-api-stream/1321773)）。所以不要指望 `auto` 自动恢复。

## 修法一：新建容器，用文字历史接着聊

最稳妥的做法，是把用户和助手的文字消息存在自己这边。容器过期后，不带 `previous_response_id`，也不带旧的 `code_interpreter_call`，只把文字历史和新容器一起发过去：

```python
from openai import BadRequestError, OpenAI

client = OpenAI()
MODEL = "gpt-6.3-astra"

def ask(history, container_id):
    return client.responses.create(
        model=MODEL,
        input=history,  # 只放 user / assistant 的文字
        tools=[{"type": "code_interpreter", "container": container_id}],
    )

def ask_with_rebuild(history, container_id, source_file_ids):
    try:
        return ask(history, container_id), container_id
    except BadRequestError as e:
        if "container is expired" not in str(e).lower():
            raise  # 其他 400 不要靠重建来掩盖
    new = client.containers.create(name="analysis", file_ids=source_file_ids)
    return ask(history, new.id), new.id
```

用的时候注意：

1. `source_file_ids` 填原始文件在 `/v1/files` 里的 ID（`file-` 开头）。创建容器时，这些文件会被复制进去。
2. 返回的新容器 ID 要存下来，下一轮用它。
3. 上一轮算出来的变量、中间文件都没了。后续问题如果依赖它们，就让模型重新读取原始文件再算一遍。
4. 原来的容器如果指定了 `memory_limit`，新建时要重新指定，不填就是默认的 1 GB。

这样做的代价是，之前的推理内容和代码执行记录不再进入上下文。

## 修法二：用 Conversations API 时，删掉旧的调用条目

如果是用 `conversation` 保存会话，同一个讨论里有用户给出了另一种办法：找到会话里类型为 `code_interpreter_call` 的条目，用[删除条目接口](https://developers.openai.com/api/reference/resources/conversations/subresources/items/methods/delete)删掉，再重新发送。

这是用户的经验，不是官方给出的恢复步骤，使用前先在测试会话里确认。另外，OpenAI 的[前缀说明](https://developers.openai.com/api/docs/guides/keep-prefix-unchanged)提到，在较新的前沿模型上，改动前面的历史会让后面的推理条目被丢弃，可能增加用量，也可能影响回答质量。会话不长的话，直接用修法一另起一段更简单。

## `cfile_` 文件怎么下载

模型生成的文件，会出现在助手消息的 `annotations` 里，类型是 `container_file_citation`，带有 `container_id`、`file_id` 和 `filename`。下载时，前两个 ID 都要用上：

```bash
curl "https://api.openai.com/v1/containers/$CONTAINER_ID/files/$FILE_ID/content" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -o result.csv
```

有时文件已经生成，`annotations` 却是空的，社区里有[用户报告过](https://community.openai.com/t/responses-api-code-interpreter-with-gpt-4-1-sometimes-creates-mnt-data-docx-but-returns-no-container-file-citation/1397663)这种情况。正文里的 `sandbox:/mnt/data/...` 不是可以下载的网址，这时应该去列容器里的文件。下面的函数先读引用，没有引用再列文件：

```python
import os

def save_outputs(client, response, out_dir):
    os.makedirs(out_dir, exist_ok=True)
    found, containers = {}, set()
    for item in response.output:
        if item.type == "code_interpreter_call":
            containers.add(item.container_id)
        elif item.type == "message":
            for part in item.content:
                for a in getattr(part, "annotations", None) or []:
                    if a.type == "container_file_citation":
                        found[(a.container_id, a.file_id)] = a.filename
    if not found:
        for cid in containers:
            for f in client.containers.files.list(cid):
                if f.source == "assistant":
                    found[(cid, f.id)] = f.path
    saved = []
    for (cid, fid), name in found.items():
        target = os.path.join(out_dir, f"{fid}-{os.path.basename(name)}")
        data = client.containers.files.content.retrieve(fid, container_id=cid)
        data.write_to_file(target)
        saved.append(target)
    return saved
```

列文件时，可能会把同一容器里前几轮生成的文件也带出来，要按文件名或 `created_at` 再筛一次。如果返回的是空列表，先看响应里有没有 `code_interpreter_call`：没有的话，说明模型这次根本没运行代码，文件自然不存在。可以把 `tool_choice` 设为 `"required"`；如果同时挂了多个工具，`required` 不保证选中的是 Code Interpreter，生成文件这一步最好只挂它一个。

## 怎么避免再次过期

- **收到响应就下载。** 不要等用户点「下载」时才去容器里取。先存到自己的存储，再把自己的链接给用户。官方也建议把容器当作临时环境，数据保存在自己的系统里。
- **短时间内还要用，可以定时查询容器来续期。** 查询会刷新 `last_active_at`。但有用户反映，即使每 5 分钟查一次，容器大约 24 小时后仍会过期（[原帖](https://community.openai.com/t/what-is-the-best-practice-for-keeping-containers-alive/1321557)）。官方指南没有写明总时长上限，不要把续期当成长期保存的办法。
- **留意 `expires_after`。** [创建容器接口](https://developers.openai.com/api/reference/resources/containers/methods/create)可以传 `expires_after`，按闲置分钟数设置过期时间，官方示例用的都是 20 分钟。接口参考没有写明最多能设多少，不要默认它能设得更长，以创建后返回的 `expires_after.minutes` 为准。
- **自己记录最后使用时间。** 距上次使用接近 20 分钟，就直接新建容器，省掉一次注定失败的请求。

## 怎么确认修好了

1. 新建一个测试容器，让模型生成一个小 CSV，确认程序已经把它存到本地，并且能打开。
2. 停止对这个容器的所有操作，等 20 分钟以上，再用旧容器 ID 调用 `ask_with_rebuild()`。
3. 应当正常得到回答，返回的容器 ID 和旧的不同。
4. 再问一个需要读取原始文件的问题，确认文件确实进了新容器。

如果第 2 步报的不是 `Container is expired.`，代码会原样抛出，请按那条报错的内容处理。

## 常见疑问

**Chat Completions 能用 Code Interpreter 吗？** 不能。官方指南写明只支持 Responses API。

**报的是「Previous response with id … not found」，是同一个问题吗？** 不是。那是响应记录没有保存或已过期，和容器无关，看[这一篇](../openai-responses-previous-response-not-found-fix/)。

**Claude 的代码执行工具也是 20 分钟过期吗？** 不是，两家规则不同。Claude 那边生成的文件拿不到，看[这一篇](../claude-files-api-400-not-downloadable-invalid-file-type-fix/)。

本文的容器和文件都在 OpenAI 官方平台上。第三方入口是否支持 Code Interpreter 和 `/v1/containers`，要另行确认，我们没有验证过 OpenLux 的支持情况。如果只是想给普通的模型请求多备一个 OpenAI 兼容入口，可以[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-code-interpreter-container-expired-cfile-download-fix&utm_content=footer)，在控制台「令牌」页创建 Key，Base URL 填 `https://api.openlux.ai/v1`。

## 同专题文章

- [OpenAI Agents SDK TypeScript 版怎么接入 OpenAI 兼容 / Claude 中转 API：baseURL、setOpenAIAPI、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-typescript-relay-api-baseurl-setup/)
- [OpenAI file_search 检索不到内容、向量库文件卡在 in_progress 或 failed 怎么办：状态、last_error、过滤条件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-file-search-vector-store-in-progress-failed-no-results-fix/)
- [OpenAI Webhook 验签失败、报 InvalidWebhookSignatureError 怎么办：原始请求体、签名密钥与时间戳逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-webhook-invalid-signature-error-fix/)
- [OpenAI 结构化输出拿不到结果怎么办：parsed 是 None、返回 refusal、报 LengthFinishReasonError 或 JSON 只出一半](https://a37836323.github.io/openlux-api-guides/news/openai-structured-outputs-parsed-none-refusal-fix/)
- [OpenAI Ruby SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-ruby-sdk-relay-api-base-url-setup/)
- [换成 GPT-6.2 Astra / Sol 后调用失败怎么改：工具调用要走 Responses，reasoning_effort 不能填 none，temperature、top_p、logprobs、flex 要去掉](https://a37836323.github.io/openlux-api-guides/news/gpt-6-2-astra-sol-migration-tools-responses-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
