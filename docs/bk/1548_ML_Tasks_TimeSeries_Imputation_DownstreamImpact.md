-----

| Title     | ML Tasks TimeSeries Imputation DownstreamImpact        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:10:31Z`                                 |
| Updated @ | `2026-12-05T05:10:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1548) |

-----

# 插补对下游任务的影响

插补通常是**预处理步骤**，目标是让后续的**预测、分类、异常检测**更好。但\*\*"插补误差小"不等于"下游效果好"**：有的方法把序列填得很平滑，MAE
很低，却抹掉了**波动与异常\*\*，使下游性能下降。因此要**直接度量下游影响**，并考虑**不插补、端到端处理缺失**等替代方案。评估协议见
[插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)。

## 为什么会不一致

| 现象        | 原因                                                                                         |
| --------- | ------------------------------------------------------------------------------------------ |
| 低 MAE，下游差 | 插补倾向于**均值回归**，方差被低估，分布变窄                                                                   |
| 抹掉异常      | 异常点被当成缺失/噪声平滑掉，异常检测失效                                                                      |
| 引入偏差      | MAR/MNAR 下简单插补有偏，预测系统性偏移，见 [缺失机制](1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism.md) |
| 伪造信息      | 插补值被下游模型当作真实观测，产生过度自信                                                                      |

## 度量

**任务级损失**比较不同插补方案：

$$
\\Delta\_{\\text{task}}=\\mathrm{Metric}*{\\text{task}}\\bigl(\\text{插补后训练与测试}\\bigr)-\\mathrm{Metric}*{\\text{task}}\\bigl(\\text{完整数据}\\bigr)
$$

其中：

  - $\\mathrm{Metric}\_{\\text{task}}$：下游指标（预测 MAE、分类准确率、检测
    F1），需要在**同一划分**上计算
  - $\\Delta\_{\\text{task}}$：相对"完整数据上界"的损失，越小越好；也应与"不插补（保留掩码）"的基线比较

## 实验设计建议

1.  在完整数据上人为制造缺失，分别用不同插补方法 → 训练/测试下游模型 → 比较 $\\Delta\_{\\text{task}}$。
2.  对照包括：**零填充 + 掩码输入**、**前向填充**、**线性插值**、**深度插补**，见
    [线性与样条插值](1549_ML_Tasks_TimeSeries_Imputation_Interpolation.md)、[SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md)。
3.  报告多种缺失率与缺失模式，并检查**训练时缺失与测试时缺失是否同分布**。
4.  **多重插补**给出不确定性：下游模型在多个插补副本上训练并汇总，见 [EM
    与多重插补](1552_ML_Tasks_TimeSeries_Imputation_EMMultipleImputation.md)。

## 替代策略

| 策略             | 做法                                                                                               | 适用                                                                    |
| -------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| 端到端缺失感知模型      | 把掩码与时间间隔直接作为输入（GRU-D、连续时间模型），见 [GRU-D 与 BRITS](1553_ML_Tasks_TimeSeries_Imputation_GRUDBRITS.md) | 缺失率高、信息性缺失                                                            |
| 不插补，直接用支持缺失的模型 | 树模型原生处理 NaN；[Chronos](0660_ML_Tasks_TimeSeries_Foundation_Chronos.md) 类可接受缺失                     | 缺失较少                                                                  |
| 先插补再检测的陷阱      | 异常被插补消除                                                                                          | 异常检测任务需要特别小心，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md) |

## Reference

  - Che et al., *Recurrent Neural Networks for Multivariate Time Series
    with Missing Values*, Scientific Reports, 2018
  - Luo et al., *Multivariate Time Series Imputation with Generative
    Adversarial Networks*, NeurIPS 2018
  - Tashiro et al., *CSDI*, NeurIPS 2021（对下游预测的讨论）
