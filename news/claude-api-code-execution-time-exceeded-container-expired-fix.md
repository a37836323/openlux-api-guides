---
layout: default
title: "Claude API 代码执行报 execution_time_exceeded、output_file_too_large、unavailable 怎么办：错误码、容器过期与装不了包逐项排查"
description: "Claude API 的 code_execution 工具报 execution_time_exceeded、output_file_too_large、file_not_found 或 unavailable 怎么办：区分工具错误码、代码返回码和三种超时，处理容器过期、文件丢失与容器不能联网装包。"
permalink: /news/claude-api-code-execution-time-exceeded-container-expired-fix/
date: 2026-12-29
---

> 更新日期：2026-12-29 · 一手来源：[Claude Code execution tool 官方文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool)

# Claude API 代码执行报 execution_time_exceeded、output_file_too_large、unavailable 怎么办：错误码、容器过期与装不了包逐项排查

先分清是哪一层出了问题。代码执行工具本身出错时，错误码写在响应的结果块里，类型名以 `_tool_result_error` 结尾，例如 `execution_time_exceeded`。如果是 Claude 写的代码跑失败了，结果块类型正常，但 `return_code` 不是 0，原因在 `stderr` 里。如果请求引用了已经过期的容器，API 会直接返回错误，去掉 `container` 参数重发就能拿到新容器。

本文适用于在 Messages API 的 `tools` 里使用 `code_execution` 的场景，依据是 Anthropic 官方的 [Code execution tool 文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool)和 [Programmatic tool calling 文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling)，核对日期为 2026 年 12 月 29 日。

## 先按现象对号入座

| 你看到的现象 | 含义 | 处理方向 |
|---|---|---|
| 结果块里有 `error_code` | 工具调用失败 | 按下文的错误码表处理 |
| `return_code` 不是 0 | 代码跑了，但执行失败 | 看 `stderr`，常见的是缺包、联网失败 |
| 输出里有 `detection_timeout` | 单个 Python 单元超过 90 秒 | 拆小步骤，换新版工具类型 |
| `stderr` 里有 `TimeoutError: Calling tool` | 你的工具结果回得太慢 | 约 4 分钟内返回 `tool_result` |
| 带 `container` 的请求报错 | 容器可能已过期 | 去掉 `container` 重发，并重新放入文件 |
| 有 `server_tool_use`，没有结果块 | 这一步还没完成 | 看 `stop_reason`，按要求续轮 |
| 上一轮生成的文件不见了 | 新请求用了新容器 | 传回上次的容器 ID |

## 用一段代码把三种情况分开

工具出错时，结果块长这样：

```json
{
  "type": "bash_code_execution_tool_result",
  "tool_use_id": "srvtoolu_01VfmxgZ46TiHbmXgy928hQR",
  "content": {
    "type": "bash_code_execution_tool_result_error",
    "error_code": "unavailable"
  }
}
```

下面的 Python 函数把工具错误、代码失败和未完成的调用分别列出来：

```python
TOOLS = {"code_execution", "bash_code_execution", "text_editor_code_execution"}


def check_code_execution(message):
    report = {"tool_errors": [], "code_failures": [], "pending": []}
    finished = set()
    for block in message.content:
        if block.type not in {f"{name}_tool_result" for name in TOOLS}:
            continue
        finished.add(block.tool_use_id)
        result = block.content
        if result.type.endswith("_tool_result_error"):
            report["tool_errors"].append(result.error_code)
            continue
        stderr = getattr(result, "stderr", "") or ""
        failed = getattr(result, "return_code", 0) != 0
        if failed or "TimeoutError: Calling tool" in stderr:
            report["code_failures"].append(stderr[-500:])
    for block in message.content:
        if block.type == "server_tool_use" and block.name in TOOLS:
            if block.id not in finished:
                report["pending"].append(block.id)
    return report
```

单独判断 `TimeoutError` 是有原因的：官方给出的超时示例里，`return_code` 仍然是 0，只看返回码会漏掉。

流式输出也能这样检查。每个结果块会在一个 `content_block_start` 事件里完整到达，不用自己拼接。

## 六个 error_code 分别怎么改

前三列来自官方文档，最后一列是据此给出的处理建议。

