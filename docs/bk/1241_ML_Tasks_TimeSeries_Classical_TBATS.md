-----

| Title     | ML Tasks TimeSeries Classical TBATS                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:25:56Z`                                 |
| Updated @ | `2026-12-03T03:25:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1241) |

-----

# TBATS 与多季节

很多高频序列同时含**多个周期**：小时用电有日周期（24）与周周期（168），日销量有周周期（7）与年周期（365.25），呼叫中心话务有日、周、年。传统的季节
ARIMA/ETS 只能处理**单一整数周期**，且周期很长时（168、365）参数爆炸。**TBATS**（De Livera,
Hyndman, Snyder, 2011）用**三角函数（傅里叶）表示季节**，天然支持**多重、非整数、长周期**季节。相关概念见 [季节
趋势分解
STL](1230_ML_Tasks_TimeSeries_Data_STL.md)、[功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。

## 名字的含义

TBATS = **T**rigonometric seasonality（三角季节）+ **B**ox-Cox 变换 + **A**RMA
errors（ARMA 误差）+ **T**rend（趋势）+ **S**easonal components（季节成分）。

## 傅里叶季节

一个周期为 $m$ 的季节成分用 $K$ 对正余弦表示：

$$ s\_t=\\sum\_{k=1}^{K}\\Bigl\[a\_k\\cos\!\\Bigl(\\frac{2\\pi k
t}{m}\\Bigr)+b\_k\\sin\!\\Bigl(\\frac{2\\pi k t}{m}\\Bigr)\\Bigr\] $$

其中：

  - $m$：季节周期，**可以是非整数**（如 365.25 或 52.18）；
  - $K$：谐波个数，越大季节形状越灵活（$K\\le m/2$）；
  - $a\_k,b\_k$：第 $k$ 阶谐波的系数；TBATS 中它们**随时间缓慢演化**（状态空间里的状态，而非常数）。

优势：自由度只有 $2K$（而 ETS 季节状态需要 $m$ 个），所以 $m=168$ 或 365 时也轻松；多重季节只需对每个周期各用一组
$K\_i$。

## 模型结构

在 Box-Cox 变换后的序列 $y\_t^{(\\omega)}$ 上：

$$ y\_t^{(\\omega)}=\\ell\_{t-1}+\\phi
b\_{t-1}+\\sum\_{i=1}^{M}s^{(i)}\_{t-1}+d\_t $$

其中：

  - $\\omega$：Box-Cox 参数，见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)；
  - $\\ell\_t$：水平；$b\_t$：趋势（可带阻尼 $\\phi$）；
  - $s^{(i)}\_t$：第 $i$ 个季节成分（共 $M$ 个周期），由傅里叶项演化；
  - $d\_t$：**ARMA($p,q$) 误差**，吸收剩余的自相关；
  - 水平、趋势、季节均按状态空间形式更新，见 [简单 Holt Holt-Winters 指数平滑与
    ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)。

<!-- end list -->

``` mermaid
flowchart TD
    Y["原序列"] --> B["Box-Cox 变换 稳定方差"]
    B --> S["水平 趋势 多个傅里叶季节"]
    S --> R["ARMA 误差 吸收残余自相关"]
    R --> F["预测 再逆 Box-Cox"]
```

图中：TBATS 先变换稳定方差，再用状态空间同时估计水平、趋势与多个傅里叶季节，最后用 ARMA 处理残差相关。结论：把"多周期 +
非整数周期 + 自相关"放进一个统一模型。

## 与相关方法对比

