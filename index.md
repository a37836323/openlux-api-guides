---
layout: default
title: OpenLux API 实战指南
description: 解决 API 接入、错误排查、安全重试、模型成本和最新接口变化
permalink: /
---

# OpenLux API 实战指南

这里不堆泛泛的产品介绍，只整理开发者在真实接入中会遇到的问题。新闻栏目只收录有官方一手依据、并且能转化为实际操作建议的 API 与模型变化。

## 遇到这些报错，先看这里

| 搜索的问题 | 排查文章 |
|---|---|
| 买了 ChatGPT Plus，API 还报 429 insufficient_quota？ | [订阅、API 余额与限流怎么区分](./news/chatgpt-plus-api-insufficient-quota/) |
| Unsupported parameter: max_tokens 怎么改？ | [max_completion_tokens 与 max_output_tokens](./news/openai-unsupported-max-tokens-fix/) |
| No tool output found for function call 怎么修？ | [call_id 与工具结果回传排查](./news/responses-no-tool-output-found-fix/) |

## 按问题找教程

| 你遇到的问题 | 建议先看 |
|---|---|
| 模型找不到、账户无权调用 | [模型 ID、入口与权限检查](./news/qwen-model-not-found-permission-check/) |
| JSON 能解析但数据不能入库 | [字段、类型与事实验收](./news/qwen-json-output-business-validation/) |
| 对话越聊越长或忘记早先条件 | [历史裁剪与事实保留](./news/qwen-chat-history-budget-and-facts/) |
| 回答只出一半或缺少结尾 | [结束原因与输出完整性](./news/qwen-output-truncation-finish-reason/) |
| 重复材料没有省下费用 | [缓存命中与账单排查](./news/qwen-context-cache-hit-troubleshooting/) |

