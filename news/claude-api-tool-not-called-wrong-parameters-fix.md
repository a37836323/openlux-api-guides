---
layout: default
title: "Claude API 不调用工具、选错工具或参数类型不对怎么办：工具描述、strict、tool_choice 与并行调用逐项排查"
description: "Claude API 返回 200 却不调用工具、选错工具、参数类型不对或不并行调用时，按 Anthropic 官方排错页逐项排查：改工具描述、加 strict、tool_choice 不支持强制调用的模型、工具结果放进一条消息，附校验参数的 Python 函数。"
permalink: /news/claude-api-tool-not-called-wrong-parameters-fix/
date: 2026-12-24
---

> 更新日期：2026-12-24 · 一手来源：[Claude Docs: Troubleshooting tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use)

# Claude API 不调用工具、选错工具或参数类型不对怎么办：工具描述、strict、tool_choice 与并行调用逐项排查

**直接结论**：请求返回 200，但 Claude 没调用你的工具、调错了工具，或者把数字传成了字符串，通常要改的是工具定义和消息历史，而不是反复重试。按现象对应着改：

- **不调用、调错**：先把 `description` 写清楚「什么时候该用、什么时候不该用」，再查有没有重名工具。
- **参数类型错、缺字段、多出字段**：给工具加 `strict: true`，让输入按 `input_schema` 生成。
- **该并行却一个一个调**：把同一轮的所有 `tool_result` 放进**一条** user 消息。
- **想用 `tool_choice` 强制调用**：先看模型支不支持，Opus 5.6、Sonnet 5.6 等新模型会直接返回 400。

本文适用于通过 Anthropic Messages 接口（`/v1/messages`）使用自定义工具的程序，依据是 Anthropic 官方的 [Troubleshooting tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use) 排错页及文中链接的相关文档。

## 先看响应，确认是哪一种

把出问题那次响应的 `stop_reason` 和 `content` 里每个块的 `type` 打印出来，再对照下表：

| 看到的现象 | 官方给的常见原因 | 先做什么 |
|---|---|---|
| 只有 `text` 块，没有 `tool_use` | 工具重名，或 schema 太笼统 | 查重名，补描述，加 `input_examples` |
| 想要工具 B，却调了 A | 两个工具的描述分不清 | 写明各自「何时用」 |
| `"2"` 而不是 `2`，或缺必填字段 | schema 有歧义，没开严格模式 | 加 `strict: true` |
| 出现 schema 里没有的参数 | 没开严格模式 | 加 `strict: true` |
| 枚举值不在列表里 | 没开严格模式，或枚举太大 | 缩小枚举，或用示例展示合法取值 |
| 能并行的调用总是分好几轮 | 工具结果的消息格式不对 | 所有结果放进一条 user 消息 |

有两种情况不属于本文：

- `stop_reason` 是 `max_tokens`，说明输出被截断，先看[回答只出一半的处理方法](../claude-api-stop-reason-max-tokens-truncated-fix/)。
- 工具调用变成了正文里的一段文字，而且你在 Opus 5 上关掉了思考，看[这一篇](../claude-opus-5-thinking-disabled-tool-call-as-text-fix/)。

## 不调用或选错工具：先改描述

官方的 [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) 把详细的描述称为影响工具表现的最重要因素，建议每个工具至少写 3～4 句，讲清四件事：做什么、什么时候用和不用、每个参数的含义、有哪些限制。

下面是一个查订单工具的写法，可以照着改：

```json
{
  "name": "orders_get_status",
  "description": "按订单号查询一笔订单的当前状态和物流单号。用户问某笔订单到哪了、是否发货时使用。不能按手机号或姓名搜索订单，用户没给订单号时先向用户询问。不返回退款进度，退款问题请用 refunds_get_status。",
  "input_schema": {
    "type": "object",
    "properties": {
      "order_id": {
        "type": "string",
        "description": "订单号，例如 A20261224001"
      }
    },
    "required": ["order_id"]
  },
  "input_examples": [
    {"order_id": "A20261224001"}
  ]
}
```

改的时候按这个顺序检查：

1. **有没有重名**。接了多个 MCP 服务或插件时容易撞名。官方建议给名字加服务前缀，例如 `github_list_prs`、`slack_send_message`。
2. **相近的操作能不能合并**。官方建议把 `create_pr`、`review_pr`、`merge_pr` 这类工具合成一个，用 `action` 参数区分，减少选择时的歧义。
3. **复杂参数加 `input_examples`**。每个示例都要符合 `input_schema`，不符合时接口通常返回 400。示例会占输入 token，简单的约 100 个，带嵌套对象的约 200 个。

