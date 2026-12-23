---
layout: default
title: "GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办"
description: "GitHub Copilot SDK 用 BYOK 接 OpenAI 兼容或 Claude 中转 API：createSession 的 provider 里 type、baseUrl（带不带 /v1）、wireApi、apiKey 怎么填，model 必填，TypeScript 与 Python 最小示例，curl 验证，以及 401、404、Model not specified、找不到 CLI 的排查。"
permalink: /news/github-copilot-sdk-byok-relay-api-provider-setup/
date: 2026-12-20
---

> 更新日期：2026-12-20 · 一手来源：[GitHub Docs: Copilot SDK BYOK (bring your own key)](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/byok)

# GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办

先说结论：GitHub Copilot SDK 支持 BYOK（bring your own key），在 `createSession` / `create_session` 时传一个 `provider` 对象，就能让 SDK 不走 GitHub Copilot 的模型和鉴权，改为调用你自己的模型提供方。接 OpenAI 兼容中转时，`type` 填 `"openai"`，`baseUrl` 填 `https://api.openlux.ai/v1`，`apiKey` 填中转令牌，并**必须**同时传 `model`；接 Claude 时也可以把 `type` 改成 `"anthropic"`，`baseUrl` 填不带 `/v1` 的 `https://api.openlux.ai`。

本文依据是 GitHub 官方文档 [Copilot SDK：BYOK (bring your own key)](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/byok)，安装与运行方式参考官方的 [Setup guides](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/choosing-a-setup-path) 和 [Default setup (bundled CLI)](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/bundled-cli)。字段名按官方写法：TypeScript / .NET / Java 用驼峰（`baseUrl`），Python 用下划线（`base_url`）。GitHub Desktop、Copilot CLI 的接法见本站另外两篇。

## 适用前提：SDK 是怎么跑起来的

官方说明，所有 Copilot SDK 集成都是同一个结构：你的程序调用 SDK，SDK 再通过 JSON-RPC 和 Copilot CLI（运行时）通信。所以除了装 SDK，还要确认运行时能找到：

| 语言 | 安装命令（官方） | Copilot CLI 运行时 |
|---|---|---|
| Node.js / TypeScript | `npm install @github/copilot-sdk` | 随 SDK 自带 |
| Python | `pip install github-copilot-sdk` | 建议先跑一次 `python -m copilot download-runtime`；不跑的话首次使用时会尝试自动下载 |
| .NET | `dotnet add package GitHub.Copilot.SDK` | 随 SDK 自带 |
| Go | `go get github.com/github/copilot-sdk/go` | 不作为依赖自动带；构建时用官方打包工具内嵌，或放进 PATH，或设置 `COPILOT_CLI_PATH` |
| Java | 见官方 README | 不自带，要单独装 CLI 并放进 PATH，或用 `setCliPath(...)` 指定 |

官方还提醒：每个 SDK 都有最低语言版本要求（见各语言 README 的 Prerequisites），版本太低时包管理器可能悄悄装到旧版 SDK，而不是直接报版本冲突。遇到示例里的字段或方法对不上时，先核对语言版本和实际装上的 SDK 版本。

用 BYOK 时，官方写明用户**不需要 GitHub 账号**，也不经过 GitHub Copilot 鉴权；用量由你的提供方统计，不计入 Copilot 的 premium requests 额度，限流也按提供方的规则来。

## 第一步：先用命令行确认地址和令牌

在 OpenLux 控制台「令牌」页（`https://www.openlux.ai/console/token`）创建令牌，放进环境变量 `OPENLUX_API_KEY`，再调模型列表接口：

```sh
curl https://api.openlux.ai/v1/models \
  -H "Authorization: Bearer $OPENLUX_API_KEY"
```

能返回一串模型 ID，说明地址和令牌都没问题，后面代码里的 `model` 就从这里挑；返回 401 `Invalid token` 就是令牌不对，先别写代码。

## 第二步：填 provider 配置

官方 `ProviderConfig` 里和接入中转有关的字段：

| 字段（TS / Python） | 中转怎么填 | 官方说明 |
|---|---|---|
| `type` / `type` | `"openai"`；Claude 也可用 `"anthropic"` | 默认 `"openai"`，OpenAI 兼容接口都用它 |
| `baseUrl` / `base_url` | `"openai"` 填 `https://api.openlux.ai/v1`；`"anthropic"` 填 `https://api.openlux.ai` | 必填。OpenAI 类型要写完整路径（官方示例 `https://api.openai.com/v1`），Anthropic 示例是不带 `/v1` 的 `https://api.anthropic.com` |
| `apiKey` / `api_key` | 中转令牌 | 本地提供方（如 Ollama）才可以不填 |
| `bearerToken` / `bearer_token` | 一般不用 | 设置后优先于 `apiKey`，是静态字符串，SDK 不会自动刷新 |
| `wireApi` / `wire_api` | `"completions"` 或 `"responses"` | 默认 `"completions"`（Chat Completions）；`"responses"` 用于多轮状态、工具命名空间和推理。`type` 为 `"anthropic"` 时这个设置无效，始终走 Messages API |

`wireApi` 怎么选，看 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里该模型的 `supported_endpoint_types`：

| 模型示例（在售 ID） | supported_endpoint_types | 推荐写法 |
|---|---|---|
| `gpt-6.2-sol`、`gpt-6.3-astra` | openai、openai-response | `type: "openai"`，`wireApi` 两种都行 |
| `claude-sonnet-5-5`、`claude-haiku-5-5` | anthropic、openai（等） | `type: "anthropic"`；或 `type: "openai"` 配 `"completions"` |
| 只有 openai 的模型 | openai | `type: "openai"` 配 `"completions"` |

