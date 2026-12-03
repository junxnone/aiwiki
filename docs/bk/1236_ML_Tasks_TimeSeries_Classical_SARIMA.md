-----

| Title     | ML Tasks TimeSeries Classical SARIMA                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:25:29Z`                                 |
| Updated @ | `2026-12-03T03:25:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1236) |

-----

# SARIMA 与 SARIMAX

**SARIMA**（Seasonal ARIMA）在
[ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md) 的基础上加入**季节性的
AR、差分、MA 项**，用来处理有固定周期的序列（月度销量、小时用电）。**SARIMAX**
再加**外生回归变量**（X），可以把日历、价格、天气等协变量纳入。它是经典统计预测里表达力最强的线性模型之一，但参数多、定阶复杂。

## 记号

$\\text{SARIMA}(p,d,q)(P,D,Q)\_m$：

| 参数      | 含义                             |
| ------- | ------------------------------ |
| $p,d,q$ | **非季节**部分：AR 阶数、差分次数、MA 阶数     |
| $P,D,Q$ | **季节**部分：季节 AR、季节差分次数、季节 MA 阶数 |
| $m$     | 季节周期（月度 12，小时数据 24，周数据 52）     |

模型方程：

$$
\\Phi(B^m),\\phi(B),(1-B)^d(1-B^m)^D,y\_t=c+\\Theta(B^m),\\theta(B),\\varepsilon\_t
$$

其中：

  - $B$：滞后算子；$B^m y\_t=y\_{t-m}$ 表示回到上一个周期；
  - $\\phi(B),\\theta(B)$：非季节 AR/MA 多项式（阶
    $p,q$）；$\\Phi(B^m),\\Theta(B^m)$：季节 AR/MA 多项式（阶 $P,Q$），变量是
    $B^m$；
  - $(1-B)^d$：非季节差分；$(1-B^m)^D$：季节差分（$y\_t-y\_{t-m}$）；
  - $c$：常数项（漂移）；$\\varepsilon\_t$：白噪声。

**直观**：季节项把"相隔 $m$ 步"的点连起来；乘号表示季节与非季节效应**相乘**（交互），而不是简单相加。例如
$(0,1,1)(0,1,1)\_{12}$ 就是著名的**航空模型**（airline model）。

## 识别流程

``` mermaid
flowchart TD
    A["原序列"] --> B["稳定方差 对数或 Box-Cox"]
    B --> C["季节差分 D 为 1 若季节强"]
    C --> D["一阶差分 d 为 1 若仍有趋势"]
    D --> E["看 ACF PACF 在滞后 1 2 3 和 m 2m 处"]
    E --> F["非季节 p q 由低滞后 季节 P Q 由 m 倍数滞后"]
    F --> G["候选模型 用 AIC 或 AICc 比较 再做残差检验"]
```

图中：先稳定方差，再做季节与一阶差分，然后分别看**低滞后**（定 $p,q$）与**季节滞后** $m,2m$（定 $P,Q$）的
ACF/PACF，最后用信息准则选择并检验残差，见 [模型定阶 ACF PACF
与信息准则](1237_ML_Tasks_TimeSeries_Classical_OrderSelection.md)、[残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)。

经验：

  - 季节强度可用 STL 的季节强度 $F\_S$ 判断是否需要季节差分，见 [季节 趋势分解
    STL](1230_ML_Tasks_TimeSeries_Data_STL.md)；
  - 差分阶数用单位根检验确认，多数情况 $d+D\\le 2$，见 [单位根检验 ADF 与
    KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)；
  - 季节 ACF 在 $m,2m,\\dots$ 衰减缓慢 → 需要季节差分。

## 代码

``` python
import statsmodels.api as sm
mod = sm.tsa.statespace.SARIMAX(y, order=(1, 1, 1), seasonal_order=(0, 1, 1, 12),
                                trend="n", enforce_stationarity=False, enforce_invertibility=False)
res = mod.fit(disp=False)
print(res.summary())
res.plot_diagnostics(figsize=(10, 8))                    # 残差、QQ、ACF
fc = res.get_forecast(steps=24)
pred, ci = fc.predicted_mean, fc.conf_int(alpha=0.2)

# 自动搜索
import pmdarima as pm
auto = pm.auto_arima(y, seasonal=True, m=12, stepwise=True, information_criterion="aicc")
print(auto.order, auto.seasonal_order)
```

## SARIMAX：加入外生变量

SARIMAX 本质是**带 ARIMA 误差的回归**：

$$ y\_t=\\boldsymbol\\beta^{\\top}\\mathbf x\_t+\\eta\_t,\\qquad
\\Phi(B^m)\\phi(B)(1-B)^d(1-B^m)^D\\eta\_t=\\Theta(B^m)\\theta(B)\\varepsilon\_t
$$

其中：

  - $\\mathbf x\_t$：外生变量向量（价格、促销、节假日哑变量、温度等）；
  - $\\boldsymbol\\beta$：回归系数，描述外生变量的影响；
  - $\\eta\_t$：回归残差，用 SARIMA 结构建模其自相关；
  - 差分同时作用于 $y\_t$ 与 $\\mathbf x\_t$（statsmodels 中 `exog` 会被一起差分）。

<!-- end list -->

``` python
mod = sm.tsa.statespace.SARIMAX(y, exog=X_train, order=(1, 0, 1), seasonal_order=(1, 0, 1, 7))
res = mod.fit(disp=False)
fc = res.get_forecast(steps=14, exog=X_future)           # 预测需要提供未来的外生变量
```

**关键限制**：预测时必须提供**未来的外生变量**，所以只适用于**未来已知的协变量**（日历、计划价格）。若外生变量本身需要预测，误差会传递。节假日处理见
[节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md)，协变量分类见 [单变量 多变量
与协变量](1198_ML_Tasks_TimeSeries_Intro_Variates.md)。

## 局限

| 局限         | 说明                                                                                    |
| ---------- | ------------------------------------------------------------------------------------- |
| **单一季节周期** | 只能一个 $m$；多重季节（日+周）用 [TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md) 或傅里叶项回归 |
| **长周期**    | $m$ 很大（如 168、365）时参数多、估计慢，改用傅里叶项 + ARIMA 误差                                           |
| 线性、高斯      | 难处理非线性、强异方差，见 [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)         |
| 定阶复杂       | 参数组合多；自动搜索耗时                                                                          |
| 局部模型       | 每条序列一套参数，不借用其他序列信息，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)          |
| 对异常值/突变敏感  | 需先处理，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)                         |
| 不能很好外推趋势拐点 | 差分模型的趋势假设强                                                                            |

## 实用建议

1.  先与 [朴素 季节朴素 漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md) 和
    [ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md) 对比，SARIMA
    不一定更好；
2.  长周期用**傅里叶项 + 非季节 ARIMA**（Hyndman 的 "dynamic harmonic
    regression"）更实用；
3.  开启 `enforce_stationarity=False` 常能让搜索收敛，但检查参数合理性；
4.  用 AICc 比较（小样本修正），**比较不同差分阶数的 AIC 无意义**（数据不同）；
5.  批量序列用 `statsforecast.AutoARIMA`，见 [statsforecast 与
    NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)。

## Reference

  - [Forecasting: Principles and Practice - Seasonal ARIMA
    models](https://otexts.com/fpp3/seasonal-arima.html)
  - [Box & Jenkins, Time Series Analysis: Forecasting and Control
    (airline
    model)](https://www.wiley.com/en-us/Time+Series+Analysis%3A+Forecasting+and+Control%2C+5th+Edition-p-9781118675021)
  - [statsmodels -
    SARIMAX](https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html)
