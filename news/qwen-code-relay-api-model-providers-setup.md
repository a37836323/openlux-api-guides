---
layout: default
title: "Qwen Code 怎么接入 OpenAI 兼容中转 API：settings.json 的 modelProviders、baseUrl、envKey 与模型设置，报 401、404 怎么办"
description: "Qwen Code 接 OpenAI 兼容中转 API：在 ~/.qwen/settings.json 的 modelProviders.openai 里配置 baseUrl、envKey 与模型 ID，Key 放 .env，用 /model 切换，附 401、404、模型列表看不到的排查。"
permalink: /news/qwen-code-relay-api-model-providers-setup/
date: 2026-12-10
---

> 更新日期：2026-12-10 · 一手来源：[Alibaba Cloud Model Studio · Qwen Code](https://www.alibabacloud.com/help/en/model-studio/qwen-code)

# Qwen Code 怎么接入 OpenAI 兼容中转 API：settings.json 的 modelProviders、baseUrl、envKey 与模型设置，报 401、404 怎么办

Qwen Code 除了用 Qwen 账号登录，也可以填 API Key 连任何 OpenAI 兼容接口。接中转只要在 `~/.qwen/settings.json` 的 `modelProviders.openai` 里加一条模型：`baseUrl` 写到 `/v1` 为止，`envKey` 写放 Key 的环境变量名，`id` 写中转在售的模型 ID，再把 `security.auth.selectedType` 设成 `openai`、`model.name` 设成默认模型。配好后直接运行 `qwen`，不用再走 `/auth`。

本文按阿里云官方的 [Qwen Code 配置说明](https://www.alibabacloud.com/help/en/model-studio/qwen-code) 和 Qwen Code 官方文档的 [Authentication](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/auth/)、[Model Providers](https://qwenlm.github.io/qwen-code-docs/en/users/configuration/model-providers/) 两页整理，适用于用 `modelProviders` 配置模型的 Qwen Code 命令行版本（官方 README 写明 npm 安装需要 Node.js 22 及以上：`npm install -g @qwen-code/qwen-code@latest`）。

## 先准备三样：地址、Key、模型 ID

| 配置项 | 填什么 | 说明 |
|---|---|---|
| `baseUrl` | `https://api.openlux.ai/v1` | 官方要求填到 `/v1` 根路径，不要填完整的 `/v1/chat/completions`，SDK 会自己拼请求路径 |
| Key | 在 OpenLux 控制台「令牌」页创建 | 地址：`https://www.openlux.ai/console/token` |
| `id`（模型 ID） | 例如 `qwen3.8-max`、`qwen3.7-plus`、`claude-sonnet-5-5` | 只用价格接口 `https://www.openlux.ai/api/pricing_new` 里在售、`supported_endpoint_types` 含 `openai` 的模型 |
| `envKey` | 例如 `OPENLUX_API_KEY` | 只是环境变量的**名字**，不是 Key 本身 |

`id` 会原样作为请求里的模型名发出去，写错一个字符就会报模型不存在。

## 第一步：先用 /v1/models 确认地址和 Key 都对

在终端里先发一个最小请求，排除地址和 Key 的问题，再去改 Qwen Code 配置：

```bash
export OPENLUX_API_KEY="你的OpenLux令牌"
curl -s https://api.openlux.ai/v1/models \
  -H "Authorization: Bearer $OPENLUX_API_KEY"
```

返回模型列表，说明地址和 Key 都对；返回 401、`Invalid token`，说明 Key 错了或没带上，先去令牌页核对。列表里能看到要用的模型 ID，后面写进 `id` 时直接复制。

## 第二步：在 ~/.qwen/settings.json 里加中转模型

文件位置：macOS / Linux 是 `~/.qwen/settings.json`，Windows 是 `C:\Users\<用户名>\.qwen\settings.json`，没有就新建。官方建议把 `modelProviders` 写在这个用户级文件里，不要写在项目目录的 `.qwen/settings.json`：项目级的 `modelProviders` 会整段覆盖用户级的，不会合并。

```json
{
  "modelProviders": {
    "openai": [
      {
        "id": "qwen3.8-max",
        "name": "qwen3.8-max (OpenLux)",
        "baseUrl": "https://api.openlux.ai/v1",
        "envKey": "OPENLUX_API_KEY"
      },
      {
        "id": "claude-sonnet-5-5",
        "name": "claude-sonnet-5-5 (OpenLux)",
        "baseUrl": "https://api.openlux.ai/v1",
        "envKey": "OPENLUX_API_KEY"
      }
    ]
  },
  "security": {
    "auth": {
      "selectedType": "openai"
    }
  },
  "model": {
    "name": "qwen3.8-max"
  }
}
```

各字段的作用（按官方字段表）：

- `modelProviders` 的键表示协议，接 OpenAI 兼容中转就用 `openai`。键名写错（比如写成 `openai-custom`）又没有做 `providerProtocol` 映射，整段会被跳过，`/model` 里看不到这些模型。
- `name` 只是 `/model` 列表里显示的名字，不写就显示 `id`。
- `security.auth.selectedType` 告诉 Qwen Code 启动时用哪种协议；不设就要每次进去手动 `/auth`。
- `model.name` 是启动时默认用的模型，必须和上面某条的 `id` 一致。

文件里已有别的设置（比如阿里云示例里的 `$version`、`env`），只把这三段合并进去，其他字段保持原样。

## 第三步：把 Key 放进环境变量

`envKey` 只写变量名，Key 本身要放在环境变量里。官方给的来源和优先级（从高到低）：

| 优先级 | 放在哪里 | 说明 |
|---|---|---|
| 1 | 命令行参数 `--openai-api-key` | 总是生效 |
| 2 | 系统环境变量（`export`、写进 `~/.zshrc` / `~/.bashrc`） | 会覆盖 `.env` 和 `settings.json` 里的 `env` |
| 3 | `.env` 文件 | 只在系统环境里没有这个变量时才生效 |
| 4 | `settings.json` 的 `env` 字段 | 最低优先级，Key 以明文存放 |

推荐写在 `~/.qwen/.env`：

```bash
OPENLUX_API_KEY=你的OpenLux令牌
```

注意两点：Qwen Code 只加载**找到的第一个** `.env`（从当前目录往上依次找 `.qwen/.env`、`.env`，都没有才看 `~/.qwen/.env`、`~/.env`），多个文件不合并；`.env` 放在项目里时要加进 `.gitignore`，别把 Key 提交上去。

## 第四步：启动、切换模型和确认生效

1. 运行 `qwen`。配置齐全时会直接进入会话，不再弹认证选择。
2. 输入 `/model` 打开模型列表，能看到 `qwen3.8-max (OpenLux)` 等条目，选中即可切换。
3. 输入 `/doctor` 查看当前认证状态。
4. 随便问一句，正常回复就说明请求已经走中转。

官方说明：运行中的会话会自动读取 `settings.json` 里 `modelProviders` 的改动，不用重启，重新打开 `/model` 就能看到新加的模型；只有顶层的 `providerProtocol` 改了才需要重启。

GPT 系列也可以走 Responses 接口：在那条模型里加 `"wireApi": "responses"`，`baseUrl` 仍是 `https://api.openlux.ai/v1`。只对价格接口里 `supported_endpoint_types` 含 `openai-response` 的模型这样配；不写 `wireApi` 时默认走 Chat Completions。

## 常见报错和排查

| 现象 | 常见原因 | 怎么改 |
|---|---|---|
| 401、`Invalid token` | Key 写错、已删除，或变量没传进 Qwen Code | 先用第一步的 curl 验证 Key；再看 `envKey` 和 `.env` 里的变量名是否一字不差 |
| 改了 `.env` 里的 Key 仍报 401 | 系统环境里还有同名旧变量，`.env` 不会覆盖它 | `unset` 掉旧变量或改掉 shell 配置里的旧值，重开终端 |
| 404，或提示模型不存在 | `id` 不是在售模型 ID；或模型不支持 `openai` 接口 | 对照 `/v1/models` 和价格接口改 `id`，大小写、点号、横线都要一致 |
| 404 `Invalid URL (POST /v1/chat/completions/chat/completions)` | `baseUrl` 写成了完整的 `/v1/chat/completions`，SDK 又拼了一遍路径 | 只写 `https://api.openlux.ai/v1` |
| 拿不到正常的 JSON 回复 | `baseUrl` 少了 `/v1`，请求发到了 `https://api.openlux.ai/chat/completions`，这不是接口地址 | 补上 `/v1` |
| `/model` 里没有新加的模型 | `modelProviders` 的键名写错被跳过；或项目级 `.qwen/settings.json` 覆盖了用户级 | 键名用 `openai`；删掉项目级的 `modelProviders` 或把模型也写进去 |
| 启动后仍让你选认证方式 | 没设 `security.auth.selectedType` | 设为 `openai`，并让 `model.name` 等于某条 `id` |

另外，官方提到 Qwen Code 会按模型 ID 查内置的上下文窗口和输出上限，查不到就用通用默认值。如果用的模型上下文比默认值小、长对话报超长，可以在该模型的 `generationConfig.contextWindowSize` 里按模型实际窗口填写；需要更长输出时，按阿里云文档在 `generationConfig.samplingParams.max_tokens` 里调整。

## 开始使用

配置文件写好后，先用 `/v1/models` 确认 Key，再在 `/model` 里切到中转模型即可开始写代码。还没有 OpenLux 账号的，可以先注册并在控制台创建令牌：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=qwen-code-relay-api-model-providers-setup&utm_content=footer)

## 同专题文章

- [GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-app-byok-relay-api-provider-setup/)
- [GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-sdk-byok-relay-api-provider-setup/)
- [GitHub Desktop 的 Copilot 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Format、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-desktop-copilot-relay-api-provider-setup/)
- [LangChain.js ChatAnthropic 怎么接入 Claude 中转 API：anthropicApiUrl、ANTHROPIC_API_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatanthropic-relay-api-baseurl-setup/)
- [LangChain.js 怎么接入 OpenAI 兼容中转 API：ChatOpenAI 的 configuration.baseURL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatopenai-relay-api-baseurl-setup/)
- [Qwen4 工具调用不生效：如何用 vLLM 部署 Qwen4-35B-A3B 的 OpenAI 兼容 API 并设置 `reasoning_effort`？](https://a37836323.github.io/openlux-api-guides/news/qwen4-vllm-tool-calling-reasoning/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
