---
layout: default
title: "Jetson Orin Nano 8GB 跑 π0.5 内存不足：如何改用 Ash 在 TensorRT 部署？"
description: "π0.5 全精度在 Jetson Orin Nano Super 8GB 中无法装入；Ash 两个版本可用 TensorRT 运行，约占 2.9GB。"
permalink: /news/jetson-orin-nano-8gb-pi05-out-of-memory-ash/
date: 2026-12-05
---

> 更新日期：2026-12-05 · 一手来源：[Hugging Face Blog](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)

# Jetson Orin Nano 8GB 跑 π0.5 内存不足：如何改用 Ash 在 TensorRT 部署？

如果你使用的是 **Jetson Orin Nano Super 8GB**，并在 JetPack 6.2.1 的 stock PyTorch 或 TensorRT 中运行原始 π0.5，遇到显存或内存不足，建议不要继续沿用同一部署路径反复调参。已公开的测试显示，原始 π0.5 的两个版本在该平台上都无法装入内存；可以先评估 **Ash-Droid** 或 **Ash-Libero**，再用 TensorRT、bf16 和 batch size 1 复现其边缘设备条件。

本文适合需要本地运行机器人 VLA、正在做 Jetson 边缘部署，或希望判断“模型能否装进 8GB 内存”的工程师。这里需要特别区分三类信息：

- **官方发布事实**：Multiverse Computing 在 Hugging Face 文章中公布的模型规模、测试软件栈和延迟数据。
- **OpenLux 目录快照**：用于确认目录中是否存在对应条目，不等同于模型已经上线或可直接调用。
- **作者建议**：基于上述条件给出的部署、验证和选型步骤。

## 先判断：你的问题是模型太大，还是部署条件不一致？

官方测试中，原始 π0.5 的 DROID 和 LIBERO 两个版本，在 Jetson Orin Nano Super 8GB 上使用 stock PyTorch 和 TensorRT，均因内存不足无法运行。测试环境是：

- JetPack 6.2.1
- CUDA 12.6
- PyTorch 2.10.0
- TensorRT 10.3.0.30

Ash 的测试则使用 bf16、未量化、batch size 1，并通过 TensorRT CUDA Graph 运行。Ash-Droid 的中位每决策延迟为 230ms，Ash-Libero 为 221ms，峰值内存约 2.9GB。

因此，不应简单把“原始 π0.5 跑不起来”归结为某个单独的 TensorRT 参数错误。至少在上述官方测试条件下，原模型确实没有装入 8GB 板载内存。其他 JetPack、TensorRT、模型拆分方式或自定义执行管线可能产生不同结果，但不能直接套用这里的数字。

## Ash-Droid 和 Ash-Libero 有什么区别？

两者都源自 π0.5 的压缩与再训练，但定位不同。官方把 Ash-Droid 称为通用版（generalist），由 `pi05_droid_jointpos` 压缩而来，在 MolmoSpaces、RoboLab 上测试；Ash-Libero 是专用版（specialist），由 `pi05_libero` 压缩而来，在 LIBERO-PRO 上测试。

| 模型 | 参数量 | 权重文件 | 主要取向 | Jetson TensorRT 中位延迟 | 峰值内存 |
|---|---:|---:|---|---:|---:|
| 原始 π0.5 | 3.62B | 7.47GB | DROID 或 LIBERO 原始版本 | 无法运行 | 未能完成测试 |
| Ash-Droid | 1.51B | 3.02GB | 通用版（源自 pi05_droid_jointpos） | 230ms | 约 2.9GB |
| Ash-Libero | 1.46B | 2.92GB | 专用版（源自 pi05_libero） | 221ms | 约 2.9GB |

这里的权重文件大小不能直接等同于运行时内存。推理时还需要考虑激活、TensorRT engine、CUDA 图、输入图像、控制器和其他机器人软件的占用。实际部署仍应保留余量，而不是因为权重约 3GB 就认为一定能在任何 8GB 环境中运行。

作者建议可以按以下方式选择：

- 如果需要通用操作能力（沿用 π0.5 DROID 版本的场景），先评估 **Ash-Droid**。
- 如果沿用的是 π0.5 LIBERO 版本、主要做 LIBERO 类任务，先评估 **Ash-Libero**。
- 如果项目需要真实硬件控制，不要只根据仿真 benchmark 分数决定上线，必须用目标相机、动作空间和机械臂重新验证。

