---
layout: default
title: "smolagents 怎么接入 OpenAI 兼容中转 API 调用 GPT、Claude 模型：OpenAIModel 的 api_base、Key 与模型设置"
description: "smolagents 接入 OpenAI 兼容中转 API 的配置步骤：安装 openai 扩展，用 OpenAIModel（旧名 OpenAIServerModel）填 api_base（带 /v1）、api_key 与模型 ID，先 curl 验证再交给 CodeAgent，附模型接口类型选择和 401、404、stop 参数等报错对照。"
permalink: /news/smolagents-openaimodel-relay-api-base-url-setup/
date: 2026-11-29
---

> 更新日期：2026-11-29 · 一手来源：[Hugging Face smolagents 官方文档](https://huggingface.co/docs/smolagents/reference/models)

# smolagents 怎么接入 OpenAI 兼容中转 API 调用 GPT、Claude 模型：OpenAIModel 的 api_base、Key 与模型设置

先说结论：smolagents 接 OpenAI 兼容中转，用 `OpenAIModel` 这个模型类就够了。`api_base` 填中转地址（接 OpenLux 填 `https://api.openlux.ai/v1`，要带 `/v1`），`api_key` 填中转令牌，`model_id` 填中转在售、并且支持 OpenAI 兼容接口的模型 ID，然后把它交给 `CodeAgent` 或 `ToolCallingAgent`。

本文的类名、参数名和示例写法来自 Hugging Face 官方文档 [smolagents Models 参考](https://huggingface.co/docs/smolagents/reference/models) 和 [Guided tour](https://huggingface.co/docs/smolagents/guided_tour)，按文档当前的 v1.26.0 版本整理。官方说明 smolagents 是实验性 API，随时可能变化，升级后如果参数名对不上，以你所装版本的文档为准。

## 适用范围与准备

| 项目 | 填什么 | 说明 |
|---|---|---|
| 安装 | `pip install 'smolagents[openai]'` | `OpenAIModel` 依赖 openai 扩展，没装会报 ModuleNotFoundError |
| 模型类 | `OpenAIModel` | 旧代码里的 `OpenAIServerModel` 是同一个类的别名，参数相同 |
| `api_base` | `https://api.openlux.ai/v1` | 官方示例写的是 `https://api.openai.com/v1`，中转同样带 `/v1` |
| `api_key` | OpenLux 令牌 | 在控制台「令牌」页创建：https://www.openlux.ai/console/token |
| `model_id` | 如 `gpt-5.5`、`claude-sonnet-5-5`、`qwen3.8-max` | 以 OpenLux 价格页在售列表为准，名字要完全一致 |

官方参考页对 `OpenAIModel` 的描述是「连接任意 OpenAI 兼容 API 服务器」，`api_base` 就是「OpenAI 兼容 API 服务器的基础地址」。按 [v1.26.0 源码](https://github.com/huggingface/smolagents/blob/v1.26.0/src/smolagents/models.py)，它把 `api_base` 原样交给 `openai.OpenAI(base_url=...)`，请求走的是 Chat Completions，也就是 `/v1/chat/completions`。

价格本文不写具体数字，以官网价格页为准。

## 第一步：先用 curl 确认地址和令牌

在写 Python 之前，先单独测中转，失败时就能确定是地址或令牌的问题，和 smolagents 无关：

```bash
curl https://api.openlux.ai/v1/models \
  -H "Authorization: Bearer 你的OpenLux令牌"
```

能列出模型，说明地址和令牌都对；返回 401 `Invalid token`，说明令牌错了、没带上或已删除，回控制台检查或重新创建。

## 第二步：用 OpenAIModel 连上中转

把令牌放进环境变量，不要写死在代码里：

```python
import os
from smolagents import OpenAIModel

model = OpenAIModel(
    model_id="gpt-5.5",
    api_base="https://api.openlux.ai/v1",
    api_key=os.environ["OPENLUX_API_KEY"],
)

messages = [{"role": "user", "content": [{"type": "text", "text": "Hello"}]}]
print(model(messages))
```

这一步只调用一次模型、不跑智能体，能打印出回复内容，就说明 smolagents 到中转这一段是通的。

官方文档说明，所有模型类都可以在创建时直接传 `temperature`、`max_tokens`、`top_p` 等参数，会原样转给底层的补全请求。比如：

```python
model = OpenAIModel(
    model_id="claude-sonnet-5-5",
    api_base="https://api.openlux.ai/v1",
    api_key=os.environ["OPENLUX_API_KEY"],
    temperature=0.7,
    max_tokens=1000,
)
```

想换 Claude、DeepSeek、Qwen，只改 `model_id`，`api_base` 不变，因为这些模型在 OpenLux 上都能走 OpenAI 兼容接口。至于具体某个模型能不能看图、能不能稳定调用工具，以模型本身为准。

## 第三步：交给智能体运行

模型对象建好后，按官方 Guided tour 的写法交给智能体：

```python
from smolagents import CodeAgent

agent = CodeAgent(tools=[], model=model, add_base_tools=True)
agent.run("Could you give me the 118th number in the Fibonacci sequence?")
```

两种智能体怎么选，官方的说法是：

- `CodeAgent`：模型把工具调用写成 Python 代码，默认在本地执行，适合多步推理、组合多个工具。官方提醒模型可能生成任意代码，不要随意放开危险的 import。
- `ToolCallingAgent`：模型输出 JSON 格式的工具调用，不执行代码，适合调接口、取文档这类单一动作，结果更好校验。

注意 `add_base_tools=True` 加的默认工具箱需要安装 `toolkit` 扩展（`pip install 'smolagents[toolkit]'`），它和中转无关。

## 模型 ID 怎么选

这是接中转时最容易踩的坑。`OpenAIModel` 只走 Chat Completions，所以模型必须支持 OpenAI 兼容接口。OpenLux 价格接口里每个模型都有 `supported_endpoint_types` 字段，价格页上也有标注：

| 字段里有什么 | 能不能用 OpenAIModel | 例子 |
|---|---|---|
| 含 `openai` | 可以 | `gpt-5.5`、`claude-sonnet-5-5`、`deepseek-v4-pro`、`qwen3.8-max` |
| 只有 `openai-response` | 不行，这类模型只走 Responses 接口 | `gpt-5.4`、`gpt-5-mini` |
| `anthropic` 和 `openai` 都有 | 可以，走 `openai` 那条 | Claude 系列 |

所以如果你在 OpenAI 官网习惯用的型号放进来报错，先去价格页看它支持哪些接口，换一个带 `openai` 的型号。

## 常见报错对照

| 现象 | 原因 | 处理 |
|---|---|---|
| ModuleNotFoundError，提示 Please install 'openai' extra | 没装 openai 扩展 | `pip install 'smolagents[openai]'` |
| 401 `Invalid token` | 令牌错、没读到环境变量，或已删除 | 先跑第一步的 curl；打印确认 `os.environ` 里确实有值 |
| 404 `Invalid URL`，路径里出现两个 `/v1` | `api_base` 末尾多写了一段 `/v1` | 只填 `https://api.openlux.ai/v1` |
| 404，或返回的不是 JSON | `api_base` 少了 `/v1`，或填成了控制台网页地址 | 改成 `https://api.openlux.ai/v1` |
| 提示模型不存在 | 模型 ID 拼错、不在售，或只支持 Responses 接口 | 按上一节换成带 `openai` 的在售模型 ID |
| 报不支持 `stop` 参数 | 智能体默认会传停止词，部分模型不接受 | 用官方的 `REMOVE_PARAMETER` 去掉它，见下文 |
| 报不支持 system 角色 | 个别模型不接受 system 消息 | 用 `custom_role_conversions` 把 system 映射成其他角色 |

关于 `stop`：按 v1.26.0 源码，smolagents 对 o3（o3-mini 除外）、o4、gpt-5 开头的模型和 grok 系列会自动不发 `stop`，并在本地按停止词截断回复；其他模型如果上游报这个参数不支持，官方文档给的写法是：

```python
from smolagents import OpenAIModel, REMOVE_PARAMETER

model = OpenAIModel(
    model_id="gpt-5.5",
    api_base="https://api.openlux.ai/v1",
    api_key=os.environ["OPENLUX_API_KEY"],
    stop=REMOVE_PARAMETER,
)
```

官方说明 `REMOVE_PARAMETER` 用来明确排除某个本来会自动带上的参数，让服务商用自己的默认值。

## 还能用 LiteLLMModel 吗

可以。官方文档里 `LiteLLMModel` 同样有 `api_base`、`api_key` 参数，示例注释也写了可以换成远程 OpenAI 兼容服务器。但它的 `model_id` 写法由 LiteLLM 决定，多了一层转换；只接一个 OpenAI 兼容中转时，用 `OpenAIModel` 更直接，出错时也更容易对上原始报错。

## 怎么算接入成功

1. 第一步的 curl 能列出模型；
2. 第二步单独调用 `model(messages)` 能打印回复；
3. `agent.run(...)` 跑完能给出最终答案，日志里能看到每一步执行的内容。

三步都通过，就说明 smolagents 已经通过中转正常调用模型。还没有令牌的话，可以先 [注册 OpenLux 并创建令牌](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=smolagents-openaimodel-relay-api-base-url-setup&utm_content=footer)。

## 同专题文章

- [Hugging Face Chat UI 怎么接入 OpenAI 兼容中转 API：OPENAI_BASE_URL、Key 与模型设置（npm / Docker）](https://a37836323.github.io/openlux-api-guides/news/huggingface-chat-ui-relay-api-openai-base-url-setup/)
- [LangChain OpenAIEmbeddings 怎么接中转 API 的嵌入模型：base_url、check_embedding_ctx_length、text-embedding-3 与 dimensions 设置](https://a37836323.github.io/openlux-api-guides/news/langchain-openaiembeddings-relay-api-base-url-setup/)
- [LangChain 怎么接入 OpenAI 兼容中转 API：ChatOpenAI、init_chat_model 的 base_url、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/langchain-chatopenai-relay-api-base-url-setup/)
- [调用 API 报 400「Invalid 'tools[0].function.name'」怎么办：工具名只能用字母、数字、下划线和横线，OpenAI 最长 64 字符](https://a37836323.github.io/openlux-api-guides/news/api-400-invalid-tools-function-name-fix/)
- [GitHub Copilot CLI 怎么接入 OpenAI 兼容 / Claude 中转 API：providers.json、Base URL、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/github-copilot-cli-relay-api-providers-json-setup/)
- [怎么用 Transformers 部署 Rumble-2-Flash 语音识别模型？](https://a37836323.github.io/openlux-api-guides/news/how-to-deploy-rumble-2-flash-with-transformers/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
