-----

| Title     | ML Tasks TimeSeries Imputation EvalMasking             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:10:25Z`                                 |
| Updated @ | `2026-12-05T05:10:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1547) |

-----

# 插补评估与掩码协议

插补的真值**就是缺失的那部分，我们并不知道**，因此评估只能靠**人为掩码**：从完整数据中随机隐藏一部分已知值，让模型去填，再与被隐藏的真值比较。协议里的**掩码方式、比例、与训练的关系**会显著影响结论，必须统一说明。缺失机制背景见
[缺失机制](1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism.md)。

## 协议步骤

1.  取**完整**（或近似完整）的数据集；
2.  按选定的**掩码模式**制造人为缺失，得到评估掩码 $M^{\\text{eval}}$；
3.  **训练阶段不得看到** $M^{\\text{eval}}$ 位置的真值（既不能作输入，也不能作监督）；
4.  模型在含缺失的输入上插补；
5.  只在 $M^{\\text{eval}}=1$ 的位置计算指标。

$$
\\mathrm{MAE}=\\frac{\\sum\_{t,c}M^{\\text{eval}}*{t,c},\\bigl|x*{t,c}-\\hat
x\_{t,c}\\bigr|}{\\sum\_{t,c}M^{\\text{eval}}\_{t,c}},\\qquad
\\mathrm{MRE}=\\frac{\\sum M^{\\text{eval}},|x-\\hat x|}{\\sum
M^{\\text{eval}},|x|} $$

其中：

  - $M^{\\text{eval}}\_{t,c}\\in{0,1}$：评估掩码，1 表示该位置被人为隐藏且参与评估
  - $x\_{t,c},\\hat x\_{t,c}$：真值与插补值；MAE 是掩码位置的平均绝对误差
  - MRE：相对误差，使不同量纲的数据可比较；对概率插补还会用 CRPS，见
    [CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)

## 掩码模式

| 模式        | 做法                  | 难度与用途               |
| --------- | ------------------- | ------------------- |
| 点随机（MCAR） | 每个点以概率 $p$ 被隐藏      | 最简单，是最常见的基准设定       |
| 块缺失       | 随机选起点，隐藏连续 $L$ 个点   | 更难，考察长程插补           |
| 变量缺失      | 整个变量段被隐藏            | 考察跨变量信息             |
| 真实缺失模式回放  | 把真实数据集中的缺失模式搬到完整数据上 | **更接近实际**（MAR/MNAR） |
| 缺失率扫描     | 10% 到 90%           | 看方法对缺失率的鲁棒性         |

## 常见陷阱

1.  **掩码泄漏**：把评估位置的值当训练目标，会虚高；自监督训练时要再额外隐藏一部分（训练掩码）并与评估掩码分离。
2.  **只报单一缺失率**：高缺失率下方法排序可能反转。
3.  **只看点指标**：忽略了对**分布与自相关**的保持；概率插补要看校准，见 [PIT
    与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)。
4.  **忽略下游**：好的 MAE 不等于好的下游任务表现，见
    [插补对下游任务的影响](1548_ML_Tasks_TimeSeries_Imputation_DownstreamImpact.md)。
5.  模型对比参考 [SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md)、[CSDI
    进阶](1556_ML_Tasks_TimeSeries_Imputation_CSDIAdvanced.md)
    的实验设定；时序分类/预测的划分见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## Reference

  - Du, Côté & Liu, *SAITS*, Expert Systems with Applications, 2023
  - Tashiro et al., *CSDI*, NeurIPS 2021
  - Du et al., *PyPOTS: A Python Toolbox for Data Mining on
    Partially-Observed Time Series*, 2023
