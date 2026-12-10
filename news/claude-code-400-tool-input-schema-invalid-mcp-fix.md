---
layout: default
title: "Claude Code 报 400「tools.N.custom.input_schema: JSON schema is invalid」怎么办：找出出问题的 MCP 工具，修 input_schema 或先停用服务器"
description: "Claude Code 报 400「tools.N.custom.input_schema: JSON schema is invalid」或「Property keys should match pattern」时，按官方错误参考升级到 v2.1.300+、用调试日志或逐个停用找出出问题的 MCP 服务器，并按 draft 2020-12 和参数名规则修 input_schema。"
permalink: /news/claude-code-400-tool-input-schema-invalid-mcp-fix/
date: 2026-12-10
---

> 更新日期：2026-12-10 · 一手来源：[Claude Code 官方文档 Error reference](https://code.claude.com/docs/en/errors#tool-input-schema-is-invalid)

# Claude Code 报 400「tools.N.custom.input_schema: JSON schema is invalid」怎么办：找出出问题的 MCP 工具，修 input_schema 或先停用服务器

先说结论：这条报错的意思是，Claude Code 发出的请求里**有一个工具的 `input_schema` 没通过 API 的 JSON Schema 校验，API 因此拒绝了整个请求**。出问题的几乎总是某个 MCP 服务器提供的工具，和 Key、Base URL、模型都没有关系，换 Key 或换地址解决不了。处理顺序是：先把 Claude Code 升到新版本，让会话不再每轮都失败；再找出是哪个 MCP 服务器，停用它或修它的工具定义。

本文的报错原文、版本号和处理办法都来自 Claude Code 官方文档：[Error reference 的「Tool input schema is invalid」一节](https://code.claude.com/docs/en/errors#tool-input-schema-is-invalid)，以及 MCP 文档的 [Tools with invalid input schemas](https://code.claude.com/docs/en/mcp#tools-with-invalid-input-schemas)。

## 两种报错原文分别说明什么

官方列出的两种写法：

```text
API Error: 400 ... tools.N.custom.input_schema: JSON schema is invalid
API Error: 400 ... tools.N.custom.input_schema.properties: Property keys should match pattern '^[a-zA-Z0-9_.-]{1,64}$'
```

| 报错里的关键字 | 官方解释 | 常见原因 |
|---|---|---|
| `JSON schema is invalid` | 这个 schema 不是合法的 JSON Schema draft 2020-12 | 工具定义按旧版草案写，或在 `$schema` 里声明了别的草案版本 |
| `Property keys should match pattern ...` | 顶层参数名不符合报错里给出的规则 | 参数名带空格、中文或其他符号，或超过 64 个字符 |
| `tools.N` 里的数字 N | 是这个工具在请求工具列表里的**位置** | 官方特别说明它不是名字，没法直接拿去查 |

两条规则在官方 MCP 文档里写得很具体：顶层参数名长度 1～64 个字符，只能用 ASCII 字母、数字和 `_`、`.`、`-`；schema 要能通过 JSON Schema draft 2020-12 元模式的校验。

## 为什么平时不报、有时又报

官方文档说，Claude Code 加载 MCP 服务器的工具时会先按上面两条规则自查，**不合格的工具会被直接排除**，同一服务器的其他工具照常可用，所以正常情况下请求里根本不会带上坏工具。

但官方也写明了会漏过去的情况：

- 开着「功能开关拉取」（feature flag fetching），但这些开关**还没拉到**。这时坏工具原样发出，只在服务器日志里记一行 `input schema would be rejected by the Anthropic API`。
- 工具的 `$schema` 声明了 draft 2020-12 以外的草案，这时跳过合法性检查（参数名检查仍然做）。
- 低于 v2.1.328 的版本，关掉功能开关拉取时也不会排除；低于 v2.1.216 的版本完全不做这项检查。

**走中转的用户特别容易碰到第一种。** 官方在环境变量文档的「First session after an install or upgrade」里写明：如果你只用 `ANTHROPIC_AUTH_TOKEN`、没有 API Key，并且 `ANTHROPIC_BASE_URL` 指向的不是 Anthropic 自己的地址（比如 LLM 网关），Claude Code 没有凭据去拉功能开关，所以之后的会话也都拿不到新拉取的开关；每次都在全新容器里跑（如 CI）也是同样情况。这正是上面「开着拉取但还没拉到」的情形。

## 第一步：升级 Claude Code，先让会话恢复

在终端运行：

```bash
claude update
```

官方说明，从 v2.1.300 起，API 拒收某个工具的 schema 时，Claude Code 会**把这个工具改成不带参数再重发一次**，会话可以继续；低于 v2.1.300 时，每一轮只要带着这个工具就会报同样的 400，看起来就是「整个会话卡死」。

升级后如果还看到报错，或者调试日志里出现 `the API refused this tool's input schema`，说明确实有一个坏工具，继续往下排查。官方提醒：这时 Claude 仍能调用这个工具，但**看不到它的参数**，所以根本问题还是要修。

## 第二步：找出是哪个 MCP 服务器

报错只给位置、不给名字，官方建议这样找：

1. v2.1.216 及以上：看各个 MCP 服务器的日志，找点名某个工具「input schema would be rejected」的那一行。
2. 用 `claude --debug` 启动并复现（调试日志在 `~/.claude/debug/<session-id>.txt`），日志里含 `the API refused this tool's input schema` 的行会写出工具名；这行末尾 `The API said:` 后面是 API 拒收的具体原因。
3. 日志里都找不到，就**逐个停用服务器**：在 `/mcp` 面板里把服务器切成停用（官方说明停用不会删配置，记录在 `~/.claude.json` 的 `disabledMcpServers`），每停一个重试一次，报错消失时最后停掉的就是它。

另外，被 Claude Code 自动排除的工具，它会告诉 Claude 排除了哪些、为什么，所以也可以直接问 Claude「哪些 MCP 工具因为 schema 被排除了」。

## 第三步：修工具定义（你维护这个 MCP 服务器时）

只是使用别人的服务器，停用它、等作者修复即可。你自己维护的，按官方两条规则改 `input_schema`：

- **参数名**：只用 `a-z`、`A-Z`、`0-9`、`_`、`.`、`-`，1～64 个字符。例如 `user name`、`用户名` 都会命中第二种报错，改成 `user_name`。
- **合法性**：要符合 [JSON Schema draft 2020-12](https://json-schema.org/draft/2020-12)。按旧草案写法的定义要改成 2020-12 的写法，例如 `required` 应该是放在对象层级的字符串数组，而不是写在单个参数上的 `true`；如果 `$schema` 里写了别的草案地址，也一并改掉。
- Claude API 的 [工具定义文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) 对 `input_schema` 的说明同样是「一个 JSON Schema 对象」。

官方说明，修好后下次 Claude Code 加载这个服务器的工具时，被排除的工具会自动回来；可以在 `/mcp` 里对这个服务器选 **Reconnect** 让它马上重新加载。

## 同一类、容易混在一起的工具报错

| 报错原文 | 官方说明 | 处理办法 |
|---|---|---|
| `tools.N.custom.name: String should have at most 128 characters` | MCP 工具全名（`mcp__<服务器>__<工具>`）超过 128 字符；v2.1.292 起改为不发送该工具，不再报 400 | 升级；或在 MCP 配置里给服务器起更短的名字 |
| `tool_use.name: String should have at most 200 characters` | 历史记录里有超长工具名，低于 v2.1.281 时会一直报错、`/compact` 和 `--resume` 也失败 | `claude update` 后恢复会话，新版本加载时会修复 |
| `context_management: Extra inputs are not permitted` | 网关或上游不认识预发布字段，和工具 schema 无关 | 见 [Claude Code 走中转报 Extra inputs are not permitted](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-400-extra-inputs-not-permitted-fix/) |

## 怎么确认已经修好

满足下面三条就算解决：

1. 正常发一条会用到该服务器工具的消息，不再出现 `tools.N.custom.input_schema` 的 400。
2. `claude --debug` 启动后，调试日志里没有 `the API refused this tool's input schema`。
3. `/mcp` 里这个服务器显示已连接，工具数和你预期的一致。

如果你通过中转用 Claude Code（`ANTHROPIC_BASE_URL` 指向中转地址），这条 400 说的是请求里的工具定义，按本文处理即可；地址和 Key 是否正确，可以另外用 `/v1/models` 或一条不带 MCP 工具的最小对话来确认。

想用一个 Base URL 接入 Claude、GPT、Gemini 等模型，可以在这里注册 OpenLux：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-code-400-tool-input-schema-invalid-mcp-fix&utm_content=footer)

## 同专题文章

- [Claude Code 报「Prompt is too long」「Context limit reached」怎么办：/context 查占用、/compact 压缩与中转模型的上下文窗口设置](https://a37836323.github.io/openlux-api-guides/news/claude-code-prompt-is-too-long-context-limit-fix/)
- [Claude Code 走中转报 429、Repeated 529 Overloaded 或一直 Retrying 怎么办：限流、过载与重试变量逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-429-529-overloaded-retry-fix/)
- [Claude Code 走中转报 401、Invalid API key 或一直让你 /login 怎么办：AUTH_TOKEN 与 API_KEY 怎么选、凭据优先级与 /status 排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-401-invalid-api-key-fix/)
- [Claude Code 走中转报 Unable to connect to API、Request timed out 怎么办：连接失败、超时与流式中断逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-unable-to-connect-timeout-fix/)
- [Claude Code 走中转后 /model 里看不到或切不了模型：网关模型发现、ANTHROPIC_DEFAULT_*_MODEL 与 Model not found 排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-model-picker-missing-models-fix/)
- [Claude Code 走中转报 400「Extra inputs are not permitted」怎么办：context_management、output_config 与 thinking 逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-400-extra-inputs-not-permitted-fix/)

[查看「Claude Code 接入与报错」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-code/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
