---
layout: default
title: "Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查"
description: "Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」或「messages with role 'tool' must be a response to a preceeding message」时，按漏回结果、中断、裁剪历史、插入消息四种情况排查，附检查和修复历史的 Python 函数。"
permalink: /news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/
date: 2026-12-23
---

> 更新日期：2026-12-23 · 一手来源：[DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/guides/tool_calls/)

# Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查

这条报错说的是**你发出去的 `messages` 历史不完整**：某条 assistant 消息里有 `tool_calls`，但紧跟在它后面的 `tool` 消息没有把每个 `tool_call_id` 都回上。原样重试不会好，要改历史：每个调用补一条 `role: "tool"` 的消息，`tool_call_id` 填调用的 `id`，中间不要夹别的消息。

它还有一条方向相反的「孪生」报错：`messages with role 'tool' must be a response to a preceeding message with 'tool_calls'`（`preceeding` 是报错原文的拼写）。意思是有 `tool` 结果，前面却找不到发起它的调用，多半是裁剪历史时把前半截删了。

本文适用于 OpenAI 格式的 Chat Completions 接口（`/v1/chat/completions`），包括 DeepSeek 等兼容接口。用的是别的接口，请看对应的篇目：

- Responses API 报 `No tool output found for function call`：看[这一篇](../responses-no-tool-output-found-fix/)。
- Claude Messages API 报 `tool_use ids were found without tool_result`：看[这一篇](../claude-api-tool-use-without-tool-result-fix/)。

## 官方规则：一次调用配一条结果，紧跟着放

