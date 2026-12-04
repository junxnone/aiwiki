-----

| Title     | ML Tasks TimeSeries Math Stationarity                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:59:57Z`                                 |
| Updated @ | `2026-12-04T02:54:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1212) |

-----

# 平稳性 弱平稳与严平稳

**平稳性**（stationarity）是经典时间序列分析的基石：只有序列的统计规律**不随时间变化**，用一条有限的样本去估计均值、方差、自相关才有意义。与之配套的**遍历性**（ergodicity）则说明"**用同一条序列的时间平均可以代替总体（系综）平均**"。理解这两个概念才知道为什么要差分、去趋势，以及现代深度模型为什么要做实例归一化。

## 严平稳与弱平稳

| 类型                         | 定义                                                                                                  | 强度          |
| -------------------------- | --------------------------------------------------------------------------------------------------- | ----------- |
| **严平稳**（strict）            | 任意有限个时刻的联合分布，在时间平移下不变：$(y\_{t\_1},\\dots,y\_{t\_n})\\overset{d}{=}(y\_{t\_1+h},\\dots,y\_{t\_n+h})$ | 强，现实中难以检验   |
| **弱平稳**（covariance / 二阶平稳） | 均值常数、方差有限且常数、自协方差只依赖滞后                                                                              | 弱，实践中使用的是这个 |

弱平稳的三个条件写成公式：

$$ \\mathbb E\[y\_t\]=\\mu,\\qquad
\\text{Var}(y\_t)=\\sigma^2\<\\infty,\\qquad
\\text{Cov}(y\_t,y\_{t-k})=\\gamma\_k\\ \\ (\\text{只依赖 }k) $$

其中：

  - $\\mu$：与 $t$ 无关的常数均值；
  - $\\sigma^2=\\gamma\_0$：有限且常数的方差；
  - $\\gamma\_k$：自协方差，只与滞后 $k$ 有关，见
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)。

关系：严平稳 + 二阶矩有限 ⟹ 弱平稳；反过来一般不成立（高斯过程例外，弱平稳与严平稳等价）。

## 典型的非平稳形态

``` mermaid
flowchart TD
    S["非平稳序列"] --> T["确定性趋势 均值随时间变化"]
    S --> U["随机趋势 单位根 随机游走"]
    S --> P["季节性 周期均值"]
    S --> V["方差变化 异方差 波动聚集"]
    S --> B["结构突变 水平或斜率跳变"]
    T --> T2["去趋势 回归减去趋势"]
    U --> U2["差分"]
    P --> P2["季节差分 或 季节虚拟变量"]
    V --> V2["对数或 Box-Cox 变换 GARCH"]
    B --> B2["分段建模 或 突变点检测"]
```

图中：左半是非平稳的五种来源，右半是对应的处理方式。结论：**不是所有非平稳都用差分解决**——趋势平稳用去趋势，随机趋势用差分，方差变化用变换，见
[差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)、[季节 趋势分解
STL](1230_ML_Tasks_TimeSeries_Data_STL.md)、[异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)。

### 趋势平稳 vs 差分平稳

  - **趋势平稳（TS）**：$y\_t=a+bt+\\varepsilon\_t$，减去趋势后平稳；冲击影响是**暂时的**；
  - **差分平稳（DS）**：$y\_t=\\delta+y\_{t-1}+\\varepsilon\_t$（带漂移的随机游走），差分后平稳；冲击影响是**永久的**，见
    [白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)。

两者在短样本上很难区分，但**预测行为完全不同**：TS 的长期预测沿趋势线，区间有界；DS 的区间随 $h$ 一直变宽。区分靠单位根检验，见
[单位根检验 ADF 与 KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)。

## 为什么平稳性重要

