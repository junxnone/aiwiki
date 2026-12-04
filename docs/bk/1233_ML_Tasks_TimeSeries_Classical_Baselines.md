-----

| Title     | ML Tasks TimeSeries Classical Baselines                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:19:32Z`                                 |
| Updated @ | `2026-12-04T03:49:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1233) |

-----

# 朴素 季节朴素 漂移基线

任何预测项目的第一步，都不是上模型，而是**建立基线**（baseline）：几个**几乎零成本、零参数**的简单预测方法。它们回答"一个复杂模型到底比最简单的做法好多少"。很多时候基线出乎意料地强，**打不过季节朴素的模型不应该上线**。MASE
等指标也直接以朴素预测的误差作为尺度，见 [MAPE sMAPE
MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)。

## 四种基本基线

设观测到 $y\_1,\\dots,y\_T$，预测未来 $h$ 步 $\\hat y\_{T+h\\mid T}$，季节周期为 $m$。

| 方法                       | 预测公式                                                         | 适合                    |
| ------------------------ | ------------------------------------------------------------ | --------------------- |
| **平均法**（Mean）            | $\\hat y\_{T+h\\mid T}=\\bar y=\\frac1T\\sum\_{t=1}^{T}y\_t$ | 围绕稳定水平波动、无趋势无季节       |
| **朴素法**（Naive）           | $\\hat y\_{T+h\\mid T}=y\_T$                                 | 随机游走（金融价格），**最后一个值**  |
| **季节朴素**（Seasonal naive） | $\\hat y\_{T+h\\mid T}=y\_{T+h-m\\lceil h/m\\rceil}$         | 有明显季节，**上一个周期同一时刻的值** |
| **漂移法**（Drift）           | $\\hat y\_{T+h\\mid T}=y\_T+h\\cdot\\dfrac{y\_T-y\_1}{T-1}$  | 有稳定趋势，把首末连线外推         |

其中：

  - $T$：训练样本长度；$h$：预测步长；$m$：季节周期（日数据取周内周期 7，月度取 12，小时取 24 或 168）；
  - $\\lceil h/m\\rceil$：不小于 $h/m$
    的最小整数，使索引总是落回**最近的完整周期**，即把"上一个周期"的值重复使用；
  - $(y\_T-y\_1)/(T-1)$：整段数据的平均每步变化（漂移）；漂移法就是从最后一点沿首末连线延伸。

<!-- end list -->

``` mermaid
flowchart TD
    D["数据特征"] --> A{"有明显季节?"}
    A -->|"是"| S["季节朴素 上一周期同一时刻"]
    A -->|"否"| B{"有稳定趋势?"}
    B -->|"是"| R["漂移法 首末连线外推"]
    B -->|"否"| C{"更像随机游走还是围绕均值波动?"}
    C -->|"随机游走"| N["朴素法 最后一个值"]
    C -->|"围绕均值"| M["平均法"]
```

图中：按数据特征选最合适的最简基线；季节最强就用季节朴素。结论：**这四个基线覆盖了大多数"零模型"情形**，应并列出来作为参照，见
[时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 代码

``` python
import numpy as np, pandas as pd

def naive(y, h):          return np.repeat(y.iloc[-1], h)
def mean_fc(y, h):        return np.repeat(y.mean(), h)
def drift(y, h):
    slope = (y.iloc[-1] - y.iloc[0]) / (len(y) - 1)
    return y.iloc[-1] + slope * np.arange(1, h + 1)
def seasonal_naive(y, h, m):
    last_cycle = y.iloc[-m:].values
    return np.array([last_cycle[(i) % m] for i in range(h)])      # 重复最后一个周期

# statsforecast 版本（批量、更快）
from statsforecast import StatsForecast
from statsforecast.models import Naive, SeasonalNaive, HistoricAverage, RandomWalkWithDrift
sf = StatsForecast(models=[Naive(), SeasonalNaive(season_length=24), HistoricAverage(), RandomWalkWithDrift()], freq="h")
fc = sf.forecast(df=Y_df, h=48)              # Y_df: unique_id, ds, y
```

## 变体：更强的"简单"基线

| 变体          | 做法                                           | 说明                                                                 |
| ----------- | -------------------------------------------- | ------------------------------------------------------------------ |
| 季节朴素 + 漂移   | 上一周期值加上年度趋势                                  | 同时处理季节与趋势                                                          |
| 多周期平均（季节平均） | 用最近 $k$ 个周期同一时刻的**均值/中位数**                   | 比只取上一周期更稳，抗噪声                                                      |
| 同期同类日平均     | 按"星期×小时"分组取历史均值                              | 日历效应，负荷预测里常用                                                       |
| 移动平均        | 最近 $w$ 个点的均值                                 | 见 [移动平均与加权平滑](1234_ML_Tasks_TimeSeries_Classical_MovingAverage.md) |
| 上一年同日       | 365/364 天前                                   | 年度季节（零售）                                                           |
| 最近值 + 季节增量  | $y\_T+\\bigl(S\_{T+h}-S\_T\\bigr)$（$S$ 为季节项） | 水平 + 季节                                                            |

实践中"**星期×小时分组均值**"这种基线对于负荷与客流预测往往非常难被击败，见
[能源负荷与新能源出力预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)。

## 基线为什么重要

1.  **衡量价值**：复杂模型 vs 基线的提升，才是真实增益；
2.  **MASE 的分母**：MASE 以朴素/季节朴素在训练集上的平均绝对误差归一化，使不同尺度序列可比，见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)；
3.  **发现问题**：模型比基线还差，常常意味着泄漏、过拟合或实现错误，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
4.  **上线保底**：模型失败时回落到基线；
5.  **竞赛经验**：M3/M4/M5 都显示简单方法很强，见 [M3 M4 M5
    预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)；
