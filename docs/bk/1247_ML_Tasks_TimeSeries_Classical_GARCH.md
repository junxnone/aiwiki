-----

| Title     | ML Tasks TimeSeries Classical GARCH                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:33:51Z`                                 |
| Updated @ | `2026-12-04T03:50:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1247) |

-----

# ARCH 与 GARCH 波动率

前面的模型都假设残差**方差恒定**。但金融收益、汇率、通胀、甚至某些传感器与服务指标，呈现**波动聚集**：大波动之后常跟着大波动，平静期之后继续平静。**ARCH**（Engle,
1982）与 **GARCH**（Bollerslev,
1986）让**条件方差随时间变化**，并能预测未来波动，是风险管理（VaR）、期权定价、仓位控制的基石。Engle
因 ARCH 获 2003 年诺贝尔经济学奖。场景背景见
[金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md)。

> **延伸阅读**：多资产的条件协方差与动态相关（BEKK、DCC），见 [DCC 与 BEKK 多元
> GARCH](1338_ML_Tasks_TimeSeries_Classical_MultivariateGARCH.md)。

## 为什么需要

以收益率 $r\_t$ 为例，典型"风格化事实"：

  - 收益几乎无自相关（均值难预测）；
  - **平方收益 $r\_t^2$ 有显著自相关**（波动可预测）——线性 ACF 看不出，要看**残差平方的 ACF**，见
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)、[Ljung-Box
    白噪声检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md) 的 ARCH-LM 检验；
  - 厚尾（极端值比正态更常见）、杠杆效应（下跌后波动更大）。

## ARCH 与 GARCH

把收益分解为均值与新息：$r\_t=\\mu\_t+\\varepsilon\_t$，$\\varepsilon\_t=\\sigma\_t
z\_t$，$z\_t\\sim$ i.i.d.（均值 0、方差 1，如正态或 t 分布）。关键是对**条件方差**
$\\sigma\_t^2$ 建模。

**ARCH($q$)**：条件方差依赖过去的平方新息：

$$ \\sigma\_t^2=\\omega+\\sum\_{i=1}^{q}\\alpha\_i,\\varepsilon\_{t-i}^2
$$

**GARCH($p,q$)**：加入过去的条件方差，参数更省：

$$
\\sigma\_t^2=\\omega+\\sum\_{i=1}^{q}\\alpha\_i,\\varepsilon\_{t-i}^2+\\sum\_{j=1}^{p}\\beta\_j,\\sigma\_{t-j}^2
$$

其中：

  - $\\sigma\_t^2$：时刻 $t$ 的**条件方差**（给定过去信息的波动）；$\\varepsilon\_t$：新息（残差）；
  - $\\omega\>0$：常数项；$\\alpha\_i\\ge0$：对**近期冲击**的反应系数（"ARCH
    项"）；$\\beta\_j\\ge0$：对**过去波动**的持续系数（"GARCH 项"）；
  - 平稳性条件（对 GARCH(1,1)）：$\\alpha+\\beta\<1$；长期（无条件）方差为
    $\\omega/(1-\\alpha-\\beta)$；
  - 波动**持续性**由 $\\alpha+\\beta$ 衡量，越接近 1，冲击的影响消散越慢（金融数据常在 0.95 以上）。

**GARCH(1,1)**（最常用）：

$$
\\sigma\_t^2=\\omega+\\alpha,\\varepsilon\_{t-1}^2+\\beta,\\sigma\_{t-1}^2
$$

它相当于对平方新息做**指数平滑**，所以与 EWMA 波动率（RiskMetrics，$\\lambda=0.94$）相近，见
[移动平均与加权平滑](1234_ML_Tasks_TimeSeries_Classical_MovingAverage.md)。

## 常见扩展

| 模型                        | 特点                                                                          | 解决的问题                                                                |
| ------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **GJR-GARCH**             | 对负冲击额外项 $\\gamma,\\varepsilon\_{t-1}^2\\mathbb 1\[\\varepsilon\_{t-1}\<0\]$ | **杠杆效应**：坏消息波动更大                                                     |
| **EGARCH**（Nelson）        | 对 $\\ln\\sigma\_t^2$ 建模，不需要参数非负约束                                           | 非对称、避免正性约束                                                           |
| **IGARCH**                | $\\alpha+\\beta=1$                                                          | 波动冲击永久，对应 EWMA                                                       |
| **FIGARCH**               | 分数积分                                                                        | **长记忆**波动，见 [长记忆与分数差分](1213_ML_Tasks_TimeSeries_Math_LongMemory.md)  |
| **GARCH-M**               | 波动进入均值方程                                                                    | 风险溢价                                                                 |
| **多元 GARCH**：DCC、BEKK、CCC | 多资产条件协方差/相关                                                                 | 组合风险，见 [动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md) |
| **GARCH-t / 偏 t**         | 新息用 t 分布                                                                    | **厚尾**                                                               |
| **随机波动（SV）**              | 波动本身是随机过程（隐变量）                                                              | 更灵活，估计更难（状态空间/MCMC）                                                  |
| HAR-RV                    | 用已实现波动率的日、周、月平均                                                             | 高频数据的实用预测，见 [金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md) |