| 方面    | 原因                          |
| ----- | --------------------------- |
| 参数可估计 | 平稳时用单条序列的样本矩估计均值/自协方差是一致的   |
| 预测有意义 | 平稳序列的"未来与过去同分布"，外推才可靠       |
| 模型假设  | ARMA 要求平稳；ARIMA 通过差分把非平稳变平稳 |
| 回归不伪  | 非平稳序列间回归会产生**伪回归**          |
| 评估    | 训练期与测试期分布一致，指标才可信           |

现实中的大多数序列**并不严格平稳**，所以实用的态度是：**通过变换让序列"足够平稳"，并持续监控分布漂移**，见
[概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## 遍历性：一条序列能代表总体吗

**系综平均**（对大量独立"平行宇宙"的同一时刻取平均）与**时间平均**（对一条序列的所有时刻取平均）在一般情况下不同。**遍历性**保证：

$$ \\frac1T\\sum\_{t=1}^{T}y\_t\\ \\xrightarrow{\\ T\\to\\infty\\ }\\
\\mathbb E\[y\_t\]=\\mu $$

其中：

  - $T$：观测长度；$\\frac1T\\sum y\_t$：样本时间均值；
  - $\\mathbb E\[y\_t\]$：理论均值（系综平均）；
  - 箭头表示依概率（或几乎必然）收敛，对自协方差同理。

直观含义：我们**只有一条历史**（宇宙只有一个），要用它估计规律，就必须假设过程是遍历的。一个充分条件是自协方差随滞后衰减，$\\gamma\_k\\to
0$。

**反例**：每个个体有各自**固定的个体水平**（如每个用户的基础用电量不同），整体的系综平均与单个用户的时间平均不同；用单个用户的历史估计"总体均值"就会有偏。这也是**全局模型**在多序列场景下要引入静态协变量的原因之一，见
[全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

> **延伸阅读**：样本均值的方差、有效样本量、长期方差（HAC）与块自助法，见
> [遍历性与单条序列估计](1332_ML_Tasks_TimeSeries_Math_Ergodicity.md)。

## 检验与诊断

| 方法      | 看什么                                                               |
| ------- | ----------------------------------------------------------------- |
| 时序图     | 均值是否漂移、方差是否变化、有无突变                                                |
| 滚动统计    | 滚动均值/标准差是否稳定                                                      |
| ACF     | 缓慢线性衰减 → 非平稳，见 [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md) |
| ADF 检验  | 原假设：存在单位根（非平稳）                                                    |
| KPSS 检验 | 原假设：（趋势）平稳                                                        |
| 分段比较    | 不同时间段的分布是否一致（KS 检验、PSI）                                           |

常见组合：**同时做 ADF 与 KPSS**，两者结论一致才放心，见 [单位根检验 ADF 与
KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)。

## 深度模型里的平稳性

深度学习预测模型通常不要求平稳，但**分布漂移**（训练与测试的均值方差不同）会损害效果。主流对策是**实例归一化**：对每个输入窗口减均值、除标准差，输出再还原，见
[RevIN 可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。[Non-stationary
Transformer](0669_ML_Tasks_TimeSeries_Deep_NonstationaryTransformer.md)
则进一步指出"过度平稳化"会丢失有用信息，并设计去平稳注意力补偿。

## 实用流程

1.  画图、看滚动统计、做 ACF；
2.  方差随水平增大 → 对数/Box-Cox；
3.  趋势 → 差分（1 次通常够，$d\\ge 2$ 少见）或去趋势；
4.  季节 → 季节差分或季节项；
5.  做 ADF + KPSS 确认；
6.  过度差分会引入负自相关、增大方差——差分到刚好平稳即可。

## Reference

  - [Forecasting: Principles and Practice - Stationarity and
    differencing](https://otexts.com/fpp3/stationarity.html)
  - [Hamilton, Time Series Analysis (1994),
    Chapter 3](https://press.princeton.edu/books/hardcover/9780691042893/time-series-analysis)
  - [Kim et al., Reversible Instance Normalization for Accurate
    Time-Series Forecasting against Distribution Shift
    (ICLR 2022)](https://openreview.net/forum?id=cGDAkQo1C0p)
