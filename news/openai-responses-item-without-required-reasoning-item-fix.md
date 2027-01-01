---
layout: default
title: "Responses API 报 400「was provided without its required 'reasoning' item」怎么办：推理项丢失、历史截断、流式中断逐项排查"
description: "Responses API 报 400「was provided without its required 'reasoning' item」或「without its required following item」怎么办：按报错里的 msg_、fc_、rs_ ID 判断缺哪一项，修正历史保存、截断和流式中断，附 Python 代码和坏历史的抢救办法。"
permalink: /news/openai-responses-item-without-required-reasoning-item-fix/
date: 2026-12-31
---

> 更新日期：2026-12-31 · 一手来源：[OpenAI 推理模型官方文档](https://developers.openai.com/api/docs/guides/reasoning)

# Responses API 报 400「was provided without its required 'reasoning' item」怎么办：推理项丢失、历史截断、流式中断逐项排查

这个 400 的意思是：你回传的对话历史不完整。推理模型的一次输出里，推理项（`rs_` 开头）和它后面的消息、工具调用是一起产生的，你只传回了其中一部分。

处理办法按情况选一个：

1. **能让服务端保存历史**：改用 `previous_response_id`，每轮只传新内容。
2. **自己维护历史**：把每次 `response.output` 里的所有项按原顺序全部追加，不要只挑文本或工具调用。
3. **历史已经坏了**：原样重试没有用。退回到上一个完整的轮次，或者用下文的函数把旧历史转成不带 ID 的普通内容。

本文适用于直接调用 `/v1/responses` 的程序，也说明了 Codex、Cline 这类客户端和中间网关该怎么查。规则依据 OpenAI 的[推理模型指南](https://developers.openai.com/api/docs/guides/reasoning)、[对话状态指南](https://developers.openai.com/api/docs/guides/conversation-state)和[函数调用指南](https://developers.openai.com/api/docs/guides/function-calling)。官方错误码页没有单独解释这条报错，来自 GitHub 用户报告的内容会注明。文中 Python 代码用 SDK 3.76.1 和模拟数据离线跑过，没有调用真实接口。

## 先看清是哪一种报错

两条报错很像，缺的东西正好相反：

| 报错原文 | 缺什么 | 常见原因 |
|---|---|---|
| `Item 'msg_…' of type 'message' was provided without its required 'reasoning' item: 'rs_…'` | 有消息，缺它前面的推理项 | 只保存了消息；截断历史时切掉了推理项 |
| `Item 'fc_…' of type 'function_call' was provided without its required 'reasoning' item: 'rs_…'` | 有工具调用，缺推理项 | 工具循环里只回传了调用和结果 |
| `Item 'ws_…' of type 'web_search_call' was provided without its required 'reasoning' item: 'rs_…'` | 有搜索记录，缺推理项 | 网关或程序去掉了推理项 |
| `Item 'rs_…' of type 'reasoning' was provided without its required following item` | 有推理项，缺它后面的内容 | 流式输出被打断，只存下了推理项 |

报错里的两个 ID 就是线索。在你保存的历史里搜这两个 ID，会有三种结果：

- **`rs_` 找不到**：保存或截断时丢了，看「原因一」和「原因二」。
- **两个都在，但 `rs_` 排在后面**：顺序错了。[Codex 的一个 issue](https://github.com/openai/codex/issues/33044) 里，用户贴出的分析就是消息先落盘、推理项晚到了两秒多。
- **历史里都正常，发出去的请求里却没有**：中间有框架或网关改了请求，看「原因四」。

## 原因一：只保存了文本或工具调用

最常见的错误写法，是从 `response.output` 里只挑 `message` 或 `function_call` 存起来。函数调用指南写明，推理模型随工具调用一起返回的推理项，必须和工具结果一起传回。

下面的写法保留全部输出，并且等整轮结束才写进历史：

```python
import json

def run_turn(client, history, user_text, tools, run_tool, model="gpt-6.3-astra"):
    pending = [{"role": "user", "content": user_text}]
    while True:
        resp = client.responses.create(
            model=model, input=history + pending, tools=tools, store=False
        )
        if resp.status != "completed":
            raise RuntimeError(f"本轮未完成：{resp.status}")
        pending += [item.to_dict(mode="json") for item in resp.output]
        calls = [i for i in resp.output if i.type == "function_call"]
        if not calls:
            history += pending
            return resp.output_text
        for call in calls:
            result = run_tool(call.name, json.loads(call.arguments))
            pending.append({
                "type": "function_call_output",
                "call_id": call.call_id,
                "output": json.dumps(result, ensure_ascii=False),
            })
```

三个要点：

- **用 `to_dict(mode="json")` 转成字典再存。** OpenAI 的仓库贡献者在[相关 issue 的回复](https://github.com/openai/openai-openapi/issues/536)里给的就是这种写法，或者直接 `history.extend(response.output)`；普通的 `model_dump()` 会多带出没有设置过的默认值。
- **不要自己补一条空消息去凑对。** 同一条回复明确说，不要插入占位消息。
- **中途失败时 `history` 不变**，不会留下半截内容。但工具可能已经执行过，下单、写文件这类操作要自己防重复。

`store=False` 时，推理项默认带有加密内容 `encrypted_content`，原样传回即可，不要改动。用 Node 的话，官方示例是用 `openai/lib/responses/ResponseInputItems` 里的 `toResponseInputItems(response.output)` 转换后追加。

## 原因二：按条数截断历史

「只留最近 20 条」很容易正好切在推理项和消息之间。这种错时有时无，对话长了才出现。

截断要以用户消息为边界，整轮保留或整轮丢弃：

```python
def keep_last_turns(history, turns):
    starts = [i for i, x in enumerate(history) if x.get("role") == "user"]
    if turns < 1 or len(starts) <= turns:
        return list(history)
    head = [x for x in history[:starts[0]] if x.get("role") in ("developer", "system")]
    return head + history[starts[-turns]:]
```

用框架时也要检查它怎么截断。OpenAI Agents SDK（Python）的 `SessionSettings(limit=N)` 就是按条数取历史，[有用户报告](https://github.com/openai/openai-agents-python/issues/5507)它会触发这个 400。我们用 0.30.0 版离线检查了 SDK 拼出来的请求内容：窗口从普通消息开始时，SDK 已经去掉了那条消息的 ID；从 `function_call` 或 `web_search_call` 开始时，ID 仍然保留，前面的推理项却没有了。用到工具的会话，不要只靠 `limit` 控制长度。

截断不报错，也不等于没有影响。官方说明，从 GPT-6.2 起，改动推理项之前的历史，API 会把后面的推理项移除，响应的 `input_transformations` 里会写 `prefix_mismatch`。长对话更推荐用官方的[压缩功能](https://developers.openai.com/api/docs/guides/compaction)。

## 原因三：流式输出被打断

用户点了停止、网络断开，程序却把已收到的部分存进了历史，就可能只剩一个 `rs_` 推理项。Codex 的[一个 issue](https://github.com/openai/codex/issues/5778) 里，使用 Azure 托管模型的用户在模型思考时打断，之后每条消息都返回 400。

- **只在收到 `response.completed` 后保存**，直接用事件里 `response.output` 的完整列表，顺序也不会错。
- **逐项保存时用 `response.output_item.done`**，不要用 `response.output_item.added`。前面那位贡献者提醒，后者的加密内容可能还不完整。
- **没有完成的那一轮整个丢掉**，保留用户的问题，重新发一次。

如果用的是 Agents SDK，又遇到「缺少后续项」这一种，官方文档提供了 `reasoning_item_id_policy="omit"`：保留推理内容，去掉推理项的 ID。它只处理 SDK 自己生成的后续输入，不会改你手动传进去的历史。

## 原因四：中间的网关或框架去掉了推理项

程序没有问题，换了地址才报错，就要看请求在路上有没有被改过。[vLLM Semantic Router 的一个 issue](https://github.com/vllm-project/semantic-router/issues/9028) 记录了完整过程：网关去掉了加密推理项，却留下消息和工具调用的 ID，于是 Codex 每次工具循环的第二个请求都返回 400。修复代码已经合并，用它的话先升级。

排查方法：

1. 用同一段历史分别请求官方地址和网关地址。只有后者失败，问题就在网关。
2. 关掉网关的历史改写、上下文裁剪类插件，再试一次。
3. 对话中途不要切换服务商、地址或组织。官方说明，换组织或换到不兼容的模型后，API 会移除原来的推理项。
4. 客户端支持的话，可以改走 Chat Completions。它的消息里没有这种项目 ID，不会触发这条报错。但推理指南写明，GPT-6 Astra 等新模型在 Chat Completions 里不支持函数调用，要用工具就仍得走 Responses，先查所用模型的说明。

## 历史已经坏了怎么救

首选退回到上一个完整的轮次。如果旧对话必须保留，可以把它转成不带 ID 的普通内容，让接口把它当作新输入：

```python
def plain_history(items):
    kept, dropped = [], []
    for item in items:
        kind = item.get("type") or "message"
        if kind == "compaction":
            raise ValueError("历史里有压缩项，请从压缩点之后的完整轮次恢复")
        if kind == "message" and item.get("role") == "assistant":
            parts = item["content"]
            if not isinstance(parts, str):
                parts = "".join(p.get("text") or p.get("refusal") or "" for p in parts)
            new = {"role": "assistant", "content": parts}
            if item.get("phase"):
                new["phase"] = item["phase"]
            kept.append(new)
        elif kind in ("message", "function_call", "function_call_output",
                      "custom_tool_call", "custom_tool_call_output"):
            kept.append({k: v for k, v in item.items() if k != "id"})
        else:
            dropped.append((kind, item.get("id")))
    return kept, dropped
```

使用前要知道它的代价：

- **推理项会全部丢掉**，模型看得到之前说过什么，但接不上当时的思考。所以它只适合抢救旧对话，不要每轮都用。
- **搜索、代码执行这类托管工具的记录也会丢掉**，因为它们离开 ID 就不能回传。返回的 `dropped` 列出了丢掉的项，请检查一遍。
- **`call_id` 必须保留**，它负责把工具调用和结果对上。

去掉 ID 是上述网关项目采用的修法，不是 OpenAI 官方文档写的恢复步骤，请先拿一段副本试。

## 用 Codex、Cline 等客户端时怎么办

你改不了客户端拼请求的方式，按这个顺序试：

1. 重启客户端再继续原会话。Codex 有用户反映这样能暂时恢复。
2. 不行就新开会话，把旧会话的结论和待办用文字贴过去。
3. 升级客户端，再看问题是否还在。
4. 去掉自定义地址，用官方地址跑同样的操作，分清是客户端还是网关的问题。
5. 提交 issue 时附上版本号、模型名、报错原文，以及出错前有没有打断或用过搜索。

## 怎么确认修好了

1. 连续问三轮，其中至少一轮会调用工具，全部返回 200。
2. 打印第二轮请求的 `input`，每个 `fc_`、`msg_` 前面都能找到同一次响应里的 `rs_` 项（那次响应本来就没有推理项的除外）。
3. 在模型思考时主动打断一次，再发下一条消息，不报 400。
4. 把对话拉长到触发截断，再问一轮，仍然正常。

## 常见疑问

**报错是 `No tool output found for function call`，也按这篇查吗？** 不是，那是缺工具结果，看[这一篇](../responses-no-tool-output-found-fix/)。

**改用 `previous_response_id` 后提示找不到响应？** 通常是响应没有保存，看[这一篇](../openai-responses-previous-response-not-found-fix/)。

**可以把推理关掉来绕开吗？** 不建议。这样补不回历史里缺的那一项，而且 GPT-6 Astra、GPT-6.2 等模型不接受 `none` 这个推理强度。

想换一个 OpenAI 兼容入口做对照测试，可以[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-responses-item-without-required-reasoning-item-fix&utm_content=footer)，在控制台「令牌」页创建 Key，Base URL 填 `https://api.openlux.ai/v1`，请求路径是 `/v1/responses`。选模型前先看价格页，确认它支持 Responses 接口。我们没有用真实 Key 测过推理项在这个入口的多轮回传，请新开对话，先按上面的步骤跑一遍再正式使用。

## 同专题文章

- [Responses API 报 400「Invalid value: 'text'. Supported values are: 'input_text'…」「Missing required parameter: 'tools[0].name'」怎么办：Chat 写法逐项改](https://a37836323.github.io/openlux-api-guides/news/openai-responses-invalid-value-text-input-text-tools-name-fix/)
- [OpenAI 推理摘要拿不到怎么办：summary 是空数组、报 400「must be verified to generate reasoning summaries」逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-reasoning-summary-empty-not-verified-fix/)
- [OpenAI Agents SDK TypeScript 版怎么接入 OpenAI 兼容 / Claude 中转 API：baseURL、setOpenAIAPI、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-typescript-relay-api-baseurl-setup/)
- [OpenAI file_search 检索不到内容、向量库文件卡在 in_progress 或 failed 怎么办：状态、last_error、过滤条件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-file-search-vector-store-in-progress-failed-no-results-fix/)
- [OpenAI Code Interpreter 报 400「Container is expired.」、cfile_ 文件下载不到怎么办：20 分钟过期、重建容器与及时取回文件](https://a37836323.github.io/openlux-api-guides/news/openai-code-interpreter-container-expired-cfile-download-fix/)
- [OpenAI Webhook 验签失败、报 InvalidWebhookSignatureError 怎么办：原始请求体、签名密钥与时间戳逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-webhook-invalid-signature-error-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
