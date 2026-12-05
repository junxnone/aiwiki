-----

| Title     | ML Tasks TimeSeries Foundation ScalingLaw              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:55:19Z`                                 |
| Updated @ | `2026-12-05T04:55:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1498) |

-----

# 时序基础模型扩展律

LLM 里**扩展律（scaling
law）**说明：模型规模、数据量与算力增加时，损失按幂律下降。**时序基础模型是否也遵循扩展律？**初步研究给出**肯定但有细节差异**的答案：模型参数、数据量、算力增加都能降低误差，但与语言不同的是**数据的"多样性"与"质量"同样关键**，并且在小数据基准上收益可能饱和。需要说明：具体指数依赖于模型、数据与评测，以下以论文给出的趋势为准。

## 幂律形式

$$
L(N,D)\\approx\\Bigl\[\\Bigl(\\frac{N\_c}{N}\\Bigr)^{\\alpha\_N/\\alpha\_D}+\\frac{D\_c}{D}\\Bigr\]^{\\alpha\_D}
$$

其中：

  - $L$：验证损失；$N$：模型参数量；$D$：训练数据量（观测点或 token 数）
  - $N\_c,D\_c,\\alpha\_N,\\alpha\_D$：通过拟合得到的常数，反映参数与数据各自的边际收益
  - 该形式沿用 Kaplan 等对语言模型的拟合；时序上用相同形式拟合并检验是否成立

## 已有结论（概述）

| 观察      | 说明                                                                                         |
| ------- | ------------------------------------------------------------------------------------------ |
| 规模增益    | 模型与数据同时放大，分布内与分布外的误差都下降                                                                    |
| 数据多样性   | 增加领域覆盖，比单纯重复同领域数据更有用                                                                       |
| 合成数据    | 适量合成数据可提升泛化，过量会偏离真实分布，见 [KernelSynth](1497_ML_Tasks_TimeSeries_Foundation_KernelSynth.md)  |
| 小模型的竞争力 | 在许多基准上，小模型（几 M 参数）与大模型差距不大，见 [TTM](0655_ML_Tasks_TimeSeries_Foundation_TTM.md)             |
| 上下文长度   | 更长上下文常有帮助，但边际收益递减，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md) |

## 与 LLM 的差异

1.  **时序数据总量远小于文本**，预训练语料通常在 $10^{10}$ 到 $10^{11}$ 个观测点量级，数据受限先于参数受限。
2.  **信噪比低、领域异质**，"更多数据"不一定"更多信息"。
3.  **评测基准小且饱和**，不容易观测到幂律，也容易受
    [评估污染](1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination.md)
    影响。

## 实践含义

  - 预算有限时，优先**提升数据多样性与质量**，其次再放大模型。
  - 选型时用 [GIFT-Eval](1347_ML_Tasks_TimeSeries_Foundation_GIFTEval.md)
    一类基准比较**同尺度**模型，并考虑
    [部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)。
  - 需要小模型时用
    [蒸馏与小型化](1500_ML_Tasks_TimeSeries_Foundation_Distillation.md)。

## Reference

  - Edwards et al., *Scaling-laws for Large Time-series Models*, 2024
  - Kaplan et al., *Scaling Laws for Neural Language Models*, 2020
  - Shi et al., *Time-MoE: Billion-Scale Time Series Foundation Models
    with Mixture of Experts*, ICLR 2025
