-----

| Title     | ML Tasks TimeSeries Math BayesHierarchical             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:33:53Z`                                 |
| Updated @ | `2026-12-04T09:33:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1363) |

-----

# 贝叶斯层次模型

当有**很多相关的序列/个体**，每条数据量又有限时，两种极端做法都不理想：**完全池化**（所有序列共用一组参数）忽略个体差异，**完全不池化**（每条独立估计）在数据少时噪声大。**贝叶斯层次模型（多层模型、混合效应模型）**取中间：每条序列有自己的参数，但这些参数来自一个**共同的上层分布**，数据少的序列自动向总体均值**收缩**。它是全局模型思想的概率版本，也是冷启动、小样本预测、层级预测的理论基础。统计基础见
[贝叶斯统计](https://junxnone.github.io/math/#/0074_数理统计_贝叶斯统计)。

## 三种池化方式

| 方式           | 做法                   | 优点                     | 缺点             |
| ------------ | -------------------- | ---------------------- | -------------- |
| 完全池化         | 所有序列共享同一组参数          | 参数少，稳                  | 忽略个体差异，偏差大     |
| 不池化          | 每条序列独立估计             | 个性化                    | 数据少的序列方差大，易过拟合 |
| **部分池化（层次）** | 个体参数来自共同先验，先验的参数也要学习 | 数据多的序列接近自身估计，数据少的向总体收缩 | 计算更复杂，需要推断超参数  |

## 模型结构

以 $J$ 条序列、第 $j$ 条的观测 $y\_{jt}$ 为例，两层模型：

$$ y\_{jt}\\sim\\mathcal
N\\bigl(\\theta\_j+\\boldsymbol\\beta\_j^{\\top}\\mathbf x\_{jt},\\
\\sigma^2\\bigr),\\qquad \\theta\_j\\sim\\mathcal N(\\mu\_\\theta,\\
\\tau^2),\\qquad \\mu\_\\theta\\sim\\mathcal N(0,10^2),\\
\\tau\\sim\\text{Half-}t $$

其中：

  - $\\theta\_j$：第 $j$ 条序列的个体水平（也可是斜率、季节幅度等）；
  - $\\mu\_\\theta$：总体均值；$\\tau^2$：个体间方差（**超参数**，要被数据估计）；
  - $\\sigma^2$：观测噪声方差；$\\mathbf x\_{jt}$：协变量，系数 $\\boldsymbol\\beta\_j$
    同样可以分层；
  - 最后两个分布是对超参数的**先验**（弱信息）。

<!-- end list -->

``` mermaid
flowchart TD
    H["超参数 mu tau"] --> T1["序列 1 参数 theta_1"]
    H --> T2["序列 2 参数 theta_2"]
    H --> TJ["序列 J 参数 theta_J"]
    T1 --> Y1["观测 序列 1"]
    T2 --> Y2["观测 序列 2"]
    TJ --> YJ["观测 序列 J"]
```

图中：超参数生成每条序列的参数，参数再生成观测。结论：**序列之间通过超参数共享统计强度**，信息可以在序列间"借用"。

## 收缩效应

对正态-正态模型，个体参数的后验均值是**个体估计与总体均值的加权平均**：

$$ \\hat\\theta\_j=\\lambda\_j,\\bar
y\_j+(1-\\lambda\_j),\\mu\_\\theta,\\qquad
\\lambda\_j=\\frac{\\tau^{2}}{\\tau^{2}+\\sigma^{2}/n\_j} $$

其中 $\\bar y\_j$ 为第 $j$ 条序列的样本均值，$n\_j$ 为其观测数，$\\lambda\_j\\in(0,1)$
为**收缩权重**：

  - $n\_j$ 大 → $\\lambda\_j\\to1$：更相信自身数据；
  - $n\_j$ 小或 $\\sigma^2$ 大 → $\\lambda\_j\\to0$：向总体均值收缩；
  - $\\tau^2$ 大（个体差异大）→ 收缩弱。

这解释了层次模型对**短序列、新序列**的优势：它们的估计被总体"拉回"，不会因少量噪声数据而剧烈波动（Stein 悖论的实践意义）。

## 在时序预测中的使用

| 场景         | 层次结构                                                                                          |
| ---------- | --------------------------------------------------------------------------------------------- |
| 多 SKU 需求预测 | SKU → 品类 → 总体；水平、促销弹性、季节幅度分层                                                                  |
| 多设备退化      | 设备 → 型号；退化速率分层，见 [退化轨迹与 Wiener 过程](1587_ML_Tasks_TimeSeries_Maintenance_WienerDegradation.md) |
| 多地区流行病/销量  | 地区参数共享先验                                                                                      |
| 层级时间序列     | 与协调方法互补，见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)                       |
| 新序列冷启动     | 用总体先验作为新序列的初始预测                                                                               |

时序层次模型常把**状态空间模型**与层次先验结合：每条序列有自己的局部水平/趋势，其方差参数在序列间共享先验，见
[结构时间序列](1336_ML_Tasks_TimeSeries_Classical_StructuralTS.md)。

## 推断方法

| 方法                 | 说明                                                                                |
| ------------------ | --------------------------------------------------------------------------------- |
| **MCMC（NUTS/HMC）** | 标准做法，可得完整后验，见 [MCMC 采样](https://junxnone.github.io/math/#/0145_数理统计_贝叶斯统计_MCMC采样) |
| **变分推断**           | 更快，近似，见 [变分推断](https://junxnone.github.io/math/#/0146_数理统计_贝叶斯统计_变分推断)            |
| 经验贝叶斯              | 先估计超参数，再按其计算个体后验；快但低估不确定性                                                         |
| 频率派混合模型            | 如线性混合效应模型（REML），结果与经验贝叶斯类似                                                        |

**常见计算问题**：个体间方差 $\\tau$ 接近 0 时的"漏斗"几何会使采样困难，需要**非中心参数化**（把
$\\theta\_j=\\mu+\\tau z\_j$，$z\_j\\sim\\mathcal N(0,1)$）。

## 诊断与评估

1.  **后验预测检验**：用后验模拟新数据，与观测对比；
2.  **留出序列/时段验证**：按时间滚动，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
3.  比较**池化/不池化/层次**三种预测的误差，层次通常在数据少的序列上更优；
4.  检查收缩程度与 $\\tau$ 的后验：$\\tau$ 的后验过大说明序列异质，可能需要分组层次；
5.  概率预测的校准检查，见 [PIT
    直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)。

## 局限

  - 假设序列"可交换"（来自同一总体）；异质性强时需要多层或混合先验；
  - 计算成本高于全局机器学习模型；
  - 先验选择影响小样本结果，需要敏感性分析；
  - 大规模（百万序列）时需要变分推断或可扩展近似。

## Reference

  - [Gelman & Hill, Data Analysis Using Regression and
    Multilevel/Hierarchical Models
    (Cambridge, 2007)](https://doi.org/10.1017/CBO9780511790942)
  - [Gelman et al., Bayesian Data Analysis (3rd ed.,
    CRC, 2013)](https://sites.stat.columbia.edu/gelman/book/)
  - [Efron & Morris, Stein's Paradox in Statistics (Scientific
    American, 1977)](https://doi.org/10.1038/scientificamerican0577-119)
  - [Betancourt & Girolami, Hamiltonian Monte Carlo for Hierarchical
    Models (2013, arXiv 1312.0906)](https://arxiv.org/abs/1312.0906)
