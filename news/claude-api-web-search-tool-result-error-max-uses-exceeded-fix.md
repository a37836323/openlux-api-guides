---
layout: default
title: "Claude API 的 web_search 搜不到结果怎么办：200 响应里的 max_uses_exceeded、too_many_requests、query_too_long 与 400「未启用」逐项排查"
description: "Claude API 的 web_search 没有返回搜索结果的逐项排查：200 响应里的 max_uses_exceeded、too_many_requests、query_too_long 等六个 error_code，以及 400 未启用、域名名单、encrypted_content 丢失和 pause_turn 续轮的改法。"
permalink: /news/claude-api-web-search-tool-result-error-max-uses-exceeded-fix/
date: 2026-12-27
---

> 更新日期：2026-12-27 · 一手来源：[Claude Docs: Web search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)

# Claude API 的 web_search 搜不到结果怎么办：200 响应里的 max_uses_exceeded、too_many_requests、query_too_long 与 400「未启用」逐项排查

先看 HTTP 状态码。返回 200 不代表搜索成功：搜索出错时，Claude API 照样返回 200，错误写在 `web_search_tool_result` 块的 `error_code` 里，只检查状态码会漏掉。返回 400 则是请求本身没被接受，可能是组织关掉了网页搜索、域名名单写错，或者回传历史时丢了 `encrypted_content`。

本文适用于在 Messages API 的 `tools` 里使用 `web_search` 工具的场景，依据是 Anthropic 官方的 [Web search tool 文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)，核对日期为 2026 年 12 月 27 日。

## 先按现象对号入座

| 你看到的现象 | 含义 | 处理方向 |
|---|---|---|
| 200，`content` 是对象，带 `error_code` | 这一次搜索失败 | 按下文的错误码表处理 |
| 200，`content` 是空列表 `[]` | 搜索成功，但没有匹配结果 | 放宽域名名单或换个问法，不是报错 |
| 200，没有任何 `server_tool_use` 块 | Claude 判断不需要搜索 | 在提示词里明确要求先搜索 |
| 200，有 `server_tool_use`，没有对应的结果块 | 搜索还没执行，这一轮没结束 | 看 `stop_reason`，按要求续轮 |
| 400，提示网页搜索未启用 | 组织管理员关掉了该功能 | 到 Console 的 Capabilities 页打开 |
| 400，与域名、地区或历史消息有关 | 请求参数不合法 | 按下文「返回 400」一节改 |

## 用一段代码把失败的搜索找出来

出错时，结果块长这样：

```json
{
  "type": "web_search_tool_result",
  "tool_use_id": "srvtoolu_a93jad",
  "content": {
    "type": "web_search_tool_result_error",
    "error_code": "max_uses_exceeded"
  }
}
```

正常时 `content` 是列表，出错时变成单个对象。如果程序直接按列表遍历，就可能抛异常，或者把错误当成「没搜到」。下面的 Python 函数先判断类型，再分类统计：

```python
def check_web_search(message):
    report = {"ok": 0, "empty": 0, "errors": [], "pending": []}
    finished = set()
    for block in message.content:
        if block.type != "web_search_tool_result":
            continue
        finished.add(block.tool_use_id)
        if not isinstance(block.content, list):
            report["errors"].append(block.content.error_code)
        elif block.content:
            report["ok"] += 1
        else:
            report["empty"] += 1
    for block in message.content:
        if block.type == "server_tool_use" and block.name == "web_search":
            if block.id not in finished:
                report["pending"].append(block.id)
    return report
```

把 `client.messages.create(...)` 的返回值传进去即可。`errors` 不为空就记日志；`pending` 不为空，说明还要续轮。流式输出也一样：结果块会在一个 `content_block_start` 事件里完整到达，在那里检查就行。

## 六个 error_code 分别怎么改

前两列来自官方文档，最后一列是据此给出的处理建议。

| `error_code` | 官方含义 | 建议 |
|---|---|---|
| `max_uses_exceeded` | 超过 `max_uses` 允许的次数 | 调高上限，或把问题拆小 |
| `too_many_requests` | 触发限流 | 降低并发，隔一段时间再试 |
| `query_too_long` | 搜索词超过长度上限 | 别让 Claude 拿整段原文去搜，要求用简短关键词 |
| `invalid_tool_input` | 搜索词参数无效 | 记下 `server_tool_use` 里的 `input.query`，再调整提示词 |
| `request_too_large` | 搜索请求太大，通常是域名名单太长 | 精简 `allowed_domains` 或 `blocked_domains` |
| `unavailable` | 服务内部错误 | 稍后重试，持续出现就带上请求 ID 反馈 |

官方说明，出错的搜索不收搜索费，但会占用 `max_uses` 的次数。

## max_uses_exceeded：次数是按「轮」算的

`max_uses` 限制的是一轮里的搜索次数，而一轮可能跨好几个请求。下面两种请求都算接着上一轮：

- 收到 `pause_turn` 后，把响应原样发回去继续；
- 最后一条消息只包含 `tool_result` 块。

所以续轮时即使再写一遍 `"max_uses": 5`，前面请求里直接调用的搜索仍然计算在内。例外是测试版的 Resumable Messages：用续轮令牌继续时，`max_uses` 按每个请求分别计算。官方给的参考是：查单个事实通常要 1～3 次，做对比或涉及多个对象的调研可能要 10 次以上。可以据此设置：

```json
{
  "type": "web_search_20250305",
  "name": "web_search",
  "max_uses": 10
}
```

如果用的是 `web_search_20260209` 或更新的版本，搜索默认由 Claude 写的代码来调用。这时超过次数，表现是**代码执行以报错结束**，不一定能看到 `max_uses_exceeded`，要一并检查代码执行的结果块。

