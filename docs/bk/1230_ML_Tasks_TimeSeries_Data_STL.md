-----

| Title     | ML Tasks TimeSeries Data STL                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:19:15Z`                                 |
| Updated @ | `2026-12-04T02:54:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1230) |

-----

# 季节 趋势分解 STL

把一条时间序列拆成**趋势（trend）+ 季节（seasonal）+
余项（remainder）**，是理解数据、构造特征、预测与异常检测的基本功。最常用的分解方法是
**STL**（Seasonal and Trend decomposition using Loess，Cleveland et al.,
1990），以及官方统计机构广泛使用的
**X-13ARIMA-SEATS**。分解的价值不在"画一张好看的图"，而在于**把不同性质的成分分开处理**。相关预处理见
[差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)。

## 加法与乘法模型

| 模型 | 形式                                  | 适用               |
| -- | ----------------------------------- | ---------------- |
| 加法 | $y\_t=T\_t+S\_t+R\_t$               | 季节波动幅度**不随水平变化** |
| 乘法 | $y\_t=T\_t\\times S\_t\\times R\_t$ | 季节波动幅度**随水平增大**  |

其中：

  - $y\_t$：观测值；$T\_t$：趋势-循环成分（缓慢变化的水平）；
  - $S\_t$：季节成分（周期 $m$ 内重复的模式，满足一个周期内和约为 0）；
  - $R\_t$：余项（不规则成分），应近似白噪声。

乘法模型取对数后即为加法：$\\ln y\_t=\\ln T\_t+\\ln S\_t+\\ln R\_t$，所以常对 STL
**先取对数再分解**（或用 Box-Cox），见 [差分与对数变换
Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)。

## 经典分解的局限与 STL 的改进

| 方法              | 做法                            | 局限                               |
| --------------- | ----------------------------- | -------------------------------- |
| 经典分解            | 移动平均估计趋势，按周期平均得到季节            | 季节固定不变、端点缺失、对异常值敏感               |
| **STL**         | 用 **LOESS（局部加权回归）** 迭代估计趋势与季节 | 仅加法；**季节可随时间缓慢变化**；稳健；任意周期；能处理缺失 |
| X-13ARIMA-SEATS | ARIMA 预扩展 + 滤波，含交易日/节假日调整     | 官方统计标准，功能强但较复杂                   |
| 傅里叶/回归          | 用傅里叶项与趋势回归                    | 季节固定                             |
| MSTL            | STL 扩展到**多重季节**（日 + 周 + 年）    | 见下                               |

STL 的主要参数：

| 参数         | 含义                          |
| ---------- | --------------------------- |
| `period`   | 季节周期 $m$（日内小时数据 24，周内日数据 7） |
| `seasonal` | 季节平滑窗口（奇数）；越大季节越接近固定，越小越灵活  |
| `trend`    | 趋势平滑窗口；越大趋势越平滑              |
| `robust`   | 是否用稳健权重抵抗异常值（**建议开启**）      |

``` mermaid
flowchart TD
    Y["原序列 y"] --> D["去趋势 y 减 T"]
    D --> S["按周期的 LOESS 平滑 得到季节 S"]
    S --> A["去季节 y 减 S"]
    A --> T["LOESS 平滑 得到趋势 T"]
    T --> D
    T --> R["余项 R 等于 y 减 T 减 S"]
    R --> W["稳健权重 降低异常值影响 外层循环"]
```

图中：STL 在"内循环"里交替估计季节与趋势（互相去除对方），"外循环"根据余项计算稳健权重，降低异常值影响，直到收敛。结论：**STL
是迭代的局部回归**，参数控制平滑程度，开启稳健性后异常值不会污染季节和趋势。

## 代码

``` python
import pandas as pd, matplotlib.pyplot as plt
from statsmodels.tsa.seasonal import STL, MSTL, seasonal_decompose

stl = STL(y, period=12, seasonal=13, robust=True).fit()           # y 为带 DatetimeIndex 的序列
stl.plot(); plt.show()
trend, seasonal, resid = stl.trend, stl.seasonal, stl.resid

# 季节强度与趋势强度（Hyndman 定义）
Ft = max(0, 1 - resid.var() / (trend + resid).var())              # 趋势强度，0~1
Fs = max(0, 1 - resid.var() / (seasonal + resid).var())           # 季节强度，0~1

# 多重季节：小时数据同时有日(24)与周(168)周期
mstl = MSTL(y, periods=(24, 24 * 7)).fit()
mstl.seasonal.plot()
```

