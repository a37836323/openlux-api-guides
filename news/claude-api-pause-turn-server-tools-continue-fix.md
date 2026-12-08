---
layout: default
title: "Claude API 用 web_search、代码执行时回答没写完、stop_reason 是 pause_turn 怎么办：把 content 原样回传续上，tools、container 不能变"
description: "Claude API 用 web search、web fetch、代码执行等服务端工具时返回 stop_reason: pause_turn、回答没写完的处理：服务端循环默认 10 次迭代上限，按官方写法把 content 原样回传、tools 不变、不加 user 消息、带回 container ID，并列出丢 encrypted_content、漏掉暂停响应导致 400 等 6 个常见错误写法与验证方法。"
permalink: /news/claude-api-pause-turn-server-tools-continue-fix/
date: 2026-12-09
---

> 更新日期：2026-12-09 · 一手来源：[Anthropic 官方文档：Server tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools)

# Claude API 用 web_search、代码执行时回答没写完、stop_reason 是 pause_turn 怎么办：把 content 原样回传续上，tools、container 不能变

先说结论：Claude API 返回 `stop_reason: "pause_turn"`，**不是报错，也不是回答写完了**，而是服务端工具（web search、web fetch、代码执行等）在 API 内部循环调用时达到了迭代上限，这一轮被暂停了。官方给的处理方法是：把这次响应的 `content` **原样**作为一条 `assistant` 消息加回 `messages`，带上**和上次相同的 `tools`**，**后面不要再加 `user` 消息**，再发一次请求，Claude 就会接着这一轮往下做；如果响应里有 `container`，还要把它的 ID 一起传回去。

本文依据 Anthropic 官方文档 [Server tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools)、[Stop reasons and fallback](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons) 和 [Web search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) 整理，适用于直接调用 Messages API（`/v1/messages`）并在 `tools` 里加了服务端工具的开发者。回答因为 `max_tokens` 被截断的情况，请看 [Claude API 回答只出一半、stop_reason 是 max_tokens 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-max-tokens-truncated-fix/)；web fetch 续轮报 400 的情况，请看 [Claude API 带 web_fetch 工具报 400 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-api-web-fetch-400-error-fix/)。

## 先确认：你遇到的是不是 pause_turn

很多人看到的现象是“搜了几次就停了”“回答只说了一半”“代码执行跑到一半没结果”。先看响应里的 `stop_reason`，不同取值的处理完全不同：

| stop_reason | 官方说明的含义 | 该怎么做 |
|---|---|---|
| `end_turn` | Claude 正常写完了这一轮 | 直接使用结果 |
| `pause_turn` | 服务端工具循环达到迭代上限，这一轮被暂停 | 把 `content` 原样回传，继续这一轮（本文） |
| `tool_use` | Claude 要调用**你自己的**工具 | 执行工具，回传 `tool_result` |
| `max_tokens` | 输出达到了你设的 `max_tokens` | 调大 `max_tokens` 或续写 |
| `model_context_window_exceeded` | 输出填满了模型的上下文窗口 | 按截断处理 |
| `refusal` | Claude 拒绝回答 | 看 `stop_details`，按官方说明改提示词或换模型重试 |

两条容易混的规则，官方都写明了：

- Claude 停下来调用**你运行的工具**时，`stop_reason` 一定是 `tool_use`，**不会**是 `pause_turn`。
- 同一组并行调用里既有服务端工具、又有你的工具时，API 先不执行服务端工具，返回的也是 `tool_use`。这种情况要回传 `tool_result`，不是本文的续法。

## 为什么会出现 pause_turn

用了 web search 这类服务端工具后，API 会在服务器内部跑一个“采样 → 调工具 → 再采样”的循环，你在响应里能看到 `server_tool_use` 块和对应的结果块（如 `web_search_tool_result`），但不需要自己执行工具。Stop reasons 文档说明，这个循环**每个请求默认最多 10 次迭代**，达到上限就返回 `pause_turn`；Server tools 文档也说明，长时间运行的一轮可能被暂停。

所以，需要多次搜索的对比、调研类问题，或者代码执行要跑很多步的任务，更容易碰到 `pause_turn`。这不是 Key、余额或网络的问题，不用重试原请求，也不要从头再问一遍。

## 正确的续轮写法

按官方文档，续上一个暂停的轮次要满足四点：

1. **原样回传**：保留之前的所有消息，把这次响应的 `content` 不做任何修改地作为 `assistant` 消息加进去，包括末尾那个还没有结果块的 `server_tool_use` 块。
2. **不加 user 消息**：`assistant` 消息后面直接发请求，不要再补一句“继续”。
3. **tools 不变**：带上和上次相同的 `tools`。官方说明，暂停的轮次可能以一个还没执行的 `server_tool_use` 结尾，续轮里缺了这个工具，API 会返回校验错误。
4. **container 带回去**：响应里有 `container`（例如用了代码执行工具）时，把它的 ID 传回去；不传的话会开一个新容器，这一轮前面生成的文件就丢了。

官方给的 Python 写法（节选，注释为本文所加）：