| `error_code` | 出现在 | 官方含义 | 建议 |
|---|---|---|---|
| `execution_time_exceeded` | 所有子工具 | 超过最长执行时间 | 拆成几步，中间结果存文件 |
| `output_file_too_large` | bash | 命令输出超过大小上限 | 完整结果写进文件，只打印摘要 |
| `file_not_found` | 文件编辑 | 查看或编辑的文件不存在 | 查容器 ID 有没有传回、路径对不对 |
| `invalid_tool_input` | 所有子工具 | 传给工具的参数无效 | 记下 `server_tool_use` 里的 `input` 再调整提示词 |
| `too_many_requests` | 所有子工具 | 工具用量触发限流 | 降低并发，隔一段时间再试 |
| `unavailable` | 所有子工具 | 工具暂时不可用 | 稍后重试，持续出现就带上请求 ID 反馈 |

这些错误出现在响应内容里，按 HTTP 状态码触发的自动重试不会处理，需要在自己的代码里判断。整个请求直接返回 429 是另一回事，见 [Claude API 报 429 的排查](../claude-api-429-rate-limit-error-fix/)。

## 执行超时：先分清是哪一种

代码执行有三种超时，改法不同。

**整次工具调用超时。** 返回 `execution_time_exceeded`。官方文档没有写明具体上限是多少秒，所以不要按某个固定数字设计任务。容器只有 1 个 CPU、5 GiB 内存和 5 GiB 磁盘，大文件全量计算、暴力搜索这类任务要先缩小规模。

**单个 Python 单元超过 90 秒。** 这个限制出现在「从代码里调用工具」（programmatic tool calling）的场景。它不返回错误码，而是一个普通结果：`return_code` 不为 0，输出里带有 `detection_timeout`。可以把工具类型换成 `code_execution_20260521`，这一版会在工具说明里告诉 Claude 有 90 秒限制，让它自己安排耗时步骤：

```json
{
  "type": "code_execution_20260521",
  "name": "code_execution"
}
```

它和 `code_execution_20260120` 的运行环境相同，换版本不会放宽时间限制。

**等你的工具结果超时。** Claude 的代码调用你定义的工具后会暂停，等你返回 `tool_result`，约 4 分钟等不到就在代码里抛出 `TimeoutError`。计时从代码发起调用时开始，比你收到响应还早。响应里的 `expires_at` 晚于这个时间，不能当截止时间用。给自己的工具设一个更短的超时，到时间先返回错误说明，比一直不回要好。

在提示词里可以直接写明要求，例如：「先用前 1000 行验证脚本，再分批处理全部数据，每批结果存成文件，只打印行数和汇总。」

## 容器过期：去掉 container 参数重发

官方的规则有四条：

- 容器创建 30 天后过期，过期后不能恢复；
- 闲置约 5 分钟后，容器会被存档，30 天内带着它的 ID 发请求就能恢复；
- 响应里的 `expires_at` 是一个较短的滚动时间，不代表 30 天的期限；
- 不传容器 ID，每个请求都会用新容器。

所以，看到 `expires_at` 已经过去，不必急着放弃这个容器，可以先带 ID 试一次。请求因为容器过期报错时，再按下面的顺序处理：

1. 去掉 `container` 参数，重新发送请求。
2. 用 `container_upload` 内容块把需要的文件重新放进去。新容器里没有旧文件。
3. 保存新响应里的 `container.id`，替换掉旧值。

正常续用时，把上一次的 ID 传回去即可：

```python
def container_args(previous):
    if previous is not None and previous.container:
        return {"container": previous.container.id}
    return {}
```

调用时写成 `client.messages.create(..., **container_args(last_response))`。

有一种情况不能省略容器 ID：Claude 的代码正在等你的工具结果。这时请求里没有 `container`，API 会拒绝。容器还按工作区隔离，换了另一个工作区的 Key，也不要指望能接着用原来的容器。

## 装不了包、访问不了网址：容器没有外网

`pip install` 失败、请求外部接口连不上，都不是偶发的网络故障。官方说明，容器完全禁止访问外网，运行时不能下载或安装任何包，重试没有用。改法有三种：

- **换成预装的库。** 常用的有 pandas、numpy、scipy、scikit-learn、matplotlib、openpyxl、python-docx、pypdf、pdfplumber，Python 版本是 3.11。可以在提示词里写明「只使用预装库」。
- **先把数据准备好。** 在自己的程序里下载文件，通过 Files API 上传，再用 `container_upload` 放进请求。
- **需要专用依赖时，用自己的环境执行。** 定义一个客户端工具，由你的服务器运行代码并返回结果。

