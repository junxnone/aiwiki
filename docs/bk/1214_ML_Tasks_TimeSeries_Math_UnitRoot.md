-----

| Title     | ML Tasks TimeSeries Math UnitRoot                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:00:07Z`                                 |
| Updated @ | `2026-12-04T03:51:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1214) |

-----

# 单位根检验 ADF 与 KPSS

判断一条序列是否平稳、是否需要差分，**不能只靠眼睛**。**单位根检验**用统计假设检验回答"序列是否含有单位根（随机趋势）"。最常用的是
**ADF**（Augmented Dickey-Fuller）和
**KPSS**（Kwiatkowski-Phillips-Schmidt-Shin）。它们的**原假设相反**，所以实践中通常**联合使用**。概念背景见
[平稳性](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)、[白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)。

## 单位根是什么

考虑 AR(1)：$y\_t=\\phi y\_{t-1}+\\varepsilon\_t$。当 $\\phi=1$
时为随机游走，其特征方程有一个根等于 1（"单位根"），序列**非平稳**，冲击永久；当
$|\\phi|\<1$ 时平稳。因此检验平稳性等价于检验 $\\phi=1$ 是否成立。

## ADF 检验

把 AR(1) 的两边减去 $y\_{t-1}$，得到便于检验的回归形式（含常数项、趋势项、滞后差分项）：

$$ \\Delta y\_t=\\alpha+\\beta
t+\\gamma,y\_{t-1}+\\sum\_{i=1}^{p}\\delta\_i,\\Delta
y\_{t-i}+\\varepsilon\_t,\\qquad \\gamma=\\phi-1 $$

其中：

  - $\\Delta y\_t=y\_t-y\_{t-1}$：一阶差分；
  - $\\alpha$：常数项（漂移）；$\\beta t$：线性趋势项（可选）；
  - $\\gamma$：待检验系数，$\\gamma=0$ 等价于存在单位根；
  - $\\sum\\delta\_i\\Delta y\_{t-i}$：加入 $p$
    个滞后差分项以吸收残差的自相关（"Augmented"），$p$ 用
    AIC/BIC 选取；
  - $\\varepsilon\_t$：白噪声误差。

|            | 内容                                                   |
| ---------- | ---------------------------------------------------- |
| 原假设 $H\_0$ | $\\gamma=0$，**存在单位根（非平稳）**                           |
| 备择 $H\_1$  | $\\gamma\<0$，平稳（或趋势平稳）                               |
| 统计量        | $\\gamma$ 的 t 统计量（但**不服从 t 分布**，用 Dickey-Fuller 临界值） |
| 结论         | 统计量**小于**临界值（更负）/ p 值小 → 拒绝 $H\_0$ → 平稳              |

三种回归设定（`regression` 参数）：`n`（无常数无趋势）、`c`（仅常数，默认）、`ct`（常数 +
趋势）。**设定要与数据匹配**：有明显趋势时用 `ct`，否则检验功效会下降。

## KPSS 检验

KPSS 把序列分解为确定趋势、随机游走与平稳误差之和：

$$ y\_t=\\xi t+r\_t+\\varepsilon\_t,\\qquad r\_t=r\_{t-1}+u\_t,\\quad
u\_t\\sim(0,\\sigma\_u^2) $$

其中：

  - $\\xi t$：确定性趋势（可只含常数）；
  - $r\_t$：随机游走部分，$u\_t$ 为其白噪声增量；
  - $\\varepsilon\_t$：平稳误差；
  - 原假设为 $\\sigma\_u^2=0$，即**随机游走项方差为零**——序列是（趋势）平稳的。

|            | 内容                                        |
| ---------- | ----------------------------------------- |
| 原假设 $H\_0$ | **（趋势）平稳**                                |
| 备择 $H\_1$  | 存在单位根                                     |
| 结论         | 统计量**大于**临界值 / p 值小 → 拒绝 $H\_0$ → **非平稳** |
| 设定         | `regression='c'`（水平平稳）或 `'ct'`（趋势平稳）      |

**注意**：KPSS 的 $H\_0$ 与 ADF **相反**，所以二者的"拒绝"含义相反，最容易看错。

## 联合解读

