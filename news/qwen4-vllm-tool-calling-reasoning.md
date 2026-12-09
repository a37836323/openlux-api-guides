---
layout: default
title: "Qwen4 工具调用不生效：如何用 vLLM 部署 Qwen4-35B-A3B 的 OpenAI 兼容 API 并设置 `reasoning_effort`？"
description: "使用官方 Qwen4 vLLM 镜像部署模型，配置工具调用，并通过请求参数调整推理强度。"
permalink: /news/qwen4-vllm-tool-calling-reasoning/
date: 2026-12-06
---

> 更新日期：2026-12-06 · 一手来源：[Hugging Face Blog](https://huggingface.co/blog/qwen4)

# Qwen4 工具调用不生效：如何用 vLLM 部署 Qwen4-35B-A3B 的 OpenAI 兼容 API 并设置 `reasoning_effort`？

如果你已能启动 Qwen4-35B-A3B，但工具调用没有被解析、推理强度参数不生效，优先按官方的 Qwen4 专用 vLLM 镜像启动服务，并同时配置 `--enable-auto-tool-choice`、`--tool-call-parser qwen4` 和 `--reasoning-parser qwen4`。随后通过 `/v1/chat/completions` 请求，在 `chat_template_kwargs` 中传入 `reasoning_effort`。

本文适合需要在自有 NVIDIA GPU 环境中部署 `Qwen/Qwen4-35B-A3B`、对接 OpenAI 风格 Chat Completions 客户端，并希望启用工具调用和推理强度控制的开发者。

> **结论先行：** 工具调用和推理解析不是仅靠模型名自动启用的功能。对于官方给出的 vLLM 部署方式，需要使用 `qwen4` 专用镜像，并显式指定 Qwen4 的工具调用解析器与推理解析器；推理强度则应放在请求的 `chat_template_kwargs.reasoning_effort` 内，而不是自行假设其他请求字段。

## 官方发布事实：Qwen4-35B-A3B 与 vLLM 的支持范围

根据 Hugging Face 于 2026 年 12 月 4 日发布的[官方博客](https://huggingface.co/blog/qwen4)，Hugging Face 与 Qwen 团队协作，为 Qwen4 提供首日生态支持，其中包括 vLLM。

与本文部署相关的官方事实如下：

| 项目 | 官方材料中的信息 | 对部署的含义 |
|---|---|---|
| 模型标识 | `Qwen/Qwen4-35B-A3B` | 启动参数和请求体中的 `model` 使用该名称 |
| vLLM 镜像 | `vllm/vllm-openai:qwen4` | 使用面向 Qwen4 的专用镜像，而非自行推断通用镜像兼容性 |
| 官方 BF16 示例硬件 | 单张 NVIDIA H200 141GB | 这是官方示例环境，不代表其他显卡一定可按相同配置运行 |
| 其他官方部署示例 | SageMaker 用 FP8 检查点 `Qwen/Qwen4-35B-A3B-FP8`、单张 H100 80GB；Google Cloud 用 2 张 H100 并加 `--tensor-parallel-size=2` | 显卡不是 H200 时，先对照这些官方示例，不要自行猜参数 |
| 原生上下文 | 1M token | 官方 vLLM 示例用 `--max-model-len auto`，不手填长度 |
| API 形式 | OpenAI 兼容 Chat Completions API | 请求目标为 `/v1/chat/completions`（同一请求也适用于 SGLang，端口改为 30000） |
| 工具调用 | 支持自动工具选择与 Qwen4 工具调用解析器 | 需要同时启用自动选择和 `qwen4` 解析器 |
| 推理解析 | 支持 `qwen4` 推理解析器 | 服务端需要传入 `--reasoning-parser qwen4` |
| 推理强度 | `xhigh`、`high`、`low`、`off` | 在 `chat_template_kwargs.reasoning_effort` 中设置 |

官方材料还说明，该模型支持文本、图像和视频输入并输出文本；本文只聚焦服务启动、工具调用配置和推理强度传参，不对未提供的显存需求、吞吐表现或其他硬件可行性作推断。

## 启动前检查：不要先把问题归因于请求体

工具调用“不生效”时，常见误区是只检查客户端是否传了工具定义，却没有先确认服务端解析链路。建议先完成以下检查。

### 部署环境检查清单

- [ ] 已准备可运行 Docker 的 GPU 环境，并允许容器使用 GPU。
- [ ] 已设置 `HF_TOKEN` 环境变量；官方启动示例将其传入容器。
- [ ] 已将 Hugging Face 缓存目录挂载到容器，例如 `~/.cache/huggingface`。
- [ ] 镜像为 `vllm/vllm-openai:qwen4`，而不是未验证的替代标签。
- [ ] 模型参数为 `Qwen/Qwen4-35B-A3B`。
- [ ] 已传入 `--trust-remote-code`。
- [ ] 已启用 `--enable-auto-tool-choice`。
- [ ] `--tool-call-parser` 和 `--reasoning-parser` 都设置为 `qwen4`。
- [ ] 客户端请求目标为 `/v1/chat/completions`，且端口与容器映射一致。

其中最后三项直接关系到工具调用和推理输出的解析。如果缺少 `--tool-call-parser qwen4`，即使模型生成了与工具有关的内容，服务端也未必能按 Qwen4 格式解析为结构化工具调用结果。

## 用官方参数启动 vLLM 服务

以下命令依据官方博客中的 vLLM 配方整理。它部署 BF16 检查点，并同时启用工具调用、推理解析和 MTP 推测解码配置。

```bash
docker run --gpus all --shm-size 16g -p 8000:8000 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -e HF_TOKEN \
  vllm/vllm-openai:qwen4 \
  --model Qwen/Qwen4-35B-A3B \
  --trust-remote-code \
  --max-model-len auto \
  --kv-cache-dtype nvfp4 \
  --attention-config.indexer_kv_dtype fp8 \
  --enable-auto-tool-choice \
  --tool-call-parser qwen4 \
  --reasoning-parser qwen4 \
  --speculative-config '{"method": "mtp", "num_speculative_tokens": 2, "index_share_for_mtp_iteration": true}'
```

启动后，服务监听容器内的默认 API 端口，并通过 `-p 8000:8000` 暴露为本机 `8000` 端口。因此，Chat Completions 地址应为：

```text
http://localhost:8000/v1/chat/completions
```

### 为什么这几个参数不能省略？

- `--enable-auto-tool-choice`：启用自动工具选择路径。
- `--tool-call-parser qwen4`：指定按 Qwen4 的工具调用格式解析输出。
- `--reasoning-parser qwen4`：指定按 Qwen4 的推理格式解析输出。
- `--trust-remote-code`：官方示例包含该参数，应与模型加载方式保持一致。
- `--max-model-len auto`：采用官方示例中的自动长度配置，而不是在缺少验证的情况下手动填写上下文长度。

如果你的目标只是普通文本对话，也不建议在尚未完成基础验证前任意删改这些参数；否则，后续很难区分故障来自模型加载、模板处理、工具解析还是客户端协议。

## 在 Chat Completions 中调整 `reasoning_effort`

官方示例明确指出：Qwen4 的推理强度通过 `chat_template_kwargs.reasoning_effort` 设置，可用值为：

- `xhigh`
- `high`
- `low`
- `off`

官方在 Transformers 一节说明：不传 `reasoning_effort` 时默认是 `high`。vLLM 一节没有单独写默认值，所以要固定档位时请显式传入。

容易写错的地方是把 `reasoning_effort` 当成 OpenAI 推理模型那样写在请求体顶层；按官方示例，它要放在 `chat_template_kwargs` 里。用 OpenAI Python SDK 调用时，官方示例的写法是通过 `extra_body` 传入：

```python
extra_body={"chat_template_kwargs": {"reasoning_effort": "low"}}
```

下面是官方 API 结构所支持的文本与图像消息示例，并将推理强度设为 `low`：

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen/Qwen4-35B-A3B",
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "What do you see in this image?"
          },
          {
            "type": "image_url",
            "image_url": {
              "url": "https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/transformers/rabbit.png"
            }
          }
        ]
      }
    ],
    "max_tokens": 1024,
    "chat_template_kwargs": {
      "reasoning_effort": "low"
    }
  }'
