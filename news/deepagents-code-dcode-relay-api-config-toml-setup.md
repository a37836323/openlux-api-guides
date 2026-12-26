---
layout: default
title: "Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办"
description: "LangChain 终端编码 Agent Deep Agents Code（dcode）接入 OpenAI 兼容或 Claude 中转 API：config.toml 里 base_url 带不带 /v1、api_key_env 怎么填、use_responses_api 何时关闭，以及 401、404、看不到模型的排查。"
permalink: /news/deepagents-code-dcode-relay-api-config-toml-setup/
date: 2026-12-24
---

> 更新日期：2026-12-24 · 一手来源：[LangChain Docs: Deep Agents Code Config file](https://docs.langchain.com/oss/deepagents/code/config-file)

# Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办

Deep Agents Code（命令是 `dcode`）是 LangChain 出的终端编码 Agent，官方支持接入与 OpenAI 或 Anthropic 接口兼容的地址。接中转 API 只要改一个文件 `~/.deepagents/config.toml`：在 `[models.providers.openai]` 或 `[models.providers.anthropic]` 下写 `base_url`、`api_key_env` 和 `models`，再把 Key 放进环境变量。

最容易填错的是两处：

- **OpenAI 类地址带 `/v1`，Anthropic 类地址不带 `/v1`。**
- **dcode 的 OpenAI 提供方默认走 Responses API。** 只支持 Chat Completions 的模型，要加 `use_responses_api = false`，否则请求会失败。

本文按 2026-12-24 的官方文档整理，适用于 macOS、Linux 和 Windows 的 WSL（官方说明 dcode 不正式支持 Windows 原生环境）。主要依据是官方 [Config file](https://docs.langchain.com/oss/deepagents/code/config-file) 页的 Compatible APIs 一节。文中没有用真实 Key 在 dcode 里跑过完整任务，配好后请按第四步自己验证。

## 先选走哪种接口

dcode 用「提供方:模型」的写法指定模型。同一个中转 Key，不同模型要放在不同的提供方下面：

| 模型 | 放在哪个提供方 | base_url | 额外设置 |
|---|---|---|---|
| Claude（如 `claude-sonnet-5-5`、`claude-opus-5-5`） | `anthropic` | `https://api.openlux.ai` | 无 |
| GPT（如 `gpt-6.2-astra`、`gpt-6.2-sol`） | `openai` | `https://api.openlux.ai/v1` | 保持默认的 Responses API |
| 只有 Chat Completions 接口的模型（如 `qwen4-max`） | `openai` | `https://api.openlux.ai/v1` | `use_responses_api = false` |

一个模型支持哪些接口，看 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里的 `supported_endpoint_types`：有 `openai-response` 的可以走 Responses，有 `anthropic` 的可以放在 `anthropic` 提供方，只有 `openai` 的就走 Chat Completions。

GPT 不建议图省事统一关掉 Responses。OpenAI 的 [GPT-6.2 指南](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra)要求工具调用走 Responses API，而 dcode 读写文件、执行命令都靠工具调用。

另外，dcode 只能用支持工具调用的模型，选模型时先确认这一点。

## 第一步：安装 dcode，准备 Key

官方[快速开始](https://docs.langchain.com/oss/deepagents/code/quickstart)给的安装命令：

```bash
curl -LsSf https://langch.in/dcode | bash
```

OpenAI、Anthropic 和 Gemini 的支持包默认自带，不用另外安装。

然后在 OpenLux 控制台的[令牌页](https://www.openlux.ai/console/token)创建一个 Key，写进 `~/.deepagents/.env`：

```bash
OPENLUX_API_KEY=你的令牌
```

`OPENLUX_API_KEY` 这个名字是自己起的，只要和后面 `api_key_env` 里写的一致就行。用单独的名字，可以避免和电脑上已有的 `OPENAI_API_KEY` 混在一起。

先用 curl 确认地址和 Key 都对，再去配客户端：

```bash
curl https://api.openlux.ai/v1/models \
  -H "Authorization: Bearer 你的令牌"
```

能列出模型就说明没问题。后面填模型名时，照这里返回的 ID 原样写。

## 第二步：写 config.toml

打开 `~/.deepagents/config.toml`，没有就新建；已有内容的话，把下面几段合并进去，不要重复写同名的表。只用其中一类模型时，保留对应那段即可。

```toml
[models.providers.anthropic]
base_url = "https://api.openlux.ai"
api_key_env = "OPENLUX_API_KEY"
models = ["claude-sonnet-5-5", "claude-opus-5-5"]

[models.providers.openai]
base_url = "https://api.openlux.ai/v1"
api_key_env = "OPENLUX_API_KEY"
models = ["gpt-6.2-astra", "gpt-6.2-sol", "qwen4-max"]

[models.providers.openai.params."qwen4-max"]
use_responses_api = false
```

各项的作用：

- `base_url`：覆盖这个提供方的默认地址。写在 `config.toml` 里的优先级最高，会盖过 `OPENAI_BASE_URL` 这类环境变量。
- `api_key_env`：填**环境变量的名字**，不是 Key 本身。官方也提醒不要把 Key 写进 `params`。
- `models`：让这些模型出现在 `/model` 选择器里。不写也能用，直接输入完整模型名即可。
- `params."模型名"`：只对这一个模型生效的参数。上面的写法让 `qwen4-max` 走 Chat Completions，两个 GPT 模型仍走默认的 Responses。

注意：这样改了以后，`openai:` 和 `anthropic:` 开头的**所有**模型都会发到中转地址，不再直连官方。

## 第三步：选模型，设为默认

启动时直接指定：

```bash
dcode --model anthropic:claude-sonnet-5-5
```

已经在会话里的话，先运行 `/reload` 重新读取 `.env` 和配置，再切换：

```txt
/model openai:gpt-6.2-astra
```

想以后都用这个模型，可以设成默认：

```bash
dcode --default-model anthropic:claude-sonnet-5-5
```

没设默认时，dcode 会用上一次切换到的模型。

如果填的是 dcode 不认识的模型，官方建议再补上它的上下文上限，数值以模型厂商公布的为准：

```toml
[models.providers.openai.profile."模型名"]
max_input_tokens = 128000
```

不设的话，dcode 显示不了上下文占用，自动压缩会按约 170,000 token 的固定值触发。模型窗口比这小时，对话变长后可能还没压缩就先报错。

## 第四步：验证是否接通

按顺序做三个检查：

1. **看配置有没有生效**：运行 `dcode config`，它会列出每项设置的当前值和来源，密钥只显示「已配置 / 未配置」。再用 `dcode config path` 确认读的是哪个文件。
2. **发一条最小请求**：

   ```bash
   dcode -n "只回复 OK" --model anthropic:claude-sonnet-5-5
   ```

3. **试一次工具调用**：进入一个测试目录，启动 `dcode`，让它「新建 hello.py，打印 Hello」。默认的手动审批模式下，dcode 会先展示改动让你确认；文件写成功，就说明工具调用也通了。

三步都通过，再到 OpenLux 控制台看有没有对应的调用记录，确认请求确实走了中转。

## 常见报错怎么改

下表的 401、404 报错原文来自 OpenLux 网关对无效请求的返回，其余依据 dcode 官方文档：

| 现象 | 常见原因 | 怎么改 |
|---|---|---|
| 401 `Invalid token` | Key 错误、已删除，或 dcode 实际用了另一个 Key | 先跑第一步的 curl；curl 正常就看下一节的 Key 优先级 |
| 404 `Invalid URL (POST /v1/v1/messages)` | `anthropic` 的 `base_url` 多写了 `/v1` | 改成 `https://api.openlux.ai` |
| 404 `Invalid URL (POST /v1/v1/responses)` | `openai` 的地址写成了 `/v1/v1` | 改成 `https://api.openlux.ai/v1` |
| 返回内容解析失败、像是收到网页 | `openai` 的地址漏了 `/v1`，请求打到了网站页面 | 补上 `/v1` |
| 某个模型在 `openai` 下调用失败，GPT 却正常 | 这个模型没有 Responses 接口 | 给它单独加 `use_responses_api = false` |
| 报错提到 `prompt_cache_key` | dcode 默认会带这个字段，接口不接受 | 在 `[models]` 下加 `openai_prompt_cache_key = false`（需 v0.1.46 或更高版本） |
| 提示模型不存在 | 模型 ID 写错 | 照 `/v1/models` 返回的 ID 原样填 |
| `/model` 里看不到模型 | 没写进 `models` 列表，或改完没重新加载 | 补进列表后运行 `/reload`，或直接输入 `/model 提供方:模型名` |
| 用 `-n` 时能回答，但不执行命令 | 非交互模式默认禁用 shell | 用 `-S` 列出允许的命令，如 `-S "pytest,git"` |

遇到限流或服务端的临时错误时，dcode 默认会在首次请求后再重试 5 次，看起来像卡住。排查时可以加 `--max-retries 0`，让错误直接显示出来。

如果 Claude 报 400，并提到 `thinking.type.enabled`，检查 `params` 里是不是写了 `budget_tokens`，改法见[这篇排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-thinking-type-enabled-not-supported-fix/)。

## curl 正常，dcode 却报 401

这种情况多半是 dcode 拿了另一个 Key。官方[凭据说明](https://docs.langchain.com/oss/deepagents/code/credentials)给出的优先级从高到低是：

1. 带 `DEEPAGENTS_CODE_` 前缀的环境变量；
2. 在 `/auth` 里保存过的 Key；
3. 普通环境变量，包括 `.env` 里的。

所以，如果以前在 `/auth` 里给 OpenAI 或 Anthropic 存过官方 Key，它会排在 `.env` 里的 `OPENLUX_API_KEY` 前面；而地址又以 `config.toml` 为准，结果就是官方 Key 被发到了中转地址。两种改法任选一种：

- 运行 `dcode auth list` 看 Key 的来源，再用 `dcode auth remove openai`（或 `anthropic`）删掉旧 Key。删之前确认自己另有备份。
- 不动旧 Key，把 `.env` 里的变量名改成 `DEEPAGENTS_CODE_OPENLUX_API_KEY`，`config.toml` 里的 `api_key_env` 保持 `OPENLUX_API_KEY` 不变。

还有一种情况：项目目录里的 `.env` 会优先于 `~/.deepagents/.env`，终端里 `export` 过的值又优先于这两个文件。换目录后突然报 401，就检查这两处有没有同名的旧值。

## 不想改配置文件：用 /auth 填地址

在会话里运行 `/auth`，选中 OpenAI 或 Anthropic，粘贴 Key，再把地址填进可选的 base URL 一栏，规则和上面一样：OpenAI 带 `/v1`，Anthropic 不带。

要注意两点：base URL 留空会使用官方默认地址；`config.toml` 里如果已经写了 `base_url`，会以配置文件为准。需要 `use_responses_api = false` 的模型，仍然要在 `config.toml` 里设置。

## 配置清单

1. curl 调 `https://api.openlux.ai/v1/models` 能列出模型。
2. `anthropic` 的地址不带 `/v1`，`openai` 的地址带 `/v1`。
3. `api_key_env` 填的是变量名，Key 在 `~/.deepagents/.env` 里。
4. 只支持 Chat Completions 的模型单独设了 `use_responses_api = false`。
5. `dcode -n "只回复 OK"` 有正常回复，新建文件的测试也成功。

还没有 Key 的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=deepagents-code-dcode-relay-api-config-toml-setup&utm_content=footer)，在控制台「令牌」页创建后按上面的步骤配置。

## 同专题文章

- [huggingface_hub 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：base_url、api_key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/huggingface-hub-inferenceclient-relay-api-base-url-setup/)
- [LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langsmith-playground-relay-api-openai-compatible-endpoint-setup/)
- [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)
- [Gemini 编码 Agent 总生成过时 API 代码？接入 Docs MCP 和 Agent Skills 的处理方法](https://a37836323.github.io/openlux-api-guides/news/fix-outdated-gemini-api-code-with-docs-mcp/)
- [GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-app-byok-relay-api-provider-setup/)
- [GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-sdk-byok-relay-api-provider-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
