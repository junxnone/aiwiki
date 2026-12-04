-----

| Title     | ML Tasks TimeSeries Classical MarkovSwitching          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:01:23Z`                                 |
| Updated @ | `2026-12-04T10:01:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1407) |

-----

# Markov switching 区制转换

许多序列在**不同"区制（regime）"**之间切换：经济的扩张/衰退、市场的低波动/高波动、设备的正常/退化/故障、用电的工作日/节假日模式。区制是**不可直接观测**的，但决定了序列的均值、方差、动态。**Markov
switching 模型（Hamilton
1989）**用一个**隐马尔可夫链**表示当前区制，不同区制下用不同参数的子模型。它与**结构突变**（永久改变）不同，强调**反复切换**，并能提供**区制概率**与**持续期**。基础见
[马尔可夫链与平稳分布](1357_ML_Tasks_TimeSeries_Math_MarkovChain.md)。

## 模型

设隐状态 $S\_t\\in{1,\\dots,K}$ 为一阶马尔可夫链，转移矩阵
$P=(p\_{ij})$，$p\_{ij}=P(S\_t=j\\mid S\_{t-1}=i)$。观测在各区制下服从：

$$
y\_t=\\mu\_{S\_t}+\\phi\_{S\_t},(y\_{t-1}-\\mu\_{S\_{t-1}})+\\sigma\_{S\_t},\\varepsilon\_t,\\qquad
\\varepsilon\_t\\sim\\mathcal N(0,1) $$

其中：

  - $\\mu\_{S\_t}$：区制依赖的**均值**；$\\sigma\_{S\_t}$：区制依赖的**标准差**；
  - $\\phi\_{S\_t}$：区制依赖的自回归系数（Hamilton 原始模型对增长率用 AR(4)，均值切换）；
  - 可**选择**哪些参数随区制切换：只切换均值、只切换方差，或全部（含 AR 系数、截距、回归系数）。

两区制的**转移概率**与**期望持续期**：

$$
P=\\begin{pmatrix}p\_{11}&1-p\_{11}\\1-p\_{22}\&p\_{22}\\end{pmatrix},\\qquad
\\mathbb E\[D\_i\]=\\frac1{1-p\_{ii}} $$

其中 $D\_i$ 为区制 $i$ 的持续期；例如 $p\_{11}=0.95$ 表示区制 1 平均持续 20
期。**稳态概率**：$\\pi\_1=\\dfrac{1-p\_{22}}{2-p\_{11}-p\_{22}}$。

## 估计与推断

| 项        | 方法                                                         |
| -------- | ---------------------------------------------------------- |
| **似然**   | 用 **Hamilton 滤波**递推 $P(S\_t=j\\mid y\_{1:t})$，同时得到对数似然     |
| **参数估计** | 极大似然（数值优化）或 **EM**（Baum-Welch 在隐马尔可夫中的版本）；贝叶斯用 MCMC（Gibbs） |
| **滤波概率** | $P(S\_t\\mid y\_{1:t})$：仅用到当前的信息，可用于**实时识别**               |
| **平滑概率** | $P(S\_t\\mid y\_{1:T})$：用全样本，更准，用于事后分析（**不可用于预测**，否则泄漏）    |
| **预测**   | $P(S\_{t+h}\\mid y\_{1:t})=P^{h}$ 作用于当前滤波概率；预测分布是各区制预测的混合  |

Hamilton 滤波的核心递推：

$$ \\xi\_{t\\mid t}(j)\\ \\propto\\ \\sum\_{i}p\_{ij},\\xi\_{t-1\\mid
t-1}(i);f\\bigl(y\_t\\mid S\_t=j,,y\_{1:t-1}\\bigr) $$

其中 $\\xi\_{t\\mid t}(j)=P(S\_t=j\\mid y\_{1:t})$，$f(\\cdot)$ 为区制 $j$
下的条件密度；先用转移矩阵做**预测**，再用当前观测的似然做**更新**，最后归一化。

``` mermaid
flowchart LR
    A["上期区制概率"] --> B["乘 转移矩阵 预测 本期区制"]
    B --> C["乘 各区制下 观测似然"]
    C --> D["归一化 得 本期滤波概率"]
    D --> E["预测 混合各区制 预测分布"]
    D --> A
```

图中：滤波的预测-更新循环。结论：区制概率是**软分配**，边界不清时为 0.5 附近，比硬分类更诚实。

