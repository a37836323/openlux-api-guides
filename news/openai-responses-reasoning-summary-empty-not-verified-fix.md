---
layout: default
title: "OpenAI 推理摘要拿不到怎么办：summary 是空数组、报 400「must be verified to generate reasoning summaries」逐项排查"
description: "OpenAI Responses API 的推理摘要 summary 是空数组，或报 400「Your organization must be verified to generate reasoning summaries」怎么办：参数写法、组织验证、空摘要处理与流式事件逐项排查。"
permalink: /news/openai-responses-reasoning-summary-empty-not-verified-fix/
date: 2027-01-01
---

> 更新日期：2027-01-01 · 一手来源：[OpenAI 推理模型官方文档](https://developers.openai.com/api/docs/guides/reasoning)

# OpenAI 推理摘要拿不到怎么办：summary 是空数组、报 400「must be verified to generate reasoning summaries」逐项排查

**直接结论**：想从 OpenAI 推理模型拿到「思考过程」的文字，要用 Responses API，并在请求里写 `"reasoning": {"summary": "auto"}`。写了仍然是 `"summary": []`，不一定是故障：[OpenAI 推理模型文档](https://developers.openai.com/api/docs/guides/reasoning)写明，即使设成 `auto`，模型也可能不返回推理项，或者返回空的 `summary` 数组。如果是 400 且提到 `must be verified to generate reasoning summaries`，才是组织验证的问题。

本文适用于调用 `/v1/responses` 的程序，资料核对日期为 2027 年 1 月 1 日。代码用 openai Python 3.77.0 对本地模拟响应跑过，没有用真实 Key 调用模型。

## 先对号入座：五种「看不到摘要」

| 你看到的现象 | 原因 | 怎么改 |
|---|---|---|
| 400，`param` 是 `reasoning.summary`，提到 `must be verified` | 组织没有完成验证，或验证的不是这个 Key 所属的组织 | 完成验证；暂时去掉 `summary` 也能先恢复调用 |
| 有 `reasoning` 项，`summary` 是 `[]`，请求里没写 `summary` | 没有请求摘要 | 加 `"summary": "auto"` |
| 写了 `auto`，`summary` 还是 `[]`，正文正常 | 官方说明的正常情况 | 程序允许摘要为空，正文单独显示 |
| 用的是 Chat Completions | 这个接口不提供推理摘要 | 改用 Responses API |
| 非流式有摘要，流式界面没有 | 前端只处理了正文事件 | 处理 `response.reasoning_summary_text.delta` |

有一点先说清楚：拿到的始终是**摘要**。官方文档写明 API 不提供原始推理内容，换参数也拿不到完整思维链。

## 第一步：把参数写对

下面是最小请求。`effort` 建议显式写上，因为 API 参考说明，不写时有的模型默认是 `none`，也就是不推理，自然没有摘要。

```bash
curl https://api.openai.com/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-6.3-astra",
    "input": "一个水池，甲管 6 小时注满，乙管 9 小时注满，两管同开几小时注满？",
    "reasoning": {"effort": "medium", "summary": "auto"}
  }'
```

容易写错的地方：

- `summary` 要放在 `reasoning` 对象里面，不是请求体顶层；
- 可选值是 `auto`、`concise`、`detailed`。官方说明摘要格式因模型而异，`auto` 会选该模型支持的最详细一档，不确定时用它；
- 旧代码里的 `generate_summary` 已标为弃用，改成 `summary`。

## 第二步：处理 400「must be verified」

下面的报错来自一位通过 Azure Foundry 调用 o4-mini 的用户在 GitHub 上[贴出的原文](https://github.com/Azure-Samples/ai-model-start/issues/13)：

```text
Your organization must be verified to generate reasoning summaries.
Please go to: https://platform.openai.com/settings/organization/general
and click on Verify Organization. If you just verified, it can take up
to 15 minutes for access to propagate.
```

同一条错误里，`type` 是 `invalid_request_error`，`param` 是 `reasoning.summary`，`code` 是 `unsupported_value`。只看 `code` 容易误以为是 `auto` 这个值写错了，要连 `message` 一起看。

按这个顺序处理：

1. 到 OpenAI 平台的[组织设置页](https://platform.openai.com/settings/organization/general)看验证状态。推理文档提示，在最新的推理模型上使用摘要之前，可能需要先完成组织验证。
2. 确认报错请求用的 Key 就属于这个组织。[组织验证帮助页](https://help.openai.com/en/articles/10910291-api-organization-verification)说明，一个组织通过，不代表另一个组织也开通。
3. 刚验证完就等一等再试。报错里写的是最多 15 分钟，帮助页只说状态同步需要时间，没有给出保证时限。
4. 业务等不了，就先删掉 `summary` 字段，其他参数不动。这样只是不返回摘要，模型照常推理和回答。

如果报的是 `must be verified to stream this model`，那是流式输出的限制，看[这篇排查](../openai-organization-verified-stream-error/)。

## 第三步：代码要允许摘要为空

常见的写法是直接取 `response.output[0].summary[0].text`。只要这一轮没有推理项，或者摘要为空，这行就会抛异常，连正常的回答也一起丢了。官方建议把助手消息单独处理，这样没有摘要也能显示回答。

```python
def split_response(response):
    """返回 (推理摘要, 正文, 诊断信息)。没有摘要不算失败。"""
    summaries, reasoning_items = [], 0
    for item in response.output:
        if item.type != "reasoning":
            continue
        reasoning_items += 1
        for part in item.summary or []:
            if part.type == "summary_text" and part.text:
                summaries.append(part.text)

    usage = response.usage
    details = usage.output_tokens_details if usage else None
    info = {
        "status": response.status,
        "reasoning_items": reasoning_items,
        "reasoning_tokens": details.reasoning_tokens if details else None,
    }
    return "\n\n".join(summaries), response.output_text, info
```

拿到 `info` 后这样判断：

- `reasoning_tokens` 大于 0、摘要为空：模型推理过，只是这次没给摘要；
- `reasoning_tokens` 是 0：这一轮没有推理。检查 `effort` 是不是 `none`，或者问题太简单；
- `status` 是 `incomplete`、正文也是空的：先看是不是输出上限被推理用完了，见 [max_output_tokens 被用光的处理方法](../openai-responses-incomplete-max-output-tokens-fix/)。

看不到摘要不等于没花钱。官方说明推理 token 虽然不可见，但会占用上下文窗口，并按输出 token 计费。

## 第四步：流式输出要多接一类事件

摘要和正文走的是不同事件。只监听 `response.output_text.delta` 的前端，请求参数写对了也看不到摘要。

| 事件 | 含义 |
|---|---|
| `response.reasoning_summary_part.added` | 新开一段摘要，一次回答可以有多段 |
| `response.reasoning_summary_text.delta` | 摘要文字的增量 |
| `response.reasoning_summary_text.done` | 这一段摘要的完整文字 |
| `response.output_text.delta` | 正文的增量 |

```python
def stream_answer(client, **kwargs):
    """分开收集摘要和正文；返回 (摘要, 正文, 最终 response 或 None)。"""
    parts, answer, final = [], [], None
    with client.responses.create(stream=True, **kwargs) as stream:
        for event in stream:
            if event.type == "response.reasoning_summary_part.added":
                parts.append("")
            elif event.type == "response.reasoning_summary_text.delta":
                if not parts:
                    parts.append("")
                parts[-1] += event.delta
            elif event.type == "response.output_text.delta":
                answer.append(event.delta)
            elif event.type in (
                "response.completed", "response.incomplete", "response.failed"
            ):
                final = event.response
            elif event.type == "error":
                raise RuntimeError(event.message)
    return "\n\n".join(p for p in parts if p), "".join(answer), final
```

要实时显示，就在两个 `delta` 分支里把 `event.delta` 发给界面。界面上「正在思考」的提示不要只靠摘要事件触发：摘要可能整轮都不出现，应当在请求发出后就显示，收到第一段正文或流结束时关掉。

## 走中转或自建网关时，多查两处

- **接口要对**。推理摘要是 Responses API 的功能，OpenAI 的[迁移对照表](https://developers.openai.com/api/docs/guides/migrate-to-responses)里，Chat Completions 一栏标的是不支持。客户端如果只会发 `/v1/chat/completions`，加这个参数没有意义。
- **回显不等于生效**。有用户报告过，[vLLM 的 Responses 接口](https://github.com/vllm-project/vllm/issues/63184)接受并回显了 `reasoning.summary`，返回的 `summary` 却一直是空数组。判断有没有摘要，要看 `output` 里有没有 `summary_text`，不要看响应顶层的 `reasoning` 字段。

用 OpenLux 时，Responses 协议的 Base URL 填 `https://api.openlux.ai/v1`，Key 在控制台「令牌」页创建，模型要选价格页标注支持 `openai-response` 的。中转使用的上游组织不归你管，遇到 `must be verified` 时在自己的 OpenAI 后台验证没有用，把报错里的 request id 发给服务商处理。我们没有用真实 Key 测过各模型在 OpenLux 上返回摘要的情况，接入前请先用第一步的请求自己试一次。

## 怎么确认修好了

1. 用第一步的请求，换一道需要多步推理的题，返回 200，不再有 400。
2. `output` 里能找到 `type` 为 `reasoning` 的项，`summary` 里有 `summary_text`。一次没有就多试几次，不要凭单次结果下结论。
3. 故意问一个很简单的问题，即使没有摘要，程序也能正常显示正文、不抛异常。
4. 多轮对话中，`summary` 为空的推理项不要当成废数据删掉。自己维护历史时，`output` 里的每一项都要原样带回；漏掉会引发的报错见[缺少 reasoning 项的 400 排查](../openai-responses-item-without-required-reasoning-item-fix/)。

需要用 Responses 协议调用 GPT 系列模型，可以[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-responses-reasoning-summary-empty-not-verified-fix&utm_content=footer)，创建令牌后按第一步的请求验证。

## 同专题文章

- [Responses API 报 400「Invalid value: 'text'. Supported values are: 'input_text'…」「Missing required parameter: 'tools[0].name'」怎么办：Chat 写法逐项改](https://a37836323.github.io/openlux-api-guides/news/openai-responses-invalid-value-text-input-text-tools-name-fix/)
- [Responses API 报 400「was provided without its required 'reasoning' item」怎么办：推理项丢失、历史截断、流式中断逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-item-without-required-reasoning-item-fix/)
- [OpenAI Agents SDK TypeScript 版怎么接入 OpenAI 兼容 / Claude 中转 API：baseURL、setOpenAIAPI、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-typescript-relay-api-baseurl-setup/)
- [OpenAI file_search 检索不到内容、向量库文件卡在 in_progress 或 failed 怎么办：状态、last_error、过滤条件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-file-search-vector-store-in-progress-failed-no-results-fix/)
- [OpenAI Code Interpreter 报 400「Container is expired.」、cfile_ 文件下载不到怎么办：20 分钟过期、重建容器与及时取回文件](https://a37836323.github.io/openlux-api-guides/news/openai-code-interpreter-container-expired-cfile-download-fix/)
- [OpenAI Webhook 验签失败、报 InvalidWebhookSignatureError 怎么办：原始请求体、签名密钥与时间戳逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-webhook-invalid-signature-error-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