```python
def handle_server_tool_conversation(client, user_query, tools, max_requests=5):
    messages = [{"role": "user", "content": user_query}]
    container_id = None
    for _ in range(max_requests):
        response = client.messages.create(
            model="claude-opus-5-5",
            max_tokens=4096,
            messages=messages,
            tools=tools,
            container=container_id,
        )
        if response.stop_reason != "pause_turn":
            return response
        # 原样加回 assistant 内容，不加 user 消息
        messages.append({"role": "assistant", "content": response.content})
        if response.container:
            container_id = response.container.id
    return response
```

官方提醒，这个函数返回的只是**最后一段**响应。要给用户展示完整的一轮，或者接着往下聊，要把每次暂停时的响应也保留下来。

## 最常见的 6 个错误写法

| 错误写法 | 后果（官方说明） | 改法 |
|---|---|---|
| 没检查 `stop_reason`，把暂停时的半截内容当最终答案 | 用户只看到一半回答 | 每次响应都检查，是 `pause_turn` 就继续 |
| 续轮时在 `assistant` 后面加一条“请继续” | 不符合官方续轮要求 | 去掉这条 `user` 消息 |
| 只把文本取出来回传，丢了 `server_tool_use`、搜索结果块或其中的 `encrypted_content` | 搜索结果的 `encrypted_content` 缺失或被改动时，请求返回 400 校验错误 | 回传 SDK 返回的完整 `content` |
| 续轮时删掉或改了服务端工具定义 | 返回校验错误 | 用同一份 `tools` |
| 用了代码执行却没传 `container` | 新开容器，前面的文件丢失 | 把 `response.container.id` 传回去 |
| 多次暂停后只保留最后一次的响应 | 续轮只含新内容，漏掉更早的暂停响应会丢失那部分工作，还可能返回 400 | 按顺序保留每一次暂停的响应 |

另外，续轮也可能再次暂停。官方建议像普通重试循环一样**设置续轮次数上限**（官方示例最多发 5 次请求），到上限还在暂停就停下来，把已有内容和状态记录下来，不要无限循环。

## 和次数、批处理、超时有关的几点

- **`max_uses` 按整轮计算**：Web search 文档说明，一轮可以跨多个请求，从 `pause_turn` 续上的请求仍算同一轮，前面请求里的搜索次数也计入 `max_uses`（通过动态过滤、在代码执行里发起的搜索除外）。超出后，搜索结果块里会出现 `max_uses_exceeded` 错误码，HTTP 状态仍是 200。
- **用量看 usage**：搜索次数记在 `usage.server_tool_use.web_search_requests`，搜索结果按输入 token 计费，费用以官网价格页为准。续轮越多，回传的历史越长，输入 token 也越多。
- **Message Batches 也会暂停**：Server tools 文档说明，批处理里服务端工具循环的单轮迭代上限更高，但达到上限同样以 `pause_turn` 结束，需要用返回的内容再提交一个后续请求。
- **客户端超时**：官方 C# 示例的注释提醒，服务端工具的一轮可能运行几分钟，可能超过 SDK 默认的超时时间。如果你看到的是客户端超时而不是 `pause_turn`，先把 SDK 的超时调长。

## 改完怎么验证

1. 用一个需要多次搜索的问题（比如同时对比几家产品）发请求，记录每次响应的 `stop_reason`。
2. 遇到 `pause_turn` 时，程序自动续轮，续轮请求里 `messages` 的最后一条是 `assistant`，`tools` 与首轮一致，有 `container` 时带上了它的 ID。
3. 最终响应的 `stop_reason` 是 `end_turn`（或其他非 `pause_turn` 的值），正文完整，带有搜索引用（`web_search_result_location`）。
4. 整个过程没有 400；续轮次数在你设定的上限以内。
5. 把各次暂停的响应和最终响应拼起来展示，用户能看到完整的一轮回答。

## 开始使用

处理好 `pause_turn`，Claude 的联网搜索和代码执行任务就不会停在半路。续轮逻辑只在你的程序里，和请求发到哪个 Base URL 无关；如果通过中转调用 Messages API，先确认中转是否支持你要用的服务端工具，再按本文写续轮。还没有令牌的话，可以先 [注册 OpenLux 并创建令牌](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-pause-turn-server-tools-continue-fix&utm_content=footer)，Anthropic Messages 协议的 Base URL 填 `https://api.openlux.ai`（不带 `/v1`）。

## 同专题文章

- [Anthropic TypeScript SDK 怎么接入 Claude 中转 API：baseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-typescript-sdk-relay-api-base-url-setup/)
- [Terraform 管理 Claude Platform 时找不到资源怎么办？工作区、服务账号和 Managed Agents 支持范围说明](https://a37836323.github.io/openlux-api-guides/news/claude-terraform-provider-beta-setup/)
- [Claude API 返回的 thinking 是空字符串、看不到思考过程怎么办：display 默认 omitted，改 summarized 或 updates](https://a37836323.github.io/openlux-api-guides/news/claude-api-thinking-empty-display-omitted-fix/)
- [Claude API 报 403「The account linked to this API key does not have permission for this endpoint」怎么办：工作区角色、Key 归属与 402 billing_error 逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-403-permission-error-402-billing-error-fix/)
- [Anthropic Python SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-python-sdk-relay-api-base-url-setup/)
- [Claude API 报 400「You have reached your specified API usage limits」怎么办：自设消费限额、工作区限额与 429 月度上限怎么区分](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-specified-api-usage-limits-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