强度指标：$F\_T=\\max\\bigl(0,1-\\text{Var}(R\_t)/\\text{Var}(T\_t+R\_t)\\bigr)$，$F\_S=\\max\\bigl(0,1-\\text{Var}(R\_t)/\\text{Var}(S\_t+R\_t)\\bigr)$。其中
$\\text{Var}(\\cdot)$ 是方差；越接近 1，成分越强、余项越小。这两个数可以**量化"该不该用季节模型"**。

## 用分解做什么

| 用途          | 做法                                                                                                                                           |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 理解数据        | 看趋势方向、季节形状、季节强度、余项有无结构                                                                                                                       |
| **分解 + 预测** | 季节成分用季节朴素外推，对**去季节序列**用 ETS/ARIMA 预测趋势，再加回季节，见 [简单 Holt Holt-Winters 指数平滑与 ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)          |
| 去季节后检验      | 对 STL 余项做平稳性、自相关检验，见 [单位根检验 ADF 与 KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)                                                           |
| 异常检测        | 在**余项**上用稳健阈值，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)、[控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) |
| 特征工程        | 把趋势、季节成分作为特征输入 GBDT/深度模型，见 [滞后 滚动 日历 傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)                                                         |
| 深度模型内置分解    | [Autoformer](0636_ML_Tasks_TimeSeries_Deep_Autoformer.md)、[DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md) 在模型里做移动平均分解                    |
| 季节调整（统计局）   | 去除季节后看同比/环比趋势                                                                                                                                |

``` python
# 分解后预测（statsmodels 的 STLForecast：对去季节序列用 ARIMA，季节项外推）
from statsmodels.tsa.forecasting.stl import STLForecast
from statsmodels.tsa.arima.model import ARIMA
fc = STLForecast(y, ARIMA, model_kwargs=dict(order=(1, 1, 0), trend="t"), period=12).fit()
print(fc.forecast(24))
```

## X-13ARIMA-SEATS 简介

美国人口普查局与欧洲统计局采用的季节调整标准：

  - 先用 **regARIMA** 模型**预扩展序列**（缓解端点问题）并**自动识别异常值**（AO、LS、TC，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)）；
  - 对**交易日、复活节、节假日**做回归调整；
  - 再用 X-11 滤波或 SEATS（基于 ARIMA）完成分解；
  - Python 通过 `statsmodels.tsa.x13` 调用外部二进制，或使用 R 的 `seasonal` 包。

适合**月度/季度经济指标**的官方级季节调整；对高频（小时/分钟）多季节数据，用 MSTL 更合适。

> **延伸阅读**：regARIMA 预调整、X-11 与 SEATS、质量诊断，以及 MSTL 的算法与代码，见 [X-13 与 MSTL
> 分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md)。

## 注意事项

1.  **周期必须已知**：用 [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md) 或
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md) 确认；
2.  乘法季节先取对数；含零值用 `log1p`；
3.  分解**使用了全序列（双侧）**，不能用来直接构造预测特征（含未来信息）。做特征要用**因果版本**，或在每个预测起点只用历史重新分解，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
4.  序列太短（不足两个周期）无法稳定分解；
5.  趋势窗口太小会把季节吸进趋势；季节窗口太小会让季节过度拟合；
6.  余项里若仍有明显周期或自相关，说明分解不充分（周期设错或存在其他季节）。

## Reference

  - [Cleveland et al., STL: A Seasonal-Trend Decomposition Procedure
    Based on Loess (Journal of Official
    Statistics, 1990)](https://www.scb.se/contentassets/ca21efb41fee47d293bbee5bf7be7fb3/stl-a-seasonal-trend-decomposition-procedure-based-on-loess.pdf)
  - [Forecasting: Principles and Practice - Time series
    decomposition](https://otexts.com/fpp3/decomposition.html)
  - [Bandara, Hyndman, Bergmeir, MSTL
    (arXiv 2107.13462)](https://arxiv.org/abs/2107.13462)
  - [statsmodels - STL /
    MSTL](https://www.statsmodels.org/stable/generated/statsmodels.tsa.seasonal.STL.html)
