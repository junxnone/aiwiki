-----

| Title     | ML Tasks TimeSeries Data MCompetitions                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:09:56Z`                                 |
| Updated @ | `2026-12-04T03:50:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1220) |

-----

# M3 M4 M5 预测竞赛数据

**M 系列竞赛**（Makridakis
Competitions）是时间序列预测领域最有影响力的公开评测。它们用**大量真实序列、统一的预测步长和指标、盲测**来比较方法，反复得出了影响深远的经验结论（"简单方法往往不输复杂方法"、"组合预测稳健"、"混合模型与全局模型的优势"）。这些数据集至今仍是预测方法的标准基准。竞赛复盘见
[M4 M5 竞赛复盘](1317_ML_Tasks_TimeSeries_Eval_MCompetitions.md)，数据集总览见
[时间序列数据集](0623_Datasets_TS.md)。

## 三届竞赛概览

|      | M3（2000）          | M4（2018）                    | M5（2020）                     |
| ---- | ----------------- | --------------------------- | ---------------------------- |
| 序列数  | 3003 条            | 100,000 条                   | 42,840 条（层级）                 |
| 来源   | 人口、工业、金融、宏观、微观等   | 同类多领域                       | **沃尔玛**日销量                   |
| 频率   | 年、季、月、其他          | 年、季、月、周、日、小时                | 日                            |
| 预测步长 | 年 6、季 8、月 18、其他 8 | 年 6、季 8、月 18、周 13、日 14、时 48 | **28 天**                     |
| 协变量  | 无                 | 无                           | **价格、促销、日历事件**               |
| 预测形式 | 点预测               | 点预测（另有区间赛道）                 | **点预测 + 概率预测（分位数）**          |
| 指标   | sMAPE 等           | sMAPE、MASE → OWA            | **WRMSSE**（点）、**WSPL**（不确定性） |

表后说明：各列依次是三届竞赛。注意**M5 是层级、带协变量、有概率赛道**的零售数据，更贴近业务；M3/M4
是**单变量、无协变量**的"纯时间序列"。以上数字以官方论文为准。

## M3

  - 3003 条序列，由 Makridakis & Hibon（2000）发表；
  - 当时的核心发现：**统计上更复杂的方法并不一定更准**；指数平滑类与 **Theta 方法**（后者在 M3 中表现突出）表现很好，见
    [Theta 方法](1240_ML_Tasks_TimeSeries_Classical_Theta.md)；
  - 数据短（多数不到 100 个点），因此至今常被用作"小样本"基准。

## M4

  - 100,000 条序列，6 种频率，覆盖广；
  - 评测指标 **OWA**（Overall Weighted Average）：相对朴素方法 Naive2 的 sMAPE 与 MASE
    的平均：

$$
\\text{OWA}=\\frac12\\left(\\frac{\\text{sMAPE}}{\\text{sMAPE}*{\\text{Naive2}}}+\\frac{\\text{MASE}}{\\text{MASE}*{\\text{Naive2}}}\\right)
$$

其中：

  - $\\text{sMAPE}$、$\\text{MASE}$：被评方法的对称平均绝对百分比误差与平均绝对标度误差，见 [MAPE
    sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)；

  - $\\text{sMAPE}*{\\text{Naive2}}$、$\\text{MASE}*{\\text{Naive2}}$：基准方法
    Naive2（对季节调整后的序列做朴素预测）的对应指标；

  - OWA $\<1$ 表示优于 Naive2，越小越好。

  - 主要结论（据官方总结）：**统计 + 机器学习的混合方法（如
    ES-RNN）和基于统计模型组合的方法领先**；纯机器学习方法整体表现不佳；组合预测（combination）普遍优于单个模型，见
    [ES-RNN
    统计与深度混合](1278_ML_Tasks_TimeSeries_Deep_ESRNN.md)、[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)；

  - 后续的 N-BEATS（Oreshkin et al.）在 M4 上使用纯深度架构取得了很强的结果，见
    [N-BEATS](0628_ML_Tasks_TimeSeries_Deep_NBEATS.md)。

## M5

  - 使用沃尔玛 3 个州 10 家门店的 3049 种商品，共 **42,840 条层级序列**（从商品-门店到全局共 12
    个聚合层），包含日历（节假日、SNAP 补贴日）、价格、促销信息；
  - 预测未来 **28 天**；有两个赛道：Accuracy（点预测）与 Uncertainty（9 个分位数）；
  - 指标 **WRMSSE**（Weighted Root Mean Squared Scaled
    Error）：按各层级序列的销售额加权、按训练期一步差分误差归一化的
    RMSE；
  - 关键经验：**LightGBM 全局模型 +
    精心的特征工程**包揽了多数领先方案；深度模型表现一般；数据中的**零膨胀与层级结构**至关重要，见
    [LightGBM
    全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)、[零售与供应链需求预测](1199_ML_Tasks_TimeSeries_Scenario_Retail.md)、[层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。

## 获取与使用

``` python
# Nixtla datasetsforecast：M3/M4/M5 的统一加载
# pip install datasetsforecast
from datasetsforecast.m4 import M4
Y_df, *_ = M4.load(directory="data", group="Monthly")        # 长表：unique_id, ds, y
print(Y_df.head())

from datasetsforecast.m5 import M5
Y, X, S = M5.load("data")                                     # 目标、协变量（价格/日历）、静态属性

from datasetsforecast.m3 import M3
Y_m3, *_ = M3.load("data", group="Monthly")
```

统计方法基线（statsforecast）与深度模型（NeuralForecast）都有现成的 M4/M5 复现脚本，见
[statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)。其他来源：Kaggle（M5）、GitHub
`Mcompetitions/M4-methods`、`Mcompetitions/M5-methods`。

## 使用时的注意

1.  **官方划分与步长必须照用**：每个频率的 horizon 固定，不能自己随意选，否则不可比；
2.  **M4/M5 的指标与预处理**：M4 的 sMAPE 在序列接近零时不稳定（有数据集的问题）；M5 的 WRMSSE
    依赖层级权重文件，务必使用官方实现；
3.  **M3/M4 只给一个起点的预测**（单次测试窗口），统计上方差较大；结论需要多数据集一致；
4.  **竞赛 ≠ 业务**：竞赛评估固定时刻的点预测，业务可能更关心库存成本、分位数与稳定性，见
    [点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)；
5.  **数据泄漏**：M5 中价格与促销属于"未来已知"，但自己构造特征时仍要防止用到预测日之后的信息，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 对方法选择的启示

  - 简单基线（季节朴素、ETS、Theta）在很多序列上很强，**务必先建立基线**，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
  - **组合**与**全局模型**是稳健的两大法宝，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)；
  - 深度模型需要大量相似序列才能体现优势；
  - 评估必须**分频率、分步长**报告。

## Reference

  - [Makridakis & Hibon, The M3-Competition: results, conclusions and
    implications
    (IJF, 2000)](https://doi.org/10.1016/S0169-2070%2800%2900057-1)
  - [Makridakis et al., The M4 Competition: 100,000 time series and 61
    forecasting methods
    (IJF, 2020)](https://doi.org/10.1016/j.ijforecast.2019.04.014)
  - [Makridakis et al., M5 accuracy competition: Results, findings, and
    conclusions
    (IJF, 2022)](https://doi.org/10.1016/j.ijforecast.2021.11.013)
  - [M5 Forecasting - Accuracy
    (Kaggle)](https://www.kaggle.com/c/m5-forecasting-accuracy)
  - [Nixtla
    datasetsforecast](https://github.com/Nixtla/datasetsforecast)
