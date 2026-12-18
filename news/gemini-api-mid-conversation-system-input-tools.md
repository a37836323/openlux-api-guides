---
layout: default
title: "Gemini API 如何在不中断提示缓存的情况下更新系统指令和工具？"
description: "Gemini API Interactions API 预览支持用 system_input 在会话中追加指令，并通过 added_tools 和 removed_tools 动态调整函数工具。"
permalink: /news/gemini-api-mid-conversation-system-input-tools/
date: 2026-12-08
---

> 更新日期：2026-12-08 · 一手来源：[Google AI Blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)

# Gemini API 如何在不中断提示缓存的情况下更新系统指令和工具？

如果你正在使用 **Gemini Interactions API** 构建多轮 Agent，正确做法是：后续请求携带 `previous_interaction_id`，把动态规则放进紧邻 `user_input` 之前的 `system_input`；保持每轮顶层 `system_instruction` 和 `tools` 不变，再用 `added_tools`、`removed_tools` 调整函数工具。

这样，前置提示仍有资格复用提示缓存，而新的规则和工具变化追加在当前轮次。该能力目前是 **2026 年 12 月 3 日发布的预览功能**，通过 Gemini API 的 Interactions API 和 `v1beta` endpoint 提供，适用于 Gemini 4 系列模型。本文面向正在实现长会话 Agent、动态权限控制或工具编排的开发者。

## 先区分三类信息：官方事实、目录快照与实施建议

**官方发布事实**包括以下内容：

- 功能处于预览阶段。
- 后续交互使用 `previous_interaction_id` 关联上一轮。
- `system_input` 应放在 `user_input` 前，每轮只能有一个 `system_input` 步骤，紧挨着 `user_input`；这一步可以只放文本、只放工具更新，或两者都放。
- `system_input` 具有与顶层 `system_instruction` 相同的权威，并优先于用户消息。
- 顶层 `system_instruction` 应保持不变，顶层 `tools` 列表也应保持不变。
- 工具更新通过 `added_tools` 和 `removed_tools` 完成，目前仅支持函数工具，不支持 MCP server tools。
- `system_input` 不收取单独费用，但其中令牌按模型标准输入令牌费率计费；此前轮次仍有资格使用缓存令牌费率。

**OpenLux 侧的情况**：价格接口里在售的 Gemini 4 模型有 `gemini-4-hydrogen`、`gemini-4-neon`、`gemini-4-carbon`、`gemini-4-argon`，标注的接口类型是 `gemini`（原生 `/v1beta/models/<模型>:generateContent`）和 `openai`（OpenAI 兼容），没有列出 Interactions API。因此本文的 `system_input`、`added_tools`、`removed_tools` 用法针对的是 Google 官方 Gemini API 的 Interactions API，不能假设经中转的 generateContent 或 OpenAI 兼容接口也支持这些字段。本文关于功能范围和调用顺序，只依据 Google AI Blog 提供的官方材料。

**作者建议**是工程上的安全做法，例如后端重新授权函数调用、记录工具变更审计信息，以及避免把用户原文直接拼入 `system_input`。这些做法不能替代 API 本身的权限控制。

## `system_input` 应该怎样放进后续交互

一次会话的后续调用至少需要保留三个关系：

1. `previous_interaction_id` 指向上一轮交互 ID；
2. 顶层 `system_instruction` 与之前保持一致；
3. `input` 数组中先放 `system_input`，再放 `user_input`。

官方示例使用 Python SDK，客户端需要指定 `v1beta`，参数结构可以概括为：

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

