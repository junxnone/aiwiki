-----

| Title     | ML Tasks TimeSeries Math SparseLasso                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:40:57Z`                                 |
| Updated @ | `2026-12-04T09:40:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1374) |

-----

# 稀疏表示与 Lasso 路径

**稀疏性**是处理高维时序问题的重要先验：在大量候选特征（滞后、协变量、字典原子）中，真正起作用的往往只有少数几个。**Lasso** 通过
$\\ell\_1$ 惩罚自动选择变量，**弹性网**兼顾相关特征，**稀疏编码/字典学习**用少量原子表示信号，**稀疏
VAR**用于高维多变量依赖结构发现。本文介绍这些方法的原理、**正则化路径**、调参、以及在时序预测与因果结构发现中的使用。

## Lasso

线性回归 $y=\\mathbf X\\boldsymbol\\beta+\\epsilon$ 中加 $\\ell\_1$ 惩罚：

$$ \\hat{\\boldsymbol\\beta}=\\arg\\min\_{\\boldsymbol\\beta}\\
\\frac{1}{2n}\\lVert\\mathbf y-\\mathbf
X\\boldsymbol\\beta\\rVert\_2^{2}+\\lambda\\lVert\\boldsymbol\\beta\\rVert\_1
$$

其中 $\\lambda\\ge0$
控制稀疏程度，$\\lVert\\boldsymbol\\beta\\rVert\_1=\\sum\_j\\lvert\\beta\_j\\rvert$。$\\ell\_1$
约束域有"尖角"，解倾向落在坐标轴上，使**部分系数恰好为 0**，实现变量选择。对标准化后的特征，坐标下降的每一步有**软阈值**闭式：

$$ \\hat\\beta\_j\\leftarrow\\mathcal
S\\bigl(z\_j,\\lambda\\bigr)=\\text{sign}(z\_j),\\bigl(\\lvert
z\_j\\rvert-\\lambda\\bigr)\_{+} $$

其中 $z\_j$ 为特征 $j$ 与当前偏残差的相关，$(\\cdot)\_+=\\max(\\cdot,0)$。

## 正则化路径

当 $\\lambda$ 从大（全部系数为 0，$\\lambda\_{\\max}=\\max\_j\\lvert\\mathbf
x\_j^{\\top}\\mathbf y\\rvert/n$）逐渐减小，系数逐个进入模型，形成**分段线性的路径**（LARS
算法可精确计算全路径）。

``` mermaid
flowchart LR
    A["lambda 很大 系数全为 0"] --> B["逐渐减小 重要特征先进入"]
    B --> C["更多特征进入 系数增大"]
    C --> D["lambda 趋 0 接近 OLS 过拟合"]
    B --> E["用时间序列交叉验证 选 lambda"]
```

图中：路径展示变量进入顺序，进入越早越重要。结论：路径本身就是**变量重要性排序**，且交叉验证可选出合适的 $\\lambda$。

| 选 $\\lambda$ 的方法 | 说明                                                                             |
| ---------------- | ------------------------------------------------------------------------------ |
| 时序交叉验证           | 用滚动/扩展窗口，**不能随机划分**，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md) |
| **1-SE 规则**      | 选交叉验证误差在最小值一个标准误内的最大 $\\lambda$（更稀疏更稳）                                         |
| AIC/BIC          | 以自由度（非零系数个数）近似                                                                 |
| 稳定性选择            | 在子样本上重复 Lasso，统计变量被选概率，缓解不稳定                                                   |

## 家族方法

| 方法                 | 惩罚                                    | 解决的问题               |
| ------------------ | ------------------------------------- | ------------------- |
| Lasso              | $\\ell\_1$                            | 稀疏选择                |
| **弹性网**            | $\\alpha\\ell\_1+(1-\\alpha)\\ell\_2$ | 相关特征成组选入            |
| Group Lasso        | 组内 $\\ell\_2$、组间 $\\ell\_1$           | 整组变量（如同一特征的多个滞后）一起选 |
| **Adaptive Lasso** | 加权 $\\ell\_1$                         | 具有 oracle 性质        |
| Fused Lasso        | 相邻系数差的 $\\ell\_1$                     | 系数分段常数，**变点检测**     |
| SCAD / MCP         | 非凸                                    | 减少大系数的偏差            |
| 稀疏 PCA / 稀疏字典      | 载荷/编码稀疏                               | 可解释成分               |

