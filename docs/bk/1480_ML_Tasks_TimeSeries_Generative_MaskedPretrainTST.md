-----

| Title     | ML Tasks TimeSeries Generative MaskedPretrainTST       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:51:30Z`                                 |
| Updated @ | `2026-12-05T04:51:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1480) |

-----

# 掩码预训练 TST

**TST（Time Series Transformer）**把 BERT 的**掩码语言建模**搬到多变量时序：随机掩掉输入里的一部分值，让
Transformer 编码器**重构被掩部分**，在无标签数据上预训练，再微调到分类或回归。它是时序里最早的 Transformer
无监督预训练框架之一，也是
[MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)、[SimMTM](1288_ML_Tasks_TimeSeries_Generative_SimMTM.md)
等后续工作的基础。

## 流程

``` mermaid
flowchart LR
    X["多变量序列"] --> M["随机掩码 约 15%"]
    M --> E["Transformer 编码器"]
    E --> R["线性重构头"]
    R --> L["仅在被掩位置计算 MSE"]
    E --> F["预训练后 微调分类 回归"]
```

图中：对输入随机掩码后送入编码器，重构头预测原值，损失只在被掩位置计算；预训练完成后保留编码器，加任务头微调。结论：重构被掩部分迫使模型利用上下文推断缺失值，从而学到时间与变量相关性。

## 掩码策略与损失

与 BERT 的随机掩码不同，时序里**相邻点高度相关**，单点掩码太容易被插值解决，所以 TST 使用**几何分布长度的连续片段**掩码：

$$
\\mathcal{L}*{\\text{rec}}=\\frac{1}{|\\mathcal{M}|}\\sum*{(t,c)\\in\\mathcal{M}}\\bigl(x\_{t,c}-\\hat
x\_{t,c}\\bigr)^2,\\qquad
\\ell\\sim\\mathrm{Geometric}\\bigl(1/l\_m\\bigr) $$

其中：

  - $\\mathcal{M}$：被掩的（时间，变量）位置集合；$\\hat x$：重构值
  - $\\ell$：被掩片段长度，服从几何分布，均值为 $l\_m$（原论文取 3 左右）；掩码比例约 15%
  - 变量维度可以**每个变量独立**掩码，也可以整段同时掩码，二者对应不同难度

## 经验

| 点     | 说明                                                                                 |
| ----- | ---------------------------------------------------------------------------------- |
| 数据量小时 | 预训练能显著提升少标签下的分类/回归，优于从头监督训练                                                        |
| 掩码方式  | 连续片段比随机单点更有效                                                                       |
| 位置编码  | 使用可学习位置编码，序列长度固定                                                                   |
| 局限    | 重构任务偏重低层细节，对高层语义的表示不一定最优，与 [对比学习](1478_ML_Tasks_TimeSeries_Generative_TSTCC.md) 互补 |

## Reference

  - Zerveas et al., *A Transformer-based Framework for Multivariate Time
    Series Representation Learning*, KDD 2021
  - Devlin et al., *BERT: Pre-training of Deep Bidirectional
    Transformers for Language Understanding*, NAACL 2019
  - Dong et al., *SimMTM: A Simple Pre-Training Framework for Masked
    Time-Series Modeling*, NeurIPS 2023
