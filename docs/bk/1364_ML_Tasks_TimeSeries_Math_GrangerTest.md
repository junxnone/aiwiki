-----

| Title     | ML Tasks TimeSeries Math GrangerTest                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:33:59Z`                                 |
| Updated @ | `2026-12-04T09:33:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1364) |

-----

# 格兰杰因果检验

\*\*格兰杰因果（Granger causality）\*\*回答一个可操作的问题：**加入变量 $x$ 的历史，是否能显著改善对 $y$
的预测？**如果能，就称 $x$ "格兰杰引起"
$y$。它不是哲学意义上的因果，而是**预测意义上的因果**，但因其简单、可检验，成为时间序列依赖分析的第一工具。更进一步的方法见
[格兰杰因果进阶](1561_ML_Tasks_TimeSeries_Causal_GrangerAdvanced.md)，VAR 框架见
[向量自回归 VAR](1244_ML_Tasks_TimeSeries_Classical_VAR.md)。

## 定义

给定信息集，若在预测 $y\_{t+1}$ 时，包含 $x$ 的过去能降低均方预测误差：

$$ \\sigma^2\\bigl(y\_{t+1}\\mid y\_{\\le t},,x\_{\\le
t}\\bigr)\<\\sigma^2\\bigl(y\_{t+1}\\mid y\_{\\le t}\\bigr) $$

其中 $\\sigma^2(\\cdot\\mid\\cdot)$ 为最优预测的误差方差；不等式成立则 $x$ 格兰杰引起
$y$。注意"全部相关信息"需被包含，遗漏第三个变量会产生**虚假因果**。

## 检验方法（线性）

在二元 VAR 中比较**受限**模型（只含 $y$ 自身滞后）与**非受限**模型（再加 $x$ 的滞后）：

$$
y\_t=c+\\sum\_{i=1}^{p}a\_iy\_{t-i}+\\sum\_{i=1}^{p}b\_ix\_{t-i}+\\epsilon\_t,\\qquad
H\_0:\\ b\_1=\\dots=b\_p=0 $$

其中 $p$ 为滞后阶数。统计量：

$$
F=\\frac{(\\text{RSS}\_R-\\text{RSS}\_U)/p}{\\text{RSS}\_U/(n-2p-1)}\\
\\sim\\ F(p,,n-2p-1) $$

其中 $\\text{RSS}\_R,\\text{RSS}\_U$ 分别为受限与非受限模型的残差平方和，$n$ 为样本数；拒绝 $H\_0$
表示 $x$ 格兰杰引起 $y$。**要对两个方向分别检验**，可能出现单向、双向（反馈）或无因果。

``` mermaid
flowchart TD
    A["两个序列 x y"] --> B["检验平稳性 必要时差分或 VECM"]
    B --> C["选滞后阶 p AIC BIC"]
    C --> D["检验 x 引起 y"]
    C --> E["检验 y 引起 x"]
    D --> F["解读 单向 双向 无"]
    E --> F
```

图中：先预处理与选阶，再做两个方向的检验。结论：**滞后阶选择与平稳性处理**决定检验是否可信。

## 关键前提与处理

| 问题       | 影响                    | 处理                                                                                                                                 |
| -------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **非平稳**  | 伪回归，F 统计量不服从标准分布      | 差分后检验；若协整，用 **Toda-Yamamoto** 方法（在水平 VAR 中多加 $d\_{\\max}$ 阶滞后，只检验前 $p$ 阶）                                                          |
| **滞后阶**  | 太小遗漏，太大功效下降           | 用信息准则（AIC/BIC）选择，见 [模型定阶 ACF PACF 与信息准则](1237_ML_Tasks_TimeSeries_Classical_OrderSelection.md)                                     |
| **遗漏变量** | 第三变量同时驱动 $x,y$ 造成虚假因果 | 加入条件变量（多变量格兰杰），或用条件检验                                                                                                              |
| **采样频率** | 低频采样会掩盖或造成瞬时因果        | 用与真实因果延迟匹配的频率                                                                                                                      |
| **非线性**  | 线性检验漏检                | 非线性格兰杰、神经格兰杰，见 [神经格兰杰](1565_ML_Tasks_TimeSeries_Causal_NeuralGranger.md)、[传递熵](1563_ML_Tasks_TimeSeries_Causal_TransferEntropy.md) |
| **多重检验** | 多变量对检验时假阳性增多          | Bonferroni/FDR 校正                                                                                                                  |
| **结构突变** | 全样本检验失效               | 分段或滚动检验                                                                                                                            |

## 与相关概念的区别

| 概念        | 回答                    | 区别                                                                           |
| --------- | --------------------- | ---------------------------------------------------------------------------- |
| 相关        | 同步变化                  | 无方向，无时间先后                                                                    |
| **格兰杰因果** | $x$ 的**过去**是否增量预测 $y$ | 有时间方向；仍是预测意义，非干预意义                                                           |
| 传递熵       | 非线性信息流                | 线性高斯下与格兰杰等价                                                                  |
| 结构因果/干预   | 改变 $x$ 对 $y$ 的效应      | 需要因果图或实验，见 [因果推断基础 潜在结果](1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes.md) |
| 同期因果      | $x\_t\\to y\_t$       | 格兰杰检验无法识别，需要识别假设                                                             |

一个常见误区：**格兰杰因果 ≠ 可通过操控 $x$ 改变 $y$**。例：公鸡打鸣"引起"日出（预测上领先），但干预公鸡并不改变日出。

## 在预测与运维中的使用

1.  **特征/协变量筛选**：先检验哪些外生变量对目标有增量预测力，再放入模型，见
    [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)；
2.  **指标关联**：运维指标间的领先-滞后关系，辅助根因分析，见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)；
3.  **宏观与金融**：货币政策与产出、油价与通胀等；
4.  结果解读时报告**滞后阶、F 值、p 值与方向**，并做稳健性（换滞后阶、换样本段）。

## 实务建议

1.  流程：单位根检验 → 选阶 → 双向检验 → 稳健性；
2.  样本较短（几十个点）时检验功效低，别过度解读"不显著"；
3.  对多变量系统用**条件格兰杰**或图结构方法（如 PCMCI），见 [PCMCI 与
    tigramite](1562_ML_Tasks_TimeSeries_Causal_PCMCI.md)；
4.  与脉冲响应结合描述动态，见 [VAR
    脉冲响应与方差分解](1340_ML_Tasks_TimeSeries_Classical_VARImpulseResponse.md)。

## Reference

  - [Granger, Investigating Causal Relations by Econometric Models and
    Cross-spectral Methods
    (Econometrica, 1969)](https://doi.org/10.2307/1912791)
  - [Toda & Yamamoto, Statistical inference in vector autoregressions
    with possibly integrated processes (Journal of
    Econometrics, 1995)](https://doi.org/10.1016/0304-4076%2894%2901616-8)
  - [Lütkepohl, New Introduction to Multiple Time Series Analysis
    (Springer, 2005)](https://doi.org/10.1007/978-3-540-27752-1)
  - [Shojaie & Fox, Granger Causality: A Review and Recent Advances
    (Annual Review of Statistics and Its
    Application, 2022)](https://doi.org/10.1146/annurev-statistics-040120-010930)
