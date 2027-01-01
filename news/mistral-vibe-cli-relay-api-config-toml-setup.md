---
layout: default
title: "Mistral Vibe CLI 怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 api_base、api_style 与 Key 设置，报 401、404 怎么办"
description: "Mistral Vibe CLI 接入 OpenAI 兼容或 Claude 中转 API 的 config.toml 写法：api_base 什么时候带 /v1、api_style 怎么选、Key 放哪里，以及 401、404、缺少 Key 等报错的改法。"
permalink: /news/mistral-vibe-cli-relay-api-config-toml-setup/
date: 2027-01-02
---

> 更新日期：2027-01-02 · 一手来源：[Mistral 官方文档：Vibe CLI Configuration](https://docs.mistral.ai/vibe/code/cli/configuration)

# Mistral Vibe CLI 怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 api_base、api_style 与 Key 设置，报 401、404 怎么办

Mistral 的命令行编程工具 Vibe CLI 不只能用 Mistral 自家模型。在 `~/.vibe/config.toml` 里加一段 `[[providers]]`（地址、Key 的变量名、接口风格）和一段 `[[models]]`（模型 ID），再把 `active_model` 指向这个模型的别名，就能走中转。

最容易填错的是地址：**`api_style` 是 `openai` 或 `openai-responses` 时，`api_base` 要写到 `/v1`；是 `anthropic` 时不带 `/v1`**，Vibe 会自己补上 `/v1/messages`。写反就是 404。

本文按 Mistral 官方的 [Configuration](https://docs.mistral.ai/vibe/code/cli/configuration)、[Configuration reference](https://docs.mistral.ai/vibe/code/cli/configuration-reference) 和 [API keys and profiles](https://docs.mistral.ai/vibe/code/cli/api-keys-profiles) 三页整理，适用于 Vibe CLI 3.2 系列。请求路径和报错原文是用 3.2.10 对着本机模拟服务核对的，没有用真实令牌跑完整的编程任务。

## 先准备：地址、Key、模型 ID 和接口风格

还没装的话，官方给的通用安装命令是 `uv tool install --python 3.14 mistral-vibe`，装完运行 `vibe --version` 能看到版本号即可。

接口风格写在 provider 上，一个 provider 只能有一种，所以要同时用 Claude 和 GPT，就写两个 provider。OpenLux 这边对应关系如下：

| 想用的模型 | `api_style` | `api_base` | 实际请求路径 |
|---|---|---|---|
| Claude，例如 `claude-opus-5-6` | `anthropic` | `https://api.openlux.ai` | `/v1/messages` |
| GPT，例如 `gpt-6.3-astra` | `openai-responses` | `https://api.openlux.ai/v1` | `/v1/responses` |
| 只有 OpenAI 兼容接口的模型，例如 `qwen3.8-flash` | `openai` | `https://api.openlux.ai/v1` | `/v1/chat/completions` |

- Key 在 OpenLux 控制台的[令牌页](https://www.openlux.ai/console/token)创建。
- 模型 ID 以[价格接口](https://www.openlux.ai/api/pricing_new)里在售的为准。`supported_endpoint_types` 里有 `anthropic`、`openai-response`、`openai`，分别对应上表三种风格。
- GPT 建议走 `openai-responses`。Vibe 每次请求都会带上工具定义，而 OpenAI 对部分新模型要求工具调用必须走 Responses，详见 [GPT-6.2 工具调用迁移说明](https://a37836323.github.io/openlux-api-guides/news/gpt-6-2-astra-sol-migration-tools-responses-fix/)。

## 第一步：用 /v1/models 确认地址和 Key

先排除地址和 Key 的问题，再改配置：

```bash
export OPENLUX_API_KEY="你的OpenLux令牌"
curl -s https://api.openlux.ai/v1/models -H "Authorization: Bearer $OPENLUX_API_KEY"
```

返回模型列表就说明两样都对，顺便从里面复制模型 ID。返回 401 `Invalid token`，先回令牌页核对。

## 第二步：把 Key 放进 ~/.vibe/.env

`config.toml` 里只写变量名，不写 Key 本身。在 `~/.vibe/.env` 里加一行，Vibe 启动时会自动读取：

```bash
OPENLUX_API_KEY=你的OpenLux令牌
```

官方写明的查找顺序是：终端环境变量 → `~/.vibe/.env` → 系统钥匙串，用找到的第一个。所以换了新 Key 却仍报 401 时，先看终端里是不是还留着旧的 `export`。

## 第三步：在 config.toml 里加 provider 和模型

打开 `~/.vibe/config.toml`（Windows 在用户目录的 `.vibe` 文件夹里）。这是重要配置，改之前先复制一份备份。下面是三种风格各一个的完整写法，用不到的可以删：

```toml
active_model = "opus-relay"

[[providers]]
name = "openlux-claude"
api_base = "https://api.openlux.ai"
api_key_env_var = "OPENLUX_API_KEY"
api_style = "anthropic"
backend = "generic"

[[providers]]
name = "openlux-gpt"
api_base = "https://api.openlux.ai/v1"
api_key_env_var = "OPENLUX_API_KEY"
api_style = "openai-responses"
backend = "generic"

[[providers]]
name = "openlux-compat"
api_base = "https://api.openlux.ai/v1"
api_key_env_var = "OPENLUX_API_KEY"
api_style = "openai"
backend = "generic"

[[models]]
name = "claude-opus-5-6"
provider = "openlux-claude"
alias = "opus-relay"

[[models]]
name = "gpt-6.3-astra"
provider = "openlux-gpt"
alias = "gpt-relay"

[[models]]
name = "qwen3.8-flash"
provider = "openlux-compat"
alias = "qwen-relay"
```

四个要点：

1. **`active_model` 必须放在第一个 `[[...]]` 之前**。这是 TOML 的规则：写在表后面，它就成了那个表里的字段，等于没设。文件里原本有 `active_model` 就直接改那一行，不要再加一行。
2. `active_model` 填的是 `alias`，不是模型 ID；`name` 才是发给中转的模型 ID，要一字不差。
3. `[[models]]` 的 `provider` 要和某个 `[[providers]]` 的 `name` 完全一致。
4. 遇到 Vibe 不认识的模型，它会按 262,144 token 的上下文窗口处理并给出警告。这时按模型厂商公布的数值，在该模型下加一行 `max_context_length`，自动压缩才会在合适的时候触发。

## 第四步：验证是否真的走了中转

先发一个最小请求，再逐个切换模型：

```bash
vibe -p "只回复 ok" --max-turns 1
vibe -p "只回复 ok" --max-turns 1 --model gpt-relay
vibe -p "只回复 ok" --max-turns 1 --model qwen-relay
```

三条都有正常回复，就说明三个 provider 都配对了。然后运行 `vibe` 进入交互界面，输入 `/status`，核对当前模型、provider 和 Key 的来源；切换模型用 `/model`。最后到中转控制台看有没有对应的调用记录，有记录才算确认走了中转。

## 常见报错对照

| 现象 | 原因 | 改法 |
|---|---|---|
| 404，`Invalid URL (POST /v1/v1/messages)` | `anthropic` 风格的 `api_base` 多写了 `/v1` | 改成 `https://api.openlux.ai` |
| 404，`Invalid URL (POST /chat/completions)` | `openai` 风格少写了 `/v1` | 改成 `https://api.openlux.ai/v1` |
| `Invalid API key (from ...)` | 中转返回 401：Key 错误、已删除或读到了旧值 | 看括号里的来源：`from env var` 是终端变量，`in $VIBE_HOME/.env` 是 `.env` 文件，改对应的那一处 |
| `Missing OPENLUX_API_KEY environment variable` | 没找到 Key | 检查 `~/.vibe/.env` 的变量名是否与 `api_key_env_var` 一致 |
| `Missing MISTRAL_API_KEY environment variable for mistral provider` | `active_model` 没生效，Vibe 在用默认的 Mistral 模型 | 把 `active_model` 移到文件最前面，并核对别名 |
| 404，提示模型不存在 | `name` 写错，或该模型不在售 | 从 `/v1/models` 的结果里重新复制 |
| `the server returned no token usage` | 服务端的流式回复没有带用量 | Vibe 要求兼容接口支持 `stream_options.include_usage`；换用支持的接口风格，或向服务商反馈 |

如果你登录过 Mistral 账号，`active_model` 没生效时可能不会报缺 Key，而是直接用了 Mistral 的模型，所以一定要看 `/status`。

## 改了配置却不生效

- **被项目配置盖住了**：项目里的 `.vibe/config.toml` 优先于用户级文件，环境变量 `VIBE_ACTIVE_MODEL` 又优先于项目配置。公司统一下发的管理员配置优先级最高，本地改不动。
- **键名拼错**：Vibe 启动时会对不认识的设置给出警告和建议写法。想让它直接拒绝启动，可以设 `VIBE_STRICT_CONFIG=1`，适合放在 CI 里。
- **改乱了起不来**：官方的办法是把 `~/.vibe/config.toml` 改名再启动，Vibe 会回到内置默认值，然后从备份里一段段加回来。

## 哪些功能不会跟着走中转

- **自带的网页搜索**：`web_search` 由 Mistral 的接口提供，用的是 Mistral 模型，不走你配置的中转。不需要的话，在 `config.toml` 顶部加 `disabled_tools = ["web_search"]`。
- **会话标题和智能审批**：没有单独设置时，如果你的 Mistral provider 有合适的小模型，Vibe 会优先用它；否则用当前会话的模型。想固定用当前模型，在文件末尾加：

```toml
[utility_models]
title = "active"
smart_approve = "active"
```

配置里填的是什么风格，就只代表请求格式对得上；思考强度、图片输入等能力是否可用，还要看具体模型，建议先用小任务试过再放到正式项目里。

需要 Key 的话，可以在这里[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=mistral-vibe-cli-relay-api-config-toml-setup&utm_content=footer)，创建令牌后按上面四步填写。

## 同专题文章

- [LangChain ChatGoogleGenerativeAI 怎么接入 Gemini 中转 API：base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchain-chatgooglegenerativeai-gemini-relay-api-base-url-setup/)
- [huggingface.js 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：endpointUrl、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/huggingface-js-inferenceclient-relay-api-endpointurl-setup/)
- [huggingface_hub 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：base_url、api_key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/huggingface-hub-inferenceclient-relay-api-base-url-setup/)
- [LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langsmith-playground-relay-api-openai-compatible-endpoint-setup/)
- [Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/deepagents-code-dcode-relay-api-config-toml-setup/)
- [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
