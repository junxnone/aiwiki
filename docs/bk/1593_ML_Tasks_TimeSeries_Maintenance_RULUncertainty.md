-----

| Title     | ML Tasks TimeSeries Maintenance RULUncertainty         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:24:28Z`                                 |
| Updated @ | `2026-12-05T05:24:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1593) |

-----

# RUL 不确定性

RUL
预测直接影响**维护决策**：提前太多浪费寿命，推迟太晚导致故障。只给一个点估计不够，需要**预测分布**或**区间**，让决策者权衡风险。不确定性来源于：**退化过程本身的随机性**（偶然）、**模型与参数的不确定**（认知）、**测量噪声**、**未来工况的不确定**。方法见
[深度集成](1441_ML_Tasks_TimeSeries_Deep_DeepEnsemble.md)、[MC
Dropout](1440_ML_Tasks_TimeSeries_Deep_MCDropoutBNN.md)、[共形预测](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)。

## 概率 RUL 的表达

| 表达                | 方法                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------- |
| 统计模型的解析分布         | [Wiener](1587_ML_Tasks_TimeSeries_Maintenance_DegradationWiener.md) 的逆高斯、Weibull 条件分布 |
| 分位数回归             | 直接输出 RUL 的多个分位数，见 [损失函数选择](1446_ML_Tasks_TimeSeries_Deep_LossSelection.md)            |
| 贝叶斯/集成/MC Dropout | 多次前向取样本分布                                                                             |
| 异方差回归             | 网络输出均值与方差，用高斯负对数似然                                                                    |
| 共形预测              | 分布无关、有**有限样本覆盖保证**的区间                                                                 |

## 评估：校准与锐度

**校准**：名义 $1-\\alpha$ 的区间应覆盖约 $1-\\alpha$ 的真值；**锐度**：区间应尽量窄。联合用区间评分：

$$
\\mathrm{Winkler}\_\\alpha=(u-l)+\\frac2\\alpha(l-y)\\mathbb{1}\[y\<l\]+\\frac2\\alpha(y-u)\\mathbb{1}\[y\>u\],\\qquad
\\mathrm{PICP}=\\frac1N\\sum\_i\\mathbb{1}\[l\_i\\le y\_i\\le u\_i\] $$

其中：

  - $\[l,u\]$：$1-\\alpha$ 预测区间；$y$：真实 RUL；$\\alpha$：显著性水平（如 0.1 对应 90%
    区间）
  - Winkler 分数 = 区间宽度 + 对未覆盖的惩罚（越远惩罚越重），越小越好；PICP：区间覆盖率，应接近名义值
  - 详见 [区间评分 Winkler 与
    MSIS](1397_ML_Tasks_TimeSeries_Metrics_WinklerMSIS.md)、[PIT
    与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)

## 面向决策的不确定性

不同时点的不确定性要**随寿命推进而收缩**：越接近失效，预测应越精确。评估时应按**剩余寿命区间分段**报告误差与覆盖率，而不是整体平均。

**保守预测**：由于晚预测代价更高，可使用**低分位数**作为决策依据：

$$ \\text{触发维护：}\\ \\hat q^{,\\tau}*{\\text{RUL}}\\le
\\Delta*{\\text{lead}},\\qquad \\tau\\in{0.05,\\ 0.1} $$

其中：

  - $\\hat q^{\\tau}*{\\text{RUL}}$：RUL 的 $\\tau$
    分位数预测；$\\Delta*{\\text{lead}}$：维护所需的提前量（备件交付、停机窗口）
  - 取小分位数（如 5%）意味着"有 95% 把握寿命**不会短于**该值"；当其降到提前量以下就安排维护，见
    [维护策略与成本优化](1595_ML_Tasks_TimeSeries_Maintenance_MaintenancePolicy.md)

## 实践

1.  **右删失数据**不能忽略，见 [RUL
    经典模型](1591_ML_Tasks_TimeSeries_Maintenance_RULClassical.md)。
2.  **分布漂移**（新工况）使不确定性被低估；在线监控覆盖率并重新校准，见
    [漂移检测](1518_ML_Tasks_TimeSeries_Anomaly_DriftDetection.md)。
3.  **共形校准**能为任意点预测模型加上有保证的区间，但覆盖是**边际的**，不是对每个设备/阶段成立。
4.  基准复现与评分见 [C-MAPSS
    基准复现](1594_ML_Tasks_TimeSeries_Maintenance_CMAPSSRepro.md)、[深度
    RUL 预测](1592_ML_Tasks_TimeSeries_Maintenance_RULDeep.md)。

## Reference

  - Sankararaman, *Significance, interpretation, and quantification of
    uncertainty in prognostics and remaining useful life prediction*,
    Mechanical Systems and Signal Processing, 2015
  - Angelopoulos & Bates, *A Gentle Introduction to Conformal Prediction
    and Distribution-Free Uncertainty Quantification*, 2021
  - Kendall & Gal, *What Uncertainties Do We Need in Bayesian Deep
    Learning for Computer Vision?*, NeurIPS 2017
