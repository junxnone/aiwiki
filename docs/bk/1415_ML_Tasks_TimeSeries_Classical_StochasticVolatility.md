-----

| Title     | ML Tasks TimeSeries Classical StochasticVolatility     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:07:39Z`                                 |
| Updated @ | `2026-12-04T10:07:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1415) |

-----

# 随机波动率模型 SV

[GARCH](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)
中，条件方差是**过去观测的确定性函数**：给定历史，今天的波动率已知。**随机波动率（Stochastic
Volatility，SV）**模型把对数波动率视为**一个独立的潜在随机过程**，带有自己的新息——更接近"波动率本身不可观测、有自己的随机性"的直觉，并能自然刻画波动率的**持续性、厚尾、杠杆效应**。代价是**似然没有解析式**，估计更困难（需要
MCMC、粒子滤波或拟似然）。本文给出模型、估计方法、扩展及与 GARCH 的比较。

## 基本 SV 模型

$$ y\_t=\\exp\\bigl(h\_t/2\\bigr),\\varepsilon\_t,\\qquad
h\_{t+1}=\\mu+\\phi,(h\_t-\\mu)+\\sigma\_\\eta,\\eta\_t,\\qquad
\\varepsilon\_t,\\eta\_t\\sim\\mathcal N(0,1) $$

其中：

  - $y\_t$：（去均值的）收益；
  - $h\_t=\\ln\\sigma\_t^2$：**对数波动率**，是**隐状态**，服从 AR(1)；
  - $\\mu$：长期平均对数波动率（水平）；
  - $\\phi\\in(-1,1)$：**持续性**（金融数据常 0.95\~0.99，对应强波动聚集）；
  - $\\sigma\_\\eta$：波动率的**波动率**（vol-of-vol），越大波动率变化越剧烈；
  - $\\varepsilon\_t,\\eta\_t$：两个独立新息（SV 的两个随机源，而 GARCH 只有一个）。

**为什么用对数**：保证方差为正，且对数波动率近似服从正态更合适。**无条件分布**：$y\_t$
是正态变量的**尺度混合**，自动产生**厚尾**（超额峰度）。

## 与 GARCH 比较

| 维度    | GARCH          | SV                  |
| ----- | -------------- | ------------------- |
| 波动率   | 过去信息的**确定性函数** | **独立随机过程**（隐变量）     |
| 随机源个数 | 1              | 2                   |
| 似然    | **闭式**，易估计     | **无闭式**（需积分隐变量）     |
| 估计    | 极大似然（快）        | MCMC、粒子滤波、QML、矩方法   |
| 厚尾    | 靠新息分布          | 由尺度混合内生             |
| 预测    | 解析递推           | 滤波/模拟               |
| 理论连接  | 离散近似           | 与连续时间扩散模型（期权定价）自然衔接 |
| 实践    | 工业主流（简单稳健）     | 学术与高要求场景；常显示更好的拟合   |

结论：**SV 更灵活但更难**；实践里 GARCH 往往已够用，SV 在**期权定价、需要完整波动率分布、多变量/高维因子 SV**
时更有价值。

## 估计方法

| 方法                               | 思路                                                                                     | 特点       |
| -------------------------------- | -------------------------------------------------------------------------------------- | -------- |
| **拟极大似然（QML）**（Harvey 等）         | 取 $\\ln y\_t^2=h\_t+\\ln\\varepsilon\_t^2$，把 $\\ln\\varepsilon\_t^2$ 近似为正态，用 Kalman 滤波 | 简单快，估计有偏 |
| **MCMC（Kim-Shephard-Chib 1998）** | 把 $\\ln\\chi\_1^2$ 用**高斯混合**近似，Gibbs 采样隐状态与参数                                          | 精确、标准做法  |
| **粒子滤波 + PMMH**                  | 无偏似然估计 + MCMC                                                                          | 灵活，支持非线性 |
| 有效矩方法（EMM）、间接推断                  | 匹配矩                                                                                    |          |
| 积分嵌套 Laplace（INLA）               | 近似贝叶斯                                                                                  | 快        |

状态估计：给定参数，**平滑**得到 $\\hat h\_t$（用全样本，事后分析）；**滤波**得 $h\_t\\mid
y\_{1:t}$（用于预测，因果）。

