---
layout: default
title: "Gemini 编码 Agent 总生成过时 API 代码？接入 Docs MCP 和 Agent Skills 的处理方法"
description: "官方建议为编码 Agent 接入 Gemini Docs MCP 与 Agent Skills，获取实时 API 文档并减少过时 SDK 用法。"
permalink: /news/fix-outdated-gemini-api-code-with-docs-mcp/
date: 2026-12-23
---

> 更新日期：2026-12-23 · 一手来源：[Google AI Blog](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/)

# Gemini 编码 Agent 总生成过时 API 代码？接入 Docs MCP 和 Agent Skills 的处理方法

用 Claude Code、Cursor、Codex 或 VS Code Copilot 写 Gemini API 代码时，如果 Agent 总是给出 `gemini-1.5` 这类已弃用的模型，或者导入旧的 `google-generativeai` SDK，按谷歌官方的设置页做三件事：

1. 接上 Gemini Docs MCP 服务器，让 Agent 能查当前文档；
2. 安装 `gemini-api-dev` 技能，让它按当前 SDK 的写法生成代码；
3. 在项目规则文件里写明禁用旧 SDK。

最短的做法是在项目根目录运行两条命令，然后重启编辑器或终端会话：

```bash
npx add-mcp "https://gemini-api-docs-mcp.dev"
npx skills add google-gemini/gemini-skills --skill gemini-api-dev
```