| ADF（$H\_0$ 单位根） | KPSS（$H\_0$ 平稳） | 结论            | 处理        |
| --------------- | --------------- | ------------- | --------- |
| 拒绝              | 不拒绝             | **平稳**        | 可直接建模     |
| 不拒绝             | 拒绝              | **非平稳（含单位根）** | 差分        |
| 不拒绝             | 不拒绝             | 证据不足（样本短或功效低） | 谨慎，试差分并看图 |
| 拒绝              | 拒绝              | 趋势平稳或存在结构突变   | 去趋势，检查突变  |

表后说明：两列分别是 ADF 与 KPSS
的结果，第三列是综合结论，第四列是建议处理。**当两个检验矛盾时，别硬套结论**，应结合图形、领域知识和后续的残差检验。

## 代码

``` python
from statsmodels.tsa.stattools import adfuller, kpss

adf_stat, adf_p, usedlag, nobs, crit, icbest = adfuller(y, regression="c", autolag="AIC")
print(f"ADF stat={adf_stat:.3f} p={adf_p:.3f} 临界值={crit}")       # p<0.05 → 拒绝单位根

kpss_stat, kpss_p, lags, crit = kpss(y, regression="c", nlags="auto")
print(f"KPSS stat={kpss_stat:.3f} p={kpss_p:.3f}")                  # p<0.05 → 拒绝平稳

# 判断差分阶数
from pmdarima.arima import ndiffs
print(ndiffs(y, test="adf"), ndiffs(y, test="kpss"))               # 见 statsmodels 与 pmdarima
```

KPSS 的 p 值在 statsmodels 里被限制在 0.01\~0.1 区间（查表插值），会出现
InterpolationWarning，属正常现象。

## 其他单位根检验

| 检验                                   | 特点                                                                            |
| ------------------------------------ | ----------------------------------------------------------------------------- |
| **PP**（Phillips-Perron）              | 用非参数方式修正残差自相关与异方差，不加滞后差分项                                                     |
| **DF-GLS**（Elliott-Rothenberg-Stock） | 先 GLS 去趋势，功效高于 ADF                                                            |
| **Zivot-Andrews**                    | 允许一个**内生结构突变**                                                                |
| **季节单位根检验**（HEGY、OCSB、CH）            | 判断是否需要季节差分，见 [SARIMA 与 SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md) |
| 面板单位根（LLC、IPS）                       | 多条序列                                                                          |

## 局限与陷阱

1.  **功效低**：样本短、$\\phi$ 接近 1 时，ADF 很难拒绝单位根（容易把近似单位根误判为单位根）；
2.  **结构突变**会让 ADF 偏向不拒绝单位根（把突变当成随机趋势）；
3.  **设定敏感**：常数/趋势项、滞后阶数选错会改变结论；
4.  **异方差与异常值**影响检验大小，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
5.  检验只回答"含单位根否"，**不决定差分阶之外的建模**，仍需看 ACF 与残差，见
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)、[残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)；
6.  **过度差分**会引入负自相关与更大方差，差分到平稳即可（多数情况 $d\\le 1$）；
7.  对金融收益等序列，平稳不等于可预测，见
    [金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md)。

## 与建模流程的关系

``` mermaid
flowchart LR
    A["原序列"] --> B["画图 ACF"]
    B --> C["ADF 与 KPSS"]
    C -->|"非平稳"| D["差分 或 去趋势 季节差分"]
    D --> C
    C -->|"平稳"| E["建模 ARMA 或 ETS"]
    E --> F["残差诊断"]
```

图中：先看图与 ACF，再做 ADF/KPSS；非平稳就变换后复检，平稳后建模并做残差诊断，见 [AR MA ARMA
的识别与估计](1235_ML_Tasks_TimeSeries_Classical_ARMA.md)。多变量时若各序列都含单位根，还要检验**协整**，见
[协整与 VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)。

## Reference

  - [Dickey & Fuller, Distribution of the estimators for autoregressive
    time series with a unit root
    (JASA, 1979)](https://doi.org/10.1080/01621459.1979.10482531)
  - [Kwiatkowski et al., Testing the null hypothesis of stationarity
    against the alternative of a unit root (Journal of
    Econometrics, 1992)](https://doi.org/10.1016/0304-4076%2892%2990104-Y)
  - [statsmodels - adfuller /
    kpss](https://www.statsmodels.org/stable/tsa.html)
  - [Forecasting: Principles and Practice - Unit root
    tests](https://otexts.com/fpp3/stationarity.html)