## too_many_requests：搜索有自己的限流

组织的网页搜索限额可以在 Console 的 [Rate limits 页](https://platform.claude.com/spending/rate-limits)查看，需要提高时，从该页联系销售。

用 Message Batches 跑大量搜索时，官方会按组织限制搜索速度，批次可能要更久才能完成。这是正常现象，不必急着取消重提。

要注意，这个错误出现在 200 响应里，按 HTTP 429 触发的自动重试不会处理它，需要在自己的代码里判断。整个请求直接返回 429 是另一回事，见 [Claude API 报 429 的排查](../claude-api-429-rate-limit-error-fix/)。

## 返回 400：逐项检查请求

**提示网页搜索未启用。** 请组织管理员打开 Console 的 [Capabilities 页](https://platform.claude.com/settings/capabilities)，确认没有关闭网页搜索。这一页还能限制可搜索的域名，会影响下面的名单检查。

**域名名单不合法。** 官方的规则有这几条：

- `allowed_domains` 和 `blocked_domains` 只能写一个；
- 写 `example.com`，不要带 `https://`；
- 子域名自动包含，不能写 `*.example.com`，通配符只能放在路径里，比如 `example.com/*`；
- 请求里的允许名单必须在组织允许的范围内，也不能包含组织禁止的域名。

**地区代码不支持。** `user_location` 里的 `country` 要用两位国家代码，例如 `US`；不支持的代码会返回 400。

**提示要设置 `allowed_callers`。** 新版搜索工具默认从代码里调用，不支持这种方式的模型（例如 Claude Haiku 4.5）必须改成直接调用：

```json
{
  "type": "web_search_20260209",
  "name": "web_search",
  "allowed_callers": ["direct"]
}
```

**第二轮对话才报 400。** 搜索结果里的 `encrypted_content` 必须原样传回，缺失或改动都会导致校验失败。比如保存历史时只留了标题和网址，就会出现这种情况。应当把助手消息的整个 `content` 存下来，不要自己重新拼。

## 有搜索请求却没有结果块

这种情况通常不是出错，而是搜索还没有执行，看 `stop_reason` 就能区分：

1. **`tool_use`**：Claude 同时调用了搜索和你自己的工具。先执行你的工具，再发一条**只含** `tool_result` 的用户消息，API 会在下一个请求里执行搜索。
2. **`pause_turn`**：这一轮运行太久，被暂停了。把助手消息原样放回 `messages` 再发一次，步骤见 [pause_turn 的续轮写法](../claude-api-pause-turn-server-tools-continue-fix/)。

两种情况都要带上和原来相同的 `tools`。如果去掉了搜索工具，请求会报错，信息可能以 ``but no `web_search` tool was provided`` 结尾。

另外，如果给 `web_search_20260318` 设置了 `"response_inclusion": "excluded"`，已经被代码用掉的搜索块会从响应里去掉。这时看不到结果块是设置的效果，不是搜索失败。

## 改完后怎么确认

用一个必须联网才能回答的问题，例如「先搜索，再告诉我某个项目最近一次发布的版本号」，然后核对：

- HTTP 状态码为 200，`stop_reason` 是 `end_turn`；
- `check_web_search` 返回的 `errors` 和 `pending` 都为空，`ok` 至少为 1；
- `usage.server_tool_use.web_search_requests` 大于 0；
- 正文带有 `web_search_result_location` 类型的引用，打开网址能找到对应内容。

如果设置了 `response_inclusion`，先去掉它再做这项检查。

## 常见问题

**怎么知道模型支不支持网页搜索？** 查询 Models API，看该模型的 `capabilities.server_tools.web_search.supported`。

**搜索失败了，Claude 为什么还照样回答？** 单次搜索失败不会让整个请求报错。对时效要求高的业务，应当在 `errors` 不为空时提醒用户，或者不展示这次回答，避免把没有依据的内容当成最新信息。

**通过中转地址能用 `web_search` 吗？** 搜索由 API 服务端执行，要看服务商是否支持，不能因为普通对话能用就默认搜索也能用。先用上面的方法检查一次，确认响应里有搜索结果块。

需要另一个 Claude 入口来调用 Messages 接口，可以[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-web-search-tool-result-error-max-uses-exceeded-fix&utm_content=footer)，在控制台「令牌」页创建 Key，Anthropic SDK 的 Base URL 填 `https://api.openlux.ai`（不带 `/v1`）。本文没有验证该入口是否支持 `web_search`，请先自行测试再接入业务。

## 同专题文章

- [Claude API 代码执行报 execution_time_exceeded、output_file_too_large、unavailable 怎么办：错误码、容器过期与装不了包逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-code-execution-time-exceeded-container-expired-fix/)
- [Claude Analytics API 的 model 变成 null 后，成本报表集成要怎么修？](https://a37836323.github.io/openlux-api-guides/news/claude-analytics-api-null-fields-requery-reports/)
- [Excel、Word、PPT、Outlook 里的 Claude 加载项怎么接入 Claude 中转 API：Gateway 地址、令牌与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-for-excel-word-outlook-relay-api-gateway-setup/)
- [Claude Files API 报 400 怎么办：上传的文件不能下载、file_id 和内容块类型不匹配、文件名不合规、生成的文件拿不到](https://a37836323.github.io/openlux-api-guides/news/claude-files-api-400-not-downloadable-invalid-file-type-fix/)
- [Claude API 不调用工具、选错工具或参数类型不对怎么办：工具描述、strict、tool_choice 与并行调用逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-tool-not-called-wrong-parameters-fix/)
- [Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应](https://a37836323.github.io/openlux-api-guides/news/claude-message-batches-errored-expired-results-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
