-----

| Title     | LM Frontier HybridArchitecture                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:52:48Z`                                 |
| Updated @ | `2026-12-02T12:52:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1177) |

-----

# 混合架构 Jamba

纯 Transformer 在长序列上 KV Cache 与计算昂贵，纯 SSM / 线性模型又在**精确检索**上不足。**混合架构**把
\*\*Attention 层与 Mamba / 线性递归层（常再加
MoE）\*\*交错堆叠，取各家之长。\*\*Jamba（AI21，2024）\*\*是首个生产级大规模混合
Mamba-Transformer-MoE 模型。属于 [LM RoadMap](0858_LM_RoadMap.md)，组件见 [Mamba
与状态空间模型](1169_LM_Frontier_Mamba.md)、[线性注意力](1171_LM_Frontier_LinearAttention.md)、[MoE
新进展](1170_LM_Frontier_MoE.md)。

## 设计动机

| 组件                     | 优势                        | 劣势                           |
| ---------------------- | ------------------------- | ---------------------------- |
| **Attention**          | 精确检索、上下文学习强、成熟            | $O(n^2)$ 计算、KV Cache 随长度线性增长 |
| **Mamba / SSM / 线性递归** | $O(n)$、固定大小状态、长序列吞吐高、内存恒定 | 精确回忆与 ICL 较弱                 |
| **MoE**                | 扩大容量而不增加激活计算              | 显存需装下全部专家、通信复杂               |

表中三列：组件、优势、劣势。混合的论点：**少量注意力层**足以提供检索 / ICL 能力，大部分层用高效递归层降低成本。

## Jamba 架构

``` mermaid
flowchart TD
    subgraph JambaBlock["Jamba 块（8 层）"]
      L1["Mamba + MLP"] --> L2["Mamba + MoE"] --> L3["Mamba + MLP"] --> L4["Attention + MoE"] --> L5["Mamba + MLP"] --> L6["Mamba + MoE"] --> L7["Mamba + MLP"] --> L8["Mamba + MoE"]
    end
```

图中：以 8 层为一个 Jamba 块，**Attention : Mamba = 1 : 7**，MoE 每隔一层替换 MLP；块重复堆叠。

关键参数（Jamba v0.1）：

  - **总参数 52B，激活 12B**；**16 个专家，Top-2**；
  - **256K 上下文**，**单张 80GB GPU 可处理 140K token**；
  - KV Cache 只来自少量注意力层，**KV Cache 仅为同尺寸 Transformer 的约 1/8**（如 256K
    上下文：Jamba 4GB vs Mixtral 32GB、LLaMA-2 70B 128GB）；
  - **无需显式位置编码**（Mamba 层提供隐式位置信息，注意力层不用 RoPE）；
  - 长上下文吞吐显著高于同规模 Transformer（论文报告在 128K 上约 3×）。

**Jamba 1.5（Mini 52B / Large 398B，94B 激活）**：规模扩展，引入 **ExpertsInt8
量化**（仅对 MoE 与 MLP 权重做 INT8，使 Large 能在 8×80GB 上服务 256K 上下文），并在
RULER 上取得出色的**有效上下文长度**。

训练观察（消融）：

  - **纯 Mamba 在 ICL / 格式遵循上不如 Transformer**（IMDB / QuAC / NarrativeQA
    少样本任务上出现"不遵循格式"现象），**加入少量注意力层即可恢复**；混合模型优于纯 Mamba 或纯
    Transformer；
  - **Mamba 层间需 RMSNorm** 稳定大规模训练（出现过大激活尖峰）；
  - 注意力 : Mamba 比例 1:3 与 1:7 效果相近，**1:7 更省 KV 与算力**；
  - MoE 在混合架构上同样有效。

## 其他混合架构

