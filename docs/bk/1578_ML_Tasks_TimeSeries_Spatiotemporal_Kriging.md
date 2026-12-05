-----

| Title     | ML Tasks TimeSeries Spatiotemporal Kriging             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:19:20Z`                                 |
| Updated @ | `2026-12-05T05:19:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1578) |

-----

# 空间插值与克里金

**空间插值**用有限站点的观测，估计**未观测位置**的取值，例如由气象站推断全域气温，由监测站估计空气质量地图。**克里金（Kriging）**是地统计学的经典方法：**最佳线性无偏预测（BLUP）**，权重由**空间协方差（变异函数）**决定，并同时给出**预测方差**。它是
[高斯过程回归](1430_ML_Tasks_TimeSeries_ML_GPR.md) 在空间上的同一回事。

## 普通克里金

在未观测点 $s\_0$ 的估计是观测值的线性组合，权重由**无偏性约束**与**最小化方差**求得：

$$ \\hat Z(s\_0)=\\sum\_{i=1}^{n}\\lambda\_iZ(s\_i),\\qquad
\\sum\_i\\lambda\_i=1,\\qquad \\begin{pmatrix}\\Gamma&\\mathbf 1\\
\\mathbf 1^{\\top}&0\\end{pmatrix}\\begin{pmatrix}\\boldsymbol\\lambda\\
\\mu\\end{pmatrix}=\\begin{pmatrix}\\boldsymbol\\gamma\_0\\
1\\end{pmatrix} $$

其中：

  - $\\lambda\_i$：观测点 $s\_i$ 的权重；$\\sum\\lambda\_i=1$ 保证无偏（均值未知但常数）
  - $\\Gamma\_{ij}=\\gamma(|s\_i-s\_j|)$：观测点间的**半变异函数**值；$\\boldsymbol\\gamma\_0$：观测点与目标点的半变异函数向量；$\\mu$：拉格朗日乘子
  - 预测方差为
    $\\sigma\_K^2(s\_0)=\\boldsymbol\\lambda^{\\top}\\boldsymbol\\gamma\_0+\\mu$，**离观测点越远方差越大**

## 变异函数

半变异函数描述"距离 $h$ 时差异有多大"：

$$
\\gamma(h)=\\tfrac12,\\mathbb{E}\\bigl\[(Z(s)-Z(s+h))^2\\bigr\],\\qquad
\\gamma\_{\\text{sph}}(h)=c\_0+c\\Bigl(\\tfrac{3h}{2a}-\\tfrac{h^3}{2a^3}\\Bigr)\\
\\ (0\<h\\le a) $$

其中：

  - $c\_0$：块金（nugget，微尺度变化与测量误差）；$c$：偏基台（partial
    sill）；$a$：变程（range，超过则不再相关）
  - 实际中先算**经验变异函数**，再拟合球状/指数/高斯模型；这一步与 GP 中学习核超参数对应

## 方法对比与时空扩展

| 方法         | 特点                                                                               |
| ---------- | -------------------------------------------------------------------------------- |
| 反距离加权（IDW） | 简单，无不确定性，权重人为设定                                                                  |
| 普通/泛克里金    | 基于协方差结构的最优线性预测，**有方差**；泛克里金允许趋势项                                                 |
| 协同克里金      | 利用辅助变量（如海拔）                                                                      |
| **时空克里金**  | 协方差同时依赖空间与时间，见可分/不可分时空协方差模型                                                      |
| 深度/图方法     | 图神经网络做站点间插值（归纳式），见 [交通预测](1577_ML_Tasks_TimeSeries_Spatiotemporal_TrafficGNN.md) |
| GP + 稀疏近似  | 大规模时用诱导点或 SPDE/INLA                                                              |

## 实践

1.  **平稳性假设**：均值/变异函数是否空间平稳，必要时去趋势（泛克里金）。
2.  评估用**留一交叉验证**或空间块留出，避免相邻站点泄漏，见
    [时空数据基础](1574_ML_Tasks_TimeSeries_Spatiotemporal_Basics.md)。
3.  站点分布不均时，预测在稀疏区域的**方差**应被报告，而非只给点估计。
4.  与时序缺失的联系见
    [低秩与矩阵补全](1551_ML_Tasks_TimeSeries_Imputation_LowRankCompletion.md)、[缺失机制](1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism.md)。

## Reference

  - Matheron, *Principles of geostatistics*, Economic Geology, 1963
  - Cressie, *Statistics for Spatial Data*, Wiley, 1993
  - Rasmussen & Williams, *Gaussian Processes for Machine Learning*, MIT
    Press, 2006
  - Wikle, Zammit-Mangion & Cressie, *Spatio-Temporal Statistics with
    R*, CRC Press, 2019
