-----

| Title     | LM Frontier MoE                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:52:23Z`                                 |
| Updated @ | `2026-12-02T12:52:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1170) |

-----

# MoE 新进展

**混合专家（MoE）**用**稀疏激活**把"总参数量"与"每 token 计算量"解耦：FFN 层被替换为多个"专家"，路由器为每个
token 只选 $k$ 个。2024–2025 年，**DeepSeek-V3 / R1、Qwen3-MoE、Llama
4、Mixtral、Kimi K2、gpt-oss、GLM-4.5、MiniMax-M1** 等使 MoE
成为开源前沿模型的主流架构。属于 [LM
RoadMap](0858_LM_RoadMap.md)，训练基础见 [Train
MoE](0828_LM_Train_MoE.md)，压缩部署见 [MoE
压缩](1038_LM_Compress_MoE.md)。

## 基本结构

``` mermaid
flowchart LR
    X["token 隐状态 x"] --> R["路由器：softmax(W_r x) → Top-k"] --> E1["专家 i：FFN"]
    R --> E2["专家 j：FFN"]
    R --> E3["…（其余专家不计算）"]
    E1 --> S["加权求和：Σ g_i · E_i(x)"]
    E2 --> S
    S --> O["输出（+ 残差）"]
```

图中：路由器为每个 token 选 Top-$k$ 专家，只计算被选中的专家，输出按门控权重加权。

$$ y=\\sum\_{i\\in\\text{TopK}(g(x))}g\_i(x),E\_i(x),\\qquad
g(x)=\\text{softmax}(W\_r,x) $$

其中：$E\_i$ 是第 $i$ 个专家（通常是 SwiGLU FFN）；$g\_i$ 是路由权重；$k$ 常为 1、2 或
8（细粒度专家）。**激活参数 ≪ 总参数**：DeepSeek-V3 总 671B / 激活
37B；Qwen3-235B-A22B；Llama 4 Maverick 400B / 17B；Kimi K2 1T / 32B。

**收益**：同等**训练 / 推理 FLOPs**
下质量更高（或同质量下更便宜）；**代价**：**显存需装下全部专家**、**通信（All-to-All）**、**负载均衡**与训练稳定性、推理
Decode 小批时访存不友好，见 [Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## 近年关键设计演进

### 1\. 细粒度专家 + 共享专家（DeepSeekMoE）

  - **细粒度**：把专家切得更小、数量更多（如 256 个路由专家，每次激活 8 个），组合更灵活，**专业化更强**；
  - **共享专家（Shared Experts）**：1 个（或几个）始终激活的专家吸收通用知识，减少路由专家间的冗余；
  - 对比 Mixtral（8 专家选 2，粗粒度）：DeepSeek-V3 / Qwen3 / Kimi K2 都采用细粒度 +
    共享（Qwen3-MoE 去掉了共享专家，用全局批负载均衡替代）。

### 2\. 负载均衡：从辅助损失到无损失均衡

传统**辅助负载均衡损失**（Switch Transformer）：

$$ \\mathcal{L}*{\\text{aux}}=\\alpha,E\\sum*{i=1}^{E}f\_i,P\_i $$

其中：$E$ 是专家数；$f\_i$ 是分配给专家 $i$ 的 token 比例；$P\_i$ 是路由器给专家 $i$
的平均概率；$\\alpha$ 是系数。问题：辅助损失与语言建模目标相互干扰，$\\alpha$ 难调。

**DeepSeek-V3 的辅助损失无关（Auxiliary-loss-free）均衡**：给每个专家一个**偏置项 $b\_i$**，只用于
Top-$k$
**选择**（不参与权重计算），按实时负载动态调整（过载降低、欠载提高），**不引入干扰梯度**；再辅以极小的序列级辅助损失。同时
**Qwen3** 采用**全局批（global-batch）负载均衡**促进专家专业化。

### 3\. 路由改进

  - **Top-k 与 Token-choice vs Expert-choice**：Expert-Choice 让专家选
    token（天然均衡，但自回归解码不友好）；
  - **路由 logit 稳定化**：Router z-loss（ST-MoE）、路由器 FP32、归一化 Top-k 权重（sigmoid
    + 归一化代替 softmax，DeepSeek-V3）；
  - **节点受限路由（Node-limited routing）**：限制每个 token 最多发到 $M$
    个节点（DeepSeek-V3：4 个），**降低跨节点 All-to-All 通信**；
  - **丢 token vs 不丢 token（Dropless）**：容量因子限制会丢弃溢出 token；**MegaBlocks**
    用块稀疏矩阵乘实现无丢弃；
  - **动态 / 自适应 k、零计算 / 复制专家（MoE++、Ada-K）**、**Mixture-of-Depths** 联合，见
    [早退出与动态计算](1037_LM_Compress_EarlyExit.md)。

### 4\. 稀疏上采样（Upcycling）

用已有**稠密模型**初始化 MoE（把 FFN 复制成多个专家 + 随机初始化路由）继续训练：成本远低于从零训练（Sparse
Upcycling、Qwen1.5-MoE、MiniCPM-MoE、Skywork-MoE）。注意专家初始相同需**打破对称**（加噪 /
分化）。

### 5\. 超大规模与训练系统

  - **专家并行（EP）+ 数据并行 + 张量 / 流水并行**的组合；All-to-All 是瓶颈，需
    **通信与计算重叠**（DeepSeek **DualPipe** 双向流水线 +
    重叠；**DeepEP** 高吞吐低延迟 All-to-All；FP8 通信），见 [通信 NCCL
    与拓扑](0957_LM_Train_NCCL.md)、[DeepSpeed 与
    Megatron](0956_LM_Train_DeepSpeedMegatron.md)；
  - **FP8 混合精度训练**（DeepSeek-V3 细粒度 tile / block 缩放），见 [FP8 与 FP4
    推理](1025_MO_Quantization_LLM_FP8FP4.md)；
  - **MLA（多头潜在注意力）+ MoE** 组合降低 KV 与 FFN 计算，见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)；
  - \*\*多 Token 预测（MTP）\*\*辅助训练，见 [多 Token
    预测](1175_LM_Frontier_MultiTokenPrediction.md)；
  - Megatron-Core MoE、DeepSpeed-MoE、**FSDP +
    EP（TorchTitan）**、Megatron-Bridge。