## 想强制调用：先查模型支不支持

不传 `tool_choice` 时默认是 `auto`，由 Claude 决定要不要调用，所以「这一轮没调用」本身不算错误。

`any`（必须调用某个工具）和 `tool`（必须调用指定工具）能强制调用，但按官方当前的名单，下面这些模型不支持：

- Claude Opus 5.6、Opus 5.5
- Claude Sonnet 5.6、Sonnet 5.5
- Claude Fable 5.2、Fable 5.1，以及 Mythos 5.2、Mythos 5.1

在这些模型上强制调用，会返回 400：

```text
tool_choice: type "tool" and "any" are not supported for this model.
```

改法是保留 `auto`，在用户消息里点名工具，例如「查一下订单 A20261224001 的状态，请使用 orders_get_status 工具」。官方同时提醒，这样写 Claude 仍可能不调用，所以代码要检查响应里有没有 `tool_use` 块。

其他模型可以强制调用，但不能和手动扩展思考（`thinking: {"type": "enabled"}`）一起用。

## 参数类型错、缺字段：加 strict

官方的 [Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use) 举的例子就是这个问题：订票工具要整数 `passengers`，不开严格模式时可能收到 `"two"` 或 `"2"`，开了之后是 `2`。

`strict` 和 `name`、`description` 同级，schema 里的每个对象还要写 `additionalProperties: false`：

```json
{
  "name": "search_flights",
  "description": "按目的地和日期查询航班。",
  "strict": true,
  "input_schema": {
    "type": "object",
    "properties": {
      "destination": {"type": "string"},
      "departure_date": {"type": "string", "format": "date"},
      "passengers": {"type": "integer", "enum": [1, 2, 3, 4, 5, 6]}
    },
    "required": ["destination", "departure_date", "passengers"],
    "additionalProperties": false
  }
}
```

开之前要知道这几条限制：

- **不支持 `minimum`、`maximum`、`oneOf` 等写法**，写了会返回 400。数量范围可以像上面那样用枚举，或者在自己的代码里检查。完整规则见官方的 [schema 规则](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules)。
- **每个请求的 strict 工具数有上限**：Opus 5.6、Sonnet 5.6 是 256 个；[版本号 5.5 及更早的模型](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models)是 20 个，Fable 5.2 也按这一档算。工具多时，只给出错代价大的工具开。
- **可能没有值的字段**，官方建议仍设为必填，但允许 `null`。否则 Claude 可能编一个值，或者漏掉可选字段。
- **5.5 及更早的模型不保证枚举值的大小写**，比较时要忽略大小写。

加了 `strict` 后报 `Schema is too complex for compilation` 或正则相关的 400，看[Schema 限制与改法](../claude-api-400-structured-outputs-schema-too-complex-regex-fix/)。

`strict` 只管结构，不管业务对不对。订单号是否存在、用户有没有权限查看，还是要由你的程序检查。

## 在代码里兜底：校验后再执行，错误要回给 Claude

不管开不开 `strict`，都只在 `stop_reason` 是 `tool_use` 时执行工具。官方说明，在其他停止原因下，最后一个调用可能不完整。

下面的函数会校验参数，把错误写成 `is_error` 结果，并把同一轮的结果放进一条消息（需要先 `pip install jsonschema`）：

```python
import json
from jsonschema import Draft202012Validator

def run_tool_calls(response, tools, handlers):
    if response.stop_reason != "tool_use":
        return None  # 没有可以安全执行的调用
    schemas = {t["name"]: t["input_schema"] for t in tools}
    results = []
    for block in response.content:
        if block.type != "tool_use":
            continue
        output, error = None, None
        if block.name not in handlers or block.name not in schemas:
            error = f"没有名为 {block.name} 的工具，可用工具：{sorted(schemas)}"
        else:
            checker = Draft202012Validator(schemas[block.name])
            problems = [e.message for e in checker.iter_errors(block.input)]
            if problems:
                error = "参数不符合要求：" + "；".join(problems)
        if error is None:
            try:
                output = handlers[block.name](**block.input)
            except Exception as exc:
                error = f"工具执行失败：{exc}"
        item = {"type": "tool_result", "tool_use_id": block.id}
        if error is None:
            item["content"] = json.dumps(output, ensure_ascii=False)
        else:
            item["content"] = error
            item["is_error"] = True
        results.append(item)
    return {"role": "user", "content": results}
```