| 方法                                               | 多季节    | 长周期   | 外生变量      | 非整数周期 | 说明                                                                 |
| ------------------------------------------------ | ------ | ----- | --------- | ----- | ------------------------------------------------------------------ |
| SARIMA / ETS                                     | 否（单周期） | 差     | SARIMAX 可 | 否     | 见 [SARIMA 与 SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md) |
| **TBATS**                                        | **是**  | **好** | 否         | **是** | 自动选择，较慢                                                            |
| **MSTL**（多重 STL）                                 | 是      | 好     | 否         | 整数    | 分解 + 对去季节序列建模，快且透明                                                 |
| **傅里叶项 + ARIMA 误差**（dynamic harmonic regression） | 是      | 好     | **可**     | 是     | 灵活，可加协变量，见下                                                        |
| Prophet                                          | 是（傅里叶） | 好     | 是         | 是     | 见 [Prophet 与可加模型](1242_ML_Tasks_TimeSeries_Classical_Prophet.md)   |
| GBDT + 日历/傅里叶特征                                  | 是      | 好     | 是         | 是     | 见 [滞后 滚动 日历 傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)        |

## 代码

``` python
# 方式一：tbats 库
# pip install tbats
from tbats import TBATS
est = TBATS(seasonal_periods=[24, 24 * 7], use_box_cox=True, use_trend=True, use_arma_errors=True, n_jobs=4)
fit = est.fit(y)                                     # y 为 numpy 数组或序列
fc = fit.forecast(steps=48)
print(fit.params.components)                         # 选出的结构与每个周期的谐波数

# 方式二：statsforecast（更快，批量）
from statsforecast import StatsForecast
from statsforecast.models import AutoTBATS, MSTL, AutoARIMA
sf = StatsForecast(models=[AutoTBATS(season_length=[24, 168]),
                           MSTL(season_length=[24, 168], trend_forecaster=AutoARIMA())], freq="h")
fc = sf.forecast(df=Y_df, h=48)

# 方式三：傅里叶项 + ARIMA（可加协变量）
from statsmodels.tsa.deterministic import DeterministicProcess, Fourier
dp = DeterministicProcess(y.index, constant=True, order=1,
                          additional_terms=[Fourier(period=24, order=4), Fourier(period=168, order=3)])
X = dp.in_sample()
res = sm.tsa.SARIMAX(y, exog=X, order=(1, 0, 1)).fit(disp=False)
X_future = dp.out_of_sample(steps=48)
fc = res.get_forecast(48, exog=X_future).predicted_mean
```

## 如何选谐波数 $K$

| 方法        | 说明                                                                   |
| --------- | -------------------------------------------------------------------- |
| TBATS 自动选 | 对每个周期搜索最优 $K$（用 AIC）                                                 |
| 傅里叶回归     | 对 $K=1,\\dots,K\_{\\max}$ 比较 AICc，或交叉验证                              |
| 先看谱       | 周期图中周期的"谐波"数量，见 [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md) |
| 经验        | 日周期（24）常用 $K=3\\sim6$；周周期 $K=2\\sim4$；年周期 $K=5\\sim10$               |

$K$ 太小季节形状过于平滑（丢失尖峰），太大则过拟合噪声。

## 局限与建议

1.  **慢**：TBATS 拟合需要搜索多种结构，长序列（数万点以上）与大批量序列很慢；批量用 MSTL 或傅里叶回归；
2.  **无外生变量**：节假日、价格、天气需要另外处理，改用傅里叶 + SARIMAX/Prophet/GBDT，见
    [节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md)；
3.  **季节形状随时间变化**由状态演化吸收，但突变（节假日效应）不适应；
4.  **预测区间**基于高斯假设，需要
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)；
5.  **季节周期要正确**：用谱或 ACF 确认，见
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)；
6.  在 GBDT/深度模型时代，多季节更常用**日历 + 傅里叶特征**，TBATS 作为统计基线；
7.  先与 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)（如"星期×小时均值"）比较，复杂多季节模型未必赢。

## Reference

  - [De Livera, Hyndman, Snyder, Forecasting Time Series With Complex
    Seasonal Patterns Using Exponential Smoothing
    (JASA, 2011)](https://doi.org/10.1198/jasa.2011.tm09771)
  - [Bandara, Hyndman, Bergmeir, MSTL: A Seasonal-Trend Decomposition
    Algorithm for Time Series with Multiple Seasonal Patterns
    (arXiv 2107.13462)](https://arxiv.org/abs/2107.13462)
  - [Forecasting: Principles and Practice - Complex
    seasonality](https://otexts.com/fpp3/complexseasonality.html)