```

### 推理强度的验证方法

不要只看请求是否返回 HTTP 成功。建议逐项验证：

1. 固定相同的 `messages` 和 `max_tokens`。
2. 分别发送 `off`、`low`、`high` 或 `xhigh`。
3. 确认服务端没有因模板参数而报错。
4. 记录请求体、响应体和服务端日志，便于比较不同设置下的行为。
5. 未设置时，官方 Transformers 一节说明默认是 `high`；在 vLLM 下做对比时，建议显式传 `high`，不要依赖默认值。

对于生产调用，建议由业务侧根据任务类型选择档位：简单格式化、抽取或短答任务可先验证 `off` 或 `low`；需要更充分推理的任务再评估 `high` 或 `xhigh`。这是工程上的分层建议，不是官方对效果、成本或延迟的承诺。

## 工具调用验证：分开检查“选择工具”和“执行工具”

工具调用链路通常至少包含两层：

1. **模型与服务端阶段**：模型根据消息和工具描述决定是否调用工具，vLLM 使用 `qwen4` 解析器处理该输出。
2. **应用执行阶段**：你的应用接收工具调用信息，执行实际函数、数据库查询或外部 API 请求，再把工具结果交回后续对话。

官方材料确认 Qwen4 的 vLLM 配方支持工具调用，并给出了启用自动工具选择和 Qwen4 解析器的参数；但本文不自行补写未经材料确认的 OpenAI 工具定义 JSON 细节。实际接入时，应使用你所采用 vLLM 版本对应的工具请求格式，并重点验证以下事项：

- 工具调用请求是否抵达 `/v1/chat/completions`。
- 服务端是否以 `qwen4` 工具解析器启动。
- 响应中是否出现可供应用处理的工具调用信息。
- 应用是否真正执行了工具，而非仅记录模型意图。
- 工具执行结果是否按你的对话编排流程返回给模型。
- 对涉及网络、文件、数据库或高权限操作的工具，是否在应用层做参数校验、权限控制和审计。

尤其要注意：`--enable-auto-tool-choice` 不等于服务端会替你的应用执行真实函数。模型选择工具、vLLM 解析结果、应用执行动作，仍是不同责任边界。

## 故障排查与迁移顺序

如果已有通用 vLLM 部署，建议不要直接覆盖生产配置，可按下面顺序迁移和验证。

### 第一步：验证基础 Chat Completions

先发送纯文本请求，确认：

- API 地址可访问；
- `model` 名称正确；
- 响应可返回；
- `chat_template_kwargs` 中的 `reasoning_effort` 不会导致请求失败。

### 第二步：验证多模态请求

官方示例表明 Chat Completions 可接收文本、图像或视频输入。先从文本加图像开始，确认客户端消息结构和服务端模板处理正常，再进入工具调用验证。

### 第三步：验证工具解析配置

确认容器启动命令中同时存在：

```text
--enable-auto-tool-choice
--tool-call-parser qwen4
--reasoning-parser qwen4
```

若其中任意一项被遗漏，应先重启服务并复测，而不是先修改业务提示词。

### 第四步：验证应用侧工具执行

让工具仅执行低风险、可重复的测试动作，例如返回固定结构化数据。观察模型是否发起调用、应用是否收到解析结果、工具结果能否进入下一轮消息。完成这条闭环后，再连接真实业务系统。

### 第五步：记录版本与配置快照

至少保存以下内容：

- Docker 镜像标签；
- 完整启动参数；
- 模型名称；
- 代表性请求与响应；
- `reasoning_effort` 取值；
- 工具调用解析结果；
- 服务端日志中的错误信息。

这样当升级 vLLM、替换镜像或修改客户端时，才能定位是模板、解析器、请求格式还是应用编排发生了变化。

## 目录与可用性核验边界

本文的部署参数以 Hugging Face 官方博客为准。当前 OpenLux 公开目录没有匹配条目，因此不能从该目录推断 Qwen4-35B-A3B 的价格、托管可用性或任何官方上线日期；如需创建用于后续服务目录核验的凭据，可通过 [注册并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=qwen4-vllm-tool-calling-reasoning&utm_content=footer)。

## 官方一手来源

- https://huggingface.co/blog/qwen4

## 同专题文章

- [Qwen Code 怎么接入 OpenAI 兼容中转 API：settings.json 的 modelProviders、baseUrl、envKey 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/qwen-code-relay-api-model-providers-setup/)
- [LangChain.js ChatAnthropic 怎么接入 Claude 中转 API：anthropicApiUrl、ANTHROPIC_API_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatanthropic-relay-api-baseurl-setup/)
- [LangChain.js 怎么接入 OpenAI 兼容中转 API：ChatOpenAI 的 configuration.baseURL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/langchainjs-chatopenai-relay-api-baseurl-setup/)
- [Jetson Orin Nano 8GB 跑 π0.5 内存不足：如何改用 Ash 在 TensorRT 部署？](https://a37836323.github.io/openlux-api-guides/news/jetson-orin-nano-8gb-pi05-out-of-memory-ash/)
- [LangChain ChatAnthropic 怎么接入 Claude 中转 API：base_url、ANTHROPIC_API_URL、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/langchain-chatanthropic-relay-api-base-url-setup/)
- [在 Amazon Bedrock 部署 Claude Managed Agents，谁运行、谁计费、谁控制访问？](https://a37836323.github.io/openlux-api-guides/news/amazon-bedrock-claude-managed-agents-iam-billing/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
