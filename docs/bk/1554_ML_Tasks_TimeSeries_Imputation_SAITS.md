-----

| Title     | ML Tasks TimeSeries Imputation SAITS                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:12:42Z`                                 |
| Updated @ | `2026-12-05T05:12:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1554) |

-----

# SAITS

**SAITS（Self-Attention-based Imputation for Time
Series）**用**自注意力**做缺失值插补，以**联合优化的两个任务**训练：**MIT（Masked
Imputation Task，人工掩码重构）**与 **ORT（Observed Reconstruction
Task，观测值重构）**。模型由**两层对角掩码自注意力（DMSA）块**与**加权组合**构成，在多个数据集上超过
BRITS 等 RNN 方法，且并行效率更高。

## 联合训练目标

训练时除了数据本身的缺失，再**额外随机掩码**一部分观测值作为监督：

$$
\\mathcal{L}=\\underbrace{\\mathcal{L}*{\\text{ORT}}}*{\\text{已观测位置的重构}}+\\
\\underbrace{\\mathcal{L}*{\\text{MIT}}}*{\\text{人工掩码位置的重构}} $$

其中：

  - ORT：在**输入中可见**的观测位置上，让输出重构这些值，保证表示忠实；MIT：在**人为隐藏**的位置上预测被隐藏的真值，直接训练"插补能力"
  - 两者通常都用 MAE；MIT 对应推理时的实际任务，是主要驱动；ORT 起正则化作用
  - 这一"掩码重构"思路与 [掩码预训练
    TST](1480_ML_Tasks_TimeSeries_Generative_MaskedPretrainTST.md) 一致

## 结构

``` mermaid
flowchart LR
    X["输入 值 + 掩码"] --> B1["DMSA 块 1"]
    B1 --> I1["初步插补 X1"]
    I1 --> B2["DMSA 块 2"]
    B2 --> I2["插补 X2"]
    B1 --> W["加权组合"]
    B2 --> W
    I1 --> W
    W --> OUT["最终插补 带观测值替换"]
```

图中：第一个块得到初步插补，第二个块在此基础上细化；最终输出由两块的表示做**加权组合**（权重由缺失模式学习），并用真实观测值替换已观测位置。结论：先粗后精的两阶段降低了误差累积。

\*\*对角掩码自注意力（DMSA）\*\*的要点：

$$
\\mathrm{DMSA}(Q,K,V)=\\mathrm{softmax}\\Bigl(\\frac{QK^{\\top}}{\\sqrt{d\_k}}+M\_{\\text{diag}}\\Bigr)V,\\qquad
(M\_{\\text{diag}})\_{tt}=-\\infty $$

其中：

  - $M\_{\\text{diag}}$：对角线为 $-\\infty$
    的掩码，使每个位置**不能关注自己**，只能由其余位置推断，防止"抄输入"的平凡解
  - 其余符号同标准注意力，见 [多头注意力](0500_ML_Attention_MHA.md)

## 特点与使用

| 点   | 说明                                                                                                                                      |
| --- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 并行  | 比 BRITS 等 RNN 训练快，适合较长序列                                                                                                                |
| 缺失率 | 在高缺失率（如 50% 以上）下仍较稳                                                                                                                     |
| 局限  | 只给**点估计**，没有分布；块缺失很长时会过度平滑                                                                                                              |
| 评估  | 严格按 [插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)，并检查 [下游影响](1548_ML_Tasks_TimeSeries_Imputation_DownstreamImpact.md) |
| 工具  | PyPOTS 提供了 SAITS 及一系列插补模型的统一实现                                                                                                          |

对比 [GRU-D 与
BRITS](1553_ML_Tasks_TimeSeries_Imputation_GRUDBRITS.md)、概率方法
[CSDI 进阶](1556_ML_Tasks_TimeSeries_Imputation_CSDIAdvanced.md)。

## Reference

  - Du, Côté & Liu, *SAITS: Self-Attention-based Imputation for Time
    Series*, Expert Systems with Applications, 2023
  - Du et al., *PyPOTS: A Python Toolbox for Data Mining on
    Partially-Observed Time Series*, 2023