## 估计与预测

用**极大似然**估计（对高斯 $z\_t$ 是对数似然；对 t 分布同理）。

波动率的 $h$ 步预测（GARCH(1,1)）：

$$ \\mathbb E\\bigl\[\\sigma\_{t+h}^2\\mid\\mathcal
F\_t\\bigr\]=\\bar\\sigma^2+(\\alpha+\\beta)^{h-1}\\bigl(\\sigma\_{t+1}^2-\\bar\\sigma^2\\bigr),\\qquad
\\bar\\sigma^2=\\frac{\\omega}{1-\\alpha-\\beta} $$

其中：

  - $\\bar\\sigma^2$：长期无条件方差；$\\sigma\_{t+1}^2$：下一期条件方差（由当前信息确定）；
  - $(\\alpha+\\beta)^{h-1}$：偏离长期均值的部分按此速率**指数衰减**；
  - 含义：**短期波动预测靠近当前水平，长期预测回归到长期均值**（均值回归）。

<!-- end list -->

``` python
# pip install arch
from arch import arch_model

am = arch_model(returns * 100, mean="Constant", vol="GARCH", p=1, o=0, q=1, dist="t")   # *100 提高数值稳定性
res = am.fit(disp="off")
print(res.summary())                                   # omega, alpha[1], beta[1], nu（t 自由度）
fc = res.forecast(horizon=10, reindex=False)
print(fc.variance.iloc[-1])                            # 未来 10 步的条件方差预测

# GJR-GARCH（杠杆）
res_gjr = arch_model(returns * 100, vol="GARCH", p=1, o=1, q=1, dist="t").fit(disp="off")

# VaR（1%）：用拟合的条件均值与波动
q = res.forecast(horizon=1).variance.iloc[-1, 0] ** 0.5
```

## 诊断

| 检查                                                          | 说明                                                                                        |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **标准化残差** $\\hat z\_t=\\hat\\varepsilon\_t/\\hat\\sigma\_t$ | 应近似 i.i.d.：无自相关、无残余 ARCH 效应                                                               |
| 标准化残差的 ACF 及其平方的 ACF                                        | 都应在置信带内                                                                                   |
| ARCH-LM 检验                                                  | 残余 ARCH 效应                                                                                |
| 分布检验                                                        | QQ 图、t 分布拟合                                                                               |
| 持续性 $\\alpha+\\beta$                                        | 过接近 1 时可能存在结构突变或估计不稳                                                                      |
| 回测                                                          | VaR 违例率（Kupiec、Christoffersen），见 [金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md) |

## 在其他领域的使用

GARCH 不只用于金融：

  - **服务/运维指标**：延迟、错误率的波动聚集；动态阈值可随条件方差调整，见 [阈值选择 POT
    与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)；
  - **预测区间**：均值模型（ARIMA/ETS）的残差若有 ARCH，则预测区间宽度应随条件方差变化（ARIMA-GARCH）；
  - **能源价格**：电价尖峰与波动聚集；
  - **异常检测**：新息相对条件波动的标准化幅度。

## 局限

1.  只建模**波动大小**，不建模方向；
2.  参数估计对异常值敏感，极端日会让 $\\alpha+\\beta$ 偏高，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
3.  单一 GARCH 难刻画结构突变，需要状态切换或滚动估计；
4.  高频数据（已实现波动率）通常比日收益 GARCH 更准；
5.  多元 GARCH 参数多，维数灾难，常用 DCC 或因子 GARCH；
6.  深度模型预测波动并不显著优于 GARCH 族，需严格比较，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## Reference

  - [Engle, Autoregressive Conditional Heteroscedasticity with Estimates
    of the Variance of United Kingdom Inflation
    (Econometrica, 1982)](https://doi.org/10.2307/1912773)
  - [Bollerslev, Generalized autoregressive conditional
    heteroskedasticity (Journal of
    Econometrics, 1986)](https://doi.org/10.1016/0304-4076%2886%2990063-1)
  - [arch - Python 波动率建模库](https://arch.readthedocs.io/)
  - [Forecasting: Principles and Practice -
    条件波动率相关讨论](https://otexts.com/fpp3/)
