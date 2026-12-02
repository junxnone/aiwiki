-----

| Title     | LM Frontier Mamba                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:52:20Z`                                 |
| Updated @ | `2026-12-02T12:52:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1169) |

-----

# Mamba 与状态空间模型

**状态空间模型（SSM）**用一个固定大小的**隐状态**递归地压缩历史，推理复杂度对序列长度**线性**、每步 $O(1)$ 内存，是
Transformer（$O(n^2)$ 注意力、KV Cache 随长度线性增长）的重要替代 / 补充。**Mamba**（Gu & Dao,
2023）引入\*\*选择性（输入相关）\*\*机制，使 SSM 在语言建模上首次逼近 Transformer。属于 [LM
RoadMap](0858_LM_RoadMap.md)，对照见
[线性注意力](1171_LM_Frontier_LinearAttention.md)、[RWKV 与
RetNet](1173_LM_Frontier_RWKV.md)。

## 状态空间模型基础

连续系统 $h'(t)=Ah(t)+Bx(t),\\ y(t)=Ch(t)$，离散化（步长 $\\Delta$，零阶保持）后成为线性递归：

$$ h\_t=\\bar A,h\_{t-1}+\\bar B,x\_t,\\qquad y\_t=C,h\_t,\\qquad \\bar
A=e^{\\Delta A},\\ \\ \\bar B=(\\Delta A)^{-1}(e^{\\Delta A}-I),\\Delta
B $$

其中：$x\_t$ 是输入；$h\_t\\in\\mathbb{R}^{N}$ 是隐状态（$N$ 通常 16）；$\\Delta$
是离散步长；$A,B,C$ 是参数。该式有**两种等价计算形式**：

  - **递归形式**：每步更新隐状态——推理 $O(1)$ / token，无 KV Cache；
  - **卷积形式**：展开为长卷积核 $K=(CB,CAB,CA^2B,\\dots)$，**训练时可并行**（FFT 卷积，S4 / H3
    的做法）。

线性时不变（LTI）的 S4 能高效建模长程依赖，但**对"选择记住 /
忽略什么"无能为力**（参数不随输入变化），在语言等离散信息密集模态上弱于
Transformer。

## Mamba：选择性状态空间（S6）

**核心改动**：让 $\\Delta,B,C$ 成为**输入的函数**（输入相关 / 选择性）：

$$ B\_t=\\text{Linear}\_B(x\_t),\\quad
C\_t=\\text{Linear}*C(x\_t),\\quad
\\Delta\_t=\\text{softplus}\\big(\\text{Linear}*\\Delta(x\_t)\\big) $$

其中：$\\Delta\_t$ 大 → 更多关注当前输入（"重置 / 写入"）；$\\Delta\_t$ 小 →
保持旧状态（"忽略当前"）。这赋予模型**内容感知的遗忘与记忆**（类似门控
RNN），解决选择性复制、归纳头等任务。代价：**模型不再是 LTI，无法用卷积并行**——Mamba
用\*\*硬件感知的并行扫描（Parallel Scan）\*\*算法，在 GPU SRAM
内融合计算，避免把大状态写回显存（类似 FlashAttention 的思想）。

``` mermaid
flowchart LR
    X["输入 x_t"] --> P["线性投影 + 因果 1D 卷积 + SiLU"] --> S["选择性 SSM：Δ_t、B_t、C_t 由输入生成；h_t = Ā h_{t-1} + B̄ x_t"] --> G["门控分支（SiLU）逐元素相乘"] --> O["输出投影"]
```

图中：Mamba 块融合了 H3 / 门控 MLP 的结构——一支做选择性 SSM，另一支做门控；整个网络由重复的 Mamba
块堆叠，无注意力、无独立 MLP 块。

## Mamba-2 与 SSD

**Mamba-2（2024，"Transformers are SSMs"）**提出**结构化状态空间对偶（SSD）**：证明 SSM
与（带结构化掩码的）**线性注意力**是同一类模型的两种计算方式。把 $A$
限制为**标量乘单位阵**后，可用\*\*矩阵乘法（Tensor
Core 友好）\*\*的分块算法实现——训练比 Mamba-1 快 2–8×，并能把状态维度 $N$ 提到 64–256。同时借鉴多头 /
分组头设计，向 Transformer 的工程生态（张量并行、序列并行）靠拢。

## 优势与劣势

| 维度                  | Mamba / SSM                                       | Transformer                                                           |
| ------------------- | ------------------------------------------------- | --------------------------------------------------------------------- |
| 训练复杂度               | $O(n)$（并行扫描 / SSD）                                | $O(n^2)$（FlashAttention 降显存，计算仍二次）                                    |
| 推理每 token           | **$O(1)$ 时间与内存**（固定大小状态）                          | $O(n)$（读 KV Cache），内存随长度增长                                            |
| 长序列吞吐               | **显著更高**（较同规模 Transformer 约 3–5×），内存恒定            | KV 显存随长度膨胀，见 [KV Cache 压缩](1028_MO_Quantization_LLM_KVCompression.md) |
| **精确回忆 / 上下文检索**    | **弱**：有限状态必须压缩历史，难以做精确的"复制 / 检索第 k 个 token"       | 强：注意力可直接访问任意历史                                                        |
| **上下文学习（ICL）/ 少样本** | 较弱（纯 SSM 在 MMLU、5-shot 等任务上落后）                    | 强                                                                     |
| 语言建模质量（同规模）         | 接近（Mamba 3B 与 Transformer 6B 相当，在困惑度与常识任务上）       | 基线                                                                    |
| 长度外推                | 较好（可处理百万 token），但**检索类任务长度泛化不稳**                  | 依赖位置编码外推                                                              |
| 生态与优化               | 较新：kernel（`mamba-ssm`、`causal-conv1d`）、推理引擎支持逐步完善 | 极其成熟                                                                  |