6.  **组合预测的成员**：基线与模型平均常常更稳，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## 预测区间

基线也可以给出区间。对朴素法，假设残差为白噪声、正态：

$$ \\hat y\_{T+h\\mid T}\\pm c,\\hat\\sigma\_h,\\qquad
\\hat\\sigma\_h=\\hat\\sigma\\sqrt{h}\\ \\ \\text{（朴素法）} $$

其中：

  - $\\hat\\sigma$：一步预测残差的标准差（训练集上估计）；
  - $\\sqrt h$：随机游走方差随 $h$ 线性增长，见
    [白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)；
  - $c$：与覆盖率对应的乘数（80% 取 1.28，95% 取 1.96）。

季节朴素：$\\hat\\sigma\_h=\\hat\\sigma\\sqrt{k+1}$，其中 $k=\\lfloor
(h-1)/m\\rfloor$ 是已经跨过的完整周期数。**区间随步长变宽**，若模型的区间比基线还窄，要核对校准性，见
[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)。

## 使用流程

1.  在**同样的评估协议**（滚动起点回测）下，对每个序列跑四个基线，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
2.  选出**最强基线**作为对比对象；
3.  汇报"相对基线的提升百分比"，而不仅是绝对误差；
4.  新模型必须在多数序列上**显著**优于基线，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)；
5.  把基线保留在生产里做监控对照，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## 注意事项

  - 季节朴素对**季节周期设错**极敏感：用 ACF/谱确认，见
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)；
  - 节假日会破坏"上一周期同一时刻"（春节前后）；
  - 季节朴素对噪声敏感，用多周期平均改善；
  - 有缺失时先处理，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)；
  - 零膨胀（间歇需求）序列上，朴素法预测零或最后一次需求都会很差，见 [间歇需求 Croston 与
    TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)。

## 基线选择矩阵

不同数据特征对应不同的"最低要超过的线"：

| 数据特征        | 首选基线         | 备选          | 如何判断                                                                        |
| ----------- | ------------ | ----------- | --------------------------------------------------------------------------- |
| 无趋势、无季节，波动小 | Naive / 均值   | 简单指数平滑      | ACF 无显著峰                                                                    |
| 强季节（日、周）    | **季节朴素**     | 季节窗口平均      | 周期处 ACF 峰明显                                                                 |
| 有稳定趋势       | 漂移法          | Holt        | 差分后平稳                                                                       |
| 趋势 + 季节     | 季节朴素 + 漂移    | ETS、Theta   | STL 趋势/季节强度均高                                                               |
| 间歇需求        | 全 0、历史均值     | Croston/TSB | 零值占比高，见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md) |
| 很多序列        | 每条序列的季节朴素    | 统计模型组合      | 先用最便宜的                                                                      |
| 概率预测        | 经验分位数 + 季节朴素 | 共形区间        | 见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)            |

表后说明：基线选择要**与数据特征匹配**，否则会拿一个不合适的基线"证明"模型有效；强季节数据上拿朴素预测当基线是常见的不公平比较。

## 用基线判断问题是否值得建模

| 基线表现                    | 含义              | 下一步                                                                                       |
| ----------------------- | --------------- | ----------------------------------------------------------------------------------------- |
| 季节朴素已很好（MASE 接近 0.5 以下） | 序列高度可预测，剩余空间小   | 复杂模型难有显著收益，重点在稳健与成本                                                                       |
| 季节朴素与模型差距小且在噪声内         | 增益不显著           | 做 DM 检验，见 [基线对比与显著性检验 Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md) |
| 所有模型都不如季节朴素             | 过拟合或存在漂移/泄漏诊断问题 | 回头检查数据与协议                                                                                 |
| 朴素基线很差（MASE 远大于 1）      | 序列噪声大/结构复杂      | 引入协变量、全局模型                                                                                |

表后说明：MASE 以朴素预测为尺度，天然适合作"是否值得"的判据，见 [MAPE sMAPE
MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)。

## Reference

  - [Forecasting: Principles and Practice - Some simple forecasting
    methods](https://otexts.com/fpp3/simple-methods.html)
  - [Hyndman & Koehler, Another look at measures of forecast accuracy
    (IJF, 2006)](https://doi.org/10.1016/j.ijforecast.2006.03.001)
  - [经典统计时间序列模型](0604_ML_Tasks_TimeSeries_Classical.md)