DeepSeek 的 [Tool Calls 文档](https://api-docs.deepseek.com/zh-cn/guides/tool_calls/)把规则写得最直接：带 `tool_calls` 的 assistant 消息后面，必须紧跟每次调用对应的一条 `tool` 消息，且 `tool_call_id` 要匹配；API 会校验配对关系，并拒绝重复 ID。

LangChain 为这类错误单独写了一页 [INVALID_TOOL_RESULTS 排错文档](https://docs.langchain.com/oss/python/langchain/errors/INVALID_TOOL_RESULTS)，列出三种原因：结果少了、同一个 ID 回了多次或 ID 对不上、`tool` 消息前面没有调用。OpenAI 的[函数调用指南](https://developers.openai.com/api/docs/guides/function-calling)也说明，一次响应可能有零个、一个或多个调用，继续对话就要为每个调用返回结果。

正确的历史长这样，两个调用对应两条结果：

```json
[
  {"role": "user", "content": "北京和上海今天天气怎么样？"},
  {"role": "assistant", "content": null, "tool_calls": [
    {"id": "call_1", "type": "function",
     "function": {"name": "get_weather", "arguments": "{\"city\": \"北京\"}"} },
    {"id": "call_2", "type": "function",
     "function": {"name": "get_weather", "arguments": "{\"city\": \"上海\"}"} }
  ]},
  {"role": "tool", "tool_call_id": "call_1", "content": "晴，3 度"},
  {"role": "tool", "tool_call_id": "call_2", "content": "多云，8 度"}
]
```

## 先对号入座

把报错那次请求的 `messages` 打印出来，只看每条的 `role`、`tool_calls` 里的 `id` 和 `tool_call_id`，再对照下表：

| 历史里看到的 | 常见来由 | 怎么改 |
|---|---|---|
| 有 2 个调用，只有 1 条 `tool` | 代码只处理了 `tool_calls[0]` | 遍历所有调用，逐个回结果 |
| 有调用，后面直接是 `user` | 用户点了停止、程序超时或工具抛错，结果没写进历史 | 补一条说明失败或中断的结果 |
| `assistant` → `user` → `tool` | 工具还没跑完，新的用户消息先进了历史 | 把 `user` 挪到全部结果之后 |
| 开头或中间有一条孤立的 `tool` | 按条数或 token 裁剪历史，删掉了调用 | 整组保留或整组删除 |
| `tool_call_id` 对不上，或同一个 ID 回了两次 | 自己生成了新 ID，或重试时重复追加 | 原样使用调用里的 `id`，每个只留一条 |

这几种情况都有人报告过。比如 LangChain 有一条 issue 是[模型调用了没有注册的工具](https://github.com/langchain-ai/langchain/issues/42458)，框架没有补结果，下一次请求就报了 400；微软 agent-framework 有一条是[按条数裁剪 Redis 历史](https://github.com/microsoft/agent-framework/issues/9851)，只留下了 `tool` 消息。

## 第一步：循环里给每个调用都回结果

下面是工具循环的关键部分。`run_tool` 换成你自己的执行函数，参数要先校验：

```python
msg = response.choices[0].message
messages.append(msg)  # 原样追加，不要只存 content

for call in msg.tool_calls or []:
    try:
        args = json.loads(call.function.arguments)
        result = run_tool(call.function.name, args)
    except Exception as exc:
        result = {"error": str(exc)}  # 失败也要回
    messages.append({
        "role": "tool",
        "tool_call_id": call.id,
        "content": json.dumps(result, ensure_ascii=False),
    })
```

有三处容易出错：

- **assistant 消息要整条存回去**。只存 `content`，`tool_calls` 就丢了，后面的结果全变成孤立的 `tool`。DeepSeek 的[思考模式文档](https://api-docs.deepseek.com/zh-cn/guides/thinking_mode/)也建议直接追加整条消息；在思考模式下漏传 `reasoning_content`，会引出另一种 400。
- **工具报错、不认识的工具名、用户拒绝执行，都要回一条结果**，把原因写进 `content`，不能跳过。错误详情里如果有密钥或内部地址，先去掉再发。
- **全部结果都追加完，再发下一次请求**。工具并发执行时，等所有任务结束后再统一写进历史。

如果你的工具一次只能处理一个调用，可以在请求里设 `parallel_tool_calls: false`。OpenAI 的说明是，这样每轮只会有零个或一个调用。兼容接口是否支持这个参数，以服务商文档为准；它也只能避免漏回，解决不了中断和裁剪的问题。

## 第二步：检查并修好已经坏掉的历史

坏掉的历史存进数据库后，这个会话之后每次请求都可能继续报错，重启程序也没用。先用下面的函数定位，它要求 `messages` 里都是字典；如果存的是 Python SDK 的消息对象，先用 `model_dump(exclude_none=True)` 转一下：

```python
def check_tool_messages(messages):
    problems, waiting = [], set()
    for i, m in enumerate(messages):
        if m["role"] == "tool":
            call_id = m.get("tool_call_id")
            if call_id in waiting:
                waiting.remove(call_id)
            else:
                problems.append(f"第 {i} 条：结果 {call_id} 找不到对应的调用")
            continue
        if waiting:
            problems.append(f"第 {i} 条之前：还缺 {sorted(waiting)} 的结果")
            waiting = set()
        if m["role"] == "assistant":
            waiting = {c["id"] for c in m.get("tool_calls") or []}
    if waiting:
        problems.append(f"历史末尾：还缺 {sorted(waiting)} 的结果")
    return problems
```

返回空列表就是配对完整。有问题时，可以用下面的函数重排：能找到真实结果就挪回调用后面，找不到才补一条占位说明，孤立和重复的 `tool` 会被去掉。

```python
def repair_tool_messages(messages):
    fixed = []
    for i, m in enumerate(messages):
        if m["role"] == "tool":
            continue  # 结果统一跟在对应的调用后面
        fixed.append(m)
        if m["role"] != "assistant":
            continue
        found = {}
        for later in messages[i + 1:]:
            if later["role"] == "assistant":
                break
            if later["role"] == "tool":
                found.setdefault(later.get("tool_call_id"), later)
        for call in m.get("tool_calls") or []:
            fixed.append(found.get(call["id"]) or {
                "role": "tool",
                "tool_call_id": call["id"],
                "content": "调用被中断，结果未知",
            })
    return fixed
```

这两个函数只用构造的消息做过离线检查，没有调用真实接口。用之前注意两点：

- 先备份原历史，修复结果写到副本里，确认没问题再替换。
- **占位内容要写「结果未知」，不要写「成功」**。下单、付款、改文件这类操作，中断时可能已经执行了，先查业务记录再决定要不要重做。

## 第三步：裁剪历史时按整组删

只保留最近 N 条，很容易正好切在调用和结果中间。LangChain 的[短期记忆文档](https://docs.langchain.com/oss/python/langchain/short-term-memory)提醒，删消息后要确认历史仍然有效，多数服务商都要求带工具调用的 assistant 消息后面跟着对应的结果。

- **自己写裁剪**：把「带 `tool_calls` 的 assistant 消息 + 它的全部 `tool` 结果」当成一个整体，要么都留，要么都删。最省事的做法是只从某条 `user` 消息处切开。
- **用 LangChain**：[`trim_messages`](https://reference.langchain.com/python/langchain-core/messages/utils/trim_messages) 的说明建议用 `strategy="last"` 保留最近的消息，设 `start_on="human"` 让历史从用户消息开始，再用 `include_system=True` 保留系统消息。
- **裁剪完再检查一次**：发请求前跑一遍 `check_tool_messages`，有问题就别发，先记日志。

## 用的是现成客户端，改不了代码怎么办

1. 先新开一个会话，发同样的问题。新会话正常，说明是旧会话的历史坏了，不是 Key 或模型的问题。
2. 客户端支持编辑或回退的话，退到出错的那次工具调用之前再继续。
3. 工具运行时先别发新消息，也别点停止；如果每次停止后都会报错，升级客户端，再带上报错原文去它的仓库反馈。
4. 中间有协议转换的（例如把 Responses 请求转成 Chat Completions），也要查转换层。CC Switch 就有用户报告过，[工具返回前插进来的一条 user 消息](https://github.com/farion1231/cc-switch/issues/10599)让转换后的历史断开，之后每次请求都是 400。

## 怎么确认修好了

- 对准备发送的 `messages` 跑 `check_tool_messages`，返回空列表。
- 让模型一次调用两个工具，历史里能数出两个 `id` 和两条对应的 `tool` 消息，下一次请求正常返回。
- 故意让一个工具抛错，再在工具运行中点一次停止，两种情况之后都能继续对话。
- 把裁剪上限调小，连续聊十几轮，不再出现这两条报错。

OpenAI 的[错误码文档](https://developers.openai.com/api/docs/guides/error-codes)建议，遇到 400 先看 `error.code`、`error.param` 和 `error.message`，原因不清楚时不要重试。所以自动重试逻辑里应该排除这类 400，否则只会反复失败。

## 常见疑问

**换个模型能绕过去吗？** 不建议。历史仍然是断的，换到同样校验配对的接口还会报错。

**把 `tool_calls` 和 `tool` 消息全删掉行不行？** 可以让会话恢复，但模型会忘记之前查到的内容。必须这么做时，先把重要结果整理成一条普通文字消息。

**换成 GPT-6.2 之后工具调用不了，也是这个原因吗？** 不一定。那是另一个问题，看[GPT-6.2 的工具调用要走 Responses](../gpt-6-2-astra-sol-migration-tools-responses-fix/)。

想用另一个 OpenAI 兼容入口做对照，可以[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=chat-completions-tool-calls-must-be-followed-by-tool-messages-fix&utm_content=footer)，在控制台「令牌」页创建 Key，Base URL 填 `https://api.openlux.ai/v1`。先请求 `/v1/models` 确认地址和 Key 都对，再用一段新的、配对完整的历史测试。历史本身断了的话，换入口也要先修好。

## 同专题文章

- [huggingface_hub 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：base_url、api_key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/huggingface-hub-inferenceclient-relay-api-base-url-setup/)
- [LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langsmith-playground-relay-api-openai-compatible-endpoint-setup/)
- [Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/deepagents-code-dcode-relay-api-config-toml-setup/)
- [Gemini 编码 Agent 总生成过时 API 代码？接入 Docs MCP 和 Agent Skills 的处理方法](https://a37836323.github.io/openlux-api-guides/news/fix-outdated-gemini-api-code-with-docs-mcp/)
- [GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-app-byok-relay-api-provider-setup/)
- [GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-sdk-byok-relay-api-provider-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
