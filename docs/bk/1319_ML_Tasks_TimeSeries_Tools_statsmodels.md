-----

| Title     | ML Tasks TimeSeries Tools statsmodels                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:20:55Z`                                 |
| Updated @ | `2026-12-03T04:20:55Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1319) |

-----

# statsmodels 与 pmdarima

Python 里做**经典统计时序建模**（ARIMA、ETS、状态空间、VAR、检验与诊断）最基础的两个库：**statsmodels**
提供全面的统计建模与检验（`tsa` 子包），**pmdarima**（Python 版 `auto.arima`）提供自动选阶的
ARIMA。它们是教学与分析的首选，也是评估现代方法时的"传统基线"。大规模批量预测通常改用 [statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)。原理见
[ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)。

## 定位

| 库                  | 定位                | 强项                                                                                                 | 局限                    |
| ------------------ | ----------------- | -------------------------------------------------------------------------------------------------- | --------------------- |
| **statsmodels**    | 统计建模全家桶           | 模型 + **检验 + 诊断 + 推断**（置信区间、p 值）；SARIMAX、ETS、UnobservedComponents、VAR、Markov switching、STL、ACF/PACF | 单序列、速度一般，无自动选阶（ARIMA） |
| **pmdarima**       | `auto_arima` 自动选阶 | 逐步搜索 + 信息准则；季节 ARIMA；交叉验证工具；与 sklearn 接口接近                                                         | 维护较少；对大量序列慢           |
| **statsforecast**  | 大规模、快速            | Numba 加速；AutoARIMA/AutoETS/Theta；并行                                                                | 不提供统计推断细节             |
| **sktime / Darts** | 统一接口              | 管线、交叉验证、集成，见 [sktime 与 Darts](1321_ML_Tasks_TimeSeries_Tools_sktimeDarts.md)                       |                       |
| **arch**           | 波动率               | GARCH，见 [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)                            |                       |

## statsmodels 常用功能

| 任务            | 接口                                                | 说明                                                                                                                               |
| ------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 平稳性检验         | `adfuller`、`kpss`、`zivot_andrews`                 | 见 [单位根检验 ADF KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)                                                                    |
| 自相关           | `acf`、`pacf`、`plot_acf`、`plot_pacf`               | 见 [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)                                                                             |
| 残差检验          | `acorr_ljungbox`、`het_arch`、`jarque_bera`         | 见 [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)                                                                      |
| 分解            | `seasonal_decompose`、`STL`、`MSTL`                 | 见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)                                                                               |
| ARIMA/SARIMAX | `SARIMAX`、`ARIMA`                                 | 含外生变量、季节项、状态空间估计，见 [ARIMA 与 SARIMA](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md)                                                |
| 指数平滑          | `ExponentialSmoothing`、`ETSModel`、`Holt`          | 见 [指数平滑 ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)                                                                 |
| 状态空间          | `UnobservedComponents`、`DynamicFactor`、`MLEModel` | 见 [状态空间模型与卡尔曼滤波](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)、[动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md) |
| 多变量           | `VAR`、`VECM`、`coint_johansen`                     | 见 [向量自回归 VAR](1244_ML_Tasks_TimeSeries_Classical_VAR.md)、[协整与误差修正模型](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)        |
| 因果检验          | `grangercausalitytests`                           |                                                                                                                                  |
| 回归含 ARMA 误差   | `SARIMAX(exog=...)`                               | 动态回归                                                                                                                             |
| 预测与区间         | `get_forecast(steps).summary_frame()`             | 含置信区间（假设残差正态）                                                                                                                    |

## pmdarima：auto\_arima

`auto_arima` 在给定范围内搜索 $(p,d,q)(P,D,Q)\_m$：先用 KPSS/ADF 确定
$d$、$D$，再用\*\*逐步搜索（stepwise，Hyndman-Khandakar 算法）\*\*按
**AICc** 选最优阶：

$$ \\text{AICc}=-2\\ln L+2k+\\frac{2k(k+1)}{n-k-1} $$

其中：

  - $L$：极大似然值；$k$：参数个数；$n$：样本数；
  - AICc 对小样本做修正，防止过拟合；越小越好；
  - 比较不同差分阶数的模型时，**似然不可比**，所以先单独确定 $d,D$ 再比较 $(p,q,P,Q)$。

<!-- end list -->

