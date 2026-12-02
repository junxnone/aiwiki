-----

| Title     | LM Frontier DiffusionLM                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:52:30Z`                                 |
| Updated @ | `2026-12-02T12:52:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1172) |

-----

# 扩散语言模型

主流 LLM 是**自回归（AR）**：从左到右逐 token 生成。**扩散语言模型（Diffusion LM, dLLM）**把扩散 /
掩码去噪思想用到离散文本：从**全掩码序列**出发，经多步**并行去噪**还原文本，能**并行生成多个
token、双向建模、可编辑**。2025 年 **LLaDA、Mercury（Inception
Labs）、Gemini Diffusion、Dream** 等使其成为自回归之外的重要探索。属于 [LM
RoadMap](0858_LM_RoadMap.md)，图像扩散见 [SDXL 与
SD3](1135_LM_Diffusion_SDXLSD3.md)。

## 动机：自回归的局限

| 局限              | 说明                                                                               |
| --------------- | -------------------------------------------------------------------------------- |
| **串行解码**        | 每步只出 1 个 token，Decode 受访存限制，见 [Prefill 与 Decode](0993_LM_Infer_PrefillDecode.md) |
| **单向因果**        | 只看左侧上下文；"**逆转诅咒**"（训练过"A 是 B 的母亲"，却答不出"B 的母亲是谁"）                                 |
| **难以全局规划 / 修改** | 已生成的 token 不可回头改；错误累积（暴露偏差）                                                      |
| **可控性**         | 难以做填空、约束生成、局部编辑                                                                  |

扩散 LM
的潜在优势：**并行生成**（每步更新多个位置）、**双向注意力**、**任意位置填充**、**测试时可迭代精修**、**可控生成**。

## 离散扩散的基本方法

### 掩码扩散（Masked Diffusion，主流）

**前向过程**：对序列 $x\_0$ 的每个 token 以概率 $t$ 独立替换为 `[MASK]`，$t\\sim
U\[0,1\]$（$t=1$ 全掩码）。**反向过程**：模型 $p\_\\theta$（**无因果掩码的
Transformer**）预测被掩码位置的原 token。训练目标（LLaDA）：

$$ \\mathcal{L}(\\theta)=-\\mathbb{E}*{t\\sim
U\[0,1\],,x\_0,,x\_t}\\Big\[\\frac{1}{t}\\sum*{i=1}^{L}\\mathbb{1}\\big\[x\_t^i=\\text{\[MASK\]}\\big\]\\log
p\_\\theta\\big(x\_0^i\\mid x\_t\\big)\\Big\] $$

其中：$x\_t$ 是以掩码率 $t$ 加噪后的序列；$L$ 是序列长度；只对被掩码位置计损失；$1/t$
使其成为对数似然的**上界**（有原则的生成模型目标）。可视作**随机掩码率的
BERT / MLM 训练**，所以可以复用预训练 Transformer 与 SFT 流程。

``` mermaid
flowchart LR
    A["全掩码序列 [M][M][M][M][M][M]"] --> B["第 1 步：预测所有位置，保留高置信 token，其余重新掩码"] --> C["第 2 步：继续去噪 …"] --> D["… 若干步后得到完整文本"]
```

图中：从全掩码开始，每步并行预测所有被掩码位置，按置信度（或随机）**保留一部分**、**重新掩码其余**，迭代直到无掩码。

### 采样与"重掩码"策略

  - **步数 vs 质量**：步数 = 序列长度即退化为逐 token；步数 \< 长度即**并行解码**，每步多个
    token，质量随并行度增加而下降；
  - **置信度重掩码（Low-confidence remasking）**：每步保留预测概率高的位置，对低置信位置重掩码（LLaDA
    默认）；
  - **半自回归 / 分块（Semi-AR / Block
    diffusion）**：长序列分块，**块内扩散、块间自回归**（**BD3-LM、LLaDA
    的 block 解码、Fast-dLLM**），可复用 KV Cache、支持变长生成；
  - **随机 / 熵序、自适应并行（Dream / Fast-dLLM / dParallel）**。

### 其他离散扩散形式

  - **连续空间扩散（Diffusion-LM、CDCD、Plaid）**：在词嵌入 / 单纯形上做高斯扩散，再取整——在大规模上不如离散；
  - **吸收态 / 均匀 / SEDD（得分熵）**：Score Entropy Discrete
    Diffusion；\*\*MDLM（Masked Diffusion LM）\*\*简化并证明掩码扩散的有效；
  - **自回归 + 扩散混合**：用 AR 模型初始化扩散模型（**DiffuLLaMA / Dream** 把预训练 AR
    权重改造成扩散模型），节省预训练。

## 代表工作

| 模型                                                                                                     | 说明                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **D3PM（2021）、Diffusion-LM（2022）、SEDD（2023）、MDLM（2024）**                                                | 离散 / 掩码扩散的理论与方法奠基                                                                                                                                  |
| **LLaDA（人大 / 蚂蚁，2025）**                                                                                | **8B 规模从零预训练的掩码扩散 LLM**（约 2.3T token），经 SFT 后在 MMLU、GSM8K 等上与 LLaMA3-8B 相当，缓解**逆转诅咒**（逆转诗歌任务超过 GPT-4o）；LLaDA 1.5（偏好优化 VRPO）、LLaDA-V（多模态）、LLaDA-MoE |
| **Dream 7B（港大 / 华为）**                                                                                  | 用 Qwen2.5 初始化，扩散训练；复杂规划任务（数独、倒数游戏）强                                                                                                                |
| **Mercury / Mercury Coder（Inception Labs）**                                                            | **商用扩散 LLM**，面向代码，宣称 **1000+ tokens/s**（H100 上）                                                                                                    |
| **Gemini Diffusion（Google DeepMind）**                                                                  | 实验性文本扩散模型，宣称约 1000–2000 tokens/s，代码 / 数学接近 Gemini 2.0 Flash-Lite                                                                                   |
| **Seed Diffusion（字节）、DiffuCoder（苹果）、TraDo / SDAR、Fast-dLLM（NVIDIA）、dKV-Cache、Block Diffusion（BD3-LM）** | 代码扩散、推理加速与缓存                                                                                                                                       |
| **SMDM / 缩放研究**                                                                                        | 掩码扩散的缩放律略逊于 AR（约需 16× 算力追平 AR 的似然），但下游任务差距更小                                                                                                       |