表中三列：维度、Mamba / SSM、Transformer。

核心结论：**固定大小状态是效率来源，也是能力瓶颈**——在需要**精确长上下文检索**的任务（大海捞针、多查询联想回忆、复制）上，纯 SSM
劣于注意力（Jelassi et al. "Repeat After Me"；RULER 评测），见
[长上下文评测](1148_LM_Eval_LongContext.md)。

## 混合架构：兼得两家之长

实践中**以 SSM 为主 + 少量注意力层**的混合架构表现最好，见 [混合架构
Jamba](1177_LM_Frontier_HybridArchitecture.md)：

  - **Jamba（AI21）**：Mamba + Attention + MoE，比例约 7:1，256K 上下文，单卡 80GB 可跑；
  - **Zamba / Zamba2、Samba（微软：Mamba + 滑动窗口注意力）、Hymba（NVIDIA：同一层内并行
    attention + SSM 头）、Nemotron-H（NVIDIA：大量 Mamba-2 +
    少量注意力）、Falcon-H1、Granite 4.0（IBM：Mamba-2 /
    Transformer 混合 + MoE）**；
  - 经验：保留约 **1/8–1/6 的注意力层**即可补足检索能力，同时保持大部分推理效率。

## 其他 SSM / 线性递归模型

  - **S4 / S4D / S5 / H3 / Hyena（长卷积）/ MEGA / RetNet / RWKV / Griffin /
    RecurrentGemma（门控线性递归 + 局部注意力）/ xLSTM / Titans / DeltaNet / Gated
    DeltaNet**，大多属于"线性递归 + 并行训练"家族，见
    [线性注意力](1171_LM_Frontier_LinearAttention.md)、[RWKV 与
    RetNet](1173_LM_Frontier_RWKV.md)；
  - **Mamba 在多模态与其他领域**：Vision Mamba（Vim）、VMamba、视频、音频（Mamba-based TTS /
    ASR）、基因组（Caduceus / HyenaDNA 超长序列）、时间序列，见
    [时序基础模型](1188_LM_Frontier_TimeSeries.md)；
  - **Mamba 蒸馏 / 转换**：把预训练 Transformer 蒸馏成 Mamba /
    混合（Mamba-in-the-Llama、LoLCATs、Llamba），低成本获得线性推理。

## 使用与部署

``` python
from transformers import AutoTokenizer, AutoModelForCausalLM
tok = AutoTokenizer.from_pretrained("state-spaces/mamba-2.8b-hf")
model = AutoModelForCausalLM.from_pretrained("state-spaces/mamba-2.8b-hf", torch_dtype="auto", device_map="auto")
out = model.generate(**tok("状态空间模型的优势是", return_tensors="pt").to(model.device), max_new_tokens=60)
```

  - 推理引擎：**vLLM / SGLang 已支持 Mamba-2 与混合模型**（状态缓存取代 KV Cache）；llama.cpp
    支持 Mamba / Jamba / Granite-Hybrid；
  - **状态缓存管理**与前缀缓存：SSM 的"状态"可缓存但**不能像 KV 那样截取子前缀**，前缀复用只能在固定检查点，见
    [Prefix Cache](1002_LM_Infer_PrefixCache.md)；
  - 量化：SSM 对量化更敏感（递归累积误差、离群值），需专门处理，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
  - 训练：`mamba-ssm` CUDA kernel、与 FSDP / 张量并行的适配有限，需关注版本与硬件。

## 何时选择

| 场景                            | 建议                                                 |
| ----------------------------- | -------------------------------------------------- |
| **超长序列、低延迟、边缘 / 显存受限**        | SSM / 混合模型（恒定内存）                                   |
| **需要强检索 / ICL / 通用对话质量，生态优先** | Transformer（GQA / MLA）                             |
| **折中：长上下文 + 吞吐**              | **混合（Mamba + 少量注意力）**                              |
| **流式处理 / 无限上下文（语音、传感器、基因组）**  | SSM                                                |
| **已有强 Transformer 想降成本**      | 蒸馏 / 转换为混合，见 [蒸馏小模型实战](1036_MO_KD_LLM_Practice.md) |

表中两列：场景、建议。

## 研究前沿

  - **Mamba-3 / Gated DeltaNet / Titans（测试时记忆）**：更强的状态更新规则（Delta
    rule）提高回忆能力；
  - **状态扩容与稀疏注意力补强**；
  - **推理模型 + 线性架构**（长思维链的推理成本）；
  - **缩放律**与大规模预训练（Nemotron-H 8B–56B、Jamba 1.5 Large 398B MoE）验证；
  - 与 [扩散语言模型](1172_LM_Frontier_DiffusionLM.md)、[MoE
    新进展](1170_LM_Frontier_MoE.md) 等非自回归 / 稀疏方向结合。

## Reference

  - [Mamba: Linear-Time Sequence Modeling with Selective State
    Spaces](https://arxiv.org/abs/2312.00752)
  - [Transformers are SSMs: Generalized Models and Efficient Algorithms
    Through Structured State Space Duality
    (Mamba-2)](https://arxiv.org/abs/2405.21060)
  - [Efficiently Modeling Long Sequences with Structured State Spaces
    (S4)](https://arxiv.org/abs/2111.00396)
  - [Jamba](https://arxiv.org/abs/2403.19887) /
    [Nemotron-H](https://arxiv.org/abs/2504.03624)
  - [Repeat After Me: Transformers are Better than State Space Models at
    Copying](https://arxiv.org/abs/2402.01032)
  - [An Empirical Study of Mamba-based Language
    Models](https://arxiv.org/abs/2406.07887)
