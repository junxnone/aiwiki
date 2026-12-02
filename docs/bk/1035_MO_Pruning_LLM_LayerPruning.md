-----

| Title     | MO Pruning LLM LayerPruning                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:28Z`                                 |
| Updated @ | `2026-12-02T11:24:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1035) |

-----

# 层剪枝与深度压缩

**结构化剪枝**直接删除整层、注意力头、FFN 通道，得到**真正更小、更快的稠密模型**——不依赖稀疏硬件。LLM
里最激进也最实用的是**层剪枝（Depth Pruning）**：研究发现很多深层
Transformer 块**冗余度很高**。属于 [LM RoadMap](0858_LM_RoadMap.md)，非结构化方法见
[SparseGPT 与 Wanda](1034_MO_Pruning_LLM_SparseGPTWanda.md)。

## 冗余从哪里来

残差结构使每一层只是对隐状态做**小增量更新**：$h\_{l+1}=h\_l+f\_l(h\_l)$。深层相邻层的输入输出**余弦相似度很高**（\>
0.9），说明去掉某些层对表示影响较小。

``` mermaid
flowchart LR
    A["32 层 Transformer"] --> B["计算每层（或每段）重要性：输入输出相似度 / 删除后 PPL 变化"] --> C["删除重要性最低的若干层（常是中后部连续层）"] --> D["（可选）微调 / 蒸馏恢复"] --> E["更浅的稠密模型：延迟与显存按层数线性下降"]
```

图中：评估层重要性 → 删除 → 轻量恢复，得到更浅的稠密模型。

## 层重要性度量

| 方法                            | 度量                                                                              |
| ----------------------------- | ------------------------------------------------------------------------------- |
| **Block Influence（ShortGPT）** | $\\text{BI}*l=1-\\mathbb{E}\\big\[\\cos(h\_l,h*{l+1})\\big\]$：层输入输出越相似，影响越小，越可删 |
| **逐层移除的 PPL / 任务掉点**          | 删每一层看损失，贪心选择                                                                    |
| **层间表示相似度（角距离，Gromov 等）**     | 找一段连续层，使其首尾表示最接近，删除该段（保留尾层以便"愈合"）                                               |
| **一阶 / 二阶敏感度（Taylor）**        | 近似删除层引起的损失变化                                                                    |
| **Shapley / 搜索（进化、强化学习）**     | 组合优化选层，成本高                                                                      |

表中两列：方法、度量。

ShortGPT 的核心（Block Influence）：

$$
\\text{BI}*l=1-\\mathbb{E}*{x,t}\\frac{h\_{l,t}^{\\top}h\_{l+1,t}}{\\lVert
h\_{l,t}\\rVert\_2,\\lVert h\_{l+1,t}\\rVert\_2} $$

其中：$h\_{l,t}$ 是第 $l$ 层输入在第 $t$ 个 token 处的隐状态；期望在校准数据上计算；$\\text{BI}\_l$
小表示该层几乎没改变表示，可删除。

## 主要发现

  - **删 20%–30% 的层**（LLaMA-2 / Mistral 等）后，QA / 多选基准（MMLU 类）掉点很小，常无需微调；
  - **首尾层最关键**，冗余多在**中后部**；
  - 生成类 / 推理类任务（GSM8K、代码）更容易退化，需要恢复；
  - 删层后用 \*\*少量继续训练或 LoRA 微调（"愈合"）\*\*可恢复大部分精度（"The Unreasonable
    Ineffectiveness of the Deeper Layers"）；
  - **更大的模型更冗余**，更适合剪层。

## 相关结构化剪枝

| 方法                            | 剪什么                               | 备注                                                                     |
| ----------------------------- | --------------------------------- | ---------------------------------------------------------------------- |
| **LLM-Pruner**                | 耦合结构（头 / FFN 通道）                  | 基于梯度重要性 + LoRA 恢复                                                      |
| **Sheared-LLaMA**             | 目标结构化剪枝到指定形状（宽度 + 深度）+ 动态批加载继续预训练 | 以 \~3% 的训练量得到 1.3B / 2.7B                                              |
| **Minitron / NVIDIA 剪枝 + 蒸馏** | 宽度（隐藏维、头、FFN）+ 深度                 | 用 8B/15B 派生出 4B/8B，训练 token 降 40×，见 [小模型 SLM](1031_LM_Compress_SLM.md) |
| **SliceGPT**                  | 删除嵌入维度（正交变换后切片）                   | 无需特殊硬件                                                                 |
| **FLAP、LaCo、BlockPruner**     | 通道 / 层合并                          | 研究方法                                                                   |
| **MoE 专家剪枝 / 合并**             | 删除低频专家                            | 见 [MoE 压缩](1038_LM_Compress_MoE.md)                                    |
| **Llama 3.2 1B/3B**           | 结构化剪枝 + 蒸馏                        | 工业实例                                                                   |

表中三列：方法、剪什么、备注。

## 剪层 vs 其他压缩方式

| 维度      | 层剪枝                     | 量化         | 2:4 稀疏         |
| ------- | ----------------------- | ---------- | -------------- |
| 加速机制    | 层数减少，所有硬件通用             | 带宽 / 低精度算力 | 稀疏 Tensor Core |
| 可与其他叠加  | ✓（再量化）                  | ✓          | ✓              |
| 精度恢复成本  | 轻到中（微调 / 蒸馏）            | 低（PTQ）     | 中              |
| 对推理任务影响 | 较大                      | 小          | 中              |
| 延迟收益    | **线性**（删 25% 层 ≈ 快 25%） | 视场景        | 1.2–1.7×       |

表中四列：维度、层剪枝、量化、2:4 稀疏。

## 一个实操流程

1.  准备校准集（C4 / 业务数据）与评测套件（MMLU、GSM8K、HumanEval + 业务集）；
2.  计算每层 BI（或逐层删除的 PPL）；
3.  选连续层段删除，**保留前几层与最后几层**；
4.  无微调评测 → 如掉点超标，用 LoRA / 全参继续训练或**从原模型蒸馏**（KL + 隐状态对齐），见
    [蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)；
5.  再叠加量化（AWQ / FP8），见 [GPTQ 与
    AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)；
6.  实测延迟 / 吞吐并回归评测，见 [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md)。

## 注意

  - 删层改变了层索引：位置、KV Cache 布局、框架的 layer 配置要同步更新（`num_hidden_layers`）；
  - 删除层间有**混合架构**（如局部 / 全局注意力交替）时要保持模式；
  - 在**推理 / 数学**为主的模型上谨慎使用；
  - 评估长上下文与指令遵循，见 [长上下文评测](1148_LM_Eval_LongContext.md)；
  - 当目标是"小一档的模型"时，**直接选已有小模型再微调**通常更省事。

## Reference

  - [ShortGPT: Layers in LLMs are More Redundant Than You
    Expect](https://arxiv.org/abs/2403.03853)
  - [The Unreasonable Ineffectiveness of the Deeper
    Layers](https://arxiv.org/abs/2403.17887)
  - [Sheared LLaMA](https://arxiv.org/abs/2310.06694)
  - [LLM-Pruner](https://arxiv.org/abs/2305.11627)
  - [Compact Language Models via Pruning and Knowledge
    Distillation](https://arxiv.org/abs/2407.14679)
  - [SliceGPT](https://arxiv.org/abs/2401.15024)