## 时序中的应用

### 稀疏自回归与高维 VAR

对 $k$ 个序列的 VAR($p$)，参数 $k^2p$ 个。加 $\\ell\_1$ 惩罚得**稀疏 VAR**：

$$ \\min\_{A\_1,\\dots,A\_p}\\ \\sum\_{t}\\Bigl\\lVert\\mathbf
y\_t-\\sum\_{l=1}^{p}A\_l\\mathbf
y\_{t-l}\\Bigr\\rVert\_2^{2}+\\lambda\\sum\_{l=1}^{p}\\lVert
A\_l\\rVert\_1 $$

其中 $A\_l$ 为滞后 $l$ 的系数矩阵；非零元素给出**哪些序列影响哪些序列**的稀疏网络，可用于依赖结构发现（Lasso
版格兰杰因果），见
[格兰杰因果检验](1364_ML_Tasks_TimeSeries_Math_GrangerTest.md)、[向量自回归
VAR](1244_ML_Tasks_TimeSeries_Classical_VAR.md)。分层/组版本（按滞后分组，惩罚更长滞后更重）更符合时序直觉（Hierarchical
VAR）。

### 稀疏特征选择

对滞后、滚动特征、日历、协变量构成的大特征集，用 Lasso 路径排序，见
[特征选择与滚动重要性](1423_ML_Tasks_TimeSeries_ML_FeatureSelection.md)。

### 稀疏表示与字典学习

信号 $\\mathbf y\\approx\\mathbf
D\\boldsymbol\\alpha$，$\\boldsymbol\\alpha$ 稀疏：

$$ \\min\_{\\mathbf D,\\boldsymbol\\alpha}\\ \\lVert\\mathbf y-\\mathbf
D\\boldsymbol\\alpha\\rVert\_2^{2}+\\lambda\\lVert\\boldsymbol\\alpha\\rVert\_1
$$

其中 $\\mathbf D$ 为字典（可预设：傅里叶/小波，或从数据学习，如
K-SVD）。用途：去噪、压缩、基于稀疏编码的异常检测（重构误差大者异常）、特征提取。

### 其他

| 用途                                   | 说明                                   |
| ------------------------------------ | ------------------------------------ |
| **趋势滤波（$\\ell\_1$ trend filtering）** | 对二阶差分施加 $\\ell\_1$ 惩罚，得到分段线性趋势，拐点即变点 |
| **稀疏频谱估计**                           | 少数主导周期的识别                            |
| 压缩感知重建                               | 低于奈奎斯特采样重构稀疏信号                       |
| 稀疏动力学辨识（SINDy）                       | 从数据发现微分方程                            |

## 注意事项

1.  **标准化特征**后再用 Lasso（惩罚对尺度敏感）；
2.  强相关特征（滞后之间）下 Lasso 选择不稳定，用弹性网或稳定性选择；
3.  $\\ell\_1$ 估计有**收缩偏差**，可用"Lasso 选变量 + OLS 重估计"（relaxed Lasso）；
4.  非平稳数据上路径会随时间变，定期重选；
5.  变量选择的统计推断需要**选择后推断**方法，不能直接用 OLS 标准误。

## Reference

  - [Tibshirani, Regression Shrinkage and Selection via the Lasso (JRSS
    B, 1996)](https://doi.org/10.1111/j.2517-6161.1996.tb02080.x)
  - [Zou & Hastie, Regularization and variable selection via the elastic
    net (JRSS
    B, 2005)](https://doi.org/10.1111/j.1467-9868.2005.00503.x)
  - [Efron et al., Least Angle Regression (Annals of
    Statistics, 2004)](https://doi.org/10.1214/009053604000000067)
  - [Nicholson, Matteson, Bien, VARX-L: Structured Regularization for
    Large Vector Autoregressions with Exogenous Variables (International
    Journal of
    Forecasting, 2017)](https://doi.org/10.1016/j.ijforecast.2017.01.004)
  - [Kim, Koh, Boyd, Gorinevsky, $\\ell\_1$ Trend Filtering (SIAM
    Review, 2009)](https://doi.org/10.1137/070690274)
