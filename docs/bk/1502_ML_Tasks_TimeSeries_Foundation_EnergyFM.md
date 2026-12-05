-----

| Title     | ML Tasks TimeSeries Foundation EnergyFM                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:57:39Z`                                 |
| Updated @ | `2026-12-05T04:57:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1502) |

-----

# 电力与能源基础模型

电力与能源是时序预测最成熟的应用领域：负荷、电价、光伏、风电都有**强日周期/周周期、气象驱动、分层结构（用户—台区—区域）、需要概率预测**。**领域基础模型**用大量能源数据预训练，目标是在**新站点、新用户、数据很少**时仍有好的预测，也能支持跨区域迁移。场景背景见
[能源负荷与新能源出力预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)。

## 能源数据的特点

| 特点              | 对模型的要求                                                                        |
| --------------- | ----------------------------------------------------------------------------- |
| 强多周期（日、周、年）     | 日历嵌入与周期建模，见 [时间嵌入](1445_ML_Tasks_TimeSeries_Deep_TimeEmbedding.md)            |
| 气象协变量（温度、辐照、风速） | 支持**已知未来协变量**，见 [协变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)    |
| 分层与加总一致性        | 层级协调，见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)          |
| 概率预测            | 电价、新能源出力不确定性大，见 [分位数损失](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md) |
| 新用户冷启动          | 零样本/少样本迁移                                                                     |

## 代表工作（概述）

| 方向                                                        | 说明                                                |
| --------------------------------------------------------- | ------------------------------------------------- |
| 通用基础模型的能源评测                                               | Chronos、TimesFM、Moirai 等在电力数据集上零样本评估，常能与调优的专用模型竞争 |
| 能源领域预训练                                                   | 用大量智能电表/负荷数据预训练的模型（如 PowerPM 等），面向用户级负荷分析         |
| 与 [电价预测](1624_ML_Tasks_TimeSeries_Competition_EPF.md) 的结合 | 零样本模型作为强基线，再加协变量模型                                |

以下量衡量概率预测在新能源中的价值，**平均分位数损失**：

$$
\\mathrm{AQL}=\\frac1{|\\mathcal{T}|H}\\sum\_{\\tau\\in\\mathcal{T}}\\sum\_{h=1}^{H}\\rho\_\\tau\\bigl(y\_{t+h}-\\hat
q^{\\tau}\_{t+h}\\bigr) $$

其中：

  - $\\mathcal{T}$：分位数集合；$H$：预测步数；$\\rho\_\\tau$：分位数损失
  - 对光伏/风电，常把装机容量归一化，使不同电站可比较

## 实践建议

1.  先做 [季节朴素与 ETS
    基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)，再比较零样本基础模型，最后才考虑领域微调，见
    [微调](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)。
2.  评估按
    [滚动回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)，注意**节假日与极端天气**期的表现。
3.  项目参考：[电力负荷预测项目](1206_ML_Tasks_TimeSeries_Project_Energy.md)；赛事参考：[GEFCom
    能源预测](1623_ML_Tasks_TimeSeries_Competition_GEFCom.md)。

## Reference

  - Hong et al., *Probabilistic energy forecasting: Global Energy
    Forecasting Competition 2014 and beyond*, International Journal of
    Forecasting, 2016
  - Ansari et al., *Chronos: Learning the Language of Time Series*, TMLR
    2024
  - Aksu et al., *GIFT-Eval*, 2024（含能源类数据集的零样本评测）