| 模型                                             | 组成                                                     | 特点                                                           |
| ---------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------ |
| **Zamba / Zamba2（Zyphra）**                     | Mamba 主体 + **共享的注意力块**（参数复用）                           | 小模型（1.2B–7B）高效，边缘友好                                          |
| **Samba（微软）**                                  | Mamba + **滑动窗口注意力（SWA）** + MLP 交错                      | 理论上无限长度外推，3.8B 模型 1M 上下文                                     |
| **Hymba（NVIDIA）**                              | **同一层内**并行 Attention 头 + SSM 头，加可学习"元 token"           | 1.5B 超越同尺寸模型                                                 |
| **Nemotron-H（NVIDIA）**                         | **大量 Mamba-2 + 约 8% 注意力层**，8B / 47B / 56B              | 推理吞吐最高达同尺寸 Transformer 的 3×；支持 FP8 训练；Nemotron-Nano-v2 推理模型  |
| **Falcon-H1（TII）**                             | 每个块内并行 Attention + Mamba-2                             | 0.5B–34B                                                     |
| **Granite 4.0（IBM）**                           | Mamba-2 : Transformer ≈ 9 : 1 + MoE（Tiny / Small）      | 企业友好，显存占用相对 Transformer 降 70%+                               |
| **Qwen3-Next（80B-A3B）**                        | **Gated DeltaNet : Gated Attention = 3 : 1** + 高稀疏 MoE | 线性层 + 全注意力混合，长上下文吞吐 10×+                                     |
| **Kimi Linear**                                | Kimi Delta Attention（改进 Gated DeltaNet）+ MLA，约 3 : 1   | KV 缓存减 75%，解码最高 6×                                           |
| **MiniMax-M1**                                 | Lightning Attention : Softmax ≈ 7 : 1 + MoE            | 456B / 45.9B 激活，1M 上下文                                       |
| **RecurrentGemma / Griffin（DeepMind）**         | 门控线性递归（RG-LRU）+ **局部注意力**交错                            | 2B / 9B                                                      |
| **Gemma 3 / gpt-oss / Llama 4（"软混合"）**         | 全注意力 + **滑动窗口注意力 / NoPE 层**交错                          | 不引入递归层，仅混合不同注意力，见 [长上下文新方法](1174_LM_Frontier_LongContext.md) |
| **LFM2（Liquid AI）**                            | 门控短卷积 + 少量 GQA 注意力                                     | CPU / 端侧极速                                                   |
| **Mamba-in-the-Llama / Llamba / LoLCATs / M1** | **从预训练 Transformer 蒸馏 / 转换**为混合                        | 低成本获得线性推理                                                    |

表中三列：模型、组成、特点。

## 混合设计空间

| 维度               | 选项                                                | 经验                                               |
| ---------------- | ------------------------------------------------- | ------------------------------------------------ |
| **注意力比例**        | 1:3、1:7、约 8%–25%                                  | 约 **1/8 – 1/4** 注意力层足够；太少则检索 / ICL 退化            |
| **注意力位置**        | 均匀穿插 / 集中在中后层 / 首层 + 末层                           | 均匀较稳；研究显示中后层注意力更关键                               |
| **层内并行 vs 层间交错** | Hymba / Falcon-H1 层内并行；Jamba / Nemotron-H 层间交错    | 并行融合表达强，实现复杂                                     |
| **递归层类型**        | Mamba-1 / Mamba-2 / GLA / Gated DeltaNet / 门控线性递归 | **Delta 规则类回忆能力更强**，Mamba-2 训练 / 推理更硬件友好         |
| **注意力类型**        | 全注意力（GQA / MLA）/ 滑动窗口 / 稀疏                        | 滑动窗口 + 全局层是简单有效组合                                |
| **MoE**          | 与 MLP 交替使用                                        | 提升容量，增加部署复杂度，见 [MoE 压缩](1038_LM_Compress_MoE.md) |
| **位置编码**         | 注意力层 NoPE / RoPE                                  | 递归层提供位置信息，注意力层可省略 RoPE（Jamba），部分模型仍用 RoPE        |

表中三列：维度、选项、经验。

## 推理与部署

| 特性           | 说明                                                                                                                                                        |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **状态管理**     | 递归层维护**固定大小状态**（每序列常数内存），注意力层仍有 KV Cache；缓存管理器需同时处理两类状态                                                                                                   |
| **前缀缓存**     | 递归状态**不能截取任意前缀**，只能在检查点保存；vLLM 等对混合模型的 Prefix Cache 采用"块对齐的状态快照"，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)                                           |
| **批处理 / 调度** | 注意力层受 KV 影响并发，递归层不受长度影响——**总体并发显著提高**；Prefill 用分块算法                                                                                                       |
| **内核**       | `mamba-ssm`、`causal-conv1d`、`flash-linear-attention`（fla）等专用 Triton / CUDA kernel；与 FlashAttention 并存，见 [FlashAttention](0999_LM_Infer_FlashAttention.md) |
| **量化**       | Jamba 的 ExpertsInt8；递归层对量化更敏感（状态累积误差），常保持较高精度；见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)                                                          |
| **引擎支持**     | vLLM / SGLang / TensorRT-LLM / llama.cpp 逐步支持 Jamba、Nemotron-H、Granite 4.0、Qwen3-Next、Falcon-H1、LFM2，见 [vLLM](1015_LM_Infer_vLLM.md)                      |
| **并行训练**     | 张量并行需对 Mamba 层专门实现；序列 / 上下文并行对递归层需状态传递（SSD 分块）                                                                                                            |

