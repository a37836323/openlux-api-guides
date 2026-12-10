---
layout: default
title: "Claude Code 报「Prompt is too long」「Context limit reached」怎么办：/context 查占用、/compact 压缩与中转模型的上下文窗口设置"
description: "Claude Code 报 Prompt is too long、Context limit reached、Autocompact is thrashing 时，按官方错误参考用 /context 查占用、/compact 或 /clear 处理，并在中转下用 CLAUDE_CODE_AUTO_COMPACT_WINDOW、modelOverrides 设对上下文窗口。"
permalink: /news/claude-code-prompt-is-too-long-context-limit-fix/
date: 2026-12-08
---

> 更新日期：2026-12-08 · 一手来源：[Claude Code 官方 Error reference](https://code.claude.com/docs/en/errors)

# Claude Code 报「Prompt is too long」「Context limit reached」怎么办：/context 查占用、/compact 压缩与中转模型的上下文窗口设置

先说结论：Claude Code 报 `Prompt is too long`，交互界面里显示为 `Context limit reached · /compact or /clear to continue`，意思是**对话加上附件已经超过模型的上下文窗口**，本身说的是长度问题，不是余额或 Key 的问题（带 `automatic compaction failed` 后缀的情况例外，见下表）。先运行 `/context` 看是什么占满了窗口，再用 `/compact` 压缩旧对话或 `/clear` 重新开始；如果提示里带了 `automatic compaction failed`、`single exchange`、`Autocompact is thrashing` 等后缀，要按后缀分别处理。走中转（自定义 `ANTHROPIC_BASE_URL`）时，还要确认 Claude Code 按多大的窗口做自动压缩。

本文的报错原文和处理办法全部来自 Claude Code 官方 [Error reference](https://code.claude.com/docs/en/errors)、[Troubleshooting](https://code.claude.com/docs/en/troubleshooting) 和 [Model configuration](https://code.claude.com/docs/en/model-config) 三页。直接调用 Claude API 报 400「prompt is too long」的情况，请看 [Claude API 报 400「prompt is too long」怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-api-prompt-is-too-long-400-fix/)；还没把 Claude Code 接到中转的，先看 [Claude Code 怎么接入 Claude 中转 API](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-api-base-url-setup/)。

## 先按提示原文对号入座

| 提示原文 | 官方说明的原因 | 先做什么 |
|---|---|---|
| `Context limit reached · /compact or /clear to continue`（`-p` 输出里是 `Prompt is too long`） | 对话加附件超过模型的上下文窗口 | 运行 `/compact` 或 `/clear` |
| 上一行后面多了 `auto-compact is off · /config to turn it on` | 你在用户设置里关掉了自动压缩 | 在 `/config` 里重新打开 Auto-compact |
| `Prompt is too long · automatic compaction failed: <底层错误>` | 自动压缩这一步本身因为别的错误失败，例如模型不可用、鉴权失败 | 先解决冒号后面那个错误，否则 `/compact` 也会因同一个错误失败 |
| `Prompt is too long · this conversation is a single exchange and cannot be compacted ...` | 对话只有一轮，没有更早的内容可以压缩，空间被这一条提示和每次都要发送的系统提示、工具定义、附件占了 | `/clear` 后少贴内容、减少附件和工具 |
| `/context` 顶部显示 `Context exceeds the 200k-token limit by 94k tokens` | 对话已经超过模型的上下文窗口 | 自动压缩开着的话直接发下一条即可 |
| `/context` 顶部显示 `Context is 94k tokens past the 200k-token compaction window` | 超过的是压缩窗口，不一定是模型窗口，请求仍可能成功 | 多轮对话里运行 `/compact` |
| `Autocompact is thrashing: the context refilled to the limit...` | 压缩成功了，但某个文件或工具输出马上又把窗口填满，连续好几次 | 见下文第四步 |
| `Request too large (max 32MB)...` | 请求体超过 API 的 32MB 上限，和上下文窗口是两回事 | `/compact` 去掉累积的图片和附件 |

另外两种写法也会被 Claude Code 当成同一个错误处理：Amazon Bedrock 的 `Input is too long for requested model.`，以及 Claude apps gateway 返回的 `capability_rejected: prompt_too_long`。

## 第一步：用 /context 看是谁占了窗口

运行 `/context`，它会把上下文拆成系统提示、工具、记忆文件（如 `CLAUDE.md`）和消息（Messages）几行。官方给的判断方法是比较 `Messages` 那一行和它上面几行：

- **`Messages` 最大**：是这次对话里的文件内容或工具输出把窗口填满了，压缩或清空对话就能解决。
- **上面几行加起来更大**：每次会话一开始就加载的东西太多，留给对话的空间太少。这种情况下 `/clear` 之后很快又会满，要按第三步减少启动时加载的内容。

## 第二步：压缩或清空对话

- `/compact`：把较早的轮次总结成摘要，腾出空间。可以带上要保留的重点，例如官方示例 `/compact keep only the plan and the diff`，把大段输出丢掉。
- `/clear`：前面的对话不再需要时，直接重新开始。
- 如果 `/compact` 回复 `Not enough messages to compact.`，说明对话只有一轮，没有可以总结的旧内容。这时运行 `/clear`，再用更少的粘贴内容或更小的附件重新发送。
- 如果是在 Claude Code 正在压缩时你按了停止，随后出现这个错误：对话并没有变，仍然需要压缩，运行 `/compact` 后再发一次消息即可。

## 第三步：减少每次请求都要带上的内容

系统提示、工具定义和记忆文件会随每个请求一起发送。官方给出的减法：

1. 用 `/mcp disable <name>` 关掉暂时不用的 MCP 服务器，它们的工具定义就不再占上下文。
2. 精简过大的 `CLAUDE.md`，或者把指令拆成按路径生效的规则（path-scoped rules），只在用到相关文件时才加载。
3. 大文件按路径引用，让 Claude 分段读取，不要把整份内容粘贴进对话。
4. 自动压缩默认是开着的，正常情况下它会提前避免这个错误。如果你在 `/config` 里或用 `DISABLE_AUTO_COMPACT` 关掉了它，重新打开；坚持不开的话，要在窗口满之前自己运行 `/compact`。

## 第四步：自动压缩反复失败（Autocompact is thrashing）

这个提示说明压缩本身成功了，但一个文件或工具输出立刻又把窗口填满，连续几次之后 Claude Code 停止重试，免得在没有进展的循环里浪费调用。官方的恢复步骤：

1. 让 Claude 分段读那个过大的文件，比如只读某个行范围或某个函数，不要读整份。
2. 运行带重点的 `/compact`，把大段输出丢掉。
3. 把处理大文件的工作交给子代理（subagent），它在单独的上下文窗口里运行。
4. 运行 `/autocompact` 查看当前自动压缩窗口。如果显示 `auto (400k tokens)`，官方建议运行 `/autocompact 1M` 把窗口提到 1M 再重发。走中转时，只有确认中转支持该模型的 1M 窗口才这样做，否则请求可能被中转或上游拒绝。
5. 前面的对话不再需要时，运行 `/clear`。

## 走中转时额外要查的：Claude Code 按多大的窗口压缩

自动压缩的时机取决于 Claude Code 认为模型的上下文窗口有多大。走中转时有三种常见情况：

**1. 模型 ID 能被 Claude Code 认出。** 设置了 `ANTHROPIC_BASE_URL` 后，Claude Code 仍按该模型在 Anthropic API 上的窗口计算，Fable 系列、Sonnet 5 及以后、Haiku 5.5、Opus 4.7 及以后默认是 1M。官方特别说明：**Claude Code 检测不到网关或其后端服务器实际执行的更低上限**。如果你的中转对超过 200K token 的请求会报错，在启动 Claude Code 的环境里设置：

```bash
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000
```

这样所有模型的会话都会在 200K 附近压缩。

**2. 模型 ID 不被认出**（比如网关自定义的别名），启动时会看到类似 `Model "my-gateway-opus" isn't recognized · context assumed to be 1m tokens` 的警告。如果警告里假定的窗口就是真实窗口，不用处理；否则按官方办法改：

| 情况 | 官方做法 |
|---|---|
| 模型比当前 Claude Code 版本新 | 运行 `claude update` |
| 网关给已知模型起了别的名字 | 在设置里加 `modelOverrides`，如 `"claude-opus-4-8": "my-gateway-opus"`，让 Claude Code 当作该模型处理 |
| 模型确实是 1M 窗口 | 在模型 ID 后加 `[1m]`，如 `claude --model 'my-gateway-opus[1m]'` |
| 其他窗口大小 | 设 `CLAUDE_CODE_MAX_CONTEXT_TOKENS`，如 `400000`；对不以 `claude-` 开头、也不带 `[1m]` 的未知 ID 直接生效 |

**3. 报错以 `Prompt is too long · automatic compaction failed` 开头，而且用的是自定义 `ANTHROPIC_BASE_URL`。** 官方说明，v2.1.299 之前的版本会在假定的 200K 窗口附近直接结束这一轮。按上表设置模型的上下文窗口，或者升级到 v2.1.299 及以上。

设置压缩窗口时注意单位：`/autocompact 200` 表示 200,000 token，而环境变量 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200` 表示 200 个 token，会被当成最低值 100K 处理，所以环境变量要写 `200000`。环境变量的优先级高于 `/autocompact` 命令、`--autocompact` 参数和设置文件里的 `autoCompactWindow`，而且无论怎么设，Claude Code 都会把它限制在模型的上下文窗口以内。

## 改完怎么验证

1. `/status` 里的 Base URL 和凭据是你要用的那一套。
2. 运行 `/autocompact`（不带参数），显示的窗口符合你的设置或中转的实际上限。
3. 再运行 `/context`，顶部不再出现 `Context exceeds ...` 的警告，`Messages` 和其他几行的占用都在预期范围内。
4. 发送原来的任务，不再出现 `Context limit reached`；长任务中途自动压缩后能继续，不再出现 `Autocompact is thrashing`。
5. 如果报错变成了 `Request too large (max 32MB)`，那是请求体大小的问题：运行 `/compact` 去掉累积的图片和附件，或按两次 Esc 回到加入大内容之前的那一轮。

## 开始使用

用 `/context` 找到占用、按情况压缩或清空，再把中转模型的压缩窗口设对，Claude Code 的长会话就不容易再撞上下文上限。还没有令牌的话，可以先 [注册 OpenLux 并创建令牌](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-code-prompt-is-too-long-context-limit-fix&utm_content=footer)，在控制台「令牌」页创建后，按接入篇配置 `ANTHROPIC_BASE_URL=https://api.openlux.ai`（不带 `/v1`）。

## 同专题文章

- [Claude Code 报 400「tools.N.custom.input_schema: JSON schema is invalid」怎么办：找出出问题的 MCP 工具，修 input_schema 或先停用服务器](https://a37836323.github.io/openlux-api-guides/news/claude-code-400-tool-input-schema-invalid-mcp-fix/)
- [Claude Code 走中转报 429、Repeated 529 Overloaded 或一直 Retrying 怎么办：限流、过载与重试变量逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-429-529-overloaded-retry-fix/)
- [Claude Code 走中转报 401、Invalid API key 或一直让你 /login 怎么办：AUTH_TOKEN 与 API_KEY 怎么选、凭据优先级与 /status 排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-401-invalid-api-key-fix/)
- [Claude Code 走中转报 Unable to connect to API、Request timed out 怎么办：连接失败、超时与流式中断逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-unable-to-connect-timeout-fix/)
- [Claude Code 走中转后 /model 里看不到或切不了模型：网关模型发现、ANTHROPIC_DEFAULT_*_MODEL 与 Model not found 排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-model-picker-missing-models-fix/)
- [Claude Code 走中转报 400「Extra inputs are not permitted」怎么办：context_management、output_config 与 thinking 逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-400-extra-inputs-not-permitted-fix/)

[查看「Claude Code 接入与报错」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-code/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