这个函数只用构造的响应做过离线检查，没有调用真实接口。使用时注意三点：

- 先把 `response.content` 原样作为 assistant 消息追加，再追加函数返回的这条消息。
- 错误内容要写明哪里错、怎么改，不要只写 `failed`。官方说 Claude 收到后可能会补上信息重新调用，所以循环要设重试上限。
- 异常信息里可能有密钥或内部地址，发出去之前先去掉。

## 不并行调用：检查结果是怎么发回去的

Claude 4 及以后的模型默认会并行调用工具。官方的 [Parallel tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use) 说，不并行最常见的原因是历史格式不对：每个结果单独发一条 user 消息，会让 Claude 学着减少并行。

- **正确**：assistant 里有 2 个 `tool_use`，下一条 user 消息里有 2 个 `tool_result`，文字放在它们后面。
- **还是不并行**：在系统提示词里加上官方给的这句：

```text
For maximum efficiency, whenever you need to perform multiple independent operations, invoke all relevant tools simultaneously rather than sequentially.
```

反过来，如果你的工具有先后顺序，想让它每次最多调用一个，就设 `tool_choice: {"type": "auto", "disable_parallel_tool_use": true}`。这个参数要放在 `tool_choice` 里面，并且要加在**返回 `tool_use` 的那次请求**上，加在后面的请求里，对已经发生的调用不起作用。

## 怎么确认改好了

准备 10 条左右有代表性的用户问题，要包括「应该调用」「不该调用」「信息不全」三类。改动前后各跑一遍，记录下面几项：

- 应该调用的问题，响应里有 `tool_use` 块，工具名也对。
- 不该调用的问题，没有多余的调用；信息不全时会先追问，而不是编参数。
- `run_tool_calls` 返回的结果里，不再出现「参数不符合要求」。
- 一次问两个城市的天气这类独立任务，同一个响应里能数出 2 个 `tool_use` 块。

每次只改一处，否则分不清是哪个改动起了作用。

## 常见疑问

**直接换更贵的模型能解决吗？** 描述含糊、工具重名和结果格式的问题，换模型后还在。先改工具定义，再用同一组问题比较模型。

**改了工具定义，进行中的对话要紧吗？** 要留意。在 Opus 5.6、Sonnet 5.6 等模型上，对话中途改 `tools`，会让之前的思考块失效，可能返回 400。建议新定义只用在新对话里，已经报错的看[思考块报错的处理方法](../claude-api-thinking-blocks-cannot-be-modified-fix/)。

**报 `tool_use ids were found without tool_result blocks`，是同一个问题吗？** 不是，那是漏回了结果，看[这一篇](../claude-api-tool-use-without-tool-result-fix/)。

想用另一个 Claude 入口对照测试，可以[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-tool-not-called-wrong-parameters-fix&utm_content=footer)，在控制台「令牌」页创建 Key，Anthropic SDK 的 Base URL 填 `https://api.openlux.ai`（不带 `/v1`）。工具定义本身的问题，换入口也要先改好。

## 同专题文章

- [Excel、Word、PPT、Outlook 里的 Claude 加载项怎么接入 Claude 中转 API：Gateway 地址、令牌与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-for-excel-word-outlook-relay-api-gateway-setup/)
- [Claude API 的 web_search 搜不到结果怎么办：200 响应里的 max_uses_exceeded、too_many_requests、query_too_long 与 400「未启用」逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-web-search-tool-result-error-max-uses-exceeded-fix/)
- [Claude Files API 报 400 怎么办：上传的文件不能下载、file_id 和内容块类型不匹配、文件名不合规、生成的文件拿不到](https://a37836323.github.io/openlux-api-guides/news/claude-files-api-400-not-downloadable-invalid-file-type-fix/)
- [Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应](https://a37836323.github.io/openlux-api-guides/news/claude-message-batches-errored-expired-results-fix/)
- [Claude API 发送 PDF 被拒或读不全怎么办：超过 100 / 600 页、加密 PDF、organization_media_urls_disabled 与 docx 不支持](https://a37836323.github.io/openlux-api-guides/news/claude-api-pdf-page-limit-encrypted-url-disabled-fix/)
- [Claude Plugins API：Git 同步出新版本后，为什么成员仍在用旧版？](https://a37836323.github.io/openlux-api-guides/news/claude-plugins-api-git-sync-served-version/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
