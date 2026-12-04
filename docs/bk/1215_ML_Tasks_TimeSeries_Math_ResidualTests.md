-----

| Title     | ML Tasks TimeSeries Math ResidualTests                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:09:30Z`                                 |
| Updated @ | `2026-12-04T02:54:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1215) |

-----

# Ljung-Box 白噪声检验与序列相关检验

拟合完时间序列模型后，要检查**残差里是否还留有结构**。如果残差仍然有自相关或方差变化，说明模型没有榨干信息，预测区间也不可信。本文介绍最常用的**残差检验**：检验白噪声的
**Ljung-Box / Box-Pierce**，检验一阶序列相关的 **Durbin-Watson**，检验高阶相关的
**Breusch-Godfrey**，以及检验异方差（ARCH 效应）的 **Engle ARCH-LM**。相关概念见
[白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)、[自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)。

## 检验一览

| 检验                         | 检验对象                | 原假设 $H\_0$  | 典型用途                                                                   |
| -------------------------- | ------------------- | ----------- | ---------------------------------------------------------------------- |
| Ljung-Box（LB）              | 前 $h$ 个滞后的**联合**自相关 | 残差无自相关（白噪声） | ARIMA/ETS 残差诊断                                                         |
| Box-Pierce                 | 同上（小样本偏差更大）         | 同上          | LB 的前身                                                                 |
| Durbin-Watson（DW）          | 一阶自相关               | 无一阶自相关      | 回归残差；仅一阶                                                               |
| Breusch-Godfrey（BG）        | 高阶自相关，允许滞后因变量       | 无至 $p$ 阶自相关 | 比 DW 更通用                                                               |
| Engle ARCH-LM              | 残差平方的自相关（异方差）       | 无 ARCH 效应   | 波动聚集，见 [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md) |
| Jarque-Bera / Shapiro-Wilk | 正态性                 | 残差正态        | 区间的高斯假设                                                                |

表后说明：各行依次为检验名、检验对象、原假设和用途。注意**原假设都是"没问题"**，所以 p 值**小**才是模型有问题的信号。

> **延伸阅读**：Durbin-Watson、Breusch-Godfrey、ARCH-LM、McLeod-Li、Breusch-Pagan/White、Jarque-Bera
> 与 BDS 的公式、适用条件与处理方式，见
> [序列相关与异方差检验](1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests.md)。

## Ljung-Box 检验

统计量

$$ Q\_{LB}=T(T+2)\\sum\_{k=1}^{h}\\frac{\\hat\\rho\_k^{2}}{T-k} $$

其中：

  - $T$：残差个数；$h$：检验使用的最大滞后数；
  - $\\hat\\rho\_k$：残差在滞后 $k$ 的样本自相关系数，见
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)；
  - $\\dfrac{1}{T-k}$：对高滞后（有效样本更少）的加权校正，使统计量在小样本下更接近卡方分布；
  - 在 $H\_0$ 下，$Q\_{LB}$ 近似服从 $\\chi^2\_{h-m}$，$m$ 是拟合的 ARMA
    参数个数（$p+q$）——**自由度要扣除已估计的参数**。

决策：p 值 $\<0.05$ → 拒绝白噪声 → 残差仍有自相关 → 应改进模型（增加 AR/MA 项、季节项）。

### 如何选 $h$

| 数据         | 经验取法                         |
| ---------- | ---------------------------- |
| 非季节        | $h=\\min(10,T/5)$            |
| 季节（周期 $m$） | $h=\\min(2m,T/5)$            |
| 长回归/一般     | $\\ln T$ 或 $\\sqrt T$ 附近（参考） |

$h$ 太小会漏掉远处的相关，太大则降低功效。

``` python
import statsmodels.api as sm
from statsmodels.stats.diagnostic import acorr_ljungbox, acorr_breusch_godfrey, het_arch
from statsmodels.stats.stattools import durbin_watson

res = sm.tsa.ARIMA(y, order=(1, 1, 1)).fit()
print(acorr_ljungbox(res.resid, lags=[10, 20], model_df=2))     # model_df = p+q，扣除自由度
print(durbin_watson(res.resid))                                  # 约 2 表示无一阶自相关
print(het_arch(res.resid, nlags=10))                             # ARCH-LM 检验
res.plot_diagnostics(figsize=(10, 8))                            # 残差图 + 直方图 + QQ + ACF
```

Durbin-Watson 统计量 $DW\\approx 2(1-\\hat\\rho\_1)$，取值 0\~4：约 2 无一阶相关，小于 2
正相关，大于 2 负相关。

## 残差诊断的完整清单

``` mermaid
flowchart TD
    R["模型残差"] --> A["均值接近 0 ?"]
    R --> B["无自相关 LB 与 ACF"]
    R --> C["方差稳定 无 ARCH 效应"]
    R --> D["近似正态 用于预测区间"]
    A -->|"否"| A2["有偏差 加截距 或 修正水平"]
    B -->|"否"| B2["加 AR MA 季节项"]
    C -->|"否"| C2["变换 对数 或 GARCH"]
    D -->|"否"| D2["自助法区间 或 共形"]
```

图中：四项检查——零均值、无自相关、方差稳定、近似正态——每项不通过都有对应的补救。结论：**LB 只是其中一项**，通过 LB
并不代表模型完备，见
[残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)。

## 解读时的注意事项

1.  **自由度调整**：对 ARMA 残差，卡方自由度要用 $h-p-q$；很多软件默认不扣，必须手动设置 `model_df`；
2.  **多重检验**：同时看很多滞后的 ACF，5% 会"碰巧"越线；LB 的联合检验更稳；
3.  **大样本过敏**：样本很大时，微小相关也会显著，需结合效应大小（$\\hat\\rho\_k$ 数值）判断；
4.  **对深度/ML 模型**：残差也应做同样检查，若仍有自相关，说明还有可利用的信息（比如缺少滞后特征）；
5.  **用于数据本身**：对原始序列做 LB，可检验"是否值得建模"（若本身是白噪声，最佳预测就是均值）；
6.  **异方差**：LB 对残差**平方**做检验，可检出波动聚集。

## 在建模流程里的位置

建模 → 残差诊断 → 修正 → 再诊断，直到残差像白噪声，见 [模型定阶 ACF PACF
与信息准则](1237_ML_Tasks_TimeSeries_Classical_OrderSelection.md)、[AR
MA ARMA
的识别与估计](1235_ML_Tasks_TimeSeries_Classical_ARMA.md)。预测评估之外，残差检验是**模型是否合理**的内部质量控制，而不是替代样本外评估，见
[滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

  - [Ljung & Box, On a measure of lack of fit in time series models
    (Biometrika, 1978)](https://doi.org/10.1093/biomet/65.2.297)
  - [Forecasting: Principles and Practice - Residual
    diagnostics](https://otexts.com/fpp3/diagnostics.html)
  - [statsmodels - Regression
    diagnostics](https://www.statsmodels.org/stable/diagnostic.html)