## 在 Jetson 上应如何复现 TensorRT 条件？

建议先固定软件环境，再比较模型，而不是一边升级 JetPack、一边更换精度或输入配置。官方 Jetson 测试采用以下条件：

1. JetPack 6.2.1。
2. CUDA 12.6。
3. PyTorch 2.10.0。
4. TensorRT 10.3.0.30。
5. bf16，不使用量化。
6. batch size 1。
7. 使用 TensorRT CUDA Graph。
8. 每次决策输入两张 224×224 图像和一个 64-token 指令。
9. 运行 10 个去噪步骤，再返回动作块。
10. 使用中位延迟，而不是单次最快延迟。

这组数据中，Ash-Droid 在 PyTorch eager bf16 下为 848ms，TensorRT CUDA Graph 下为 230ms；Ash-Libero 分别为 810ms 和 221ms。也就是说，TensorRT 路径带来的收益是测试结果的一部分，不能将 PyTorch eager 延迟直接当作 TensorRT 部署预期。

同时，官方数据没有证明所有机器人控制回路都能稳定达到同样频率。它测量的是一次模型决策，不等同于完整系统的端到端控制周期。相机采集、预处理、动作执行、碰撞检测、规划器和系统调度都可能继续占用时间。

## 迁移时的验证顺序

从原始 π0.5 迁移到 Ash，不建议直接替换权重后接入电机。可以按四个阶段检查。

### 第一阶段：确认模型和许可

下载对应模型仓库后，先检查模型卡、配置文件和 LICENSE。官方发布信息显示：

- Ash-Droid 为 1.51B 参数，权重文件约 3.02GB。
- Ash-Libero 为 1.46B 参数，权重文件约 2.92GB。
- 年营收低于 2000 万美元的组织，可将两模型用于包括商业用途在内的使用。
- 年营收达到或超过该门槛的组织，不应默认商业使用免费；需要查看仓库许可条款并获取相应商业许可。

这不是部署参数问题，而是上线前的合规检查。尤其要确认使用模型的组织主体，而不是只看个人开发环境。

### 第二阶段：确认输入输出接口

核对以下项目是否与现有系统一致：

- 相机数量和图像尺寸；
- 文本指令格式；
- 动作空间定义；
- DROID 与 LIBERO 对应的动作块长度；
- 是否需要针对自己的机械臂重新微调；
- 推理结果如何转换为低层控制命令。

官方测试使用了两张 224×224 图像、64-token 指令和动作块输出，但这并不代表你的机器人可以不做接口适配。模型能够完成推理，只说明计算路径可运行，不代表控制接口天然兼容。

### 第三阶段：测量内存和延迟

在目标板上分别记录：

- TensorRT engine 构建阶段的峰值内存；
- 加载模型后的常驻内存；
- 单次决策峰值内存；
- 连续运行时的内存变化；
- 预热后的中位延迟；
- 长时间运行是否出现内存增长；
- 机器人其他进程同时运行时的剩余内存。

建议先在不连接执行器的情况下进行连续推理验证，再接入真实控制链路。官方测试对 Jetson 使用了 20 次预热后的 100 次计时决策，并在 `MAXN_SUPER` 功耗模式下做了 330 秒连续运行验证（整板约 21.3～21.8W）；这可以作为测试思路，但不应被理解为你的系统已经得到同样稳定性。

### 第四阶段：验证任务效果

Ash 的任务成功率数据来自公开仿真 benchmark，而不是受控的真实机器人对比。官方材料报告 Ash-Droid 在 MolmoSpaces 和 RoboLab、Ash-Libero 在 LIBERO-PRO 上的测试结果，但这些结果不能直接替代你自己的硬件验收。

实际验证至少应覆盖：

- 训练场景内任务；
- 光照、物体位置和背景变化；
- 指令改写；
- 相机视角变化；
- 连续失败后的恢复行为；
- 动作延迟对安全边界的影响。

对于机械臂，先使用限速、限位和急停机制验证，避免将仿真 benchmark 分数当作真实设备安全指标。

## 哪些“优化方案”不能直接混用？

需要避免把不同测试条件拼接成一个看似统一的结论。

