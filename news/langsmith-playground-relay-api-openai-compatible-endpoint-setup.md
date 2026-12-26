---
layout: default
title: "LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办"
description: "LangSmith Playground 和评测器接入 OpenAI 兼容或 Claude 中转 API：工作区密钥怎么存、OpenAI Compatible Endpoint 的 Base URL 带不带 /v1、API Key Name 填什么，以及 401、404、temperature 报 400 的排查。"
permalink: /news/langsmith-playground-relay-api-openai-compatible-endpoint-setup/
date: 2026-12-25
---

> 更新日期：2026-12-25 · 一手来源：[LangSmith Docs: Connect to an OpenAI compliant model provider/proxy](https://docs.langchain.com/langsmith/custom-openai-compliant-model)

# LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办

LangSmith 的 Playground 可以接任何与 OpenAI 接口兼容的地址。做法是：先把中转 Key 存成工作区密钥（Workspace Secret），再新建一份模型配置，**Provider** 选 **OpenAI Compatible Endpoint**，填好 **Base URL**、模型名和 **API Key Name**。保存后，Playground 和 LLM-as-a-judge 评测器都能用这份配置。

最容易填错的有三处：

- **Base URL 写到 `/v1` 为止**，也就是 `https://api.openlux.ai/v1`。LangSmith 会自己在后面加 `/chat/completions`。
- **API Key Name 填的是密钥的名字，不是 Key 本身**。
- **Base URL 不能留空**。官方界面在输入框下写明，留空默认发往 OpenAI，中转 Key 发过去自然通不过鉴权。

本文按 2026-12-25 的官方文档整理，主要依据是 LangSmith 的 [Connect to an OpenAI compliant model provider/proxy](https://docs.langchain.com/langsmith/custom-openai-compliant-model) 页，适用于 LangSmith Cloud；自托管版本的菜单名称可能不同，下文会标出。文中没有用真实 Key 在 LangSmith 里跑过完整流程，配好后请按第四步自己验证。

## 先选走哪种 Provider

LangSmith 里有几个名字相近的选项，选错了后面怎么填都不对：

| Provider | 适合什么 | Base URL 怎么填 |
|---|---|---|
| **OpenAI Compatible Endpoint** | 大多数情况；价格接口里带 `openai` 类型的 GPT、Claude、Qwen 等模型 | `https://api.openlux.ai/v1` |
| **Anthropic** | 想让 Claude 走原生 Messages 接口 | 在高级选项里改 Base URL，见后文 |
| **OpenAI** | 直连 OpenAI 官方 | 官方参数表没有列出 Base URL，接中转不要选它 |
| **LangSmith Gateway** | LangSmith 自己的网关产品 | 与接入第三方中转不是一回事 |

一个模型支持哪些接口，看 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里的 `supported_endpoint_types`。2026-12-25 查询时，`claude-sonnet-5-6` 同时有 `anthropic` 和 `openai`，`gpt-6-luna` 有 `openai` 和 `openai-response`，`qwen4-max` 只有 `openai`。这三个都可以用 OpenAI Compatible Endpoint。

## 第一步：准备 Key，先用 curl 验证

在 OpenLux 控制台的[令牌页](https://www.openlux.ai/console/token)创建一个 Key。建议单独给 LangSmith 建一个，不和别的程序共用：保存后的模型配置，同一工作区的成员都能使用，出问题时也方便单独停用。

然后在本机确认地址和 Key 都对：

```bash
curl https://api.openlux.ai/v1/models \
  -H "Authorization: Bearer 你的令牌"
```

能列出模型就说明没问题。后面填模型名时，照这里返回的 ID 原样写。

## 第二步：把 Key 存成工作区密钥

按官方 [Workspace secrets](https://docs.langchain.com/langsmith/workspace-secrets) 页操作：

1. 打开 **Settings**，在侧栏顶部选 **Workspace**，再选要用的工作区。个人组织没有这个切换，直接进行下一步。
2. 在 **Configuration** 下点 **Secrets**。自托管 v0.18 里这一项叫 **Provider Credentials**，v0.16 和 v0.17 则在 **Integrations** 下的 **Provider secrets**。
3. 点 **+ Secret**，Provider 保持 **Custom**。
4. **Key** 填一个名字，例如 `OPENLUX_API_KEY`；**Value** 粘贴中转 Key。
5. 点 **Save**。

有两点要注意：

- **不要用 `OPENAI_API_KEY` 这个名字。** 它是 OpenAI 提供方的默认密钥名，混用后很难分清哪个配置在用哪个 Key。
- **保存成功不代表 Key 有效。** 官方说明 LangSmith 保存时不检查 Key，填错了要到第一次请求时才会报错。

如果页面上没有添加按钮，说明你缺少 `workspaces:manage-secrets` 权限，要请工作区管理员添加。

## 第三步：新建模型配置

按 [Manage model configurations](https://docs.langchain.com/langsmith/model-configurations) 页的步骤：

1. 进入 **Settings** > **Workspace** > **Models** > **Configurations**，点 **Create**。个人组织直接进 **Settings** > **Models**。
2. 按下表填写：

| 设置项 | 填什么 |
|---|---|
| Provider | `OpenAI Compatible Endpoint` |
| Model | `claude-sonnet-5-6`，或 `/v1/models` 返回的其他 ID |
| API Key Name | `OPENLUX_API_KEY`，与第二步的名字完全一致 |
| Base URL | `https://api.openlux.ai/v1` |
| Temperature、Top P | 先不要设置，原因见报错表 |

3. 点 **Save**，起一个名字，例如 `openlux-claude-sonnet-5-6`，再点 **Save preset**。

创建配置需要 `workspaces:manage-model-configs` 权限，工作区管理员默认就有。

也可以在 Playground 里改：点 **Prompts** 标题下模型名旁边的齿轮图标，打开 **Prompt Settings**，在 **Model Configuration** 里填同样的内容，再点 **Save as** 保存。要换模型时，每个模型各存一份配置，比反复改同一份更不容易出错。

## 第四步：在 Playground 里验证

1. 打开左侧的 **Playground**，在模型配置下拉框里选刚才保存的配置。
2. 提示词只写一句「只回复 OK」，不加工具，也不加输出结构，然后运行。
3. 能看到模型回复，就说明地址、Key 和模型名都对。
4. 再换成自己的提示词，逐项加上工具、JSON 模式或其他参数。每次只加一项，出错时就知道是哪一项引起的。

用 Claude 模型做第一次验证还有个好处：OpenAI 官方没有 Claude 模型，能正常回复就说明请求没有误发到 OpenAI。

## 用在数据集实验和评测器里

配置保存后，默认就能在 Playground 和评测器里使用。

**跑数据集实验**：在 Playground 选好提示词，从 **Test over dataset** 里选数据集，点 **Start**。官方要求数据集输入的键名与提示词变量名一致，变量最多 15 个。实验会对每条样本各发一次请求，建议先用几条样本的小数据集试跑，再跑全量。容易遇到限流时，在模型配置里调低 **Requests Per Second**，官方给出的可设范围是 0～500。

**做 LLM-as-a-judge 评测**：在 **Evaluators** 页点 **+ Evaluator**，选 **LLM-as-a-Judge Evaluator**，再在模型一栏选这份配置。官方说明评分标准会以结构化输出的形式加到提示词里，所以模型能普通对话，不等于能稳定打分。保存前先拿一条样本试跑，确认能得到分数。

Fleet、Engine 和 Insights 不会自动出现新配置，要到 **Models** 的 **Feature Access** 页，在对应功能的 **Available Models** 里勾选。

## 常见报错怎么改

下表中 401 和两条 404 的报错原文，来自 2026-12-25 向 OpenLux 网关发送无效请求得到的返回；其余依据 LangSmith 和模型厂商的官方文档。

| 现象 | 常见原因 | 怎么改 |
|---|---|---|
| 401 `Invalid token` | 请求到了中转，但 Key 错误、已删除，或 API Key Name 指向了另一个密钥 | 用同一个 Key 重跑 curl；正常就重新保存密钥，并核对 API Key Name |
| 401，提示里出现 OpenAI 的网址或 `Incorrect API key` | Base URL 留空，或 Provider 选成了 OpenAI，请求发到了 OpenAI | 改选 OpenAI Compatible Endpoint，并填上 Base URL |
| 404 `Invalid URL (POST /v1/v1/chat/completions)` | Base URL 里的 `/v1` 写了两次 | 改成 `https://api.openlux.ai/v1` |
| 404 `Invalid URL (POST /v1/chat/completions/chat/completions)` | 把完整接口路径填进了 Base URL | 删掉末尾的 `/chat/completions` |
| 返回内容解析失败，或拿到一段网页 HTML | Base URL 漏了 `/v1`，请求打到了网站页面 | 补上 `/v1` |
| 提示模型不存在 | 模型 ID 拼写错误，或填了显示名称 | 照 `/v1/models` 返回的 ID 原样填 |
| 400，提到 `temperature` 或 `top_p` | Claude Opus 5.5、Sonnet 5.6 等新模型不接受采样参数（见官方[迁移指南](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide)），GPT-6 系列开启推理时也要求去掉 | 在模型配置里取消这两项 |
| `unexpected keyword argument` | 配置里带了接口不认识的参数 | 检查 **Extra Parameters**，删掉多余的字段 |
| 下拉框里没有 OpenAI Compatible Endpoint，或显示锁定 | 管理员在组织或工作区里停用了这个提供方 | 请管理员在 Models 设置里启用 |

**本机 curl 正常，LangSmith 却连不上**：用 LangSmith Cloud 时，请求由它的服务器发出，不经过你电脑上的网络和代理，所以 `localhost` 和内网地址它访问不到。自己搭的网关如果有防火墙，要放行[官方公布的出口 IP](https://docs.langchain.com/langsmith/cloud-ip-allowlist)。

## 提示词带工具时，GPT 模型要多看一步

OpenAI Compatible Endpoint 固定走 Chat Completions，而 OpenAI 对新模型在这个接口里调用工具有限制：

- `gpt-6.2-astra`、`gpt-6.2-sol` 的工具调用必须走 Responses API，带工具的提示词不适合放在这个 Provider 下。
- `gpt-6-luna`、`gpt-6-sol` 只有把推理强度设为 `none`，才能在 Chat Completions 里调用工具。可以在 **Extra Parameters** 里加：

```json
{
  "reasoning_effort": "none"
}
```

官方说明 Extra Parameters 不能覆盖界面上已有的参数。如果界面里能直接设推理强度，就在界面里改。

各型号的具体限制见 [GPT-6 迁移报 400 排查](https://a37836323.github.io/openlux-api-guides/news/gpt-6-migration-reasoning-none-temperature-400-fix/)和 [GPT-6.2 调用失败排查](https://a37836323.github.io/openlux-api-guides/news/gpt-6-2-astra-sol-migration-tools-responses-fix/)。

## 想让 Claude 走原生接口

官方 [Model providers](https://docs.langchain.com/langsmith/playground-model-providers) 页写明，**Anthropic** 提供方的高级选项里有 **Base URL**，用来覆盖默认地址。接 OpenLux 时这样填：

- Base URL：`https://api.openlux.ai`，不带 `/v1`。
- API Key Name：仍填 `OPENLUX_API_KEY`。
- Model：选价格接口里带 `anthropic` 类型的模型，如 `claude-sonnet-5-6`。

LangSmith 文档没有说明这里的地址该不该带 `/v1`。不带 `/v1` 是按 OpenLux 的接口路径 `/v1/messages` 推出来的；如果报 404，就看报错里的实际路径，出现 `/v1/v1/messages` 说明多写了一层。

还有两个默认设置要留意：

- **Max Output Tokens 默认是 1024**，长回答容易只出一半，按需要调大。
- **Extended Thinking 用的是 Budget Tokens**。Opus 5.5、Sonnet 5.6 不接受这种写法，保持关闭，改法见 [thinking.type.enabled 报 400 排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-thinking-type-enabled-not-supported-fix/)。

没有特别需要时，先用 OpenAI Compatible Endpoint 跑通，再考虑换成原生接口。

## 配置清单

- [ ] curl 能用这个 Key 列出模型。
- [ ] 密钥存在当前工作区，名字与 API Key Name 完全一致。
- [ ] Provider 是 OpenAI Compatible Endpoint，Base URL 是 `https://api.openlux.ai/v1`。
- [ ] 模型 ID 与 `/v1/models` 返回的一致，没有设置 Temperature 和 Top P。
- [ ] 「只回复 OK」能正常返回，再加工具和输出结构。
- [ ] 数据集实验先用小数据集试跑。

还没有 Key 的话，可以[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=langsmith-playground-relay-api-openai-compatible-endpoint-setup&utm_content=footer)，创建令牌后从第一步开始配置。

## 同专题文章

- [huggingface_hub 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：base_url、api_key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/huggingface-hub-inferenceclient-relay-api-base-url-setup/)
- [Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/deepagents-code-dcode-relay-api-config-toml-setup/)
- [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)
- [Gemini 编码 Agent 总生成过时 API 代码？接入 Docs MCP 和 Agent Skills 的处理方法](https://a37836323.github.io/openlux-api-guides/news/fix-outdated-gemini-api-code-with-docs-mcp/)
- [GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-app-byok-relay-api-provider-setup/)
- [GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办](https://a37836323.github.io/openlux-api-guides/news/github-copilot-sdk-byok-relay-api-provider-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
