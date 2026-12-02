-----

| Title     | LM Frontier LongContext                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:52:38Z`                                 |
| Updated @ | `2026-12-02T12:52:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1174) |

-----

# 长上下文新方法

从 4K 到 128K、1M、甚至
10M：长上下文能力近年飞速增长，靠的是**位置编码外推**、**高效注意力**、**训练配方**与**系统优化**的组合。本文盘点**最新方法**（评测见
[长上下文评测](1148_LM_Eval_LongContext.md)，推理侧见
[长上下文推理](1012_LM_Infer_LongContext.md)）。属于 [LM
RoadMap](0858_LM_RoadMap.md)。

## 技术全景

``` mermaid
flowchart TD
    A["长上下文"] --> B["位置编码与外推：RoPE 缩放 / YaRN / LongRoPE / NoPE / iRoPE / 频率策略"]
    A --> C["注意力效率：稀疏 / 线性 / 混合 / 滑动窗口 + 全局层 / MLA"]
    A --> D["训练配方：渐进长度、长文数据、序列并行、长度外推微调、合成长依赖"]
    A --> E["系统：Ring Attention / Context Parallel / KV 压缩与卸载 / 分块 Prefill"]
    A --> F["外部记忆：RAG、层次摘要、记忆工具、Agent 上下文管理"]
```

图中：长上下文是模型结构、训练、系统与应用层共同的产物；仅"把窗口开大"效果往往很差。

## 1\. 位置编码与外推

基础：[RoPE 位置编码](0896_LM_Basics_RoPE.md)。RoPE 对第 $m$ 个位置、第 $i$ 对维度的旋转角为
$m\\theta\_i$，$\\theta\_i=b^{-2i/d}$（$b$ 为基底）。

| 方法                                                     | 思路                                                                   | 要点                                                   |
| ------------------------------------------------------ | -------------------------------------------------------------------- | ---------------------------------------------------- |
| **位置插值 PI**                                            | 位置线性压缩 $m\\to m/s$                                                   | 需少量微调，高频分辨率损失，见 [长上下文微调](0967_LM_FT_LongContext.md)  |
| **NTK-aware / Dynamic NTK**                            | 放大基底 $b$，使高频保留、低频外推                                                  | 可零微调外推 2–4×                                          |
| **YaRN**                                               | **按频率分段缩放**（高频不动、低频插值、中间平滑过渡）+ **注意力温度修正** $\\sqrt{1/t}=0.1\\ln s+1$ | 仅需少量 token 微调，目前最常用                                  |
| **LongRoPE（微软）**                                       | **进化搜索**每个维度的最优缩放因子 + 渐进扩展                                           | 扩展到 2M                                               |
| **增大 RoPE 基底（ABF）**                                    | 预训练 / 继续训练时把 $b$ 从 $10^4$ 提到 $5\\times10^5$–$10^7$                   | LLaMA-3（500K）、Qwen2.5（1M）、Qwen3 等采用；**与继续长序列训练配合**最稳 |
| **DCA（Dual Chunk Attention）/ ChunkLlama**              | 把位置重映射为块内 + 块间相对位置，**免训练外推**                                         | Qwen2.5-1M 推理侧用于外推                                   |
| **NoPE（无位置编码）/ iRoPE（Llama 4）**                        | 部分层去掉位置编码（靠因果掩码隐式位置），与 RoPE 层**交错**；配合**推理时注意力温度缩放**                 | Llama 4 Scout 宣称 **10M** 上下文                         |
| **Self-Extend、LM-Infinite、StreamingLLM（A 形掩码 + sink）** | 免训练：局部窗口 + 全局 sink                                                   | 流式无限输入，但**中间信息丢失**                                   |
| **CoPE / FoPE / HoPE / PaTH**                          | 基于内容 / 傅里叶 / 数据依赖的位置编码研究                                             | 研究前沿                                                 |

表中三列：方法、思路、要点。

YaRN 的频率分段思想（$\\lambda\_i=2\\pi/\\theta\_i$ 为波长，$L$
为原训练长度，$\\alpha,\\beta$ 为阈值）：

$$
\\theta\_i'=\\big(1-\\gamma(r\_i)\\big)\\frac{\\theta\_i}{s}+\\gamma(r\_i),\\theta\_i,\\qquad
r\_i=\\frac{L}{\\lambda\_i} $$

其中：$s$ 是扩展倍数；$\\gamma(r)$ 是分段斜坡函数（$r\<\\alpha$ 时
$\\gamma=0$，对低频（长波长）完全插值；$r\>\\beta$ 时
$\\gamma=1$，对高频保持不变；中间线性过渡）。直觉：**高频维度编码局部相对位置，不应被压缩；低频维度编码远距离，需要插值**。