``` mermaid
flowchart TD
    A["序列 y"] --> B["单位根检验 确定 d D"]
    B --> C["逐步搜索 p q P Q 起点 若干基础模型"]
    C --> D["邻域扩展 p q 加减 1 按 AICc 接受"]
    D --> E["最优 SARIMA"]
    E --> F["残差诊断 预测"]
```

图中：先确定差分阶，再在邻域内逐步搜索 AR/MA 阶，选 AICc 最小的模型。结论：stepwise
比网格搜索快得多，但**可能陷入局部最优**，必要时设
`stepwise=False` 全搜。

## 代码

``` python
import numpy as np, pandas as pd
import statsmodels.api as sm
from statsmodels.tsa.stattools import adfuller, acf, pacf
from statsmodels.stats.diagnostic import acorr_ljungbox
from statsmodels.tsa.statespace.sarimax import SARIMAX

# 1) 平稳性与自相关
print(adfuller(y)[:2])                                         # ADF 统计量与 p 值
print(acf(y, nlags=24)[:5], pacf(y, nlags=24)[:5])

# 2) SARIMAX（含外生变量）
mod = SARIMAX(y_train, exog=X_train, order=(1, 1, 1), seasonal_order=(0, 1, 1, 12), enforce_stationarity=False)
res = mod.fit(disp=False)
print(res.summary())                                           # 系数、p 值、AIC
fc = res.get_forecast(steps=12, exog=X_future)
pred, ci = fc.predicted_mean, fc.conf_int(alpha=0.2)           # 80% 区间

# 3) 残差诊断
print(acorr_ljungbox(res.resid, lags=[12, 24], return_df=True))
res.plot_diagnostics(figsize=(10, 6))

# 4) pmdarima 自动选阶
import pmdarima as pm
am = pm.auto_arima(y_train, seasonal=True, m=12, stepwise=True, information_criterion="aicc",
                   suppress_warnings=True, error_action="ignore", max_p=3, max_q=3, max_P=2, max_Q=2)
print(am.order, am.seasonal_order)
pred, ci = am.predict(n_periods=12, return_conf_int=True, alpha=0.2)

# 5) ETS
from statsmodels.tsa.holtwinters import ExponentialSmoothing
ets = ExponentialSmoothing(y_train, trend="add", seasonal="mul", seasonal_periods=12).fit()
```

## 实用提示

| 事项                         | 建议                                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **索引与频率**                  | 用带频率的 `DatetimeIndex`（`asfreq("D")`），否则预测日期错乱                                                                |
| **缺失值**                    | 先插补或用状态空间（SARIMAX 可处理 NaN），见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)                           |
| **对数/Box-Cox**             | 方差随水平变化时先变换，预测后需偏差校正，见 [差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)                         |
| **收敛警告**                   | 简化模型、缩放数据、换优化器，或 `enforce_stationarity=False`                                                                |
| **季节周期 $m$ 大**（如 365）      | SARIMAX 极慢/失败；改用傅里叶特征 + ARIMA 误差，或 TBATS/Prophet，见 [多重季节 TBATS](1241_ML_Tasks_TimeSeries_Classical_TBATS.md) |
| **批量序列**                   | 循环慢；用 statsforecast/多进程，见 [statsforecast 与 NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)         |
| **预测区间**                   | 依赖正态残差假设，必要时共形校准，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)                            |
| **对比评估**                   | 用滚动起点，见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)                             |
| **区分** `ARIMA` 与 `SARIMAX` | `statsmodels.tsa.arima.model.ARIMA` 基于状态空间，接口统一                                                              |

## 实务建议

1.  **分析与解释**用 statsmodels（有检验与推断），**大规模预测**用 statsforecast；
2.  `auto_arima` 作为快速基线，别盲信：**看残差诊断**，见
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)；
3.  总是与朴素/季节朴素对比，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
4.  记录版本（statsmodels、pmdarima 与 numpy 的兼容性问题较常见）；
5.  部署时序列化模型（`pickle`/`res.save`），或存参数后重新构建。

## Reference

  - [statsmodels - Time Series
    analysis](https://www.statsmodels.org/stable/tsa.html)
  - [pmdarima 文档](https://alkaline-ml.com/pmdarima/)
  - [Hyndman & Khandakar, Automatic Time Series Forecasting: The
    forecast Package for R
    (JSS, 2008)](https://doi.org/10.18637/jss.v027.i03)
  - [Seabold & Perktold, statsmodels: Econometric and statistical
    modeling with python
    (SciPy 2010)](https://doi.org/10.25080/Majora-92bf1922-011)