## 缩放规律与效率

  - **MoE 缩放律**：给定算力，最优"稀疏度"（激活 /
    总参数）随算力上升而更稀疏；"专家粒度"（每个专家大小）有最优值，**细粒度更优**（Krajewski
    et al. 2024，*Scaling Laws for Fine-Grained MoE*）；
  - **等价稠密容量**：MoE 的效果大致相当于**比激活参数大得多、小于总参数**的稠密模型（经验上约为
    $\\sqrt{N\_{\\text{active}}\\cdot N\_{\\text{total}}}$ 量级的估计），见
    [Scaling Law 与算力预算](0931_LM_Train_ScalingLaw.md)；
  - **知识密集 vs 推理密集**：MoE 总参数大 → **事实 / 知识容量强**；推理能力更多取决于激活参数、数据与后训练；
  - 训练成本按**激活参数**算：$C\\approx6,N\_{\\text{active}}D$，见 [训练 FLOPs
    估算](0912_LM_Basics_TrainFLOPs.md)。

## 推理部署要点

| 难点                                        | 方案                                                                      |
| ----------------------------------------- | ----------------------------------------------------------------------- |
| **显存装下全部专家**                              | 量化（FP8 / INT4）、专家并行（多卡分摊）、专家卸载到 CPU，见 [MoE 压缩](1038_LM_Compress_MoE.md) |
| **Decode 小批访存低效**（不同 token 命中不同专家，读取专家并集） | 大批 / 连续批、**EP + DP-Attention**（注意力数据并行、MoE 专家并行）、PD 分离                  |
| **通信（All-to-All）**                        | DeepEP、节点受限路由、通信计算重叠，见 [SGLang](1016_LM_Infer_SGLang.md)                |
| **负载不均 / 热点专家**                           | **EPLB（专家并行负载均衡）**：复制热门专家、重新放置                                          |
| **路由确定性与批依赖**                             | 同一 token 因批组成不同可能走不同专家（微小非确定性）                                          |
| **专家剪枝 / 合并**                             | 见 [MoE 压缩](1038_LM_Compress_MoE.md)                                     |