第一条会自动配置检测到的编码 Agent，第二条把技能装进当前项目。下面是分客户端的手动配置、验证方法和不生效时的排查，内容依据谷歌的[编码 Agent 设置文档](https://aistudio.google.com/docs/coding-agents)，核对日期为 2026 年 12 月 23 日。

## 为什么 Agent 会写出旧代码

谷歌的解释是：编码 Agent 的训练数据有截止日期，所以常常推荐已弃用的模型、旧 SDK 或过时的代码写法。只在提示词里写「请用最新版」，并没有给它当前资料。

先对照下表，确认你遇到的是不是这个问题：

| 代码里出现的内容 | 现在应该用什么 |
|---|---|
| Python 的 `google-generativeai` | `google-genai` |
| JavaScript / TypeScript 的 `@google/generative-ai` | `@google/genai` |
| Go 的 `google.golang.org/generative-ai` | `google.golang.org/genai` |
| `gemini-1.5` 等已弃用模型 | 以官方[模型页](https://aistudio.google.com/docs/models)当前列出的为准 |
| 新项目仍用 `generateContent` | 官方推荐新项目用 Interactions API |

最后一行要分清楚：谷歌把 `generateContent` 称为旧接口（legacy），但也写明它仍受完整支持。已有项目用着它不算写错，不必因为 Agent 的建议就马上迁移。旧 SDK 则不同，官方[库说明页](https://aistudio.google.com/docs/libraries)写明它们自 2025 年 11 月 30 日起已弃用。

## 第一步：接入 Gemini Docs MCP 服务器

这个公开服务器的地址是 `https://gemini-api-docs-mcp.dev`，提供两个工具：`gemini_search_docs` 按主题搜索文档，`gemini_get_doc` 读取某一页的完整内容。

如果上面的 `npx add-mcp` 没有识别出你的客户端，就手动配置。

**Claude Code**，在终端运行：

```bash
claude mcp add --transport http geminiDocs https://gemini-api-docs-mcp.dev
```

**OpenAI Codex**，在终端运行：

```bash
codex mcp add geminiDocs --url https://gemini-api-docs-mcp.dev
```

**Cursor**，写入 `~/.cursor/mcp.json`（全局）或 `.cursor/mcp.json`（项目）：

```json
{
  "mcpServers": {
    "geminiDocs": {
      "url": "https://gemini-api-docs-mcp.dev"
    }
  }
}
```

**VS Code（Copilot）**，写入工作区的 `.vscode/mcp.json`：

```json
{
  "servers": {
    "geminiDocs": {
      "type": "http",
      "url": "https://gemini-api-docs-mcp.dev"
    }
  }
}
```

Cursor 的顶层字段是 `mcpServers`，VS Code 的是 `servers`，并且多一个 `type`。两份配置不要直接互相复制。

## 第二步：安装 Gemini Agent Skills

Docs MCP 负责「查得到当前文档」，技能负责「按当前写法写」。技能只在需要时才加载，不用把一大段说明塞进提示词。官方仓库里有多个技能，按用途选：

| 技能名 | 适合的任务 |
|---|---|
| `gemini-api-dev` | 文本、流式、结构化输出、函数调用、图片和语音等常规开发，以及旧代码迁移 |
| `gemini-live-api-dev` | 实时语音和视频应用 |
| `gemini-omni-flash-api` | 视频生成和编辑 |
| `gemini-api-cli` | 在终端脚本或 CI 里直接调用 Gemini，不写 SDK 代码 |

多数项目先装 `gemini-api-dev` 就够。想让所有项目共用，在命令末尾加 `--global`：

```bash
npx skills add google-gemini/gemini-skills --skill gemini-api-dev --global
```

如果用的是 Antigravity，可以改装官方的 Gemini API 插件，它把 Docs MCP 和技能打包在一起：

```bash
agy plugin install https://github.com/google-gemini/gemini-skills
```

## 第三步：在项目规则里禁用旧 SDK

规则文件会在每次会话开始时加载，适合写「必须」和「禁止」。在项目根目录的 `AGENTS.md`、`CLAUDE.md` 或 `.cursorrules` 里加入下面几条，内容按官方推荐规则翻译整理：

```markdown
- 写 Gemini API 代码前，先查 geminiDocs MCP（gemini_search_docs / gemini_get_doc）。
- Python 用 google-genai，TypeScript/JavaScript 用 @google/genai；禁止使用 google-generativeai 和 @google/generative-ai。
- 新功能用 Interactions API（client.interactions.create），除非某个功能必须用 generateContent。
- 模型名以 https://aistudio.google.com/docs/models 为准，不使用已弃用的模型。
```

如果项目暂时要留在 `generateContent`，就把第三条改成你的实际约定，否则 Agent 可能会顺手把接口也换掉。

## 怎么确认已经生效

1. **看 MCP 是否连上。** Claude Code 运行 `/mcp`，Codex 运行 `codex mcp list`，Cursor 打开 Settings > Features > MCP，VS Code 打开 Extensions > MCP 或输出面板。
2. **看技能是否装上。** Claude Code 运行 `/skills`，Codex 检查 `.codex/skills/` 或 `~/.codex/skills/`，Cursor 打开 Settings > Rules，VS Code 在 Copilot Chat 里点 Select Tools。
3. **发一条测试请求。** 官方给的测试语句是：

```text
Look up the request schema for the Gemini Interactions API in the documentation.
```

成功的标准是：Agent 实际调用了 `geminiDocs` 的 `gemini_search_docs`，并且写出的代码使用 `client.interactions.create` 和新 SDK。如果它没有调用工具就直接作答，说明这次仍是凭记忆写的。

最后在项目里搜一遍旧包名，把依赖文件也包括进去：

```bash
grep -rnE "google-generativeai|google\.generativeai|@google/generative-ai" . --exclude-dir=node_modules --exclude-dir=.git
```

有结果就说明还有旧代码或旧依赖没清掉。规则文件里的禁用条目也会被搜出来，这属于正常情况。

## 配好了还是写旧代码，怎么排查

- **看不到 MCP 或技能：** 重启编辑器或终端会话。官方说明，多数 Agent 只在启动时加载它们。
- **全局技能被忽略：** 去掉 `--global`，在项目根目录重装一次。
- **规则不起作用：** 确认规则文件放在项目根目录，而不是子目录。
- **项目依赖仍是旧版：** MCP 和技能只影响 Agent 写什么，不会替你升级已安装的包。先装好 `google-genai` 或 `@google/genai`，再让 Agent 改调用代码。
- **客户端不能用 MCP：** 把 `https://aistudio.google.com/llms.txt` 交给 Agent 当文档索引，或者在文档网址后面加 `.md`，直接取 Markdown 正文。

迁移旧代码时，建议先只改一个调用点，跑通构建和测试后再推广到其他文件，这样出错时容易定位。

## 效果数据该怎么看

谷歌在 [2026 年 12 月 21 日的文章](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/)里提到，在它 2026 年 4 月的评估中，同时使用 MCP 和技能的通过率为 96.3%，每个正确答案用的 token 比普通提示词少 63%。这是谷歌在自己评估集上的结果，不代表你的项目也会得到同样的数字。生成的代码仍然要经过审查和测试。

## 用中转 API 时要多看一眼接口

上面的技能和规则默认引导 Agent 使用 Interactions API，而中转服务不一定提供这个接口。以 OpenLux 为例，Gemini 原生格式的 Base URL 是 `https://api.openlux.ai`，对应的请求路径是 `/v1beta/models/<模型>:generateContent`；本文没有核实 Interactions API 能否通过它调用。

所以走中转时，请在项目规则里写明使用 `generateContent`，模型名也以中转服务实际在售的为准。Docs MCP 只提供文档查询，不会改变你的请求发往哪个地址。

需要 Key 的话，可以[注册 OpenLux 并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=fix-outdated-gemini-api-code-with-docs-mcp&utm_content=footer)。

## 同专题文章

- [LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langsmith-playground-relay-api-openai-compatible-endpoint-setup/)
- [Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/deepagents-code-dcode-relay-api-config-toml-setup/)
- [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)
- [GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-app-byok-relay-api-provider-setup/)
- [GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-sdk-byok-relay-api-provider-setup/)
- [GitHub Desktop 的 Copilot 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Format、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-desktop-copilot-relay-api-provider-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
