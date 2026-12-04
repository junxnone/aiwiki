-----

| Title     | ML Tasks TimeSeries Math Martingale                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:33:36Z`                                 |
| Updated @ | `2026-12-04T09:33:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1360) |

-----

# 鞅与随机游走检验

**鞅（martingale）**是"公平游戏"的数学化：在已知全部历史的条件下，下一步的期望等于当前值。它是金融有效市场假说的数学形式，也是判断"一条序列到底**能不能预测**"的理论基础。本文讲鞅与随机游走的关系，以及**检验序列是否鞅/随机游走**的常用方法（方差比检验、游程检验、自相关检验）。随机游走的基本性质见
[白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)。

## 定义

设 ${\\mathcal F\_t}$ 为信息流（到时刻 $t$ 为止的全部信息）。过程 ${X\_t}$ 是**鞅**，若：

$$ \\mathbb E\\bigl\[\\lvert X\_t\\rvert\\bigr\]\<\\infty,\\qquad
\\mathbb E\\bigl\[X\_{t+1}\\mid\\mathcal F\_t\\bigr\]=X\_t $$

其中第一式保证期望存在，第二式说明**对下一步的最优预测就是当前值**。**鞅差序列**（martingale
difference）$d\_t=X\_t-X\_{t-1}$ 满足 $\\mathbb E\[d\_{t+1}\\mid\\mathcal
F\_t\]=0$：**不可线性也不可非线性预测均值**，但可以不独立（方差可以随时间聚集）。

| 过程           | 条件      | 能否预测均值      | 备注              |
| ------------ | ------- | ----------- | --------------- |
| 独立同分布增量的随机游走 | 增量独立    | 否           | 最强的"不可预测"       |
| 鞅（增量为鞅差）     | 条件期望为 0 | 否           | 方差可变，如 GARCH 收益 |
| 不相关增量        | 仅线性不相关  | 线性不可，非线性可能可 | 最弱形式            |

三者包含关系：独立增量 ⇒ 鞅差 ⇒ 不相关增量。**检验不同层次的"随机游走假设"需要不同的方法**。

## 与预测的关系

若价格是鞅，则**任何基于历史的点预测都不会优于"明天等于今天"**，即朴素预测是最优的。这解释了为什么：

  - 金融价格上，朴素预测很难被击败，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
  - 但**波动率**不是鞅：收益的平方有自相关，可预测，见 [ARCH 与 GARCH
    波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)；
  - 带漂移的随机游走（$\\mathbb E\[X\_{t+1}\\mid\\mathcal
    F\_t\]=X\_t+\\mu$）是次鞅/上鞅，漂移法是最优预测。

## 方差比检验（Lo-MacKinlay）

随机游走的重要特征：**$q$ 期增量的方差是 1 期增量方差的 $q$ 倍**。定义方差比：

$$
\\text{VR}(q)=\\frac{\\text{Var}\\bigl(X\_t-X\_{t-q}\\bigr)}{q,\\text{Var}\\bigl(X\_t-X\_{t-1}\\bigr)}
$$

其中 $q$ 为聚合期数。随机游走下 $\\text{VR}(q)=1$；$\\text{VR}\>1$
表示**正自相关（动量）**，$\\text{VR}\<1$
表示**负自相关（均值回归）**。与自相关的关系：

$$ \\text{VR}(q)=1+2\\sum\_{k=1}^{q-1}\\Bigl(1-\\frac kq\\Bigr)\\rho\_k
$$

其中 $\\rho\_k$ 为增量的滞后 $k$ 自相关。检验统计量对**异方差稳健**（Lo-MacKinlay 的 $Z^\*$），多个
$q$ 联合检验可用 Chow-Denning 方法。

## 其他检验

| 检验                         | 检验对象     | 原假设       | 说明                                                                      |
| -------------------------- | -------- | --------- | ----------------------------------------------------------------------- |
| 自相关/Ljung-Box              | 增量的线性相关  | 增量不相关     | 见 [Ljung-Box 白噪声检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md)     |
| 游程检验（Wald-Wolfowitz）       | 符号序列的随机性 | 符号随机排列    | 非参数，不依赖分布                                                               |
| 单位根检验（ADF/PP/KPSS）         | 是否含单位根   | 有单位根（ADF） | 见 [单位根检验 ADF 与 KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)         |
| 方差比                        | 多期方差线性增长 | 随机游走      | 对异方差稳健版本常用                                                              |
| BDS                        | 非线性依赖    | i.i.d.    | 见 [序列相关与异方差检验](1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests.md) |
| 鞅差假设检验（Escanciano-Velasco） | 条件均值可预测性 | 鞅差        | 同时检验线性与非线性                                                              |

表后说明：单位根检验与方差比检验检验的是**不同的性质**——"有单位根"不等于"增量不可预测"。例如 ARIMA(1,1,0)
有单位根但增量可预测。

## 实务解读

1.  **价格序列做鞅检验**，应在对数收益上检验，而不是价格水平；
2.  检验通过只能说明**线性均值不可预测**，不排除波动率、尾部、跨资产可预测；
3.  **检验功效**有限：真实的小幅可预测性（年化几个百分点）在有限样本中很难检出；
4.  样本中的**市场微观结构**（买卖价差反弹）会造成负自相关，短频率下方差比 $\<1$ 未必代表可交易的均值回归；
5.  预测评估要与朴素基线比较，并做显著性检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## Reference

  - [Lo & MacKinlay, Stock Market Prices Do Not Follow Random Walks:
    Evidence from a Simple Specification Test (Review of Financial
    Studies, 1988)](https://doi.org/10.1093/rfs/1.1.41)
  - [Fama, Efficient Capital Markets: A Review of Theory and Empirical
    Work (Journal of Finance, 1970)](https://doi.org/10.2307/2325486)
  - [Campbell, Lo, MacKinlay, The Econometrics of Financial Markets
    (Princeton, 1997)](https://press.princeton.edu/books/hardcover/9780691043012/the-econometrics-of-financial-markets)
  - [Escanciano & Velasco, Generalized spectral tests for the martingale
    difference hypothesis (Journal of
    Econometrics, 2006)](https://doi.org/10.1016/j.jeconom.2005.01.014)
