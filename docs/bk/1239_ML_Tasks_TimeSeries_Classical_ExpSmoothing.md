-----

| Title     | ML Tasks TimeSeries Classical ExpSmoothing             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:25:45Z`                                 |
| Updated @ | `2026-12-04T02:54:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1239) |

-----

# 简单 Holt Holt-Winters 指数平滑与 ETS

**指数平滑**（Exponential Smoothing）是与 ARIMA
并列的经典预测家族：它把序列拆成**水平（Level）、趋势（Trend）、季节（Seasonal）**三个成分，每个成分用**指数衰减的权重**随新数据更新。思想直观、几乎无需统计假设，在
M3/M4
等竞赛里长期表现强劲。**ETS**（Error-Trend-Seasonal）框架则把所有指数平滑方法纳入统一的**状态空间模型**，给出似然、信息准则与预测区间。相关基线见
[朴素 季节朴素
漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)、[移动平均与加权平滑](1234_ML_Tasks_TimeSeries_Classical_MovingAverage.md)。

## 三种基本方法

### 简单指数平滑（SES）：只有水平

$$ \\ell\_t=\\alpha y\_t+(1-\\alpha)\\ell\_{t-1},\\qquad \\hat
y\_{t+h\\mid t}=\\ell\_t $$

其中：

  - $\\ell\_t$：时刻 $t$ 的水平估计；$\\alpha\\in(0,1\]$：水平平滑系数；
  - 预测是**平坦的**：所有未来步等于当前水平；适合无趋势无季节的序列。

### Holt 线性趋势：水平 + 趋势

$$ \\ell\_t=\\alpha y\_t+(1-\\alpha)(\\ell\_{t-1}+b\_{t-1}),\\quad
b\_t=\\beta^{*}(\\ell\_t-\\ell\_{t-1})+(1-\\beta^{*})b\_{t-1},\\quad
\\hat y\_{t+h\\mid t}=\\ell\_t+h,b\_t $$

其中 $b\_t$ 是趋势（每步增量）估计，$\\beta^{\*}$
是趋势平滑系数。预测沿一条直线外推——长期会**过度外推**。**阻尼趋势**（damped）用
$\\phi\\in(0,1)$ 衰减趋势：$\\hat y\_{t+h\\mid
t}=\\ell\_t+(\\phi+\\phi^2+\\cdots+\\phi^h)b\_t$，使长期预测趋于平坦；M
系列竞赛显示阻尼趋势常常很稳。

### Holt-Winters：水平 + 趋势 + 季节

加法季节（周期 $m$）：

$$
\\ell\_t=\\alpha(y\_t-s\_{t-m})+(1-\\alpha)(\\ell\_{t-1}+b\_{t-1}),\\qquad
s\_t=\\gamma(y\_t-\\ell\_{t-1}-b\_{t-1})+(1-\\gamma)s\_{t-m} $$

其中：

  - $s\_t$：季节成分；$\\gamma\\in(0,1)$：季节平滑系数；
  - 预测：$\\hat y\_{t+h\\mid
    t}=\\ell\_t+h,b\_t+s\_{t+h-m(k+1)}$，$k=\\lfloor (h-1)/m\\rfloor$；
  - 乘法季节把减号/加号换成除/乘，适合季节幅度随水平增大的情形（见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)）。

| 平滑系数              | 取值趋近 1          | 取值趋近 0    |
| ----------------- | --------------- | --------- |
| $\\alpha$（水平）     | 水平跟随最新值，噪声大、响应快 | 水平很平滑，响应慢 |
| $\\beta^{\*}$（趋势） | 趋势快速变化          | 趋势近似固定    |
| $\\gamma$（季节）     | 季节模式快速演化        | 季节模式固定不变  |

## ETS 状态空间框架（Hyndman et al.）

ETS 用三个字母描述模型：**E**rror（误差：加法 A 或乘法 M）、**T**rend（趋势：无 N、加法 A、阻尼
Ad）、**S**easonal（季节：无 N、加法 A、乘法 M）。共 $2\\times3\\times3=18$
种组合（部分不稳定被排除）。

| 例子          | 含义                 |
| ----------- | ------------------ |
| ETS(A,N,N)  | 加法误差、无趋势、无季节 = SES |
| ETS(A,A,N)  | Holt 线性趋势          |
| ETS(A,Ad,N) | 阻尼趋势               |
| ETS(A,A,A)  | 加法 Holt-Winters    |
| ETS(M,A,M)  | 乘法误差 + 加法趋势 + 乘法季节 |

以 ETS(A,N,N) 为例，它的状态空间形式为