## 2\. 高效注意力与架构

  - **稀疏注意力**：滑动窗口 + 全局 token、块稀疏、**NSA / MoBA / DeepSeek Sparse
    Attention（DSA）**（可训练的稀疏选择）、MInference（动态稀疏 Prefill），见
    [稀疏注意力](1032_LM_Compress_SparseAttention.md)；
  - **线性注意力 / SSM / 混合**：Gated DeltaNet、Mamba-2、Lightning Attention +
    少量全注意力层，见 [线性注意力](1171_LM_Frontier_LinearAttention.md)、[Mamba
    与状态空间模型](1169_LM_Frontier_Mamba.md)、[混合架构
    Jamba](1177_LM_Frontier_HybridArchitecture.md)；
  - **局部:全局层交错**：**Gemma 3（5 个滑动窗口 : 1 个全局）**、gpt-oss（交替稠密 / 带状稀疏）、Llama
    4 iRoPE——**大幅降低 KV Cache**；
  - **MLA / GQA / MQA**：减少 KV，见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)；
  - **压缩记忆（Compressive memory）**：Infini-attention、Transformer-XL
    式记忆、**Titans / ARMT（联想递归记忆）**、Block-Recurrent，试图以有限记忆处理无限输入；
  - **层次 / 分块处理**：RMT、Landmark Attention、**Native Sparse
    Attention（原生可训练）**。

## 3\. 训练配方

长上下文**不是"开大窗口"就行**，需要专门的数据与训练：

``` mermaid
flowchart LR
    A["短上下文预训练（4K–8K，占 >90% token）"] --> B["长上下文继续预训练：逐步 32K → 128K → 1M，提高 RoPE 基底，用长依赖数据 + 短数据混合"] --> C["长上下文 SFT：多文档问答、长摘要、检索、指令"] --> D["长上下文偏好 / RL：针对长文推理与忠实度"] --> E["评测：NIAH → RULER → LongBench-v2 → 真实任务"]
```

图中：先用短序列预训练（成本低），再分阶段扩展长度；SFT 与 RL 阶段也需要长数据。

要点：

1.  **数据**：真正**有长程依赖**的文本——书籍、论文、代码仓库（跨文件）、多文档拼接 +
    问答、**合成长依赖任务**（SynthLong、Quest、**LongAlign /
    LongWriter / ProLong 配方**）；**避免简单拼接无关文本**（学不到长依赖）；
2.  **长短混合**：仍需保留大量短文本（如 ProLong：约 60% 长 / 40% 短），防止短任务退化；
3.  **渐进长度**：分阶段翻倍（8K→32K→128K），比一步到位稳；
4.  **RoPE 基底随长度调整**（基底与目标长度的关系：ABF / Code Llama 的 $10^6$）；
5.  **序列并行 / Context Parallel / Ring Attention / Ulysses**：长序列训练的显存与通信，见
    [张量并行与流水线并行](0950_LM_Train_TPPP.md)、[数据并行与 ZeRO
    FSDP](0949_LM_Train_ZeROFSDP.md)；
6.  **长上下文 SFT 数据**：避免只用短指令数据（会让模型"忘记"长输入）；长输出数据（LongWriter）提升**长生成**；
7.  **损失加权**：对远距离依赖 token 加权（LongCE / LongPPL：用"关键 token"评估长上下文 PPL，普通
    PPL 对长上下文能力不敏感）；
8.  **评估驱动**：不仅看 PPL / NIAH，必须看 RULER / LongBench-v2 / 真实任务。

