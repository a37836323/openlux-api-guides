---
layout: default
title: "Claude API 发送 PDF 被拒或读不全怎么办：超过 100 / 600 页、加密 PDF、organization_media_urls_disabled 与 docx 不支持"
description: "Claude API 发送 PDF 被拒或读不全时，按官方文档排查：每请求 600 页（上下文窗口小于 1M 时 100 页）、不支持加密 PDF、organization_media_urls_disabled 改用 base64 或 file_id、docx/xlsx 要先转换、密集 PDF 先撑满上下文。"
permalink: /news/claude-api-pdf-page-limit-encrypted-url-disabled-fix/
date: 2026-12-20
---

> 更新日期：2026-12-20 · 一手来源：[Anthropic PDF support 文档](https://platform.claude.com/docs/en/build-with-claude/pdf-support)

# Claude API 发送 PDF 被拒或读不全怎么办：超过 100 / 600 页、加密 PDF、organization_media_urls_disabled 与 docx 不支持

用 Claude Messages API 让模型读 PDF 时，请求被拒绝、只读了一部分，或者换个文件就失败，绝大多数原因都写在 Anthropic 官方的 [PDF support 文档](https://platform.claude.com/docs/en/build-with-claude/pdf-support) 里：页数超上限、PDF 带密码或加密、组织关闭了 URL 来源、把 docx / xlsx 当 PDF 发、内容太密把上下文撑满。本文按这几类逐个给出判断方法和改法，适用于直接调用 Anthropic 官方接口，以及使用 Anthropic Messages 格式的兼容接口。

如果报错是 HTTP 413 `request_too_large`（请求体超过 128 MB），那是请求大小问题，请看 [Claude API 报 413 request_too_large 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-api-413-request-too-large-fix/)，本文不再重复。

## 先对照症状找原因

| 现象 | 最可能的原因 | 改法 |
|---|---|---|
| 长文档请求被拒，短文档正常 | 整个请求超过页数上限：600 页，请求的上下文窗口小于 1M token 时为 100 页 | 拆成几段分别发送 |
| 某一个文件总是失败，别的 PDF 正常 | PDF 带密码或加密，不是标准 PDF | 另存为不加密的标准 PDF 再发 |
| 用 `url` 来源时报 `organization_media_urls_disabled` | 组织管理员关闭了 Allow images and PDFs by URL | 改用 base64 或 `file_id` 来源 |
| 发 .docx / .xlsx 失败 | `document` 块不支持这些二进制格式 | 转成 PDF 或纯文本 |
| 页数没超，仍报上下文过长或失败 | 页面密集，token 先于页数用完 | 拆分文档、压缩内嵌图片 |
| 在 Amazon Bedrock 或 Google Cloud（Google 托管）上 `url`、`file_id` 不能用 | 这些平台只支持 base64 来源 | 改用 base64 |

## 页数超限：600 页与 100 页

官方文档的限制表写明：每个请求最多 600 页；当请求的上下文窗口小于 1M token 时，上限是 100 页。文档还特别说明，这个上限针对的是**整个请求**，同一个请求里一起发送的其他内容也算在内。

所以下面几种情况都可能超限：

1. 单个 PDF 本身超过上限。
2. 一个请求里放了多个 PDF，单个不超，加起来超了。
3. 多轮对话里每一轮都把之前的 PDF 重新带上，页数跟着累加。

改法是按章节把文档拆成几段，每段单独请求，再把各段结论汇总；多轮对话里已经分析过的 PDF 不要每轮都重发。官方的性能建议里也有「需要时把大 PDF 拆成小块」这一条。

## PDF 带密码或加密

限制表里格式一栏写的是：Standard PDF（no passwords/encryption），也就是只接受不带密码、不加密的标准 PDF。

如果只有某一个文件失败，先在本地 PDF 阅读器里打开看看是否要求输入密码，或者文档属性里是否显示有安全限制。确认后用你有权限的 PDF 工具把它另存为不加密的标准 PDF，再按原来的方式发送。不要试图绕过你没有权限的加密。

## URL 来源报 organization_media_urls_disabled

官方 [Vision 文档](https://platform.claude.com/docs/en/build-with-claude/vision#turn-off-images-and-pdfs-by-url) 说明：组织管理员可以在 Claude Console 的 Capabilities 页面关闭 **Allow images and PDFs by URL**。这个开关默认是开的，改动最多可能需要一小时才生效。关闭后：

- Messages API 请求里只要有 `url` 来源的图片或 PDF，就会以错误码 `organization_media_urls_disabled` 失败；
- Message Batches 里这样的请求会得到 `errored` 结果；
- base64 和 `file_id` 来源不受影响。

所以遇到这个错误码，不要反复重试，有两条路：请管理员确认是否有意关闭；或者把 PDF 下载下来改成 base64，或先上传到 Files API 再用 `file_id` 引用。

## docx、xlsx 不能放进 document 块

PDF 文档写明，.xlsx、.docx 这类二进制格式不能放进 `document` 块，要先转成文本或 PDF。纯文本文件（.txt、.csv、.md）可以按 `text/plain` 上传到 Files API，再用 `file_id` 放进 `document` 块。

[Files API 文档](https://platform.claude.com/docs/en/build-with-claude/files#working-with-other-file-formats) 还补充：带图片的 .docx，建议先转成 PDF 再走 PDF 支持，这样图片内容也能被读到。

## 页数没超也失败：内容太密把上下文撑满

官方提醒：小字号、复杂表格、大量图形的密集 PDF，可能在达到页数上限之前就把上下文窗口撑满；即使用了 Files API，大 PDF 的请求也可能在达到页数上限前失败。原因在于每页都会同时以文本和图片两种形式交给模型：

- 文本部分：每页通常 1,500～3,000 token，视内容密度而定；
- 图片部分：每页的页面图像在所有模型上最多 1,568 个视觉 token。

处理办法是拆分文档；因为每页都按图片处理，压缩或降低 PDF 里内嵌图片的分辨率也有帮助。上下文超长的具体报错和改法见 [Claude API 报 prompt is too long 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-api-prompt-is-too-long-400-fix/)。

## 正确的请求写法

官方示例里，PDF 放在 `document` 块中，三种来源写法如下（URL 是官方示例用的 PDF；`$PDF_BASE64` 换成文件的 base64 编码，`$FILE_ID` 换成 Files API 上传后返回的 id），base64 来源要写 `media_type: application/pdf`：

```json
{"type": "document", "source": {"type": "url", "url": "https://assets.anthropic.com/m/1cd9d098ac3e6467/original/Claude-3-Model-Card-October-Addendum.pdf" } }
{"type": "document", "source": {"type": "base64", "media_type": "application/pdf", "data": "$PDF_BASE64" } }
{"type": "document", "source": {"type": "file", "file_id": "$FILE_ID" } }
```

官方建议把 PDF 放在文字提问之前；提问里引用页码时，用 PDF 阅读器显示的页码。

各平台支持的来源不同：Amazon Bedrock 和 Claude Models on Google Cloud（Google 托管）只支持 base64；Microsoft Foundry 上 `file_id` 需要 Hosted on Anthropic 的部署。Files API 上传的文件只在上传它的工作区内有效。

## 改完怎么验证

1. **先数 token。** [Token counting 文档](https://platform.claude.com/docs/en/build-with-claude/token-counting) 说明 `/v1/messages/count_tokens` 接受和创建消息相同的输入，包括 PDF，但要以 base64 发送 PDF 才能计数。把拆分后的那一段 PDF 发给它，看返回的 `input_tokens` 是否在所用模型的上下文窗口之内。
2. **再发一次真实请求。** 用同样的提问重发，HTTP 200、`stop_reason` 不是 `max_tokens`，并且回答里能引用到最后几页的内容，说明整份文档都被读到了。
3. **URL 来源的问题**改成 base64 或 `file_id` 后，同一个请求不再出现 `organization_media_urls_disabled`，就算修好。

## 经中转服务调用时

如果通过 Anthropic 兼容的中转地址调用，PDF 的页数、格式限制同样按官方规则判断。注意两点：`file_id` 只在上传它的那个 Anthropic 工作区内有效，不要把官方工作区里拿到的 `file_id` 发给别的服务；中转服务是否支持 Files API、URL 来源，以服务商说明为准，不确定时用 base64 最直接。

需要一个同时提供 Anthropic Messages 和 OpenAI 兼容格式的接口，可以在 [OpenLux 注册](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-api-pdf-page-limit-encrypted-url-disabled-fix&utm_content=footer) 后在控制台创建令牌。

## 同专题文章

- [Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应](https://a37836323.github.io/openlux-api-guides/news/claude-message-batches-errored-expired-results-fix/)
- [Claude Plugins API：Git 同步出新版本后，为什么成员仍在用旧版？](https://a37836323.github.io/openlux-api-guides/news/claude-plugins-api-git-sync-served-version/)
- [Claude API 加了 cache_control 就报 400 怎么办：断点超过 4 个、自动缓存和显式断点冲突、TTL 不一致的改法](https://a37836323.github.io/openlux-api-guides/news/claude-api-cache-control-400-breakpoints-ttl-fix/)
- [Claude 成本报表如何按 chat 和 session 标签拆分？](https://a37836323.github.io/openlux-api-guides/news/claude-usage-cost-report-chat-session-tags/)
- [Claude Opus 5 关掉思考后工具调用变成文字、回答里冒出 thinking 等 XML 标签怎么办：改回自适应思考配低 effort，或加官方给的一句提示词](https://a37836323.github.io/openlux-api-guides/news/claude-opus-5-thinking-disabled-tool-call-as-text-fix/)
- [Anthropic PHP SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-php-sdk-relay-api-base-url-setup/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
