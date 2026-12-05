-----

| Title     | ML Tasks TimeSeries Deep DeepEnsemble                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:28Z`                                 |
| Updated @ | `2026-12-05T04:42:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1441) |

-----

# 深度集成与不确定性

**深度集成（Deep Ensembles）**用不同随机种子独立训练 $M$
个网络，预测时合并它们的输出。它实现简单，在大量基准上给出的不确定性**常常优于
MC Dropout 与变分 BNN**，也是时序预测里提升精度和鲁棒性的常用手段。与 M4/M5 中"组合优于单一模型"的结论一致，见
[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## 做法

每个成员输出高斯参数 $(\\mu\_m,\\sigma\_m^2)$，用负对数似然训练；集成预测是**混合分布**，其矩为：

$$ \\mu\_*=\\frac1M\\sum\_{m=1}^{M}\\mu\_m,\\qquad
\\sigma\_*^2=\\frac1M\\sum\_{m=1}^{M}\\bigl(\\sigma\_m^2+\\mu\_m^2\\bigr)-\\mu\_\*^2
$$

其中：

  - $M$：集成规模，常取 5 到 10，收益边际递减
  - $\\mu\_m,\\sigma\_m^2$：第 $m$ 个成员的预测均值和方差
  - $\\sigma\_\*^2$：由"平均噪声 + 成员分歧"构成，成员分歧反映认知不确定性

分位数预测可直接对各成员分位数取均值（Vincentization）或对样本合并后取分位数。

## 多样性来源

| 来源                           | 说明              |
| ---------------------------- | --------------- |
| 随机初始化与数据顺序                   | 最基本，已经有效        |
| 不同回看窗口/超参数                   | 增加结构多样性，提升显著    |
| 不同架构（线性 + Transformer + CNN） | 异质集成，往往最强       |
| 不同损失函数                       | MSE、MAE、分位数损失互补 |

N-BEATS 的原始结果就依赖**大规模集成**（不同损失、不同回看窗口、不同随机种子）。

## 成本与折衷

训练和推理成本都是 $\\times M$；可以用**快照集成**（一次训练中取多个周期末的权重）或**蒸馏**把集成压缩为单网络，见
[蒸馏与小型化](1500_ML_Tasks_TimeSeries_Foundation_Distillation.md)。评价时也要报告集成对
[随机种子方差](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md) 的降低。

## Reference

  - Lakshminarayanan, Pritzel & Blundell, *Simple and Scalable
    Predictive Uncertainty Estimation using Deep Ensembles*, NeurIPS
    2017
  - Oreshkin et al., *N-BEATS*, ICLR 2020
  - Huang et al., *Snapshot Ensembles: Train 1, Get M for Free*, ICLR
    2017
