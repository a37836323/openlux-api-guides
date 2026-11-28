---
layout: default
title: "Claude API 开结构化输出或 strict 工具报 400「Schema is too complex for compilation」「Unsupported regex feature in pattern field」怎么办：Schema 限制与改法"
description: "Claude API 开启结构化输出（output_config.format）或 strict 工具后报 400「Schema is too complex for compilation」「Unsupported regex feature in pattern field」「Invalid regex in pattern field」时，按官方文档对照不支持的 Schema 特性、正则范围和 20/24/16 复杂度上限逐项修改。"
permalink: /news/claude-api-400-structured-outputs-schema-too-complex-regex-fix/
date: 2026-11-29
---

> 更新日期：2026-11-29 · 一手来源：[Anthropic 官方文档](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)

# Claude API 开结构化输出或 strict 工具报 400「Schema is too complex for compilation」「Unsupported regex feature in pattern field」怎么办：Schema 限制与改法

结论先说：给 Claude 的请求加上 `output_config.format`（JSON 输出）或在工具定义里写 `strict: true`（严格工具调用）之后报 400，多数不是模型或 Key 的问题，而是 **JSON Schema 用了不支持的写法，或者整体太复杂、编译不了**。Anthropic 官方[结构化输出文档](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)写明：JSON 输出和 strict 工具调用共用同一套 Schema 限制，用了不支持的特性会返回带详细说明的 400；官方[工具调用排错页](https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use)也把正则相关的两条报错列成了常见请求错误。

本文适用于直接调用 Anthropic Messages API（`/v1/messages`）或用官方 SDK 时遇到的这类 400。按下面的顺序对照报错原文，一般一次就能定位。

## 先按报错原文对号入座

官方排错页说明，表里的报错只截取了消息的一部分，`...` 表示会变化的内容。下表整理自官方排错页和结构化输出文档：

| 报错里出现的文字 | 原因 | 怎么改 |
|---|---|---|
| `Unsupported regex feature in pattern field: ...` | strict 工具的 `pattern` 用了无法编译的正则特性，如反向引用、单词边界、范围很大的 `{n,m}` | 简化正则 |
| `Invalid regex in pattern field: ...` | `pattern` 里有前瞻 / 后顾断言，或者正则本身有语法错误 | 去掉前瞻、后顾，修正语法 |
| `Schema is too complex for compilation` | 所有 strict Schema 合起来太复杂，超过编译出的语法规模上限 | 减少 strict 工具、可选参数、联合类型和嵌套 |
| 400 并带有说明，指向 `minimum`、`maxLength`、`oneOf` 等关键字 | 用了不支持的 Schema 特性 | 删除或改写该关键字（见下一节） |
| 请求带 `output_format` 时报 400 | `output_format` 已移到 `output_config.format`，旧参数不带 beta 头会被拒 | 改用 `output_config.format` |

第四行的具体提示文字官方没有逐条列出，以你收到的 `error.message` 为准；只要提到的是某个 Schema 关键字，就按下一节的清单查。

## 哪些 Schema 写法不支持

官方文档列出的「不支持」清单如下，对照着检查你的 Schema：

- 递归 Schema；
- `oneOf`（改用 `anyOf`）；
- `not`；
- 在同一个 Schema 对象里把 `anyOf` 和 `type`、`properties` 这类关键字写在一起（`title`、`description` 这类注释字段可以）；
- 类型互相冲突的 `allOf`，或者包含两个以上子 Schema、且其中某个直接含 `$ref` / `anyOf` / `allOf` 的 `allOf`；
- `enum` 里放复杂类型（只能是字符串、数字、布尔值或 null）；
- 外部 `$ref`（例如 `http://...` 地址）；
- 数值约束：`minimum`、`maximum`、`multipleOf`；
- 字符串长度约束：`minLength`、`maxLength`；
- 数组约束只支持 `minItems` 取 0 或 1，其他都不支持；
- 对象的 `additionalProperties` 只能是 `false`。