## 扩展

| 扩展                           | 说明                                                                                            |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| **时变转移概率（TVTP）**             | $p\_{ij}$ 依赖协变量（如利差决定衰退概率）                                                                    |
| **Markov switching GARCH**   | 波动率动态随区制切换，描述波动聚集与区制                                                                          |
| **Markov switching VAR**     | 多变量                                                                                           |
| **隐半马尔可夫**                   | 显式建模持续期（非几何），见 [隐半马尔可夫模型](1409_ML_Tasks_TimeSeries_Classical_HiddenSemiMarkov.md)             |
| **Markov switching 回归/动态因子** | 经济周期指数                                                                                        |
| **贝叶斯 / 无限状态（HDP-HMM）**      | 区制数不预设                                                                                        |
| **与门限模型比较**                  | 门限（TAR）用**可观测变量**决定切换，见 [阈值自回归 TAR 与 STAR](1408_ML_Tasks_TimeSeries_Classical_ThresholdAR.md) |

## 区制数与模型选择

| 问题          | 说明                                                                    |
| ----------- | --------------------------------------------------------------------- |
| **区制数 $K$** | 用 BIC/AIC，但**似然比检验不服从标准分布**（Davies 问题：在原假设下某些参数不可识别）；常用 Hansen 检验、自助法 |
| **标签切换**    | 区制编号可交换，估计后按均值/方差排序                                                   |
| **局部极值**    | 多初值运行                                                                 |
| **区制含义**    | 需结合业务解释（例如"高波动区制"）                                                    |
| **过拟合**     | 样本短时多区制不稳                                                             |

## 应用

| 领域   | 例                                                                                   |
| ---- | ----------------------------------------------------------------------------------- |
| 宏观   | 经济周期（扩张/衰退）、通胀水平切换                                                                  |
| 金融   | 牛熊市、波动区制、资产配置                                                                       |
| 能源   | 电价的"正常/尖峰"区制，见 [电价预测 EPF](1624_ML_Tasks_TimeSeries_Competition_ElectricityPrice.md) |
| 工业   | 设备工况/健康状态，见 [健康指标构造](1588_ML_Tasks_TimeSeries_Maintenance_HealthIndicator.md)       |
| 运维   | 流量的"平稳/突发"状态                                                                        |
| 生理信号 | 睡眠分期、癫痫发作前后                                                                         |

## 局限

  - **一阶马尔可夫**与几何持续期假设；
  - 区制数、哪些参数切换需要事先选择；
  - 区制识别在短样本中不稳；
  - 实时判别有**滞后**（滤波概率需要若干观测才收敛）；
  - 对异常值敏感（异常点可能被当作新区制）；
  - 预测增益有限，常主要用于**描述与风险分层**。

## 实务建议

1.  先用**简单变体**（只切换均值/方差，$K=2$）；
2.  实时使用**滤波概率**，**不要用平滑概率做回测**；
3.  把区制概率作为**特征**给下游预测模型；
4.  区制间的预测分布做混合，概率评估见 [PIT
    直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)；
5.  与结构突变检验、变点检测互补使用，见 [结构突变检验 Chow 与
    Bai-Perron](1406_ML_Tasks_TimeSeries_Classical_StructuralBreakTests.md)、[变点检测
    PELT 与 BOCPD](1405_ML_Tasks_TimeSeries_Classical_ChangePoint.md)。

## Reference

  - [Hamilton, A New Approach to the Economic Analysis of Nonstationary
    Time Series and the Business Cycle
    (Econometrica, 1989)](https://doi.org/10.2307/1912559)
  - [Hamilton, Analysis of time series subject to changes in regime
    (Journal of
    Econometrics, 1990)](https://doi.org/10.1016/0304-4076%2890%2990093-9)
  - [Kim & Nelson, State-Space Models with Regime Switching (MIT
    Press, 1999)](https://mitpress.mit.edu/9780262112383/state-space-models-with-regime-switching/)
  - [Filardo, Business-Cycle Phases and Their Transitional Dynamics
    (Journal of Business & Economic
    Statistics, 1994)](https://doi.org/10.1080/07350015.1994.10524557)
  - [Hansen, The Likelihood Ratio Test under Nonstandard Conditions:
    Testing the Markov Switching Model of GNP (Journal of Applied
    Econometrics, 1992)](https://doi.org/10.1002/jae.3950070509)