如果同时提供了自己的 bash 工具和 `code_execution`，Claude 面对的是两台互不相通的机器，可能会到错误的环境里找文件。官方建议在系统提示词里写清楚：变量和文件不会在两个环境之间共享，需要传递的内容要明确写进后续调用。

## 没有结果块，或者文件拿不到

有 `server_tool_use` 却没有结果块，通常是还没执行完，看 `stop_reason` 就能区分：

- **`tool_use`**：Claude 同时要用你的工具。执行后发一条**只含** `tool_result` 的用户消息，`tools` 保持不变，并传回容器 ID。
- **`pause_turn`**：这一轮运行太久，被暂停了。把助手消息原样放回再发一次，同样要带容器 ID，步骤见 [pause_turn 的续轮写法](../claude-api-pause-turn-server-tools-continue-fix/)。

代码执行成功，但响应里没有 `file_id`，多半是文件没有写到 `$OUTPUT_DIR` 的最外层。沿用同一个容器，让 Claude 把文件复制过去即可，详见 [Files API 报 400 的排查](../claude-files-api-400-not-downloadable-invalid-file-type-fix/)。

## 旧代码升级后读不到结果

从只支持 Python 的 `code_execution_20250522` 换到新版后，响应块的类型变了：原来的 `code_execution_result`，换成了 `bash_code_execution_result` 和 `text_editor_code_execution_*_result`。如果解析代码只认旧类型，就会误以为没有执行。

还有一处版本搭配要注意：请求里用了 `web_search_20260209`、`web_fetch_20260209` 或更新的版本时，如果自己又写了代码执行工具，就必须用 `code_execution_20260120` 或更新的版本，旧版本会被拒绝。

## 改完后怎么确认

发一个必须计算的请求，例如「运行代码，算出 1 到 1000 中所有质数的和，并把质数列表存成文件」，然后核对：

- `stop_reason` 是 `end_turn`；
- `check_code_execution` 返回的三个列表都为空；
- `usage.server_tool_use.code_execution_requests` 大于 0，说明代码真的跑过；
- 带着返回的容器 ID 再发一次请求，让 Claude 列出刚才的文件，能看到就说明容器续用成功。

如果这一项是 0，说明 Claude 直接回答了，没有调用工具。在提示词里明确写「运行代码来验证」再试。

## 常见问题

**怎么知道模型支不支持代码执行？** 查询 Models API，看 `capabilities.server_tools.code_execution.supported`。不要看顶层的 `capabilities.code_execution`，那个字段说的是代码里能不能调用其他工具。

**没调用工具，为什么也有执行时间？** 官方说明，请求里带了文件时，文件会预先加载到容器，即使没有调用工具也会计入执行时间。不需要分析文件的请求，就不要带 `container_upload`。

**通过中转地址能用代码执行吗？** 容器由 API 服务端提供，要看服务商是否支持，不能因为普通对话能用就默认它也能用。先用上面的方法检查一次，确认响应里有结果块。

需要另一个 Claude 入口来调用 Messages 接口，可以[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-code-execution-time-exceeded-container-expired-fix&utm_content=footer)，在控制台「令牌」页创建 Key，Anthropic SDK 的 Base URL 填 `https://api.openlux.ai`（不带 `/v1`）。本文没有验证该入口是否支持 `code_execution`，请先自行测试再接入业务。

## 同专题文章

- [Claude Analytics API 的 model 变成 null 后，成本报表集成要怎么修？](https://a37836323.github.io/openlux-api-guides/news/claude-analytics-api-null-fields-requery-reports/)
- [Excel、Word、PPT、Outlook 里的 Claude 加载项怎么接入 Claude 中转 API：Gateway 地址、令牌与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-for-excel-word-outlook-relay-api-gateway-setup/)
- [Claude API 的 web_search 搜不到结果怎么办：200 响应里的 max_uses_exceeded、too_many_requests、query_too_long 与 400「未启用」逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-web-search-tool-result-error-max-uses-exceeded-fix/)
- [Claude Files API 报 400 怎么办：上传的文件不能下载、file_id 和内容块类型不匹配、文件名不合规、生成的文件拿不到](https://a37836323.github.io/openlux-api-guides/news/claude-files-api-400-not-downloadable-invalid-file-type-fix/)
- [Claude API 不调用工具、选错工具或参数类型不对怎么办：工具描述、strict、tool_choice 与并行调用逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-tool-not-called-wrong-parameters-fix/)
- [Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应](https://a37836323.github.io/openlux-api-guides/news/claude-message-batches-errored-expired-results-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