``` mermaid
flowchart LR
    A["收益 y_t"] --> B["取 对数平方 ln y_t 的平方"]
    B --> C["线性近似状态空间 h_t 加 噪声"]
    C --> D["QML Kalman 或 混合近似 MCMC 或 粒子滤波"]
    D --> E["估计 mu phi sigma_eta 与 波动率路径"]
```

图中：把非线性 SV 转化为近似的状态空间问题求解。结论：**对数平方变换**是 SV 估计的关键技巧。

## 扩展

| 扩展                  | 说明                                                                                     |
| ------------------- | -------------------------------------------------------------------------------------- |
| **杠杆效应**            | 收益新息与波动新息相关：$\\text{Corr}(\\varepsilon\_t,\\eta\_t)=\\rho\<0$                          |
| **厚尾 SV**           | $\\varepsilon\_t\\sim t\_\\nu$                                                         |
| **跳跃**              | 加入收益跳跃（SVJ）                                                                            |
| **SV-in-mean**      | 波动率进入均值方程（风险溢价）                                                                        |
| **多变量/因子 SV**       | 高维协方差，见 [DCC 与 BEKK 多元 GARCH](1338_ML_Tasks_TimeSeries_Classical_MultivariateGARCH.md) |
| **长记忆 SV**          | $h\_t$ 为分数整合过程，见 [ARFIMA 分数整合](1416_ML_Tasks_TimeSeries_Classical_ARFIMA.md)           |
| **随机波动进入 VAR/BVAR** | 宏观预测中处理异方差，见 [贝叶斯 VAR](1411_ML_Tasks_TimeSeries_Classical_BayesianVAR.md)              |
| **实现波动率辅助**         | 联合建模高频已实现量（Realized SV），见 [HAR-RV 已实现波动率](1598_ML_Tasks_TimeSeries_Finance_HARRV.md)   |

## 预测与评估

| 项      | 说明                                                                                                    |
| ------ | ----------------------------------------------------------------------------------------------------- |
| 波动率预测  | $\\mathbb E\[h\_{t+k}\\mid h\_t\]=\\mu+\\phi^{k}(h\_t-\\mu)$；但**方差的期望**需考虑 $\\exp$ 的凸性，加方差修正项         |
| 评估损失   | QLIKE、MSE（对实现波动率），见 [项目 金融波动率预测与回测](1352_ML_Tasks_TimeSeries_Project_VolatilityBacktest.md)           |
| VaR/ES | 用预测分布的分位数，见 [风险度量 VaR 与 ES](1600_ML_Tasks_TimeSeries_Finance_VaRES.md)                                |
| 比较     | 与 GARCH、HAR 做 DM 检验，见 [基线对比与显著性检验 Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md) |
| 密度评估   | PIT，见 [PIT 直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)                              |

## 使用建议

1.  先用 GARCH/HAR 建立基线；SV 仅在需要时采用；
2.  估计务必**多链、检查收敛**（MCMC 的 $\\hat R$、有效样本量），$\\phi$ 与 $\\sigma\_\\eta$
    之间有强相关，难混合；
3.  数据尺度先标准化；
4.  极端值与异常日要谨慎（SV 对离群值的响应由 $\\sigma\_\\eta$ 决定）；
5.  在线应用用粒子滤波或预估计参数 + 滤波。

## Reference

  - [Taylor, Modelling Financial Time Series
    (Wiley, 1986)](https://www.worldscientific.com/worldscibooks/10.1142/6578)
  - [Kim, Shephard, Chib, Stochastic Volatility: Likelihood Inference
    and Comparison with ARCH Models (Review of Economic
    Studies, 1998)](https://doi.org/10.1111/1467-937X.00050)
  - [Shephard & Andersen, Stochastic Volatility: Origins and Overview
    (Handbook of Financial Time
    Series, 2009)](https://doi.org/10.1007/978-3-540-71297-8_10)
  - [Harvey, Ruiz, Shephard, Multivariate Stochastic Variance Models
    (Review of Economic Studies, 1994)](https://doi.org/10.2307/2297980)
  - [Hosszejni & Kastner, Modeling Univariate and Multivariate
    Stochastic Volatility in R with stochvol and factorstochvol
    (JSS, 2021)](https://doi.org/10.18637/jss.v100.i12)