表中两列：难点、方案。部署 DeepSeek-V3 / R1 级模型：8×H200（FP8）单机，或多机 EP + PD 分离，见
[Prefill Decode
分离](1003_LM_Infer_Disaggregation.md)、[推理引擎选型](1021_LM_Infer_EngineSelection.md)。

## 代表模型（2024–2025）

| 模型                                                                | 总 / 激活参数               | 特点                                                                 |
| ----------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------------ |
| **Mixtral 8x7B / 8x22B**                                          | 47B / 13B；141B / 39B   | 8 专家 Top-2，开源 MoE 普及者                                              |
| **DeepSeek-V2 / V3 / R1 / V3.2**                                  | 236B/21B；**671B/37B**  | MLA + DeepSeekMoE（1 共享 + 256 路由，激活 8）、FP8 训练、MTP、无损失均衡；V3.2 加稀疏注意力 |
| **Qwen3-MoE（30B-A3B、235B-A22B）/ Qwen3-Next**                      | 30B/3B；235B/22B；80B/3B | 128 专家激活 8，全局批均衡；Next 融合 Gated DeltaNet 线性注意力                      |
| **Llama 4 Scout / Maverick**                                      | 109B/17B；400B/17B      | 共享专家 + 路由专家，原生多模态，iRoPE 长上下文                                       |
| **Kimi K2**                                                       | 1T/32B                 | 384 专家激活 8，MuonClip 优化器，Agentic 优化                                 |
| **gpt-oss-120b / 20b**                                            | 117B/5.1B；21B/3.6B     | OpenAI 开源 MoE，MXFP4 量化，可单卡运行                                       |
| **GLM-4.5 / 4.6**                                                 | 355B/32B               | 推理 + Agent + 代码                                                    |
| **MiniMax-M1/M2**                                                 | 456B/45.9B             | 闪电注意力（线性）+ MoE                                                     |
| **DBRX、Grok-1、Arctic、Jamba（Mamba+MoE）、Hunyuan-Large、Ling / Ring** | —                      | 其他 MoE 实践，见 [混合架构 Jamba](1177_LM_Frontier_HybridArchitecture.md)   |

表中三列：模型、总 / 激活参数、特点。

## 研究方向与开放问题

  - **专家专业化与可解释性**：路由是否真的按"领域"划分？研究发现多按**语法 / token 类型**而非语义领域专精（Mixtral
    分析），共享专家与全局均衡可促进专业化，见
    [可解释性与可追溯](1161_LM_Safety_Interpretability.md)；
  - **稠密 vs 稀疏的取舍**：小模型（\< 10B）上 MoE 优势较小，端侧受内存限制；
  - **MoE 的微调**：路由漂移、专家崩塌、过拟合（需冻结路由 / 辅助损失 / LoRA 仅微调专家或注意力），见
    [微调框架对比](0986_LM_FT_Frameworks.md)；
  - **强化学习中的 MoE 稳定性**：训练 / 推理路由不一致导致 RL 不稳（路由回放 Router Replay 等），见
    [GRPO 与 RLVR](0977_LM_FT_GRPO.md)；
  - **MoE × 线性 / 混合注意力 × 稀疏注意力**的全栈高效架构；
  - **自适应计算 / 动态专家数**与**测试时扩展**。

## Reference

  - [Outrageously Large Neural Networks: The Sparsely-Gated
    Mixture-of-Experts Layer](https://arxiv.org/abs/1701.06538)
  - [Switch Transformers](https://arxiv.org/abs/2101.03961)
  - [DeepSeekMoE](https://arxiv.org/abs/2401.06066) / [DeepSeek-V3
    Technical Report](https://arxiv.org/abs/2412.19437)
  - [Mixtral of Experts](https://arxiv.org/abs/2401.04088)
  - [Qwen3 Technical Report](https://arxiv.org/abs/2505.09388)
  - [Scaling Laws for Fine-Grained Mixture of
    Experts](https://arxiv.org/abs/2402.07871)
  - [MegaBlocks](https://arxiv.org/abs/2211.15841) / [Sparse
    Upcycling](https://arxiv.org/abs/2212.05055)
  - [A Survey on Mixture of Experts in
    LLMs](https://arxiv.org/abs/2407.06204)