$$ y\_t=\\ell\_{t-1}+\\varepsilon\_t,\\qquad
\\ell\_t=\\ell\_{t-1}+\\alpha,\\varepsilon\_t,\\qquad
\\varepsilon\_t\\sim\\mathcal N(0,\\sigma^2) $$

其中 $\\ell\_{t-1}$ 是不可观测的水平（状态），$\\varepsilon\_t$
既是观测误差也驱动状态更新。这个形式**给出了似然函数**，因此可以：

  - 用最大似然估计 $\\alpha,\\beta,\\gamma,\\phi$ 与初始状态；
  - 用 AIC/AICc 在 18 种结构间**自动选择**；
  - 得到**理论预测区间**（点预测与 SES 相同，但区间可解析计算）。

> **延伸阅读**：30 种 ETS 组合的状态方程、似然与 AICc、预测分布与 ARIMA 的对应关系，见 [ETS
> 状态空间框架](1335_ML_Tasks_TimeSeries_Classical_ETSStateSpace.md)。

``` mermaid
flowchart LR
    Y["观测 y"] --> L["水平 level 慢变"]
    Y --> T["趋势 trend 斜率"]
    Y --> S["季节 seasonal 周期模式"]
    L --> F["预测 水平 加 趋势 加 季节"]
    T --> F
    S --> F
```

图中：三个成分各自用指数平滑更新，预测时组合。结论：ETS 的参数少、直觉清晰（越相信近期，$\\alpha$ 越大），是强基线。

## 代码

``` python
from statsmodels.tsa.holtwinters import ExponentialSmoothing
from statsmodels.tsa.exponential_smoothing.ets import ETSModel

hw = ExponentialSmoothing(y, trend="add", damped_trend=True, seasonal="mul", seasonal_periods=12).fit()
print(hw.params)
fc = hw.forecast(24)

ets = ETSModel(y, error="add", trend="add", damped_trend=True, seasonal="add", seasonal_periods=12).fit(disp=False)
print(ets.aic, ets.aicc)
pred = ets.get_prediction(start=len(y), end=len(y) + 23).summary_frame(alpha=0.2)   # 点预测与 80% 区间

# 批量自动选结构（statsforecast）
from statsforecast.models import AutoETS
sf = StatsForecast(models=[AutoETS(season_length=12)], freq="MS")
```

## 与 ARIMA 的关系

两大家族**不是互相包含**，但有等价情形：

| ETS         | 等价的 ARIMA    |
| ----------- | ------------ |
| ETS(A,N,N)  | ARIMA(0,1,1) |
| ETS(A,A,N)  | ARIMA(0,2,2) |
| ETS(A,Ad,N) | ARIMA(1,1,2) |

要点：**ETS 描述成分的演化**（水平/趋势/季节随时间缓慢变化），**ARIMA 描述自相关**。ETS 的乘法形式没有对应的
ARIMA；ARIMA 的复杂自相关结构 ETS 也不含。实践中二者互补，常一起放入**预测组合**，见
[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)、[ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)。

## 实用建议

| 情形                | 建议                                                                                                 |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| 大批量序列，要稳健自动预测     | AutoETS（statsforecast/forecast），取 AICc 最优                                                          |
| 长期预测              | 用**阻尼趋势**，避免直线外推                                                                                   |
| 季节幅度随水平增大         | 乘法季节，或对数变换后加法                                                                                      |
| 季节周期很长（如 168、365） | ETS 的季节状态多、估计难；用傅里叶项或 [TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md)                    |
| 间歇需求              | 不适合，用 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)                          |
| 需要协变量             | ETS 本身不含外生变量；用 SARIMAX 或带协变量的模型，见 [SARIMA 与 SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md) |
| 评估                | 在回测里与季节朴素比较，见 [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)                               |

## 局限

  - 只能**单一季节周期**；
  - 乘法形式在序列含零/负值时不适用；
  - 对突变（水平漂移）适应依赖 $\\alpha$，反应不够快时需调大或加干预；
  - 局部模型，不共享序列间信息；
  - 对异常值敏感，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
  - 预测区间基于高斯假设，需用
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)
    检验。

## Reference

  - [Hyndman, Koehler, Ord, Snyder, Forecasting with Exponential
    Smoothing: The State Space Approach
    (Springer, 2008)](https://link.springer.com/book/10.1007/978-3-540-71918-2)
  - [Forecasting: Principles and Practice - Exponential
    smoothing](https://otexts.com/fpp3/expsmooth.html)
  - [Gardner & McKenzie, Forecasting trends in time series (Management
    Science, 1985)](https://doi.org/10.1287/mnsc.31.10.1237)
  - [statsmodels -
    ETSModel](https://www.statsmodels.org/stable/generated/statsmodels.tsa.exponential_smoothing.ets.ETSModel.html)