准备实际调用时，[注册 OpenLux 并核对账户可用模型](https://api.openlux.ai/register?channel=c_lkv0gzwj&utm_source=content_site&utm_medium=hub&utm_campaign=problem_navigation&utm_content=hub_next_step)，再按基础指南完成小规模测试。

## 从应用场景开始

| 想完成的任务 | 实操指南 |
|---|---|
| 让企业知识库找到正确资料 | [检索召回与重排评估](./news/rag-retrieval-rerank-evaluation/) |
| 处理成千上万条文本 | [批次结果核对与失败补跑](./news/batch-ai-jobs-result-reconciliation/) |
| 翻译商品页和帮助文档 | [术语、数字与占位符检查](./news/ai-product-translation-glossary-workflow/) |
| 把扫描图片整理为表格 | [OCR 输入与单元格质量验收](./news/image-ocr-table-extraction-quality/) |
| 把会议录音整理成纪要 | [转写与行动项证据核对](./news/meeting-audio-transcription-action-items/) |

## 应用维护与核验

| 需要检查的变化 | 实操指南 |
|---|---|
| 改提示词后其他问题退步了 | [版本记录与同题回归](./news/prompt-version-regression-release/) |
| 工具返回参数却无法执行 | [函数名、字段与业务范围校验](./news/tool-call-arguments-validation-contract/) |
| 调用用量和实际账单对不上 | [时间、计费单位与重试记录核对](./news/api-usage-billing-reconciliation-workflow/) |

## 更多工具与 API 报错

| 遇到的问题 | 排查文章 |
|---|---|
| Pinecone 报 Vector dimension does not match 怎么办？ | [查看步骤](./news/pinecone-vector-dimension-mismatch-fix/) |
| MCP 报 spawn npx ENOENT：终端能用，客户端为什么找不到？ | [查看步骤](./news/mcp-spawn-npx-enoent-fix/) |
| APIRemovedInV1 怎么修？openai.ChatCompletion.create 迁移示例 | [查看步骤](./news/openai-python-apiremovedinv1-fix/) |
| OpenAI Python 报 unexpected keyword argument proxies 怎么解决？ | [查看步骤](./news/openai-httpx-unexpected-proxies-fix/) |
| Your organization must be verified to stream：已验证为什么还报错？ | [查看步骤](./news/openai-organization-verified-stream-error/) |
| Invalid schema：additionalProperties 必须为 false，嵌套对象怎么改？ | [查看步骤](./news/structured-outputs-additionalproperties-false-fix/) |
| OpenAI 图片上传报 invalid_base64 或 Invalid image，怎么排查？ | [查看步骤](./news/openai-invalid-base64-image-url-fix/) |
| Whisper API 报 413、音频超过 25MB：怎么压缩和分段？ | [查看步骤](./news/whisper-audio-413-25mb-limit-fix/) |
| Open WebUI 连不上 Ollama？Docker localhost 与 11434 排查 | [查看步骤](./news/open-webui-ollama-docker-connection-refused/) |
| OpenAI API 报 CERTIFICATE_VERIFY_FAILED：证书链怎么修？ | [查看步骤](./news/openai-python-certificate-verify-failed-fix/) |


## 按专题浏览

- [Claude Code 接入与报错](https://a37836323.github.io/openlux-api-guides/topics/claude-code/)（11 篇）
- [客户端接入：Cline、Codex CLI、Cherry Studio、n8n 等](https://a37836323.github.io/openlux-api-guides/topics/clients/)（35 篇）
- [Claude API 报错与迁移](https://a37836323.github.io/openlux-api-guides/topics/claude-api/)（63 篇）
- [OpenAI API 报错与迁移](https://a37836323.github.io/openlux-api-guides/topics/openai-api/)（66 篇）
- [Gemini API 报错与迁移](https://a37836323.github.io/openlux-api-guides/topics/gemini-api/)（29 篇）
- [其他模型与通用实践](https://a37836323.github.io/openlux-api-guides/topics/general/)（56 篇）
- [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)

## 基础指南

- [OpenLux API 接入实战：用 OpenAI SDK 切换统一网关，并处理 401、429 和流式中断](./quickstart/)
- [`this organization has been disabled` 怎么排查：先定位请求到底失败在哪一层](./organization-disabled/)
- [API 429 与流式中断实战：什么能自动重试，什么重试一次就可能出事故](./rate-limit-stream-retry/)
- [模型选型为什么不能只看每百万 Token 单价？我更建议算“每个成功任务成本”](./model-cost-per-success/)

## 最新 API 与模型动态

- 2027-01-02 · [Responses API 报 400「Invalid value: 'text'. Supported values are: 'input_text'…」「Missing required parameter: 'tools[0].name'」怎么办：Chat 写法逐项改](./news/openai-responses-invalid-value-text-input-text-tools-name-fix/)
- 2027-01-02 · [Mistral Vibe CLI 怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 api_base、api_style 与 Key 设置，报 401、404 怎么办](./news/mistral-vibe-cli-relay-api-config-toml-setup/)
- 2027-01-01 · [OpenAI 推理摘要拿不到怎么办：summary 是空数组、报 400「must be verified to generate reasoning summaries」逐项排查](./news/openai-responses-reasoning-summary-empty-not-verified-fix/)
- 2027-01-01 · [LangChain ChatGoogleGenerativeAI 怎么接入 Gemini 中转 API：base_url、Key 与模型设置，报 401、404 怎么办](./news/langchain-chatgooglegenerativeai-gemini-relay-api-base-url-setup/)
- 2026-12-31 · [Responses API 报 400「was provided without its required 'reasoning' item」怎么办：推理项丢失、历史截断、流式中断逐项排查](./news/openai-responses-item-without-required-reasoning-item-fix/)
- 2026-12-31 · [OpenAI Agents SDK TypeScript 版怎么接入 OpenAI 兼容 / Claude 中转 API：baseURL、setOpenAIAPI、Key 与模型设置，报 401、404 怎么办](./news/openai-agents-sdk-typescript-relay-api-baseurl-setup/)
- 2026-12-30 · [OpenAI file_search 检索不到内容、向量库文件卡在 in_progress 或 failed 怎么办：状态、last_error、过滤条件逐项排查](./news/openai-file-search-vector-store-in-progress-failed-no-results-fix/)
- 2026-12-30 · [Claude Code 在 Dev Container / Docker 里怎么接入 Claude 中转 API：containerEnv、令牌传入与防火墙放行，报连不上、401 怎么办](./news/claude-code-devcontainer-docker-relay-api-setup/)
- 2026-12-29 · [Claude API 代码执行报 execution_time_exceeded、output_file_too_large、unavailable 怎么办：错误码、容器过期与装不了包逐项排查](./news/claude-api-code-execution-time-exceeded-container-expired-fix/)
- 2026-12-29 · [Claude Analytics API 的 model 变成 null 后，成本报表集成要怎么修？](./news/claude-analytics-api-null-fields-requery-reports/)
- 2026-12-29 · [huggingface.js 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：endpointUrl、Key 与模型设置，报 401、404 怎么办](./news/huggingface-js-inferenceclient-relay-api-endpointurl-setup/)
- 2026-12-28 · [OpenAI Code Interpreter 报 400「Container is expired.」、cfile_ 文件下载不到怎么办：20 分钟过期、重建容器与及时取回文件](./news/openai-code-interpreter-container-expired-cfile-download-fix/)
- 2026-12-28 · [Excel、Word、PPT、Outlook 里的 Claude 加载项怎么接入 Claude 中转 API：Gateway 地址、令牌与模型设置，报 401、404 怎么办](./news/claude-for-excel-word-outlook-relay-api-gateway-setup/)
- 2026-12-27 · [Claude API 的 web_search 搜不到结果怎么办：200 响应里的 max_uses_exceeded、too_many_requests、query_too_long 与 400「未启用」逐项排查](./news/claude-api-web-search-tool-result-error-max-uses-exceeded-fix/)
- 2026-12-27 · [huggingface_hub 的 InferenceClient 怎么接入 OpenAI 兼容中转 API：base_url、api_key 与模型设置，报 401、404 怎么办](./news/huggingface-hub-inferenceclient-relay-api-base-url-setup/)
- 2026-12-26 · [Claude Files API 报 400 怎么办：上传的文件不能下载、file_id 和内容块类型不匹配、文件名不合规、生成的文件拿不到](./news/claude-files-api-400-not-downloadable-invalid-file-type-fix/)
- 2026-12-26 · [Claude Code 团队怎么统一接入 Claude 中转 API：managed-settings.json 下发 Base URL、每人一个 Key，不生效怎么查](./news/claude-code-team-managed-settings-relay-api-rollout/)
- 2026-12-25 · [OpenAI Webhook 验签失败、报 InvalidWebhookSignatureError 怎么办：原始请求体、签名密钥与时间戳逐项排查](./news/openai-webhook-invalid-signature-error-fix/)
- 2026-12-25 · [LangSmith Playground 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Key Name 与模型设置，报 401、404 怎么办](./news/langsmith-playground-relay-api-openai-compatible-endpoint-setup/)
- 2026-12-24 · [Claude API 不调用工具、选错工具或参数类型不对怎么办：工具描述、strict、tool_choice 与并行调用逐项排查](./news/claude-api-tool-not-called-wrong-parameters-fix/)
- 2026-12-24 · [Deep Agents Code（dcode）怎么接入 OpenAI 兼容 / Claude 中转 API：config.toml 的 base_url、Key 与模型设置，报 401、404 怎么办](./news/deepagents-code-dcode-relay-api-config-toml-setup/)
- 2026-12-23 · [Chat Completions 报 400「An assistant message with 'tool_calls' must be followed by tool messages」怎么办：漏回结果、中断、裁剪历史逐项排查](./news/chat-completions-tool-calls-must-be-followed-by-tool-messages-fix/)
- 2026-12-23 · [GitLab CI/CD 里的 Claude Code 怎么接入 Claude 中转 API：ANTHROPIC_BASE_URL、masked 变量与模型设置，报 Not logged in、401 怎么办](./news/claude-code-gitlab-ci-cd-relay-api-setup/)
- 2026-12-23 · [Gemini 编码 Agent 总生成过时 API 代码？接入 Docs MCP 和 Agent Skills 的处理方法](./news/fix-outdated-gemini-api-code-with-docs-mcp/)
- 2026-12-22 · [OpenAI 结构化输出拿不到结果怎么办：parsed 是 None、返回 refusal、报 LengthFinishReasonError 或 JSON 只出一半](./news/openai-structured-outputs-parsed-none-refusal-fix/)
- 2026-12-22 · [n8n 的 Custom Model Endpoint 怎么接入 OpenAI 兼容中转 API：Base URL、Bearer Token 与模型设置，报 404、拉不到模型列表怎么办](./news/n8n-custom-model-endpoint-relay-api-setup/)
- 2026-12-21 · [Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应](./news/claude-message-batches-errored-expired-results-fix/)
- 2026-12-21 · [GitHub Copilot 应用怎么接入 OpenAI 兼容 / Claude 中转 API：Model providers、Base URL、Key 与模型设置，报 401、404 怎么办](./news/github-copilot-app-byok-relay-api-provider-setup/)
- 2026-12-20 · [Claude API 发送 PDF 被拒或读不全怎么办：超过 100 / 600 页、加密 PDF、organization_media_urls_disabled 与 docx 不支持](./news/claude-api-pdf-page-limit-encrypted-url-disabled-fix/)
- 2026-12-20 · [GitHub Copilot SDK 怎么接入 OpenAI 兼容 / Claude 中转 API：BYOK 的 provider、baseUrl、wireApi、Key 与模型设置，报 401、Model not specified 怎么办](./news/github-copilot-sdk-byok-relay-api-provider-setup/)
- 2026-12-20 · [Claude Plugins API：Git 同步出新版本后，为什么成员仍在用旧版？](./news/claude-plugins-api-git-sync-served-version/)
- 2026-12-19 · [Gemini API 缓存不命中、cachedContentTokenCount 一直是 0 怎么办：4096 token 下限、thinking_level 与工具顺序、Gemini 4 不能用显式缓存](./news/gemini-api-implicit-cache-miss-cached-tokens-zero-fix/)
- 2026-12-19 · [GitHub Desktop 的 Copilot 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、API Format、Key 与模型设置，报 401、404 怎么办](./news/github-desktop-copilot-relay-api-provider-setup/)
- 2026-12-18 · [Claude API 加了 cache_control 就报 400 怎么办：断点超过 4 个、自动缓存和显式断点冲突、TTL 不一致的改法](./news/claude-api-cache-control-400-breakpoints-ttl-fix/)
- 2026-12-18 · [Claude 成本报表如何按 chat 和 session 标签拆分？](./news/claude-usage-cost-report-chat-session-tags/)
- 2026-12-18 · [OpenAI Ruby SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/openai-ruby-sdk-relay-api-base-url-setup/)
- 2026-12-17 · [Claude Opus 5 关掉思考后工具调用变成文字、回答里冒出 thinking 等 XML 标签怎么办：改回自适应思考配低 effort，或加官方给的一句提示词](./news/claude-opus-5-thinking-disabled-tool-call-as-text-fix/)
- 2026-12-17 · [Anthropic PHP SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/anthropic-php-sdk-relay-api-base-url-setup/)
- 2026-12-16 · [换成 GPT-6.2 Astra / Sol 后调用失败怎么改：工具调用要走 Responses，reasoning_effort 不能填 none，temperature、top_p、logprobs、flex 要去掉](./news/gpt-6-2-astra-sol-migration-tools-responses-fix/)
- 2026-12-16 · [Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/anthropic-ruby-sdk-relay-api-base-url-setup/)
- 2026-12-15 · [OpenAI API 报 403 misalignment_policy_violation 怎么办：Agent 对话被安全监控停止，不要自动重试，先核对已执行的操作](./news/openai-api-403-misalignment-policy-violation-fix/)
- 2026-12-15 · [Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/anthropic-csharp-sdk-relay-api-base-url-setup/)
- 2026-12-14 · [Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词](./news/claude-api-stop-reason-refusal-fallback-fix/)
- 2026-12-14 · [OpenAI Java SDK 怎么接入 OpenAI 兼容中转 API：baseUrl、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/openai-java-sdk-relay-api-base-url-setup/)
- 2026-12-13 · [Gemini API 上传视频、PDF 后引用失败或读不到文件怎么办：PROCESSING 没变 ACTIVE、FAILED、48 小时自动删除与 2 GB 上限](./news/gemini-api-files-processing-active-48h-fix/)
- 2026-12-13 · [OpenAI Go SDK 怎么接入 OpenAI 兼容中转 API：option.WithBaseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/openai-go-sdk-relay-api-base-url-setup/)
- 2026-12-13 · [Claude Compliance API 删除项目会连带删 remote sessions 吗？自动化删除前怎么避免聊天数据丢失](./news/claude-compliance-api-delete-project-remote-sessions/)
- 2026-12-12 · [Gemini Live API WebSocket 断开、报 1008 / 1011 怎么办：120 秒无消息超时、GoAway、会话时长上限与会话恢复](./news/gemini-live-api-websocket-1008-1011-disconnect-fix/)
- 2026-12-12 · [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/anthropic-go-sdk-relay-api-base-url-setup/)
- 2026-12-12 · [Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？](./news/claude-message-batch-opentelemetry-traceparent-disable-spans/)
- 2026-12-11 · [Claude API 用电脑使用工具报 400「does not support tool types: computer_20251124」怎么办：换成 computer_toolset_20260801，按模型选工具版本](./news/claude-api-400-computer-use-tool-type-not-supported-fix/)
- 2026-12-11 · [Anthropic Java SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/anthropic-java-sdk-relay-api-base-url-setup/)
- 2026-12-10 · [Claude Code 报 400「tools.N.custom.input_schema: JSON schema is invalid」怎么办：找出出问题的 MCP 工具，修 input_schema 或先停用服务器](./news/claude-code-400-tool-input-schema-invalid-mcp-fix/)
- 2026-12-10 · [Claude Admin API 密钥如何访问多个组织？创建入口和现有密钥处理方式](./news/claude-admin-api-key-cross-organization/)
- 2026-12-10 · [Qwen Code 怎么接入 OpenAI 兼容中转 API：settings.json 的 modelProviders、baseUrl、envKey 与模型设置，报 401、404 怎么办](./news/qwen-code-relay-api-model-providers-setup/)
- 2026-12-09 · [Claude API 用 web_search、代码执行时回答没写完、stop_reason 是 pause_turn 怎么办：把 content 原样回传续上，tools、container 不能变](./news/claude-api-pause-turn-server-tools-continue-fix/)
- 2026-12-09 · [LangChain.js ChatAnthropic 怎么接入 Claude 中转 API：anthropicApiUrl、ANTHROPIC_API_URL、Key 与模型设置，报 401、404 怎么办](./news/langchainjs-chatanthropic-relay-api-baseurl-setup/)
- 2026-12-08 · [Claude Code 报「Prompt is too long」「Context limit reached」怎么办：/context 查占用、/compact 压缩与中转模型的上下文窗口设置](./news/claude-code-prompt-is-too-long-context-limit-fix/)
- 2026-12-08 · [LangChain.js 怎么接入 OpenAI 兼容中转 API：ChatOpenAI 的 configuration.baseURL、Key 与模型设置，报 401、404 怎么办](./news/langchainjs-chatopenai-relay-api-baseurl-setup/)
- 2026-12-08 · [Gemini API 如何在不中断提示缓存的情况下更新系统指令和工具？](./news/gemini-api-mid-conversation-system-input-tools/)
- 2026-12-07 · [OpenAI API 流式输出 usage 是 null、拿不到 token 用量怎么办：Chat Completions 加 stream_options.include_usage，Responses 看 response.completed](./news/openai-api-stream-usage-null-include-usage-fix/)
- 2026-12-07 · [Anthropic TypeScript SDK 怎么接入 Claude 中转 API：baseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/anthropic-typescript-sdk-relay-api-base-url-setup/)
- 2026-12-07 · [Terraform 管理 Claude Platform 时找不到资源怎么办？工作区、服务账号和 Managed Agents 支持范围说明](./news/claude-terraform-provider-beta-setup/)
- 2026-12-06 · [Claude API 返回的 thinking 是空字符串、看不到思考过程怎么办：display 默认 omitted，改 summarized 或 updates](./news/claude-api-thinking-empty-display-omitted-fix/)
- 2026-12-06 · [Qwen4 工具调用不生效：如何用 vLLM 部署 Qwen4-35B-A3B 的 OpenAI 兼容 API 并设置 `reasoning_effort`？](./news/qwen4-vllm-tool-calling-reasoning/)
- 2026-12-06 · [OpenAI Node.js / TypeScript SDK 怎么接入 OpenAI 兼容中转 API：baseURL、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/openai-node-sdk-relay-api-base-url-setup/)
- 2026-12-05 · [Gemini API 回答被截断、text 为空、finishReason 是 MAX_TOKENS 怎么办：思考 token 也算进输出上限，调高上限或降低 thinking_level](./news/gemini-api-max-tokens-truncated-empty-response-fix/)
- 2026-12-05 · [OpenAI Python SDK 怎么接入 OpenAI 兼容中转 API：base_url、OPENAI_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/openai-python-sdk-relay-api-base-url-setup/)
- 2026-12-05 · [Jetson Orin Nano 8GB 跑 π0.5 内存不足：如何改用 Ash 在 TensorRT 部署？](./news/jetson-orin-nano-8gb-pi05-out-of-memory-ash/)
- 2026-12-04 · [OpenAI 图片生成报 400「moderation_blocked」「image_generation_user_error」怎么办：看 moderation_stage 判断是提示词还是生成图被拦，再改请求](./news/openai-image-api-moderation-blocked-fix/)
- 2026-12-04 · [LangChain ChatAnthropic 怎么接入 Claude 中转 API：base_url、ANTHROPIC_API_URL、Key 与模型设置](./news/langchain-chatanthropic-relay-api-base-url-setup/)
- 2026-12-03 · [Claude API 报 403「The account linked to this API key does not have permission for this endpoint」怎么办：工作区角色、Key 归属与 402 billing_error 逐项排查](./news/claude-api-403-permission-error-402-billing-error-fix/)
- 2026-12-03 · [Anthropic Python SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](./news/anthropic-python-sdk-relay-api-base-url-setup/)
- 2026-12-03 · [在 Amazon Bedrock 部署 Claude Managed Agents，谁运行、谁计费、谁控制访问？](./news/amazon-bedrock-claude-managed-agents-iam-billing/)
- 2026-12-02 · [OpenAI Responses API 报 400「Previous response with id 'resp_…' not found」怎么办：store、30 天保存期、WebSocket 缓存与手动回传历史逐项排查](./news/openai-responses-previous-response-not-found-fix/)
- 2026-12-02 · [LobeHub 知识库怎么接中转 API 的嵌入模型：DEFAULT_FILES_CONFIG、OPENAI_PROXY_URL 与 text-embedding-3 设置](./news/lobehub-relay-embedding-knowledge-base-setup/)
- 2026-12-01 · [OpenAI Batch API 任务 failed、expired 或结果里报 batch_expired 怎么办：输入文件校验、24 小时窗口与错误文件逐项排查](./news/openai-batch-api-failed-expired-batch-expired-fix/)
- 2026-12-01 · [OpenAI Agents SDK 怎么接入 OpenAI 兼容中转 API：set_default_openai_client、Base URL、Key 与模型设置，追踪报 401 怎么办](./news/openai-agents-sdk-relay-api-base-url-setup/)
- 2026-12-01 · [Olmicro 2.7B 跑 64K 上下文要多少显存？](./news/olmicro-2-7b-64k-context-memory/)
- 2026-11-30 · [Claude API 报 400「You have reached your specified API usage limits」怎么办：自设消费限额、工作区限额与 429 月度上限怎么区分](./news/claude-api-400-specified-api-usage-limits-fix/)
- 2026-11-30 · [Open WebUI 图片生成怎么接中转 API：Images & Videos 添加 OpenAI 兼容连接、URL、Key 与 gpt-image 模型设置](./news/open-webui-relay-image-generation-gpt-image-setup/)
- 2026-11-30 · [为什么 Claude Enterprise Analytics API 的 web_search_count 变高了？历史报表要不要重拉？](./news/claude-enterprise-analytics-api-counts-changed/)
- 2026-11-29 · [Claude API 开结构化输出或 strict 工具报 400「Schema is too complex for compilation」「Unsupported regex feature in pattern field」怎么办：Schema 限制与改法](./news/claude-api-400-structured-outputs-schema-too-complex-regex-fix/)
- 2026-11-29 · [smolagents 怎么接入 OpenAI 兼容中转 API 调用 GPT、Claude 模型：OpenAIModel 的 api_base、Key 与模型设置](./news/smolagents-openaimodel-relay-api-base-url-setup/)
- 2026-11-28 · [Claude API 报 400「"thinking.type.enabled" is not supported for this model」或「adaptive thinking is not supported on this model」怎么办：按模型选 adaptive 还是 enabled，budget_tokens 换成 effort](./news/claude-api-400-thinking-type-enabled-not-supported-fix/)
- 2026-11-28 · [Hugging Face Chat UI 怎么接入 OpenAI 兼容中转 API：OPENAI_BASE_URL、Key 与模型设置（npm / Docker）](./news/huggingface-chat-ui-relay-api-openai-base-url-setup/)
- 2026-11-27 · [Claude API 在浏览器里直接调用报 CORS 错误或 401「CORS requests are not allowed for this Organization」怎么办：dangerouslyAllowBrowser、请求头与改走后端](./news/claude-api-browser-cors-requests-not-allowed-fix/)
- 2026-11-27 · [LangChain OpenAIEmbeddings 怎么接中转 API 的嵌入模型：base_url、check_embedding_ctx_length、text-embedding-3 与 dimensions 设置](./news/langchain-openaiembeddings-relay-api-base-url-setup/)
- 2026-11-26 · [Gemini API 用工具检索报 400「tool_search tool must be specified when using defer_loading」怎么办：defer_loading、tool_search 与无状态回传逐项排查](./news/gemini-api-400-tool-search-defer-loading-fix/)
- 2026-11-26 · [LangChain 怎么接入 OpenAI 兼容中转 API：ChatOpenAI、init_chat_model 的 base_url、Key 与模型设置](./news/langchain-chatopenai-relay-api-base-url-setup/)
- 2026-11-25 · [Gemini API 函数调用报 400「content block is missing a thought_signature」怎么办：思维签名的回传规则与改法](./news/gemini-api-400-missing-thought-signature-function-call-fix/)
- 2026-11-25 · [Claude 桌面版怎么接入 Claude 中转 API：开发者模式、Configure Third-Party Inference、网关地址、Key 与模型设置](./news/claude-desktop-relay-api-third-party-inference-gateway-setup/)
- 2026-11-24 · [Gemini API 回答一直重复、表格横线刷屏或 JSON 里一串换行怎么办：按官方排错指南改提示词、Schema 与工具调用](./news/gemini-api-repetitive-output-table-loop-fix/)
- 2026-11-24 · [Claude Agent SDK 怎么接入 Claude 中转 API：ANTHROPIC_BASE_URL、env 选项与模型设置（Python / TypeScript）](./news/claude-agent-sdk-relay-api-base-url-env-setup/)
- 2026-11-23 · [OpenAI Embeddings 接口报 400、输入太长或数组超限怎么办：单条 8192 token、一次 2048 条、每请求 30 万 token 与空字符串逐项排查](./news/openai-embeddings-400-input-too-long-8192-token-fix/)
- 2026-11-23 · [n8n 知识库（RAG）怎么接中转 API 的嵌入模型：Embeddings OpenAI 节点、Base URL、text-embedding-3 与 Dimensions 设置](./news/n8n-relay-embeddings-openai-vector-store-setup/)
- 2026-11-23 · [Claude 客户管理加密密钥被 KMS 拒绝时，如何用 Webhook 发现与恢复告警？](./news/claude-external-key-webhook-events/)
- 2026-11-22 · [调用 API 报 400「Invalid 'tools[0].function.name'」怎么办：工具名只能用字母、数字、下划线和横线，OpenAI 最长 64 字符](./news/api-400-invalid-tools-function-name-fix/)
- 2026-11-22 · [GitHub Copilot CLI 怎么接入 OpenAI 兼容 / Claude 中转 API：providers.json、Base URL、Key 与模型设置](./news/github-copilot-cli-relay-api-providers-json-setup/)
- 2026-11-21 · [Claude API 报「Streaming is required for operations that may take longer than 10 minutes」怎么办：max_tokens 阈值、流式拿完整结果、timeout 与 Batches 逐项排查](./news/claude-api-streaming-required-10-minutes-max-tokens-fix/)
- 2026-11-21 · [Cherry Studio 知识库怎么接中转 API 的嵌入模型：添加 text-embedding-3、选嵌入模型与重建知识库，资料一直处理中怎么办](./news/cherry-studio-relay-embedding-knowledge-base-setup/)
- 2026-11-20 · [OpenAI API 开 JSON 模式报 400「'messages' must contain the word 'json'」怎么办：json_object 的提示词要求、Responses 写法与改用 Structured Outputs](./news/openai-api-400-json-object-must-contain-word-json-fix/)
- 2026-11-20 · [Dify 知识库怎么接中转 API 的嵌入模型：OpenAI-API-compatible 添加 Text Embedding、API Base URL 与 text-embedding-3 设置](./news/dify-relay-embedding-knowledge-base-setup/)
- 2026-11-19 · [Claude API 报 400「This model does not support assistant message prefill」怎么办：预填充为什么不能用、改成结构化输出与续写的写法](./news/claude-api-400-assistant-message-prefill-not-supported-fix/)
- 2026-11-19 · [Continue 接中转 API 后 Tab 自动补全不出来、补得乱或很慢怎么办：autocomplete 角色、FIM 模型与开关逐项排查](./news/continue-relay-tab-autocomplete-not-working-fix/)
- 2026-11-19 · [怎么用 Transformers 部署 Rumble-2-Flash 语音识别模型？](./news/how-to-deploy-rumble-2-flash-with-transformers/)
- 2026-11-18 · [Claude API 传图片报 400 invalid_request_error 怎么办：单图 10 MB、8000 像素、超过 20 张图的尺寸限制与格式逐项排查](./news/claude-api-image-400-size-dimension-limit-fix/)
- 2026-11-18 · [Open WebUI 知识库接中转 API 的嵌入模型：RAG_OPENAI_API_BASE_URL、Key 与 text-embedding-3 设置，报 'NoneType' object has no attribute 'encode' 或 429 怎么办](./news/open-webui-relay-embedding-knowledge-base-rag-setup/)
- 2026-11-18 · [Claude API 设置 temperature、top_p 或 top_k 后为什么可能没有文本水印？](./news/claude-api-sampling-parameters-text-watermark/)
- 2026-11-17 · [OpenAI API 输入太长报 400、超出上下文窗口怎么办：token 计数、服务器端压缩、truncation 与历史裁剪逐项排查](./news/openai-api-400-context-window-exceeded-fix/)
- 2026-11-17 · [Cherry Studio 智能体接中转 API 选不到模型、提示必须启用 API 网关或一直等待怎么办：Anthropic 端点、运行模式与 API 网关逐项排查](./news/cherry-studio-agent-relay-anthropic-endpoint-api-gateway-fix/)
- 2026-11-16 · [中转站检测：怎么判断 API 中转站是不是官方原模型（6 个自测方法，含降智排查）](./news/check-api-relay-real-model/)
- 2026-11-16 · [Gemini API 返回空、finishReason 是 SAFETY 或 RECITATION、报「Request blocked due to safety violations」怎么办：提示被拦、回答被拦与安全设置逐项排查](./news/gemini-api-safety-recitation-blocked-empty-response-fix/)
- 2026-11-15 · [LobeHub 接中转 API 后没有图片上传按钮、技能用不了或深度思考用不了怎么办：自定义模型能力开关与 MODEL_LIST 扩展配置](./news/lobehub-relay-vision-skills-model-capabilities-fix/)
- 2026-11-15 · [如何获取 Google DeepMind 的 SatWeave 和 PARDIG 天气数据集？](./news/how-to-access-pardig-satweave-weather-datasets/)
- 2026-11-15 · [OpenAI API 回答只出一半或返回空、status 是 incomplete 或 finish_reason 是 length 怎么办：输出上限、推理 token 与上下文逐项排查](./news/openai-api-incomplete-max-output-tokens-truncated-fix/)
- 2026-11-14 · [OpenAI API 报 404「The model `xxx` does not exist or you do not have access to it」怎么办：模型 ID、项目权限、Key 与已下线模型逐项排查](./news/openai-api-404-model-not-found-fix/)
- 2026-11-14 · [n8n AI Agent 接中转 API 报 400 Invalid value for 'content'、No prompt specified 或 No sessionId 怎么办：Prompt、Chat Model 与 Simple Memory 逐项排查](./news/n8n-ai-agent-relay-prompt-content-null-session-fix/)
- 2026-11-14 · [llama.cpp 升级 v1.0.0 会破坏 C API/ABI 吗？如何固定 libllama/libggml 版本并安排迁移](./news/llama-cpp-v1-api-abi-migration/)
- 2026-11-13 · [Claude API 报 400「thinking blocks cannot be modified」或「Invalid signature in thinking block」怎么办：原样回传思考块、redacted_thinking 与改了历史逐项排查](./news/claude-api-thinking-blocks-cannot-be-modified-fix/)
- 2026-11-13 · [Cline CLI 怎么接入 OpenAI 兼容中转 API：cline auth --baseurl、Key 与模型设置，报 invalid provider 或 base URL is only supported 怎么办](./news/cline-cli-relay-api-auth-baseurl-setup/)
- 2026-11-13 · [如何用 Hugging Face Jobs 微调 TRELLIS.2？遇到“需要 HF_TOKEN 和 DINOv3 权限”怎么处理](./news/how-to-finetune-trellis2-with-hugging-face-jobs/)
- 2026-11-12 · [Claude API 回答只出一半、stop_reason 是 max_tokens 怎么办：调大上限、续写与思考占用逐项排查](./news/claude-api-stop-reason-max-tokens-truncated-fix/)
- 2026-11-12 · [Zed 接中转 API 用 DeepSeek 思考模型时续轮报 400、看不到思考过程或图片发不出去怎么办：interleaved_reasoning、reasoning_effort 与 capabilities 逐项设置](./news/zed-relay-deepseek-reasoning-content-400-capabilities-fix/)
- 2026-11-11 · [Claude API 报 400「tool_use ids were found without tool_result blocks immediately after」怎么办：漏回结果、中间插了消息、文本放在结果前逐项排查](./news/claude-api-tool-use-without-tool-result-fix/)
- 2026-11-11 · [Chatbox 接中转 API 后图片发不出去、模型说看不到图片或知识库用不了怎么办：模型能力勾选、OCR、文档解析器与嵌入模型逐项排查](./news/chatbox-relay-image-file-vision-knowledge-base-fix/)
- 2026-11-11 · [Gemini 4 Carbon API 何时涨价？11 月 30 日后输入、输出 token 多少钱](./news/gemini-4-carbon-api-price-november-30/)
- 2026-11-10 · [VS Code 用自带 Key 接中转后模型选择器看不到模型、只显示 Models 或提示配置辅助模型怎么办：工作区信任、工具调用、组织策略与 harness 逐项排查](./news/vscode-byok-relay-model-not-showing-utility-model-fix/)
- 2026-11-10 · [OpenAI Python 报 APIConnectionError: Connection error 或 APITimeoutError: Request timed out 怎么办：Base URL、代理、证书与超时重试逐项排查](./news/openai-python-apiconnectionerror-timeout-fix/)
- 2026-11-09 · [Dify 接中转 API 后 LLM 节点报 InvokeConnectionError、InvokeRateLimitError 或超时怎么办：错误类型、重试与失败分支逐项排查](./news/dify-relay-llm-node-invoke-error-retry-fix/)
- 2026-11-09 · [Gemini API 报 400 INVALID_ARGUMENT 怎么办：请求体写错、未知参数、API 版本、新模型规则与 Schema 太复杂逐项排查](./news/gemini-api-400-invalid-argument-fix/)
- 2026-11-08 · [Claude Code 走中转报 429、Repeated 529 Overloaded 或一直 Retrying 怎么办：限流、过载与重试变量逐项排查](./news/claude-code-relay-429-529-overloaded-retry-fix/)
- 2026-11-08 · [Claude API 报 404 not_found_error 怎么办：请求路径、Base URL 多写 /v1、模型 ID 与文件 ID 逐项排查](./news/claude-api-404-not-found-error-fix/)
- 2026-11-07 · [Claude API 报 429 rate_limit_error 怎么办：RPM、ITPM、OTPM 限流、月度消费上限与加速限制怎么区分](./news/claude-api-429-rate-limit-error-fix/)
- 2026-11-07 · [Open WebUI 接中转 API 报 Unexpected token 'd'、回复乱码、Model not found 或证书错误怎么办：反向代理、DNS 与 CA 证书逐项排查](./news/open-webui-relay-stream-unexpected-token-dns-certificate-fix/)
- 2026-11-07 · [Cosmos3-Sim-Bimanual 如何用 vLLM-Omni 推理？59 个动作控制值怎么补齐、如何与输入帧对齐？](./news/cosmos3-sim-bimanual-vllm-omni-inference/)
- 2026-11-06 · [Gemini API 报 404 model_not_found 或 not_found 怎么办：模型名写错、旧模型已关停、Base URL 与 API 版本逐项排查](./news/gemini-api-404-model-not-found-fix/)
- 2026-11-06 · [Continue 接中转 API 报 fetch failed、证书错误或 401 怎么办：caBundlePath、代理与 secrets 读不到 Key 逐项排查](./news/continue-relay-fetch-failed-certificate-401-fix/)
- 2026-11-06 · [Transformers 如何调用 Phonon TTS？先核对模型许可和版本](./news/hugging-face-phonon-transformers-integration/)
- 2026-11-05 · [Gemini API 报 401、403 PERMISSION_DENIED 怎么办：Key 无效、被封、项目受限与 Key 限制逐项排查](./news/gemini-api-401-403-permission-denied-fix/)
- 2026-11-05 · [Claude Code 走中转报 401、Invalid API key 或一直让你 /login 怎么办：AUTH_TOKEN 与 API_KEY 怎么选、凭据优先级与 /status 排查](./news/claude-code-relay-401-invalid-api-key-fix/)
- 2026-11-04 · [Gemini API 报 503 UNAVAILABLE、500、504 怎么办：服务过载、服务端错误与超时怎么区分，重试和超时怎么设](./news/gemini-api-503-unavailable-500-504-fix/)
- 2026-11-04 · [Cline 接中转 API 连不上、超时或报证书错误怎么办：VS Code、CLI、JetBrains 的代理与 CA 证书设置](./news/cline-relay-connection-timeout-proxy-certificate-fix/)
- 2026-11-04 · [Claude API 报 401 authentication_error 怎么办：Key 过期、被停用、请求头与 Base URL 逐项排查](./news/claude-api-401-authentication-error-fix/)
- 2026-11-04 · [Codex CLI 接中转后流式卡住不结束、第二轮或工具调用失败怎么办：Responses 兼容、response.completed 与模型名逐项排查](./news/codex-cli-relay-stream-stall-tool-call-fix/)
- 2026-11-03 · [Gemini API 报 429 RESOURCE_EXHAUSTED 怎么办：RPM、TPM、每日配额与 10 分钟消费限额怎么区分，重试怎么写](./news/gemini-api-429-resource-exhausted-fix/)
- 2026-11-03 · [Claude Code 走中转报 Unable to connect to API、Request timed out 怎么办：连接失败、超时与流式中断逐项排查](./news/claude-code-relay-unable-to-connect-timeout-fix/)
- 2026-11-03 · [Claude API 报 400「prompt is too long」怎么办：上下文窗口多大、怎么数 token、历史怎么裁](./news/claude-api-prompt-is-too-long-400-fix/)
- 2026-11-03 · [Claude Code 走中转后 /model 里看不到或切不了模型：网关模型发现、ANTHROPIC_DEFAULT_*_MODEL 与 Model not found 排查](./news/claude-code-relay-model-picker-missing-models-fix/)
- 2026-11-02 · [OpenAI API 报 401 Incorrect API key provided 怎么办：Key 写错、项目不对、已撤销与 Base URL 指错逐项排查](./news/openai-api-401-incorrect-api-key-fix/)
- 2026-11-02 · [n8n 接中转后 OpenAI Chat Model 报「Bad request - please check your parameters」怎么办：429、Insufficient quota 与 Responses API 提示怎么排查](./news/n8n-openai-chat-model-bad-request-error-fix/)
- 2026-11-02 · [Claude API 报 529 overloaded_error 怎么办：和 429、500、504 怎么区分，重试与流式中途报错怎么处理](./news/claude-api-529-overloaded-error-retry-fix/)
- 2026-11-02 · [Claude Code 走中转报 400「Extra inputs are not permitted」怎么办：context_management、output_config 与 thinking 逐项排查](./news/claude-code-relay-400-extra-inputs-not-permitted-fix/)
- 2026-11-01 · [grok-imagine-image-quality 11 月 2 日退役：请求会转到 grok-imagine-image-2.0 的 low 档，要不要改 model 和 quality](./news/grok-imagine-image-quality-retirement-image-2-0-migration/)
- 2026-11-01 · [OpenAI Evals 10 月 31 日起只读、11 月 30 日停用：评测迁到 Promptfoo 要改哪些](./news/openai-evals-read-only-shutdown-promptfoo-migration/)
- 2026-11-01 · [gemini-3.1-flash-lite 最早 2027 年 5 月 7 日下线：换成 gemini-3.5-flash-lite 要改哪些（thinking_level、采样参数、预填 400）](./news/gemini-3-1-flash-lite-shutdown-gemini-3-5-flash-lite-migration/)
- 2026-11-01 · [gemini-3.7-flash、gemini-3.5-flash 已弃用并自动转到新模型：thinking_level 报错、token 变多怎么处理](./news/gemini-3-7-3-5-flash-deprecated-auto-routing-fix/)
- 2026-11-01 · [OpenAI Responses API 返回 status: incomplete、只有推理没有正文：max_output_tokens 被推理用光怎么办](./news/openai-responses-incomplete-max-output-tokens-fix/)
- 2026-11-01 · [Claude 提示缓存没命中怎么查：用 diagnostics 找出是 system、tools 还是 messages 变了](./news/claude-prompt-cache-miss-diagnostics-fix/)
- 2026-11-01 · [OpenAI Agent Builder 将于 11 月 30 日停用：工作流导出成 Agents SDK、ChatKit 改自托管，换 Base URL 后报 404/401/400 怎么改](./news/agent-builder-shutdown-agents-sdk-chatkit-migration/)
- 2026-11-01 · [gemini-3.1-flash-live-preview 最早 11 月 17 日下线：换成 gemini-3.8-live 要改哪些（thinkingLevel、函数调用、proactive_audio）](./news/gemini-live-preview-shutdown-gemini-3-8-live-migration/)
- 2026-11-01 · [gpt-realtime 将于 2027 年 1 月 20 日下线：换成 gpt-realtime-2.1 后说完「我查一下」就沉默、话说一半停住怎么办](./news/gpt-realtime-shutdown-gpt-realtime-2-1-silence-fix/)
- 2026-10-31 · [whisper-1 将于 2027 年 2 月 26 日下线：换成 gpt-transcribe 要改哪些参数（language、时间戳、字幕格式）](./news/whisper-1-shutdown-gpt-transcribe-migration/)
- 2026-10-31 · [Gemini 旧 TTS 预览模型最早 11 月 17 日下线：换成 gemini-3.8-flash-tts 要改哪些](./news/gemini-tts-preview-shutdown-gemini-3-8-flash-tts-migration/)
- 2026-10-31 · [gpt-audio、gpt-audio-mini 将于 2027 年 1 月 20 日下线：换成 gpt-audio-1.5 要改哪些](./news/gpt-audio-mini-shutdown-gpt-audio-1-5-migration/)
- 2026-10-31 · [GPT-5、o3、gpt-5-pro、o3-pro 将于 12 月 11 日下线：换成 gpt-5.6 系列要改哪些参数](./news/gpt-5-o3-shutdown-gpt-5-6-sol-migration/)
- 2026-10-31 · [OpenAI /v1/audio/translations 将于 2027 年 2 月 26 日下线：换成 gpt-realtime-translate 为什么不能只改模型名](./news/openai-audio-translations-shutdown-realtime-translate-migration/)
- 2026-10-31 · [gpt-5.1、gpt-5.3-codex、gpt-5.4-nano 将于 2027 年 4 月 1 日下线：换成 gpt-6-sol、gpt-6-luna 要改哪些参数](./news/gpt-5-1-5-3-codex-5-4-nano-shutdown-migration/)
- 2026-10-31 · [Claude Opus 4.8 快速模式 11 月 30 日移除：带 speed: "fast" 的请求会报错，留在 4.8 还是换 Opus 5.5](./news/claude-opus-4-8-fast-mode-removal-opus-5-5-migration/)
- 2026-10-31 · [tts-1、gpt-4o-mini-tts 将于 2027 年 1 月 6 日下线：换成 gpt-realtime-2.1-mini 为什么不能只改模型名](./news/tts-1-gpt-4o-mini-tts-shutdown-gpt-realtime-migration/)
- 2026-10-31 · [gpt-image-1.5、gpt-image-1-mini 将于 12 月 1 日下线：换成 gpt-image-2.5-sunburst / flare 要改哪些参数](./news/gpt-image-1-5-mini-shutdown-gpt-image-2-5-migration/)
- 2026-10-31 · [n8n 怎么接入 OpenAI 兼容中转 API 调用 GPT、Claude 模型：Base URL、Key 与模型设置](./news/n8n-relay-api-openai-compatible-setup/)
- 2026-10-31 · [Claude 的 usage_report / cost_report 被标为 legacy，如何迁移到 Analytics API 并正确传 beta header？](./news/claude-usage-cost-analytics-api-migration/)
- 2026-10-30 · [gemini-3.1-flash-image 已弃用：换成 gemini-nano-banana-2.1 要改哪些（512 分辨率、image_size 大写 K、思考档位）](./news/gemini-3-1-flash-image-deprecated-nano-banana-2-1-migration/)
- 2026-10-30 · [Gemini API 新项目默认保存请求怎么关：store=false 写法、AI Studio 日志设置，以及关掉后 previous_interaction_id 和后台执行不能用](./news/gemini-api-store-default-logging-store-false/)
- 2026-10-30 · [Gemini 函数调用返回 MALFORMED_FUNCTION_CALL 怎么办：调用前的结构化文本、宽松参数结构与调用模式改法](./news/gemini-malformed-function-call-fix/)
- 2026-10-30 · [OpenAI API 报 429 先看 error.code：限流、余额用完、消费上限与月度用量上限怎么区分](./news/openai-api-429-error-code-usage-tier-fix/)
- 2026-10-30 · [gpt-4o、gpt-4o-mini、gpt-4.1 将于 2027 年 1 月 14 日下线：换成 gpt-6-luna 要改哪些参数](./news/gpt-4o-gpt-4-1-shutdown-gpt-6-luna-migration/)
- 2026-10-30 · [换成 gemini-4-argon 后回答被截断、返回空文本或报 400：单次 32K/64K 上限与 continuation_token 续写](./news/gemini-4-argon-output-truncated-continuation-token-fix/)
- 2026-10-30 · [Claude API 报 413 request_too_large 怎么办：128 MB 请求上限、图片和 PDF 改用 file_id](./news/claude-api-413-request-too-large-fix/)
- 2026-10-30 · [gpt-3.5-turbo、gpt-4、o1、o3-mini、o4-mini 已于 10 月 23 日下线：调用失败后怎么换成 GPT-5.6](./news/openai-legacy-models-oct-23-shutdown-migration/)
- 2026-10-30 · [Dify 怎么接入 OpenAI 兼容中转 API 调用 GPT、Claude 模型：API Base URL、Key 与模型设置](./news/dify-relay-api-openai-compatible-setup/)
- 2026-10-30 · [OpenAI 可复用提示词 11 月 30 日停用：Responses 请求里的 prompt 参数怎么改成代码内提示词](./news/openai-reusable-prompt-object-shutdown-migration/)
- 2026-10-29 · [LobeHub（LobeChat）怎么接入 OpenAI 兼容 / Claude 中转 API：代理地址、Key 与模型设置](./news/lobehub-lobechat-relay-api-proxy-url-setup/)
- 2026-10-29 · [换成 Claude Opus 5.5 后报 400 怎么改：thinking 关不掉、tool_choice 不能强制，按原来的模型逐项排查](./news/claude-opus-5-5-migration-400-thinking-tool-choice-fix/)
- 2026-10-29 · [Claude Sonnet 4.5 将于 11 月 30 日退役：换成 Sonnet 5.5 后报 400 怎么改（budget_tokens、temperature、预填充、tool_choice）](./news/claude-sonnet-4-5-retirement-sonnet-5-5-migration-400-fix/)
- 2026-10-29 · [VS Code 怎么接入 OpenAI 兼容 / Claude 中转 API：Custom Endpoint、Key 与模型设置](./news/vscode-copilot-byok-custom-endpoint-relay-api-setup/)
- 2026-10-29 · [Gemini Deep Research 突然调不通：deep-research-pro-preview-12-2025 停用后 agent 参数怎么改](./news/gemini-deep-research-pro-preview-shutdown-agent-migration/)
- 2026-10-29 · [Chatbox 怎么接入 OpenAI 兼容中转 API 调用 GPT、Claude 模型：API Host、Key 与模型设置](./news/chatbox-relay-api-openai-compatible-setup/)
- 2026-10-28 · [OpenAI 报 400「Invalid service_tier argument」怎么办：项目限制了服务等级的排查与改法](./news/openai-invalid-service-tier-argument-400-fix/)
- 2026-10-28 · [Open WebUI 怎么接入 OpenAI 兼容 / Claude 中转 API：URL、Key 与模型设置](./news/open-webui-relay-api-openai-compatible-setup/)
- 2026-10-28 · [gpt-4o-transcribe-diarize 将于 2027-02-26 下线：换成 gpt-transcribe 后拿不到 diarized_json 说话人标签怎么办](./news/gpt-4o-transcribe-diarize-shutdown-diarized-json-migration/)
- 2026-10-28 · [Zed 怎么接入 OpenAI 兼容 / Claude 中转 API：API URL、Key 与模型设置](./news/zed-relay-api-openai-compatible-setup/)
- 2026-10-28 · [迁移到 GPT-6 后报 400 怎么改：reasoning_effort none、temperature 与 Chat Completions 工具调用](./news/gpt-6-migration-reasoning-none-temperature-400-fix/)
- 2026-10-28 · [Continue 怎么接入 OpenAI 兼容 / Claude 中转 API：apiBase、Key 与模型设置](./news/continue-relay-api-openai-compatible-setup/)
- 2026-10-27 · [OpenAI 传 PDF 报 400「You uploaded an invalid file」怎么办：input_file 写法、50 MB 上限与 PDF 内容排查](./news/openai-pdf-input-file-400-invalid-file-fix/)
- 2026-10-27 · [Cline 怎么接入 OpenAI 兼容 / Claude 中转 API：Base URL、Key 与模型设置](./news/cline-relay-api-openai-compatible-setup/)
- 2026-10-27 · [OpenAI 调用 MCP 工具报 424「unhandled errors in a TaskGroup」怎么办：outputSchema、structuredContent 与连通性排查](./news/openai-mcp-424-taskgroup-error-fix/)
- 2026-10-27 · [Cherry Studio 怎么接入 OpenAI 兼容 / Claude 中转 API：API 地址、Key 与模型设置](./news/cherry-studio-relay-api-custom-provider-setup/)
- 2026-10-27 · [Claude API 带 web_fetch 工具报 400 怎么办：组织未开启、域名名单冲突与续轮缺少结果块](./news/claude-api-web-fetch-400-error-fix/)
- 2026-10-27 · [Codex CLI 怎么接入 OpenAI 兼容中转 API：config.toml 自定义 provider、Key 与模型设置](./news/codex-cli-relay-api-config-toml-setup/)
- 2026-10-27 · [Transformers 模型能在 AWS Trainium2 上运行吗？torch-neuronx 编译失败或首次运行过慢怎么排查](./news/check-transformers-model-trainium-support/)
- 2026-10-26 · [Claude Code 怎么接入 Claude 中转 API：ANTHROPIC_BASE_URL、Key 与模型设置](./news/claude-code-relay-api-base-url-setup/)
- 2026-10-26 · [OpenAI Decisions API 缓存没命中怎么办：questions 不进缓存、1024 token 门槛与 30m 限制](./news/openai-decisions-api-prompt-cache-not-hit/)
- 2026-10-26 · [OpenAI Responses API 间歇性报 503 怎么办：server_is_overloaded、服务端错误与重试设置](./news/openai-responses-api-503-retry-fix/)
- 2026-10-26 · [Codex 提示用量到上限怎么办：查剩余额度与重置时间、加购 credits、改用 API Key](./news/codex-usage-limit-reached-fix/)
- 2026-10-26 · [Claude Haiku 4.5 换成 Haiku 5.5 后报 400：budget_tokens、temperature、预填充与思维块怎么改](./news/claude-haiku-5-5-migration-400-errors-fix/)
- 2026-10-25 · [OpenAI 12 小时提示缓存怎么开：prompt_cache_options.ttl 报 400、类型报错与命中核对](./news/openai-prompt-cache-12h-ttl-setup/)
- 2026-10-25 · [Anthropic SDK 升级后报 400 或鉴权失败：API 版本 2026-10-21 迁移排查](./news/anthropic-api-2026-10-21-upgrade-errors-fix/)
- 2026-10-25 · [Claude Managed Agents 报 `url_not_allowed`、`url_not_in_prior_context` 或 400：如何配置 `allowed_hosts` 与域名限制](./news/claude-managed-agents-web-fetch-url-not-allowed-fix/)
- 2026-09-12 · [OpenAI API 报 CERTIFICATE_VERIFY_FAILED：证书链怎么修？](./news/openai-python-certificate-verify-failed-fix/)
- 2026-09-12 · [Open WebUI 连不上 Ollama？Docker localhost 与 11434 排查](./news/open-webui-ollama-docker-connection-refused/)
- 2026-09-12 · [Whisper API 报 413、音频超过 25MB：怎么压缩和分段？](./news/whisper-audio-413-25mb-limit-fix/)
- 2026-09-12 · [OpenAI 图片上传报 invalid_base64 或 Invalid image，怎么排查？](./news/openai-invalid-base64-image-url-fix/)
- 2026-09-12 · [Invalid schema：additionalProperties 必须为 false，嵌套对象怎么改？](./news/structured-outputs-additionalproperties-false-fix/)
- 2026-09-12 · [Your organization must be verified to stream：已验证为什么还报错？](./news/openai-organization-verified-stream-error/)
- 2026-09-12 · [OpenAI Python 报 unexpected keyword argument proxies 怎么解决？](./news/openai-httpx-unexpected-proxies-fix/)
- 2026-09-12 · [APIRemovedInV1 怎么修？openai.ChatCompletion.create 迁移示例](./news/openai-python-apiremovedinv1-fix/)
- 2026-09-12 · [MCP 报 spawn npx ENOENT：终端能用，客户端为什么找不到？](./news/mcp-spawn-npx-enoent-fix/)
- 2026-09-12 · [Pinecone 报 Vector dimension does not match 怎么办？](./news/pinecone-vector-dimension-mismatch-fix/)
- 2026-09-12 · [No tool output found for function call 怎么修？Responses API 回传排查](./news/responses-no-tool-output-found-fix/)
- 2026-09-12 · [OpenAI 报 Unsupported parameter: max_tokens 怎么改？两个接口别填错](./news/openai-unsupported-max-tokens-fix/)
- 2026-09-12 · [买了 ChatGPT Plus，API 为什么还报 429 insufficient_quota？](./news/chatgpt-plus-api-insufficient-quota/)
- 2026-09-12 · [API 用量和账单为什么对不上：时间窗口、计费单位与重试记录核对](./news/api-usage-billing-reconciliation-workflow/)
- 2026-09-12 · [工具调用返回了参数却执行失败：函数名、字段和业务范围怎么校验](./news/tool-call-arguments-validation-contract/)
- 2026-09-12 · [提示词改好了一题却弄坏其他题：版本管理与回归测试怎么做](./news/prompt-version-regression-release/)
- 2026-09-12 · [会议录音转文字再生成纪要：怎样核对人名、数字和行动项](./news/meeting-audio-transcription-action-items/)
- 2026-09-12 · [图片转表格总有错字怎么办：OCR 输入、单元格对应与质量验收](./news/image-ocr-table-extraction-quality/)
- 2026-09-12 · [AI 翻译商品页如何保持术语一致：术语表、数字与占位符检查](./news/ai-product-translation-glossary-workflow/)
- 2026-09-12 · [一万条文本怎样批量交给 AI：任务编号、结果核对与失败补跑](./news/batch-ai-jobs-result-reconciliation/)
- 2026-09-12 · [企业知识库答非所问怎么办：先测检索召回，再决定是否加 Rerank](./news/rag-retrieval-rerank-evaluation/)
- 2026-09-12 · [Qwen 回答只出一半：finish_reason、输出上限与流式完整性排查](./news/qwen-output-truncation-finish-reason/)
- 2026-09-12 · [Qwen 多轮对话越聊越长：历史裁剪、事实保留与上下文预算](./news/qwen-chat-history-budget-and-facts/)
- 2026-09-12 · [Qwen 输出 JSON 仍然不能入库：字段、类型与事实的三层验收](./news/qwen-json-output-business-validation/)
- 2026-09-12 · [Qwen 模型找不到怎么办：模型 ID、入口与账户权限排查](./news/qwen-model-not-found-permission-check/)
- 2026-09-11 · [Claude Managed Agents 新增 `auto` 权限策略：让服务器评估并审批工具调用](./news/claude-managed-agents-auto-permission-policy/)
- 2026-09-11 · [OpenAI Agents API 发布：如何评估云端 Agent 托管与工具调用](./news/openai-agents-api-cloud-agent-evaluation/)
- 2026-09-11 · [GPT‑Live‑1 已进入 API：评估全双工语音与电话接入](./news/gpt-live-1-api-voice-experiences/)
- 2026-09-10 · [用 TRL 与 OpenEnv 部署自定义视觉奖励 GRPO：配置与排错要点](./news/trl-openenv-watercolour-grpo-training/)
- 2026-09-10 · [IBM Granite PatchTST-FM-r2 上线：如何用开源权重部署零样本时间序列预测](./news/ibm-granite-patchtst-fm-r2-deployment/)
- 2026-09-09 · [用 GRPO 微调 LFM2.5-350M：提升结构化输出合规率的复现与评测方法](./news/grpo-structured-output-finetuning-lfm25-350m/)
- 2026-09-09 · [Google WeatherNext 3 已接入 Maps Platform Weather API：开发者先验证天气数据变化](./news/googles-weathernext-3-maps-platform-weather-api/)
- 2026-09-09 · [用 ant apply 将 Claude Agent 资源纳入代码和 CI 管理](./news/ant-apply-agent-resources-as-code/)
- 2026-09-08 · [Qwen 缓存为什么没命中：从请求前缀、usage 到真实账单的排查流程](./news/qwen-context-cache-hit-troubleshooting/)
- 2026-09-08 · [Qwen 3.8 Flash 怎么选：API 费用计算、验收样本与 Max 升级条件](./news/qwen3-8-flash-api-cost-selection/)
- 2026-09-08 · [Qwen 3.8 Max API 接入指南：区域价格、百万上下文与思考模式](./news/qwen3-8-max-api-price-region-context-guide/)
- 2026-09-08 · [GPT-6 Astra API 接入指南：价格、百万上下文与 reasoning.effort 怎么选](./news/gpt-6-astra-api-price-context-guide/)
- 2026-09-08 · [Gemini 3.8 Flash 已上线：API 定价、调低 effort 与 Cyber 访问边界](./news/gemini-3-8-flash-api-pricing-effort-guide/)
- 2026-09-08 · [Confluent Cloud 早期接入 IBM Granite：用 Flink SQL 做时序预测与异常检测](./news/confluent-cloud-ibm-granite-time-series-early-access/)
- 2026-09-02 · [Gemini API 上线 Agentic Video：如何启用并降低长视频分析 Token 消耗](./news/gemini-agentic-video-understanding-api/)
- 2026-09-02 · [Claude Fable 5.1 上线：API 迁移需检查 tool_choice、思维块与数据保留](./news/claude-fable-5-1-api-migration/)
- 2026-09-02 · [在浏览器接入 Hugging Face WebGPU 内核：安装、版本与兼容性检查](./news/huggingface-webgpu-kernels-browser-inference/)
- 2026-08-29 · [Compliance API 会话转录正式可用：企业合规接入需要确认的权限与产品面](./news/compliance-api-session-transcripts-ga/)
- 2026-08-28 · [Gemini Omni 1.1 Flash 视频 API 控制指南：场景延展、首尾帧与 4K 输出](./news/gemini-omni-1-1-flash-video-api-controls/)
- 2026-08-27 · [Gemini 3.5 Transcribe 接入指南：实时与录音转写 API 怎么选](./news/gemini-3-5-transcribe-api-preview/)
- 2026-08-25 · [Claude API 电脑与浏览器工具正式可用，Files 和 Skills API 退出 Beta](./news/claude-api-computer-browser-files-skills-ga/)
- 2026-08-24 · [OpenAI 高风险 Agent 安全措施：上线前检查沙箱、隔离与审计](./news/openai-agent-security-deployment-checklist/)
- 2026-08-24 · [OpenAI API 零数据保留：符合资格客户上线前需核对的边界](./news/openai-api-zero-data-retention-eligibility-and-boundaries/)
- 2026-08-24 · [Anthropic Python SDK 1.0 发布：迁移到 httpx2 前先检查这些变更](./news/anthropic-python-sdk-v1-migration/)
- 2026-08-24 · [GPT-5.6 Sol API 与 credit pricing 未来三个月下调超20%，开发者该怎么评估](./news/gpt-5-6-sol-api-credit-pricing-cut/)

所有示例都应先使用低权限、低余额测试 Key 验证，再进入生产环境。
