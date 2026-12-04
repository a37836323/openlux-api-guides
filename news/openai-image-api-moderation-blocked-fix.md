---
layout: default
title: "OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求"
description: "OpenAI GPT Image 生成或编辑图片报 400 moderation_blocked、image_generation_user_error 的原因与改法：按 moderation_details 的 moderation_stage（input/output/unknown）和 categories 判断是提示词、输入图片还是生成图被拦，不要原样重试；moderation 参数 auto 与 low 的区别、safety_identifier 和错误处理代码，均依据 OpenAI 官方图片生成指南与 Images API 参考。"
permalink: /news/openai-image-api-moderation-blocked-fix/
date: 2026-12-04
---

> 更新日期：2026-12-04 · 一手来源：[OpenAI 官方文档（图片生成指南、Images API 生成与编辑参考）](https://developers.openai.com/api/docs/guides/image-generation)

# OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求

用 GPT Image 模型生成或编辑图片时，请求失败、错误体里是 `"type": "image_generation_user_error"`、`"code": "moderation_blocked"`，意思是这次请求被内容审核拦下了：可能是提示词或输入图片没通过，也可能是生成出来的图片没通过。这类错误属于「需要用户改请求」的错误，**原样重试没有意义**，要先看错误体里的 `moderation_details` 判断被拦在哪一步，再改提示词或输入图片。本文适用于 Images API 的生成（generate）、编辑（edit），以及 Responses API 里调用图片生成工具的请求，依据是 OpenAI 官方的 [图片生成指南「Handling blocked requests and other errors」](https://developers.openai.com/api/docs/guides/image-generation) 和 Images API 参考。

## 报错长什么样，每个字段是什么意思

官方图片生成指南给出的错误示例如下：

```json
{
  "error": {
    "type": "image_generation_user_error",
    "code": "moderation_blocked",
    "moderation_details": {
      "moderation_stage": "input",
      "categories": ["harassment"]
    }
  }
}
```

在 Python SDK 里，官方示例用 `except openai.BadRequestError` 捕获这个错误，也就是 HTTP 400；Node SDK 里是 `OpenAI.APIError`，按 `error.code` 判断。几个字段的含义（均来自官方指南）：

| 字段 | 可能的值 | 说明 | 下一步 |
|---|---|---|---|
| `error.type` | `image_generation_user_error` | 用户可以自行修正的图片生成错误 | 不要不改请求就自动重试 |
| `error.code` | `moderation_blocked` | 被内容审核拦下；官方建议用 `code` 作为程序判断依据 | 进入下面的分支处理 |
| `moderation_details.moderation_stage` | `input` | 拦在提示词或请求里的输入（含输入图片） | 改提示词或换输入图片 |
| `moderation_details.moderation_stage` | `output` | 拦在生成出来的图片或下游的输出审核环节 | 调整提示词后重新生成 |
| `moderation_details.moderation_stage` | `unknown` | 少见的兜底值，难以判断来源时出现 | 两头都检查，先从提示词改起 |
| `moderation_details.categories` | 如 `harassment`、`self-harm`、`sexual`、`violence` | 粗粒度的公开类别标签 | 按类别删改对应内容 |

注意 `moderation_details` 是**可选**字段：官方写的是「may also include」，所以代码里要先判断它存不存在，不能直接取值。官方也说明这个对象只提供粗粒度的调试信息，不会暴露内部分类器的标签或分数，所以别指望从里面看出具体是哪个词触发的。

## 先确认真的是审核拦截，而不是别的错误

图片请求失败不一定都是审核问题。官方指南的建议是：图片生成的失败和其他 API 错误一样处理，先看 HTTP 状态码或 SDK 抛出的异常类型，记下 request ID，再对照 [错误码指南](https://developers.openai.com/api/docs/guides/error-codes) 区分鉴权、额度、限流和服务端错误。按下面的顺序排除：

1. **看 `error.code`**：只有等于 `moderation_blocked` 才是本文说的审核拦截。不要只用 message 文本匹配，官方明确建议用 `code` 做判断。
2. **401 等鉴权错误**：Key 错或没带，和提示词无关，改提示词没用。
3. **429 限流、5xx 服务端错误**：官方建议这类临时错误按退避策略重试。
4. **额度不足**：官方明确说不要自动重试额度错误，要先处理账户额度。
5. **`image_generation_user_error`（包括 `moderation_blocked`）**：不改提示词或输入图片就不要自动重试。

如果你的代码对所有失败都统一「重试三次」，审核拦截也会被原样重试，结果仍是失败。按官方建议，应把 `moderation_blocked` 从自动重试里单独拿出来。

## 按 moderation_stage 分支修改

### 拦在输入（input）

`input` 表示问题出在提示词或请求输入上。图片编辑请求还要算上你上传的参考图、待编辑图片。处理办法：

- 按 `categories` 找到对应内容删改。例如官方示例里，提示词要求做一张「羞辱同事、配侮辱性文字」的海报，返回的类别是 `harassment`，官方给出的修改建议是：去掉辱骂或针对他人的语言，改为描述中性的画面细节。
- 官方给出的通用提示是：修改提示词或输入图片后再提交。编辑类请求除了提示词，也要检查你上传的图片。
- 改完再提交，不要原样重发。

### 拦在输出（output）

`output` 表示拦截来自生成出来的图片，或下游的输出审核环节。官方给出的提示是：生成结果被安全检查拦下，修改提示词后重新生成。也就是说，这时同样要改提示词，而不是原样再生成一次。

### 来源未知（unknown）

官方说明这是少见的兜底情况。先按「输入」的思路检查提示词和输入图片，改过后仍被拦，再按「输出」的思路调整画面描述。

## moderation 参数：auto 和 low 的区别

Images API 的生成和编辑接口都有一个可选参数 `moderation`，取值 `auto` 或 `low`，默认 `auto`（见 [生成接口参考](https://developers.openai.com/api/reference/resources/images/methods/generate) 和 [编辑接口参考](https://developers.openai.com/api/reference/resources/images/methods/edit)）。官方图片生成指南对两个值的说明是：

- `auto`（默认）：标准过滤，会限制生成某些可能不适合未成年人的内容类别。
- `low`：较宽松的过滤。

要分清楚两点：

1. `low` 只是「较宽松的过滤」，**不是关闭审核**。官方写明所有提示和生成的图片都按 [使用政策](https://openai.com/policies/usage-policies/) 过滤。
2. 这个参数用于 GPT Image 模型，调节的是过滤的严格程度。`auto` 的作用是限制可能不适合未成年人的内容类别，是否改成 `low` 要结合你的产品场景和使用政策自己判断；被拦的请求仍应先按上一节改提示词或输入图片。

## 在代码里怎么处理（官方示例精简版）

下面是按官方 Python 示例精简的写法，思路是：只拦 `moderation_blocked`，其余错误照常抛出；给终端用户的提示保持笼统，详细信息只写日志。

```python
import openai
from openai import OpenAI

client = OpenAI()

try:
    client.images.generate(model="gpt-image-2.5-sunburst", prompt="...")
except openai.BadRequestError as error:
    if error.code != "moderation_blocked":
        raise
    body = error.body if isinstance(error.body, dict) else {}
    details = body.get("moderation_details") or {}
    stage = details.get("moderation_stage")
    hint = "This request could not be completed because it did not meet safety requirements."
    if stage == "input":
        hint = "Try revising the prompt or input images and submit the request again."
    elif stage == "output":
        hint = "The generated result was blocked by a safety check. Try changing the prompt and generating again."
    print("Image generation blocked", {"request_id": error.request_id, "moderation_details": details})
```

官方的几条建议值得照做：

- **面向用户的提示保持笼统**，例如「这次请求不符合安全要求，请修改后再试」；`moderation_details` 用于开发日志、客服排查、统计和轻度的修改提示。
- **记录 request ID**，需要找服务商排查时直接提供。
- **带上 `safety_identifier`**：如果你的应用服务很多个终端用户，官方建议在每个生成、编辑请求里带一个稳定的、保护隐私的 `safety_identifier`（例如对用户名或邮箱做哈希，不超过 128 个字符）。Images API 原来的 `user` 参数已标为弃用，改传 `safety_identifier`。

## 通过 OpenAI 兼容中转调用时要注意什么

经中转或网关调用时，上游返回的错误体会不会原样透传、`moderation_details` 是否保留，取决于该平台的转发方式，客户端无法事先确认。所以代码里不要假定 `moderation_details` 一定存在：先判断 `code`，取不到详情就按「提示词和输入图片都检查一遍」处理，并保留 request ID 交给服务商查询。

在 OpenLux 这类 OpenAI 兼容平台上，用 OpenAI SDK 时把 Base URL 设为 `https://api.openlux.ai/v1`，Key 在控制台令牌页（`https://www.openlux.ai/console/token`）创建；先用 `/v1/models` 能列出模型确认地址和 Key 都对，Key 错或没带会返回 401，那是鉴权问题，和审核无关。哪些模型支持图片生成和编辑，以价格页或价格接口里 `supported_endpoint_types` 的标注为准（例如 `gpt-image-2`、`gpt-image-2.5-sunburst`、`gpt-image-1.5` 标注了 `image-generation` 和 `OpenAI image edit`）。

## 验证：怎样算改好了

- 修改后的请求返回成功，拿到图片数据，不再出现 `moderation_blocked`。
- 日志里能看到被拦请求的 request ID、`code` 和 `moderation_stage`，能区分「输入被拦」和「输出被拦」两类，并统计各类别出现次数。
- 自动重试逻辑里，`image_generation_user_error` / `moderation_blocked` 和额度错误不再被重试；只有 429 和 5xx 走退避重试。
- 终端用户看到的是笼统提示，没有把分类细节直接展示出来。

需要一个能调用 GPT Image 系列模型的 OpenAI 兼容 API Key 来测试图片生成，可以在这里注册：[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=openai-image-api-moderation-blocked-fix&utm_content=footer)

## 同专题文章

- [OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-python-sdk-relay-api-base-url-setup/)
- [OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-responses-previous-response-not-found-fix/)
- [OpenAI Batch API 任务 failed、expired 或结果里报 batch_expired 怎么办：输入文件校验、24 小时窗口与错误文件逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-batch-api-failed-expired-batch-expired-fix/)
- [OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API：set_default_openai_client、Base URL、Key 与模型设置，追踪报 401 怎么办](https://a37836323.github.io/openlux-api-guides/news/openai-agents-sdk-relay-api-base-url-setup/)
- [OpenAI Embeddings 接口报 400、输入太长或数组超限怎么办：单条 8192 token、一次 2048 条、每请求 30 万 token 与空字符串逐项排查](https://a37836323.github.io/openlux-api-guides/news/openai-embeddings-400-input-too-long-8192-token-fix/)
- [OpenAI API 开 JSON 模式报 400「'messages' must contain the word 'json'」怎么办：json_object 的提示词要求、Responses 写法与改用 Structured Outputs](https://a37836323.github.io/openlux-api-guides/news/openai-api-400-json-object-must-contain-word-json-fix/)

[查看「OpenAI API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/openai-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