拿不准就用默认的 `"completions"`，兼容面最广。

## 第三步：最小代码示例

TypeScript，走 OpenAI 兼容接口调 GPT（写法与官方 Foundry 示例一致，只换了地址、Key 和模型）：

```ts
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-6.2-sol",
    provider: {
        type: "openai",
        baseUrl: "https://api.openlux.ai/v1",
        wireApi: "responses",
        apiKey: process.env.OPENLUX_API_KEY,
    },
});

const response = await session.sendAndWait({ prompt: "What is 2+2?" });
console.log(response?.data.content);
await client.stop();
```

Python，走 Anthropic 接口调 Claude：

```python
import asyncio, os
from copilot import CopilotClient
from copilot.session import PermissionHandler

async def main():
    client = CopilotClient()
    await client.start()
    session = await client.create_session(
        on_permission_request=PermissionHandler.approve_all,
        model="claude-sonnet-5-5",
        provider={
            "type": "anthropic",
            "base_url": "https://api.openlux.ai",
            "api_key": os.environ["OPENLUX_API_KEY"],
        },
    )
    response = await session.send_and_wait("What is 2+2?")
    print(response.data.content)
    await client.stop()

asyncio.run(main())
```

Go、.NET、Java 的字段一一对应（Go 是 `BaseURL`、`WireAPI`、`APIKey`，.NET 是 `BaseUrl`、`WireApi`、`ApiKey`，Java 是 `setBaseUrl`、`setWireApi`、`setApiKey`），照官方 BYOK 页面对应语言的示例替换地址、Key 和模型即可。

**成功标准**：程序打印出模型的回答，没有抛出鉴权或模型相关的异常。

## 第四步：让 listModels 返回中转的模型（可选）

官方说明，用 BYOK 时 CLI 服务端不一定知道你的提供方有哪些模型。如果你的界面要靠 `client.listModels()` 给用户列模型，可以在创建客户端时传 `onListModels`（Python 是 `on_list_models`），返回你自己整理的模型列表（`id` 填 `/v1/models` 里的在售 ID）。注意两点：

- 这个处理函数会**完全替换** CLI 的 `models.list`，不会再回退去问服务端；
- 结果在第一次调用后会被缓存。

只是在代码里写死一个 `model`、不需要列模型的话，可以跳过这一步。

## 常见报错和排查

| 现象 | 常见原因 | 怎么改 |
|---|---|---|
| `Model not specified` / 提示需要 model | 传了 `provider` 但没传 `model` | 官方写明 BYOK 时 `model` 必填，补上在售 ID |
| 401 `Invalid token` 或 Authentication failed | 令牌错、过期、只粘了一部分，或环境变量没读到 | 先用第一步的 curl 验证；官方建议同时核对 Key 是否完整、`baseUrl` 格式是否符合提供方要求 |
| 404，路径里出现 `/v1/v1/` | `type: "anthropic"` 却写了 `https://api.openlux.ai/v1`，或 OpenAI 类型写成 `.../v1/v1` | Anthropic 类型不带 `/v1`；OpenAI 类型只写到 `/v1` |
| 请求失败、路径对不上 | OpenAI 类型少写 `/v1`，或把 `/chat/completions` 也写进了 `baseUrl` | 只填 `https://api.openlux.ai/v1` |
| 模型不存在 | `model` 不是在售 ID，或大小写、连字符不一致 | 照 `/v1/models` 输出原样填 |
| `wireApi: "responses"` 时请求失败 | 该模型的 `supported_endpoint_types` 里没有 `openai-response` | 改回 `"completions"`，或 Claude 改用 `type: "anthropic"` |
| 用了 `bearerToken` 一段时间后开始失败 | 官方说明静态 token 不会自动刷新 | 换新 token 后新建会话；需要自动续期时改用 `bearerTokenProvider` |
| 程序启动就报找不到 CLI | Go / Java 不把 CLI 作为依赖自动带 | Go：构建时内嵌、放进 PATH 或设置 `COPILOT_CLI_PATH`；Java：单独安装后放进 PATH，或用 `setCliPath(...)` 指定 |

## 自查清单

1. curl 调 `https://api.openlux.ai/v1/models` 能列出模型。
2. `type: "openai"` 时 `baseUrl` 是 `https://api.openlux.ai/v1`；`type: "anthropic"` 时是 `https://api.openlux.ai`。
3. `createSession` 里同时传了 `model` 和 `provider`，`model` 与 `/v1/models` 输出一致。
4. `wireApi` 与模型支持的接口一致，拿不准用 `"completions"`。
5. 令牌从环境变量读取，没有写进代码仓库。
6. Go / Java 项目已单独装好 Copilot CLI；Python 已跑过 `download-runtime`。

还没有令牌的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=github-copilot-sdk-byok-relay-api-provider-setup&utm_content=footer)，在控制台「令牌」页创建后按上面的步骤配置。

## 同专题文章

- [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)
- [Gemini 编码 Agent 总生成过时 API 代码？接入 Docs MCP 和 Agent Skills 的处理方法](https://a37836323.github.io/openlux-api-guides/news/fix-outdated-gemini-api-code-with-docs-mcp/)
- [GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-app-byok-relay-api-provider-setup/)
- [GitHub Desktop 的 Copilot 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Format、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-desktop-copilot-relay-api-provider-setup/)
- [Qwen Code 怎么接入 OpenAI 兼容中转 API：settings.json 的 modelProviders、baseUrl、envKey 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/qwen-code-relay-api-model-providers-setup/)
- [LangChain.js ChatAnthropic 怎么接入 Claude 中转 API：anthropicApiUrl、ANTHROPIC_API_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatanthropic-relay-api-baseurl-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