第一，Jetson 数据使用 bf16 且未量化；不能拿 Raspberry Pi 5 上的 INT8 SmoothQuant 结果，直接推断 Ash 在 Jetson 上还能获得同样收益。材料明确给出的 INT8 数据只对应 Raspberry Pi 5 场景。

第二，官方还提到 PyTorch 团队后来用自定义管线在同一块板上跑通了原始 π0.5：JetPack 7.2.1、TensorRT 11 和 ExecuTorch，把模型拆成共享 GPU 内存的多个程序，报告 50 动作块约 450ms、5.4GB。官方明确说双方软件和设置不同，数字不能直接比较，因此不能拿来和 Ash 的 230ms 或 221ms 作等价比较。

第三，权重大小、峰值内存和吞吐不是同一个指标。部署时应优先看目标硬件上的峰值内存和连续运行表现，而不是只比较参数量。

## 最终决策清单

如果你的目标是 Jetson Orin Nano Super 8GB 本地部署，可以按下面的顺序做决定：

- [ ] 已确认设备确实是 Jetson Orin Nano Super 8GB。
- [ ] 已记录 JetPack、CUDA、PyTorch 和 TensorRT 版本。
- [ ] 原始 π0.5 的 stock PyTorch/TensorRT 内存错误已被复现或确认。
- [ ] 通用真实机器人任务优先评估 Ash-Droid。
- [ ] LIBERO 仿真桌面任务优先评估 Ash-Libero。
- [ ] 首轮复现使用 bf16、batch size 1、TensorRT CUDA Graph。
- [ ] 已测量模型之外的系统内存占用。
- [ ] 已验证连续运行，而不只是单次推理。
- [ ] 已核对动作空间、相机输入和文本指令接口。
- [ ] 已在真实硬件上进行限速、限位和急停验证。
- [ ] 已检查 LICENSE，确认组织营收条件下的商业使用权限。
- [ ] 未把仿真成功率直接当作真实机器人成功率。

截至发稿时的 **OpenLux 公开模型目录**，没有匹配到 Ash-Droid 或 Ash-Libero 条目；因此不应把 OpenLux 目录状态当作模型已上线或可直接调用的证明。需要 API 目录核验时，可使用[注册并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=jetson-orin-nano-8gb-pi05-out-of-memory-ash&utm_content=footer)，但本地部署仍应以模型仓库、LICENSE 和目标硬件实测为准。

## 官方一手来源

- https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model
- Ash-Droid 模型仓库：https://huggingface.co/MultiverseComputingCAI/Ash-DROID
- Ash-Libero 模型仓库：https://huggingface.co/MultiverseComputingCAI/Ash-LIBERO

## 同专题文章

- [LangChain ChatAnthropic 怎么接入 Claude 中转 API：base_url、ANTHROPIC_API_URL、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/langchain-chatanthropic-relay-api-base-url-setup/)
- [在 Amazon Bedrock 部署 Claude Managed Agents，谁运行、谁计费、谁控制访问？](https://a37836323.github.io/openlux-api-guides/news/amazon-bedrock-claude-managed-agents-iam-billing/)
- [Olmicro 2.7B 跑 64K 上下文要多少显存？](https://a37836323.github.io/openlux-api-guides/news/olmicro-2-7b-64k-context-memory/)
- [smolagents 怎么接入 OpenAI 兼容中转 API 调用 GPT、Claude 模型：OpenAIModel 的 api_base、Key 与模型设置](https://a37836323.github.io/openlux-api-guides/news/smolagents-openaimodel-relay-api-base-url-setup/)
- [Hugging Face Chat UI 怎么接入 OpenAI 兼容中转 API：OPENAI_BASE_URL、Key 与模型设置（npm / Docker）](https://a37836323.github.io/openlux-api-guides/news/huggingface-chat-ui-relay-api-openai-base-url-setup/)
- [LangChain OpenAIEmbeddings 怎么接中转 API 的嵌入模型：base_url、check_embedding_ctx_length、text-embedding-3 与 dimensions 设置](https://a37836323.github.io/openlux-api-guides/news/langchain-openaiembeddings-relay-api-base-url-setup/)

[查看「其他模型与通用实践」全部文章](https://a37836323.github.io/openlux-api-guides/topics/general/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