表中两列：特性、说明。

**收益估算**：设 $L$ 层中有 $r$ 比例为注意力层，KV Cache 相对纯 Transformer 约为 $r$ 倍：

$$ \\text{KV}*{\\text{hybrid}}\\approx
r\\cdot\\text{KV}*{\\text{Transformer}} $$

其中：$r$ 是注意力层占比（Jamba 为 1/8 = 12.5%）；递归层的固定状态在长序列下可忽略。因此 256K 上下文时，Jamba
的 KV 约为同尺寸 Transformer 的 1/8，并发能力提升相应倍数，见 [KV Cache
压缩](1028_MO_Quantization_LLM_KVCompression.md)。

## 评估

  - **质量**：与同规模、同数据的 Transformer / 纯 Mamba 对照（通用基准 + 少样本 ICL + 推理 + 代码）；
  - **长上下文检索 / 推理**：RULER、NIAH、NoLiMa、LongBench v2，关注**有效长度**，见
    [长上下文评测](1148_LM_Eval_LongContext.md)；
  - **效率**：吞吐 vs 序列长度曲线、KV / 状态显存、并发上限、TTFT / TPOT，见
    [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)；
  - **训练效率**：同算力下的 loss / 下游；
  - **稳定性**：大规模训练的 loss 尖峰（Jamba 需 RMSNorm / 激活控制），见 [Loss Spike
    排查](0954_LM_Train_LossSpike.md)。

## 何时选择混合架构

| 场景                                             | 建议                                                 |
| ---------------------------------------------- | -------------------------------------------------- |
| **长上下文 + 高并发 + 显存受限**                          | 混合架构（KV 小、吞吐高）                                     |
| **对检索 / ICL / 通用质量要求最高，部署栈已围绕 Transformer 优化** | Transformer + GQA / MLA + 稀疏 / 滑动窗口                |
| **想低成本把现有 Transformer 变高效**                    | 蒸馏 / 转换为混合，见 [蒸馏小模型实战](1036_MO_KD_LLM_Practice.md) |
| **端侧 / 边缘（CPU）**                               | LFM2、Granite Nano、Zamba2 等小型混合                     |
| **需要成熟生态与最多工具支持**                              | 目前仍以 Transformer 为主；混合在快速追赶                        |

表中两列：场景、建议。

## 趋势

  - 2025 年起，\*\*"线性 / 递归层 + 少量全注意力 +
    MoE"\*\*成为超高效大模型的新范式（Qwen3-Next、Kimi
    Linear、MiniMax-M1、Nemotron-H、Granite 4.0）；
  - **Delta 规则类递归层**取代纯 Mamba 的趋势（更强回忆）；
  - **混合 + 稀疏注意力 + MTP + FP8/FP4**的全栈效率设计，见 [多 Token
    预测](1175_LM_Frontier_MultiTokenPrediction.md)；
  - 推理模型的**长思维链**使"低成本长上下文解码"需求更强，混合架构受益；
  - 开放问题：最优比例与放置、长度泛化、RL 训练中的稳定性、工具生态。

## Reference

  - [Jamba: A Hybrid Transformer-Mamba Language
    Model](https://arxiv.org/abs/2403.19887) /
    [Jamba-1.5](https://arxiv.org/abs/2408.12570)
  - [Nemotron-H: A Family of Accurate and Efficient Hybrid
    Mamba-Transformer Models](https://arxiv.org/abs/2504.03624)
  - [Samba: Simple Hybrid State Space Models for Efficient Unlimited
    Context Language Modeling](https://arxiv.org/abs/2406.07522)
  - [Hymba](https://arxiv.org/abs/2411.13676) /
    [Zamba2](https://arxiv.org/abs/2411.15242)
  - [Falcon-H1](https://arxiv.org/abs/2507.22448)
  - [Griffin: Mixing Gated Linear Recurrences with Local
    Attention](https://arxiv.org/abs/2402.19427)
  - [Qwen3-Next](https://qwen.ai/blog?id=4074cca80393150c248e508aa62983f9cb7d27cd)
    / [Kimi Linear](https://arxiv.org/abs/2510.26692)
  - [An Empirical Study of Mamba-based Language
    Models](https://arxiv.org/abs/2406.07887)