支持的部分包括：所有基本类型、`enum` / `const`、`anyOf` 和 `allOf`（上面列出的情况除外）、`$ref` / `$defs` / `definitions`、`default`、`required`，以及 `date-time`、`time`、`date`、`duration`、`email`、`hostname`、`uri`、`ipv4`、`ipv6`、`uuid` 这些字符串格式。

**改法**：数值范围、字符串长度这类约束从 Schema 里删掉，写进字段的 `description` 里提示模型，拿到结果后在你自己的代码里校验。官方 SDK 的辅助方法就是这么处理的，见下文。

## 正则 pattern 报错：哪些能用、哪些要删

官方文档给出的正则支持范围：

- 支持：完整匹配（`^...$`）和部分匹配；量词 `*`、`+`、`?` 和简单的 `{n,m}`；字符类 `[]`、`.`、`\d`、`\w`、`\s`；分组 `(...)`。
- 不支持：反向引用（如 `\1`、`\2`）；前瞻 / 后顾断言（如 `(?=...)`、`(?!...)`）；单词边界 `\b`、`\B`；范围很大的复杂 `{n,m}` 量词。

官方原话是「简单的正则效果很好，复杂的正则可能导致 400」。所以处理思路是：

1. 报 `Invalid regex`：先检查有没有 `(?=`、`(?!`、`(?<=`、`(?<!`，再检查括号、转义是否写错；
2. 报 `Unsupported regex feature`：把 `\b` 换成 `^...$` 整体匹配，去掉 `\1` 这类反向引用，把大范围的 `{n,m}` 改小或去掉；
3. 正则实在没法简化的，把格式要求写进 `description`，在代码里用完整正则二次校验。

## 「Schema is too complex for compilation」：先看三条硬上限

结构化输出会把 Schema 编译成约束采样用的语法。官方对所有带 `output_config.format` 或 `strict: true` 的请求设了三条明确上限，**按整个请求里所有 strict Schema 合计**：

| 限制项 | 上限 | 说明 |
|---|---|---|
| 每个请求的 strict 工具数 | 20 | 没写 `strict: true` 的工具不计入 |
| 可选参数总数 | 24 | 每个没列进 `required` 的参数都算一个 |
| 使用联合类型的参数总数 | 16 | 用了 `anyOf` 或类型数组（如 `"type": ["string", "null"]`）的参数 |

官方举的例子：4 个 strict 工具各有 6 个可选参数，合起来就到了 24 的上限，哪怕单看每个工具都不复杂。三条都没超也可能报这个错，因为还有内部的语法规模上限；此外编译超过 180 秒也会失败。

官方建议按这个顺序减复杂度：

1. **只给关键工具开 strict**，简单工具靠模型自身遵循 Schema；
2. **减少可选参数**，能设为必填的就放进 `required`，有默认值的让模型显式填默认值；
3. **把深层嵌套拍平**，嵌套对象里再带可选字段，复杂度会叠加；
4. **拆成多个请求或子代理**，每个请求只带一部分 strict 工具。

如果 Schema 确认合规仍然报错，官方建议带上 Schema 定义联系支持。

## 其他几种同样报 400 的情况

- **还在用旧参数 `output_format`**：该参数已移到 `output_config.format`，且已弃用；不加 `structured-outputs-2025-11-13` beta 头会返回 400。Python SDK 1.0 及以后，把 Schema 字典传给 `output_format={...}` 会直接抛 `TypeError`；传 Pydantic 模型给 `parse()` 不受影响。
- **同时开了引用（Citations）**：官方说明引用和 `output_config.format` 不兼容，一起开会返回 400。
- **同时用了助手预填充**：官方说明预填充和 JSON 输出不兼容，去掉预填充，让 `messages` 以用户消息结尾，格式交给 `output_config.format` 约束。

正确的 JSON 输出写法如下（摘自官方文档，`additionalProperties` 必须为 `false`）：

```json
"output_config": {
  "format": {
    "type": "json_schema",
    "schema": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "email": {"type": "string"}
      },
      "required": ["name", "email"],
      "additionalProperties": false
    }
  }
}
```

strict 工具则是在工具定义里加 `"strict": true`，`input_schema` 同样遵守上面的限制。