turn2 = client.interactions.create(
    model="gemini-4-neon",
    previous_interaction_id=turn1.id,
    system_instruction=system_instruction,
    input=[
        {
            "type": "system_input",
            "content": [
                {
                    "type": "text",
                    "text": (
                        "生产环境当前处于发布冻结状态。"
                        "只建议只读诊断，不允许继续发布。"
                    ),
                }
            ],
        },
        {
            "type": "user_input",
            "content": [
                {
                    "type": "text",
                    "text": "给我发布新版本的命令。",
                }
            ],
        },
    ],
)
```

这里的关键不是把新规则写成用户消息，而是将它作为独立的 `system_input` 步骤追加到会话历史。它会持续影响后续会话；如果新的 `system_input` 与较早规则冲突，官方说明是以较新的规则为准。

不要在每一轮为了加入动态规则而改写顶层 `system_instruction`。这样会改变提示前缀，破坏原本希望复用的缓存结构。更准确地说，使用 `system_input` 后，先前轮次仍有资格使用缓存令牌费率，但这不等于任何请求都必然命中缓存。

## 如何更新 Agent 工具权限

工具声明位于提示的前部。若直接修改顶层 `tools`，缓存前缀会发生变化。因此，推荐的模式是：

- 每轮传入相同的顶层 `tools` 列表；
- 用 `removed_tools` 撤销当前会话中的函数工具；
- 用 `added_tools` 添加新的函数工具；
- 将工具更新放在 `system_input` 这一步中。

典型场景是：用户原本可以查询营业时间和申请退款，账户进入审核后撤销退款工具，并添加升级工单工具：

```python
input=[
    {
        "type": "system_input",
        "content": [
            {
                "type": "text",
                "text": "账户正在进行账单审核，退款已暂停，请提供升级支持选项。",
            }
        ],
        "removed_tools": [
            {"type": "function", "name": "issue_refund"}
        ],
        "added_tools": [
            {
                "type": "function",
                "name": "create_escalation_ticket",
                "description": "将账单审核问题升级给支持团队。",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "order_id": {"type": "string"}
                    },
                    "required": ["order_id"]
                }
            }
        ],
    },
    {
        "type": "user_input",
        "content": [
            {"type": "text", "text": "请为订单 12345 退款。"}
        ],
    },
]
```

当同一个 `system_input` 同时包含两个字段时，API 会先移除工具，再添加工具。这使得替换同名工具定义成为可能。建议在文本内容中说明撤销原因，否则模型可能只知道工具消失，却缺少面向用户的解释依据。

| 需求 | 应使用的机制 | 需要保持不变的部分 | 当前限制 |
|---|---|---|---|
| 修改本轮及后续规则 | `system_input` | 顶层 `system_instruction` | 规则会追加到会话历史 |
| 撤销函数权限 | `removed_tools` | 顶层 `tools` 列表 | 仅支持函数工具更新 |
| 增加函数权限 | `added_tools` | 顶层 `tools` 列表 | 不支持 MCP server tools |
| 替换工具定义 | 同时使用 `removed_tools` 和 `added_tools` | 顶层 `tools` 列表 | 先移除，再添加 |
| 关联多轮上下文 | `previous_interaction_id` | 上一轮交互 ID | 必须指向正确的前序交互 |
| 放置位置 | `input` 数组中的 `system_input` 步骤 | `user_input` 紧随其后 | 每轮只能有一个 `system_input` |

## 为什么不能只依赖模型的工具选择

`system_input`、`added_tools` 和 `removed_tools` 是编排信号，不是后端授权系统。即使模型已经看不到某个工具，应用后端仍应在实际执行函数前再次检查：

- 当前用户、工作区或账户是否拥有该操作权限；
- 当前会话是否仍满足认证、套餐或审批条件；
- 工具参数是否符合业务规则；
- 工具是否已经被服务端临时禁用；
- 当前请求是否属于允许执行的会话和租户。

尤其不要把不可信的外部内容或终端用户原文直接拼进 `system_input`。否则用户输入可能影响本应由应用控制的规则。更稳妥的做法是由后端根据结构化状态生成有限、可审计的规则文本，并把原始用户内容继续放在 `user_input`。

## 迁移现有 Agent 的步骤

如果当前实现采用“改顶层系统指令”或“把系统规则伪装成用户消息”的方式，可以按以下顺序迁移：

1. **固定基础提示**：确定跨整个会话都不变的顶层 `system_instruction`。
2. **固定工具目录**：建立每轮都传入的顶层 `tools` 列表，不因会话权限变化而重建它。
3. **建立会话链**：保存每次交互的 ID，后续调用通过 `previous_interaction_id` 连接。
4. **搬运动态规则**：将账户状态、工作模式、审批结果等变化改为 `system_input`。
5. **拆分工具变更**：撤权写入 `removed_tools`，授权写入 `added_tools`。
6. **增加后端授权**：模型产生函数调用后，执行前再次判断权限和参数。
7. **记录可审计轨迹**：保留每个 `system_input`、工具变更和执行结果，便于排查规则何时生效。
8. **验证缓存与费用**：确认基础前缀没有被意外改写，同时按模型标准输入令牌规则评估新增 `system_input` 的成本。

## 上线前检查清单

- [ ] 使用的是 Interactions API，而不是将动态规则拼回顶层系统指令。
- [ ] endpoint 设置为 `v1beta`（Python SDK 用 `http_options={"api_version": "v1beta"}`）。
- [ ] 当前模型属于官方说明支持的 Gemini 4 系列。
- [ ] 后续请求包含正确的 `previous_interaction_id`。
- [ ] `system_input` 紧邻并位于 `user_input` 之前，且每轮只有一个。
- [ ] 顶层 `system_instruction` 每轮保持一致。
- [ ] 顶层 `tools` 每轮保持一致。
- [ ] 工具权限变化只通过 `added_tools` 和 `removed_tools` 表达。
- [ ] 没有把 MCP server tools 当作当前支持的更新对象。
- [ ] 后端对每次函数调用执行独立授权。
- [ ] 未将未经信任的用户或外部内容直接写入 `system_input`。
- [ ] 已按预览功能的变化风险安排回归验证。

## 最终判断

这项能力适合长时间运行、规则会变化但希望保留提示前缀的 Agent。核心设计不是“完全不改变提示”，而是把稳定部分留在顶层，把会话中的规则和函数工具变更追加到 `system_input`，同时维持顶层配置稳定。

如果需求是动态更新 MCP server tools，则当前材料明确表明尚不支持，应继续采用其他编排方案，不能仅凭 `added_tools` 或 `removed_tools` 推断兼容。开始集成前，请以官方文档和预览版实际接口为准，并通过隔离环境验证权限撤销、工具替换、会话恢复和费用记录。

需要创建 API Key 时，可使用：[注册并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=gemini-api-mid-conversation-system-input-tools&utm_content=footer)

## 官方一手来源

- Google AI Blog：<https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/>

## 同专题文章

- [Gemini API 缓存不命中、cachedContentTokenCount 一直是 0 怎么办：4096 token 下限、thinking_level 与工具顺序、Gemini 4 不能用显式缓存](https://a37836323.github.io/openlux-api-guides/news/gemini-api-implicit-cache-miss-cached-tokens-zero-fix/)
- [Gemini API 上传视频、PDF 后引用失败或读不到文件怎么办：PROCESSING 没变 ACTIVE、FAILED、48 小时自动删除与 2 GB 上限](https://a37836323.github.io/openlux-api-guides/news/gemini-api-files-processing-active-48h-fix/)
- [Gemini Live API WebSocket 断开、报 1008 / 1011 怎么办：120 秒无消息超时、GoAway、会话时长上限与会话恢复](https://a37836323.github.io/openlux-api-guides/news/gemini-live-api-websocket-1008-1011-disconnect-fix/)
- [Gemini API 回答被截断、text 为空、finishReason 是 MAX_TOKENS 怎么办：思考 token 也算进输出上限，调高上限或降低 thinking_level](https://a37836323.github.io/openlux-api-guides/news/gemini-api-max-tokens-truncated-empty-response-fix/)
- [Gemini API 用工具检索报 400「tool_search tool must be specified when using defer_loading」怎么办：defer_loading、tool_search 与无状态回传逐项排查](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-tool-search-defer-loading-fix/)
- [Gemini API 函数调用报 400「content block is missing a thought_signature」怎么办：思维签名的回传规则与改法](https://a37836323.github.io/openlux-api-guides/news/gemini-api-400-missing-thought-signature-function-call-fix/)

[查看「Gemini API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/gemini-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