表中两列：模型、说明。

## 推理效率：真的更快吗？

潜在加速来源：**每步并行更新多位置**。但要对比的是**总 NFE（前向次数）与每次前向成本**：

  - 标准 dLLM 每步对**全序列**做**双向注意力**（无法直接用 AR 的 KV Cache），单步成本约等于 AR 的一次
    **Prefill**；若需要 $T$ 步，总成本 $\\approx T\\times$ Prefill；
  - 仅当 $T\\ll L$（并行度高）且质量保持时才赢；**Decode 受访存限制**的 AR 与 **算力受限**的扩散
    Prefill 式计算对 GPU 利用率的影响不同——扩散更能**吃满算力**，在**小批 / 低延迟**场景有优势，见
    [Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md)；
  - **加速技术**：**近似 KV 缓存**（dKV-Cache / Fast-dLLM：缓存已确定位置的
    K/V，块级缓存）、**置信度阈值并行解码**、**蒸馏少步（一致性蒸馏用于文本）**、**块扩散**、投机式验证；报告在多数基准上提速
    **3–30×** 同时质量略降；
  - 现状：开源 dLLM 在**实际吞吐**上尚未全面超越高度优化的 AR 引擎（vLLM / SGLang），见
    [vLLM](1015_LM_Infer_vLLM.md)；商用 Mercury / Gemini Diffusion
    的高速度来自**专有实现与硬件优化**。

## 能力特点与局限

**优势**：

1.  **双向 / 任意顺序**：填空（infilling）、编辑、约束满足、结构化输出更自然；
2.  **逆转诅咒缓解**：训练时无方向偏置；
3.  **可迭代修正**：多步精修，理论上可自纠错；
4.  **并行潜力**：代码 / 结构化文本很适合。

**局限**：

1.  **变长生成不自然**：需预设生成长度（或用块扩散 / EOS 预测 / 变长去噪）；
2.  **质量—速度权衡**：并行度越高，token 间依赖建模变弱（"并行解码的**依赖丢失**"，产生重复 / 不连贯，如重复词）；
3.  **缩放与训练成本**：似然建模效率略低于 AR，需更多算力；缺少成熟的\*\*RLHF / RLVR / 推理（长
    CoT）\*\*生态（LLaDA 1.5、d1、DiffuGRPO 正在探索 RL，见 [GRPO 与
    RLVR](0977_LM_FT_GRPO.md)）；
4.  **工程生态不成熟**：推理引擎、量化、前缀缓存、投机解码、工具调用多不适配；
5.  **长上下文与 KV 缓存**：双向注意力使缓存复用困难；
6.  **评测**：AR 与扩散的"同算力 / 同数据"公平比较困难。

## 研究方向

  - **块扩散（Block Diffusion）**：AR 与扩散的折中，兼顾缓存与并行；
  - **多模态统一**：**MMaDA、LLaDA-V、Muddit**——用同一扩散框架处理文本与图像；
  - **推理与 RL**：扩散推理模型（d1、TraceRL、Diffusion-of-Thought）、可验证奖励；
  - **连续 + 离散混合**（CALM / Continuous AR）、**Flow Matching 用于文本**（Discrete
    Flow Matching）；
  - **更好的并行解码**（学习解码顺序 / 置信度校准）；
  - **与 [MTP 多 Token
    预测](1175_LM_Frontier_MultiTokenPrediction.md)、[投机解码](1009_LM_Infer_MedusaEAGLE.md)**
    的关系：同样追求单步多 token，但 AR 路线保持因果。

## 使用建议

| 场景                        | 建议                                                  |
| ------------------------- | --------------------------------------------------- |
| **生产通用对话 / Agent / 工具调用** | 仍选自回归模型，生态与质量更成熟                                    |
| **低延迟代码补全 / 填空 / 结构化生成**  | 值得评估商用扩散模型（Mercury / Gemini Diffusion）与开源 Fast-dLLM |
| **研究 / 实验**               | LLaDA、Dream、MDLM 开源代码，可做 SFT / RL / 解码策略研究          |
| **需要双向 / 编辑能力**           | 扩散 LM 有天然优势                                         |

表中两列：场景、建议。

## Reference

  - [Large Language Diffusion Models
    (LLaDA)](https://arxiv.org/abs/2502.09992)
  - [Simple and Effective Masked Diffusion Language Models
    (MDLM)](https://arxiv.org/abs/2406.07524)
  - [Discrete Diffusion Modeling by Estimating the Ratios of the Data
    Distribution (SEDD)](https://arxiv.org/abs/2310.16834)
  - [Dream 7B](https://arxiv.org/abs/2508.15487)
  - [Block Diffusion: Interpolating Between Autoregressive and Diffusion
    Language Models](https://arxiv.org/abs/2503.09573)
  - [Fast-dLLM](https://arxiv.org/abs/2505.22618)
  - [Mercury: Ultra-Fast Language Models Based on
    Diffusion](https://arxiv.org/abs/2506.17298)
  - [Structured Denoising Diffusion Models in Discrete State-Spaces
    (D3PM)](https://arxiv.org/abs/2107.03006)
