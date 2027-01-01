---
layout: default
title: "Responses API 报 400「Invalid value: 'text'. Supported values are: 'input_text'…」「Missing required parameter: 'tools[0].name'」怎么办：Chat 写法逐项改"
description: "Responses API 报 400「Invalid value: 'text'」「Missing required parameter: 'tools[0].name'」，是请求体还留着 Chat Completions 写法。按报错原文对照修改内容块、助手历史、工具定义、text.format 和 reasoning.effort，附历史消息转换函数与验证步骤。"
permalink: /news/openai-responses-invalid-value-text-input-text-tools-name-fix/
date: 2027-01-02
---

> 更新日期：2027-01-02 · 一手来源：[OpenAI 官方文档](https://developers.openai.com/api/docs/guides/migrate-to-responses)

# Responses API 报 400「Invalid value: 'text'. Supported values are: 'input_text'…」「Missing required parameter: 'tools[0].name'」怎么办：Chat 写法逐项改

这两条报错原因相同：请求发到了 `/v1/responses`，请求体里却还留着 Chat Completions 的写法。**把用户消息里的 `text` 改成 `input_text`，把工具定义里 `function` 那一层拆掉、让 `name` 直接放在工具对象上，这两处就对了。** 同一批常见的还有 `messages`、`response_format`、`reasoning_effort` 位置不对，以及历史里的助手消息、工具结果格式不对。

本文适用于：刚从 Chat Completions 换到 Responses 的代码，以及自己拼请求体的网关、插件和框架适配层。如果你不打算换接口，把地址改回 `/v1/chat/completions` 就行，OpenAI 的[迁移指南](https://developers.openai.com/api/docs/guides/migrate-to-responses)写明 Chat Completions 仍受支持。

## 先按报错原文找到要改的地方

400 响应里的 `param` 会指出位置，例如 `input[1].content[0]` 是第 2 条输入的第 1 个内容块（从 0 开始数）。

| 报错里的关键字 | 问题 | 改法 |
| --- | --- | --- |
| `Invalid value: 'text'. Supported values are: 'input_text'…` | 内容块用了 Chat 的类型名 | 用户、系统消息改成 `input_text` |
| `Invalid value: 'image_url'` | 图片块用了 Chat 写法 | 改成 `input_image`，地址直接写字符串 |
| `Invalid value: 'input_text'. Supported values are: 'output_text' and 'refusal'.` | 助手历史用了 `input_text` | 助手内容改成普通字符串，或原样传回上次的输出 |
| `Missing required parameter: 'tools[0].name'` | 工具定义多包了一层 `function` | 把 `name`、`parameters` 提到工具对象上 |
| `Unsupported parameter: 'messages'`，提示已移到 `input` | 顶层字段名没改 | `messages` 改成 `input` |
| `Unsupported parameter: 'response_format'`，提示已移到 `text.format` | 结构化输出位置变了 | 写进 `text.format`，并拆掉 `json_schema` 一层 |
| `Unsupported parameter: 'reasoning_effort'`，提示已移到 `reasoning.effort` | 推理强度位置变了 | 写成 `reasoning: {"effort": …}` |
| `Invalid value: 'tool'. Supported values are: 'assistant', 'system', 'developer', and 'user'` | 历史里还有 `role: "tool"` | 改成 `function_call_output` |
| `Unknown parameter: 'input[2].tool_calls'` | 助手消息还带着 `tool_calls` | 每个调用拆成一条 `function_call` |

表中原文来自开发者公开贴出的报错，例如 [databricks-ai-bridge #368](https://github.com/databricks/databricks-ai-bridge/issues/368) 和 [KaliGPT #11](https://github.com/SudoHopeX/KaliGPT/issues/11)；可选值列表会随接口更新变化，以你收到的为准。一条报错只指出一处，所以建议照下面几节一次改全。

## 改法一：消息内容块

Chat Completions 的写法：

```json
{"role": "user", "content": [
  {"type": "text", "text": "图里是什么？"},
  {"type": "image_url", "image_url": {"url": "https://example.com/a.jpg"} }
]}
```

Responses 的写法：

```json
{"role": "user", "content": [
  {"type": "input_text", "text": "图里是什么？"},
  {"type": "input_image", "image_url": "https://example.com/a.jpg", "detail": "auto"}
]}
```

图片有两处变化：类型名变成 `input_image`；`image_url` 从对象变成字符串。Base64 图片同样直接写 `data:image/jpeg;base64,…`，见官方[图片输入文档](https://developers.openai.com/api/docs/guides/images-vision)。PDF 等文件用 `input_file`，`filename`、`file_data` 或 `file_id` 直接写在块上，见[文件输入文档](https://developers.openai.com/api/docs/guides/file-inputs)。

只有一段纯文字时，`content` 直接写字符串最省事，不需要类型名。

## 改法二：助手的历史消息不能用 input_text

把所有 `text` 一律替换成 `input_text`，第一轮能成功，第二轮带上助手历史就会报 `Supported values are: 'output_text' and 'refusal'`。

接口参考的类型定义看起来允许助手消息用 `input_text`，但 OpenAI 支持账号在[开发者社区的这个帖子](https://community.openai.com/t/1402481)里说，他们复现了这个 400，并已把参考文档的措辞问题转给文档团队。帖子给出的两种可用写法是：

1. 助手内容写成普通字符串：`{"role": "assistant", "content": "上一轮的回答"}`；
2. 把上次响应返回的助手消息连同 `output_text` 块原样放回 `input`。

如果上一轮本来就是 Responses 返回的，优先把整个 `response.output` 接回去，不要只摘出文字。里面的推理项和函数调用项也要保留，丢了会引出另一类报错，见[缺少 reasoning item 的排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-item-without-required-reasoning-item-fix/)。

## 改法三：工具定义、tool_choice 和工具结果

Chat Completions 把函数包在 `function` 里，Responses 把字段直接放在工具对象上：

```json
{"type": "function", "name": "get_weather",
 "description": "查询城市天气",
 "parameters": {"type": "object",
   "properties": {"city": {"type": "string"} },
   "required": ["city"], "additionalProperties": false},
 "strict": false}
```

这里有三个容易漏的地方：

- **`strict` 的默认行为不同。** Chat Completions 默认非严格；Responses 不写 `strict` 时会先尝试严格模式，结构不兼容才退回非严格。想保持原来的行为，就明确写 `"strict": false`。
- **指定某个函数时也要拆层。** `tool_choice` 写成 `{"type": "function", "name": "get_weather"}`。
- **工具调用和结果是两种独立条目。** 调用是 `function_call`，结果是 `function_call_output`，两者靠同一个 `call_id` 对应。模型返回的条目里既有 `id` 又有 `call_id`，回传结果要用 `call_id`，用错会找不到对应调用，见 [No tool output found 的排查](https://a37836323.github.io/openlux-api-guides/news/responses-no-tool-output-found-fix/)。

## 改法四：顶层参数

| Chat Completions | Responses |
| --- | --- |
| `messages` | `input`（字符串或条目数组） |
| `response_format` | `text.format` |
| `reasoning_effort` | `reasoning.effort` |
| `max_completion_tokens` | `max_output_tokens` |
| `n` | 没有对应参数，需要几个结果就发几次请求 |

结构化输出除了换位置，还少了一层：`name`、`schema`、`strict` 与 `type` 并列。

```json
{"text": {"format": {"type": "json_schema", "name": "person", "strict": true,
  "schema": {"type": "object", "properties": {"age": {"type": "number"} },
    "required": ["age"], "additionalProperties": false} } } }
```

另外留意 `store`：Responses 默认保存响应。不希望保存时，明确写 `"store": false`。

## 已有的 Chat 历史怎么批量转换

数据库里存的是 Chat 格式时，可以用下面的函数转换。它遇到不认识的内容会直接抛错，不会悄悄丢数据。

```python
def part(p):
    if p["type"] == "text":
        return {"type": "input_text", "text": p["text"]}
    if p["type"] == "image_url":
        img = p["image_url"]
        return {"type": "input_image", "image_url": img["url"],
                "detail": img.get("detail", "auto")}
    if p["type"] == "file":
        return {"type": "input_file", **p["file"]}
    raise ValueError(f"未处理的内容类型: {p['type']}")

def plain(content):
    if content is None or isinstance(content, str):
        return content or ""
    return "".join(p["refusal"] if p["type"] == "refusal" else p["text"]
                   for p in content)

def to_input(messages):
    items = []
    for m in messages:
        role, content = m["role"], m.get("content")
        if role == "tool":
            items.append({"type": "function_call_output",
                          "call_id": m["tool_call_id"], "output": plain(content)})
        elif role == "assistant":
            if plain(content):
                items.append({"role": "assistant", "content": plain(content)})
            for c in m.get("tool_calls") or []:
                f = c["function"]
                items.append({"type": "function_call", "call_id": c["id"],
                              "name": f["name"], "arguments": f["arguments"]})
        elif role in ("user", "system", "developer"):
            if not isinstance(content, str):
                content = [part(p) for p in content]
            items.append({"role": role, "content": content})
        else:
            raise ValueError(f"未处理的角色: {role}")
    return items

def to_tool(t):
    f = t["function"]
    return {"type": "function", "name": f["name"],
            "description": f.get("description"),
            "parameters": f.get("parameters"),
            "strict": bool(f.get("strict", False))}
```

这段代码只用构造的消息做过离线检查，没有向 OpenAI 发过真实请求。它不处理音频输入、自定义工具和旧版 `function_call` 字段；助手消息里的多段文字会合并成一段。

## 怎么确认已经改好

1. 先发一条只有文字的请求：`{"model": "你的模型", "input": "你好"}`。能返回，说明地址、Key 和模型没问题。
2. 加上一个工具，确认不再报 `tools[0].name`。
3. **至少跑两轮**，第二轮带上助手历史和工具结果。助手历史和工具结果的格式错误要到这一步才会暴露。
4. 检查读取结果的代码：Responses 没有 `choices[0].message.content`。用 SDK 时读 `response.output_text`；直接读 JSON 时遍历 `output`，按每一项的 `type` 处理。
5. 用了流式输出的话，改为按事件类型处理，文字增量在 `response.output_text.delta` 里。

以上都正常，并且不再出现新的 400，这次迁移就算完成。

## 用框架或中转时多查一步

请求体不是自己写的，就先打印实际发出的路径和 JSON，确认两者是同一套格式。可以重点查两种情况：客户端选了「Responses」，中间的适配层仍按 Chat 的格式转发；或者代码只改了路径，没改请求体。能升级框架就先升级，暂时修不了就切回 Chat Completions。

走中转时，还要看模型支持哪种接口。以 OpenLux 为例，OpenAI 兼容地址是 `https://api.openlux.ai/v1`，Responses 走 `/v1/responses`，Chat 走 `/v1/chat/completions`。2027 年 1 月 2 日查看价格接口时，`gpt-6.3-astra` 同时标注了这两种接口，`claude-opus-5-6` 标注的是 Anthropic 和 Chat Completions，没有 Responses，这类模型就继续用 Chat 写法。具体以价格页的标注为准。

需要一个 Key 对照测试两种接口，可以[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-responses-invalid-value-text-input-text-tools-name-fix&utm_content=footer)，在控制台「令牌」页创建。

## 同专题文章

- [OpenAI 推理摘要拿不到怎么办：summary 是空数组、报 400「must be verified to generate reasoning summaries」逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-reasoning-summary-empty-not-verified-fix/)
- [Responses API 报 400「was provided without its required 'reasoning' item」怎么办：推理项丢失、历史截断、流式中断逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-item-without-required-reasoning-item-fix/)
- [OpenAI Agents SDK TypeScript 版怎么接入 OpenAI 兼容 / Claude 中转 API：baseURL、setOpenAIAPI、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-typescript-relay-api-baseurl-setup/)
- [OpenAI file_search 检索不到内容、向量库文件卡在 in_progress 或 failed 怎么办：状态、last_error、过滤条件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-file-search-vector-store-in-progress-failed-no-results-fix/)
- [OpenAI Code Interpreter 报 400「Container is expired.」、cfile_ 文件下载不到怎么办：20 分钟过期、重建容器与及时取回文件](https://a37836323.github.io/openlux-api-guides/news/openai-code-interpreter-container-expired-cfile-download-fix/)
- [OpenAI Webhook 验签失败、报 InvalidWebhookSignatureError 怎么办：原始请求体、签名密钥与时间戳逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-webhook-invalid-signature-error-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