## 4\. 系统与推理优化

  - **Prefill**：FlashAttention、**序列并行 / Ring Attention**、**分块
    Prefill**、稀疏 Prefill（MInference）、**前缀缓存**，见
    [FlashAttention](0999_LM_Infer_FlashAttention.md)、[Chunked
    Prefill](1004_LM_Infer_ChunkedPrefill.md)、[Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
  - **Decode**：KV 量化（FP8 / INT4）、KV 逐出 / 稀疏选择（H2O、SnapKV、Quest）、**KV
    卸载与分层存储**、Flash-Decoding，见 [KV Cache
    卸载与分层](1006_LM_Infer_KVOffload.md)、[上下文压缩](1013_LM_Infer_ContextCompression.md)；
  - **百万 token 部署**：Qwen2.5-1M / Qwen3 长版本提供 **DCA + MInference + 分块
    Prefill** 的推理框架；**多卡 TP + 序列并行**；
  - **成本与延迟**：1M token 的 Prefill 即使优化也需数十秒到分钟，**必须配合缓存**，见
    [推理成本估算](1014_LM_Infer_CostEstimate.md)。

## 5\. 上下文使用质量（"能放进去 ≠ 能用好"）

常见问题与新进展：

| 问题                              | 说明 / 进展                                                                                         |
| ------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Lost in the Middle**          | 中间位置信息召回差；新模型有改善但未消除                                                                            |
| **有效长度 \< 声称长度**                | RULER：多数模型有效长度仅为声称的 1/4–1/2；**NoLiMa**：无字面重叠时 32K 即大幅退化，见 [长上下文评测](1148_LM_Eval_LongContext.md) |
| **干扰敏感 / "上下文腐烂（Context Rot）"** | Chroma 等研究：随输入变长，模型表现**逐渐变得不可靠**（即使任务难度不变）；无关或相似干扰加剧                                            |
| **长输出能力**                       | 能读 1M 不等于能写 10K 连贯文本（LongWriter、LongGenBench）                                                   |
| **长上下文 ICL（Many-shot）**         | 数百示例可达到接近微调效果；推理模型在长上下文推理上仍受限                                                                   |
| **多轮 / Agent 长轨迹**              | 工具结果累积导致上下文污染与指令遗忘，需要**上下文工程**                                                                  |

表中两列：问题、说明 / 进展。

**上下文工程（Context Engineering）**——比"更长窗口"更实用：

  - **只放需要的**：RAG、重排、阈值，见 [LM RAG](0461_LM_RAG.md)；
  - **压缩与摘要**：滚动摘要、工具结果裁剪、LLMLingua，见
    [提示压缩与长文本](1071_LM_Prompt_Compression.md)；
  - **外部记忆与笔记**：把状态写入文件 / 记忆库，按需读取，见 [Agent
    记忆](1088_LM_Agent_Memory.md)；
  - **子 Agent 隔离上下文**：见 [多 Agent 协作](1089_LM_Agent_MultiAgent.md)；
  - **缓存友好的提示布局**：静态前缀稳定；
  - **位置策略**：关键信息放首尾；**问题放在文档之后**；重复关键指令。

## 代表模型（上下文长度，2025）

| 模型                              | 上下文             | 方法要点                                                            |
| ------------------------------- | --------------- | --------------------------------------------------------------- |
| **Gemini 1.5 / 2.x**            | 1M–2M           | 多模态长视频 / 文档；推测含稀疏 / 高效注意力                                       |
| **Claude 3.x / 4**              | 200K（部分 1M 测试版） | —                                                               |
| **GPT-4.1 / GPT-5**             | 1M（4.1）         | 长上下文专项训练                                                        |
| **Llama 4 Scout / Maverick**    | **10M / 1M**    | iRoPE（交错 NoPE 与 RoPE 层）+ 温度缩放                                   |
| **Qwen2.5-1M / Qwen3（256K–1M）** | 1M              | ABF + DCA + 稀疏 Prefill；渐进长度训练                                   |
| **MiniMax-01 / M1**             | 4M / 1M         | Lightning Attention（线性）+ MoE                                    |
| **DeepSeek-V3.x**               | 128K            | MLA；V3.2 引入 DSA 稀疏注意力                                           |
| **Kimi K2、GLM-4.5**             | 128K–256K       | —                                                               |
| **Magic LTM-2（100M）**           | 100M（宣称）        | 专有"序列维度算法"                                                      |
| **Jamba 1.5 / Nemotron-H**      | 256K            | Mamba 混合，见 [混合架构 Jamba](1177_LM_Frontier_HybridArchitecture.md) |

表中三列：模型、上下文、方法要点。

## 实践建议

1.  **按需求选择**：能用 RAG 解决就别硬塞长上下文（成本 / 精度 / 延迟），见 [RAG
    与微调的取舍](1084_LM_RAG_VsFineTuning.md)；
2.  需要**全局综合 / 跨文档推理**时再用长上下文，并**实测有效长度**；
3.  评估时用 **RULER / LongBench v2 / NoLiMa / 自建任务**，别只看 NIAH；
4.  自训 / 自扩展：**YaRN / ABF + 长短混合数据 + 渐进扩展 + 长 SFT**，并监控短任务回归，见
    [长上下文微调](0967_LM_FT_LongContext.md)；
5.  部署长上下文：规划 KV 显存（量化 + GQA / MLA）、PD 分离、前缀缓存、限制并发，见
    [长序列调度与抢占](1008_LM_Infer_Scheduling.md)；
6.  关注**上下文腐烂**：定期压缩 / 重置，保持关键信息在上下文首尾。

## Reference

  - [YaRN: Efficient Context Window Extension of
    LLMs](https://arxiv.org/abs/2309.00071)
  - [LongRoPE](https://arxiv.org/abs/2402.13753)
  - [How to Train Long-Context Language Models (Effectively)
    (ProLong)](https://arxiv.org/abs/2410.02660)
  - [Qwen2.5-1M Technical Report](https://arxiv.org/abs/2501.15383)
  - [Ring Attention with Blockwise Transformers for Near-Infinite
    Context](https://arxiv.org/abs/2310.01889)
  - [RULER](https://arxiv.org/abs/2404.06654) /
    [NoLiMa](https://arxiv.org/abs/2502.05167)
  - [Context Rot (Chroma
    Research)](https://research.trychroma.com/context-rot)
  - [LongPPL: What is Wrong with Perplexity for Long-context Language
    Modeling?](https://arxiv.org/abs/2410.23771)