## 让 SDK 帮你改写 Schema

官方文档说明，SDK 的辅助方法（如 Python 的 `client.messages.parse(..., output_format=Pydantic模型)`、TypeScript 配合 `zodOutputFormat()` 的 `parse()`）会自动：删除 `minimum`、`maximum`、`minLength`、`maxLength` 这类不支持的约束，并把它们写进字段描述；给所有对象加上 `additionalProperties: false`；只保留支持的字符串格式。带返回校验的辅助方法，还会按你原始的 Schema（含被删掉的约束）校验返回结果。

不同 SDK 有差别：Java SDK 是在本地校验而不是改写；TypeScript 的 `jsonSchemaOutputFormat()` 只改写、不校验返回；PHP 在客户端执行数值和长度约束。如果你手写 Schema 发原始请求，就要自己做这一步。

另外两个容易误判的点：

- 字典 / Map 类型没有列出键，Python 和 TypeScript SDK 会把它当成空 `properties` 的对象发送，Claude 只能返回 `{}`；Java、Ruby SDK 会直接报错。键不确定时，官方建议改成 `key` / `value` 数组。
- 第一次使用某个 Schema 会有额外的编译延迟，编译结果自最后一次使用起缓存 24 小时；改了 Schema 结构（或同时用工具时改了工具集合）会重新编译，只改 `name`、`description` 不会。

## 改完怎么验证

1. 先用一个只有一两个必填字段、无正则的最小 Schema 发请求，确认能返回 200，排除地址、Key 和模型问题；
2. 再逐步加回你的字段，每加一批发一次，哪一步开始 400 就是哪部分写法有问题；
3. 返回 200 后检查 `stop_reason`：官方说明 `refusal` 和 `max_tokens` 两种情况下输出可能不符合 Schema，`max_tokens` 时调大上限重试；
4. `enum` 值的大小写不保证完全一致，比较时忽略大小写。

如果你是通过中转地址调用 Claude，本文的写法都属于 Anthropic Messages 协议（`/v1/messages`）。以 OpenLux 为例，Base URL 填 `https://api.openlux.ai`（不带 `/v1`），Key 在控制台「令牌」页创建；中转是否原样转发 `output_config`、`strict` 等字段，以服务方说明为准，建议同样先用最小 Schema 试一次。

想用一个 Key 同时调用 Claude、GPT、Gemini 等模型，可以[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-400-structured-outputs-schema-too-complex-regex-fix&utm_content=footer)。

## 同专题文章

- [Claude API 报 400「"thinking.type.enabled" is not supported for this model」或「adaptive thinking is not supported on this model」怎么办：按模型选 adaptive 还是 enabled，budget_tokens 换成 effort](https://a37836323.github.io/openlux-api-guides/news/claude-api-400-thinking-type-enabled-not-supported-fix/)
- [Claude API 在浏览器里直接调用报 CORS 错误或 401「CORS requests are not allowed for this Organization」怎么办：dangerouslyAllowBrowser、请求头与改走后端](https://a37836323.github.io/openlux-api-guides/news/claude-api-browser-cors-requests-not-allowed-fix/)
- [Claude 桌面版怎么接入 Claude 中转 API：开发者模式、Configure Third-Party Inference、网关地址、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/claude-desktop-relay-api-third-party-inference-gateway-setup/)
- [Claude Agent SDK 怎么接入 Claude 中转 API：ANTHROPIC_BASE_URL、env 选项与模型设置（Python / TypeScript）](https://a37836323.github.io/openlux-api-guides/news/claude-agent-sdk-relay-api-base-url-env-setup/)
- [Claude 客户管理加密密钥被 KMS 拒绝时，如何用 Webhook 发现与恢复告警？](https://a37836323.github.io/openlux-api-guides/news/claude-external-key-webhook-events/)
- [Claude API 报「Streaming is required for operations that may take longer than 10 minutes」怎么办：max_tokens 阈值、流式拿完整结果、timeout 与 Batches 逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-streaming-required-10-minutes-max-tokens-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
