---
layout: default
title: "OpenAI Webhook 验签失败、报 InvalidWebhookSignatureError 怎么办：原始请求体、签名密钥与时间戳逐项排查"
description: "OpenAI Webhook 验签报 InvalidWebhookSignatureError 时，按报错原文区分签名不匹配与时间戳过旧：改用原始请求体、核对 whsec_ 签名密钥、检查 5 分钟时间差，附 Express、Flask、FastAPI 写法和诊断函数，依据 OpenAI 官方 Webhooks 指南与 SDK 源码。"
permalink: /news/openai-webhook-invalid-signature-error-fix/
date: 2026-12-25
---

> 更新日期：2026-12-25 · 一手来源：[OpenAI Webhooks 官方指南](https://developers.openai.com/api/docs/guides/webhooks)

# OpenAI Webhook 验签失败、报 InvalidWebhookSignatureError 怎么办：原始请求体、签名密钥与时间戳逐项排查

收到 OpenAI 的 Webhook，`client.webhooks.unwrap()` 却抛出 `InvalidWebhookSignatureError`，先看冒号后面那句话，它已经把原因分成了两类：

- **`The given webhook signature does not match the expected signature`**：签名对不上。先查请求体是不是被 JSON 中间件解析过，再查签名密钥是不是这个端点的。
- **`Webhook timestamp is too old` / `too new`**：和密钥无关，是时间差超过了 SDK 默认的 5 分钟。

本文适用于自己写服务端接收 OpenAI Webhook 的情况，比如后台响应的 `response.completed`、Batch 完成通知。依据是 OpenAI 的 [Webhooks 指南](https://developers.openai.com/api/docs/guides/webhooks)和官方 SDK 源码。文中的报错原文，是用 Python SDK 3.76.1、Node SDK 7.82.1 和自己构造的签名在本地离线触发的，没有接收真实的 OpenAI 投递。

## 先按报错原文定位

| 报错原文 | 原因 | 先做什么 |
|---|---|---|
| `The given webhook signature does not match the expected signature` | 请求体被改过，或密钥不对 | 改用原始请求体，再核对密钥 |
| `Webhook timestamp is too old` | `webhook-timestamp` 比服务器时间早 300 秒以上 | 查是否在重放旧请求、是否排队后才验签、时钟是否准确 |
| `Webhook timestamp is too new` | `webhook-timestamp` 比服务器时间晚 300 秒以上 | 校准服务器时钟 |
| `Could not find webhook-signature header`（Python） | 请求头没传进来 | 查网关是否丢了头，或请求根本不是 OpenAI 发的 |
| `Missing required header: webhook-signature`（Node） | 同上 | 同上 |
| `The webhook secret must either be set using the env var, OPENAI_WEBHOOK_SECRET…` | 没读到密钥 | 设置环境变量，或在代码里传入 |

后三行不是 `InvalidWebhookSignatureError`：Python 抛的是 `ValueError`，Node 抛的是普通 `Error`。如果代码只捕获签名错误，这几种情况通常会变成 500。

## 最常见的原因：请求体不是原文

签名是对 `webhook-id`、`webhook-timestamp` 和**原始请求体**三段拼起来算的。先解析成对象再转回字符串，空格或字段格式一变，签名就对不上，哪怕内容完全一样。

官方的 Express 示例专门写了注释：不要用 `express.json()`，因为验签需要原始文本。如果其他接口还要用 JSON 解析，就只给 Webhook 路由单独配 `express.text()`，并且放在全局 `express.json()` **之前**：

```javascript
import OpenAI from "openai";
import express from "express";

const client = new OpenAI({ webhookSecret: process.env.OPENAI_WEBHOOK_SECRET });
const app = express();

app.post("/webhook", express.text({ type: "application/json" }), async (req, res) => {
  try {
    const event = await client.webhooks.unwrap(req.body, req.headers);
    res.status(200).send();
    console.log(event.type); // 耗时的处理放到后台任务
  } catch (error) {
    if (!(error instanceof OpenAI.InvalidWebhookSignatureError)) throw error;
    console.error(error.message);
    res.status(400).send("Invalid signature");
  }
});

app.use(express.json()); // 其他路由照常解析 JSON
```

Python 里对应的写法：

| 框架 | 传给 `unwrap()` 的请求体 | 不要传 |
|---|---|---|
| Flask | `request.data` | `request.json`、`json.dumps(request.json)` |
| FastAPI | `await request.body()` | Pydantic 模型、`await request.json()` |

两种 SDK 传错时的表现不一样：Node 传入解析后的对象，报的仍是「签名不匹配」；Python 传入字典，会直接抛 `KeyError`，看上去和验签无关，其实是同一个原因。

如果代码里已经用了原始请求体，再查前面的网关、云函数或日志中间件，看有没有改写、重新编码过请求体。

## 签名密钥不对

请求体没问题，就核对密钥：

1. **签名密钥不是 API Key。** 它是创建 Webhook 端点时给的，只显示一次。OpenAI 的说法是，之后无法再次查看，丢了只能轮换。
2. **每个端点对应自己的密钥。** 测试和生产各建了一个端点，就要分别配置。项目级端点和组织级端点也是分开创建的。
3. **保留 `whsec_` 前缀。** SDK 靠这个前缀判断要不要做 Base64 解码。手动去掉后，结果就是「签名不匹配」。
4. **不要把引号存进去。** 有些部署平台会把 `"whsec_..."` 的引号当成值的一部分，这样也会不匹配。
5. **改完环境变量要重启或重新部署**，确认进程读到的是新值。

密钥丢失或泄露时，在 [Webhook 设置页](https://platform.openai.com/settings/project/webhooks)轮换。如果用 API 轮换项目级端点的密钥，参数 `keep_old_secret_active_for_24_hours` 默认是 `false`，**旧密钥立刻失效**（见[接口说明](https://developers.openai.com/api/reference/resources/webhooks/methods/rotate_secret)）。线上服务想平稳切换，就把它设为 `true`，在 24 小时内完成部署。

## 时间戳太旧或太新

SDK 默认只接受前后 300 秒以内的时间戳，用来防止重放攻击。常见的触发情况有三种：

- **拿保存下来的旧请求反复调试。** 超过 5 分钟就一定报 `too old`。改为从设置页重新发送测试事件。
- **先入队，后验签。** 队列积压超过 5 分钟就会失败。正确的顺序是收到时马上验签，通过后再入队。
- **服务器时钟不准。** 在服务器上运行 `date -u`，和标准时间对比，再检查时间同步服务。

`verify_signature()`（Node 是 `verifySignature()`）可以传 `tolerance` 放宽时间。但放宽会让旧请求更容易被重放，不建议用它来掩盖时钟问题。

## 还找不到原因：打印这几项

下面的函数只输出排查信息，不输出密钥和请求体内容：

```python
import time

def describe_delivery(raw_body, headers, secret):
    names = ("webhook-id", "webhook-timestamp", "webhook-signature")
    missing = [n for n in names if not headers.get(n)]
    ts = headers.get("webhook-timestamp") or ""
    return {
        "body_type": type(raw_body).__name__,
        "body_len": len(raw_body),
        "content_length": headers.get("content-length"),
        "missing_headers": missing,
        "age_seconds": int(time.time()) - int(ts) if ts.isdigit() else None,
        "secret_has_prefix": secret.startswith("whsec_"),
        "secret_has_quotes_or_spaces": secret != secret.strip(" \r\n\t\"'"),
    }
```

在 Flask 里这样调用：`describe_delivery(request.data, request.headers, secret)`。结果这样看：

- `body_type` 是 `dict`：请求体已经被解析过。
- `body_len` 和 `content_length` 不一致：请求体可能在途中被改写或解压过，`body_len` 为 0 则可能是已被别处读走。
- `age_seconds` 大于 300 或小于 -300：按上一节处理。
- 这几项都正常：基本就是密钥配成了别的端点的。

## 验签通过了，为什么还反复收到同一个事件

这通常是响应方式的问题。官方的规则是：

- 端点要在几秒内返回 `2xx`，否则会按指数退避重试，最长持续 72 小时。耗时的处理要放到后台。
- `3xx` 不会被跟随，直接算失败。填的 URL 如果会从 `http` 跳到 `https`，或者会补斜杠，就改成最终地址。
- 少数情况下，同一事件会重复投递。用请求头 `webhook-id` 去重。

验签失败时，照官方示例返回 `400`。不要为了让重试停下来就返回 `200`，那样这个事件就丢了。

## 怎么确认修好了

1. 在 Webhook 设置页发送一个测试事件，服务端返回 `200`，日志里能看到事件类型。
2. 再发一个真实的后台请求（`background: true`），收到 `response.completed` 后，用 `event.data.id` 能取回结果。
3. 把收到的请求体改动一个字符再验签，应当返回 `400`。这一步能证明验签真的在起作用。

本地开发时，端点需要有公网地址，官方建议用 ngrok 这类工具，或者云端开发环境。

## 常见疑问

**能不能先跳过验签？** 技术上可以收到事件，但任何知道地址的人都能伪造请求。只要收到事件后会执行操作，就应该验签。

**没有官方 SDK 的语言怎么办？** OpenAI 遵循 Standard Webhooks 规范，官方指南给出了用 `standardwebhooks` 库的 Rust 和 PHP 示例。

**暂时收不了 Webhook，有替代办法吗？** 后台响应可以改用轮询：状态是 `queued` 或 `in_progress` 时继续查询。Batch 任务的失败和过期，看[这一篇](../openai-batch-api-failed-expired-batch-expired-fix/)。

本文的 Webhook 端点和密钥都在 OpenAI 官方平台的项目里管理，第三方入口是否支持 Webhook 要另行确认。如果只是想给普通的模型请求多备一个 OpenAI 兼容入口，可以[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-webhook-invalid-signature-error-fix&utm_content=footer)，在控制台「令牌」页创建 Key，Base URL 填 `https://api.openlux.ai/v1`。

## 同专题文章

- [OpenAI Agents SDK TypeScript 版怎么接入 OpenAI 兼容 / Claude 中转 API：baseURL、setOpenAIAPI、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-typescript-relay-api-baseurl-setup/)
- [OpenAI file_search 检索不到内容、向量库文件卡在 in_progress 或 failed 怎么办：状态、last_error、过滤条件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-file-search-vector-store-in-progress-failed-no-results-fix/)
- [OpenAI Code Interpreter 报 400「Container is expired.」、cfile_ 文件下载不到怎么办：20 分钟过期、重建容器与及时取回文件](https://a37836323.github.io/openlux-api-guides/news/openai-code-interpreter-container-expired-cfile-download-fix/)
- [OpenAI 结构化输出拿不到结果怎么办：parsed 是 None、返回 refusal、报 LengthFinishReasonError 或 JSON 只出一半](https://a37836323.github.io/openlux-api-guides/news/openai-structured-outputs-parsed-none-refusal-fix/)
- [OpenAI Ruby SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-ruby-sdk-relay-api-base-url-setup/)
- [换成 GPT-6.2 Astra / Sol 后调用失败怎么改：工具调用要走 Responses，reasoning_effort 不能填 none，temperature、top_p、logprobs、flex 要去掉](https://a37836323.github.io/openlux-api-guides/news/gpt-6-2-astra-sol-migration-tools-responses-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
