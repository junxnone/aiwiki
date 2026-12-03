-----

| Title     | ML Tasks TimeSeries Math DMDKoopman                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:09:45Z`                                 |
| Updated @ | `2026-12-03T03:09:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1218) |

-----

# 动态模态分解 DMD 与 Koopman 视角

很多时间序列来自**动力系统**（流体、电网、神经活动、气候）。**Koopman
算子理论**提供了一个视角：把非线性动力系统提升到**可观测量的函数空间**，在那里演化是**线性**的。**动态模态分解（DMD）**是这一理论的数据驱动近似：从快照数据里提取**随时间指数增长/衰减/振荡的空间模态**，既能分析，也能做预测。它是
[Koopa](0672_ML_Tasks_TimeSeries_Deep_Koopa.md) 等把 Koopman
思想引入深度时序预测的理论基础。

## 动力系统与线性化

设系统状态 $\\mathbf x\_{k+1}=\\mathbf F(\\mathbf x\_k)$，$\\mathbf F$
非线性。**Koopman 算子** $\\mathcal K$ 作用在**可观测量** $g(\\mathbf x)$ 上：

$$ (\\mathcal K g)(\\mathbf x)=g\\bigl(\\mathbf F(\\mathbf x)\\bigr) $$

其中：

  - $\\mathbf x\_k$：第 $k$ 步的状态；$\\mathbf F$：真实（未知、非线性）的演化映射；
  - $g$：可观测量函数（状态的任意标量函数，如 $x\_1$、$x\_1x\_2$、$\\sin x\_2$）；
  - $\\mathcal K$：把 $g$ 映射为"下一步的 $g$"；**$\\mathcal K$ 是线性算子**（即使
    $\\mathbf F$ 是非线性），但作用空间是**无穷维**。

意义：在适当选择的可观测量（Koopman
特征函数）下，非线性动力学变成**线性演化**，可用特征值（增长率与频率）和特征函数分析。代价是维度无穷，实践中用有限维近似。

## DMD 的基本思想

给定按时间排列的快照 $\\mathbf x\_1,\\dots,\\mathbf x\_{m}$，（可能是高维，如 $n$
个传感器或网格点）。构造两个数据矩阵：

$$ \\mathbf X=\[\\mathbf x\_1,\\dots,\\mathbf x\_{m-1}\],\\qquad
\\mathbf X'=\[\\mathbf x\_2,\\dots,\\mathbf x\_m\] $$

其中：

  - $\\mathbf X\\in\\mathbb R^{n\\times(m-1)}$：前 $m-1$ 个快照；
  - $\\mathbf X'$：对应的下一时刻快照，即把 $\\mathbf X$ 的列整体后移一步。

DMD 寻找一个**最佳线性算子** $\\mathbf A$ 使 $\\mathbf X'\\approx\\mathbf A\\mathbf
X$，即

$$ \\mathbf A=\\arg\\min\_{\\mathbf A}|\\mathbf X'-\\mathbf A\\mathbf
X|\_F=\\mathbf X'\\mathbf X^{\\dagger} $$

其中：

  - $|\\cdot|\_F$：弗罗贝尼乌斯范数；
  - $\\mathbf X^{\\dagger}$：$\\mathbf X$ 的伪逆；
  - $\\mathbf A\\in\\mathbb R^{n\\times n}$：逼近的线性动力学。$n$
    很大时不直接求，而是在**低秩子空间**中计算。

### 精确 DMD 算法

1.  对 $\\mathbf X$ 做（截断）奇异值分解：$\\mathbf X\\approx\\mathbf
    U\_r\\boldsymbol\\Sigma\_r\\mathbf V\_r^{\\top}$（秩 $r$）；
2.  投影到低维：$\\tilde{\\mathbf A}=\\mathbf U\_r^{\\top}\\mathbf X'\\mathbf
    V\_r\\boldsymbol\\Sigma\_r^{-1}$（$r\\times r$）；
3.  对 $\\tilde{\\mathbf A}$ 做特征分解：$\\tilde{\\mathbf A}\\mathbf
    W=\\mathbf W\\boldsymbol\\Lambda$；
4.  **DMD 模态**：$\\boldsymbol\\Phi=\\mathbf X'\\mathbf
    V\_r\\boldsymbol\\Sigma\_r^{-1}\\mathbf W$；特征值 $\\lambda\_j$ 为**DMD
    特征值**；
5.  重构/预测：$\\mathbf
    x\_k\\approx\\sum\_{j=1}^{r}b\_j,\\lambda\_j^{,k-1}\\boldsymbol\\phi\_j$，其中
    $b\_j$ 由初始条件 $\\mathbf b=\\boldsymbol\\Phi^{\\dagger}\\mathbf x\_1$
    给出。

其中：

  - $\\mathbf U\_r,\\boldsymbol\\Sigma\_r,\\mathbf V\_r$：截断 SVD
    的左奇异向量、奇异值、右奇异向量（见
    [矩阵分解](https://junxnone.github.io/math/#/0040_线性代数_Matrix_矩阵分解)）；
  - $\\boldsymbol\\Lambda=\\text{diag}(\\lambda\_j)$：特征值对角阵；$\\boldsymbol\\phi\_j$：第
    $j$ 个 DMD 模态（空间结构）；
  - $b\_j$：模态的初始幅值。

### 特征值的含义

| 特征值 $\\lambda\_j$                         | 含义                                             |
| ----------------------------------------- | ---------------------------------------------- |
| $\\lvert\\lambda\_j\\rvert=1$             | 稳定振荡（或常值）                                      |
| $\\lvert\\lambda\_j\\rvert\<1$            | 衰减模态                                           |
| $\\lvert\\lambda\_j\\rvert\>1$            | 增长（不稳定）模态                                      |
| $\\arg\\lambda\_j$                        | 振荡频率：$\\omega\_j=\\arg(\\lambda\_j)/\\Delta t$ |
| $\\ln\\lvert\\lambda\_j\\rvert/\\Delta t$ | 增长/衰减率                                         |

表中 $\\Delta t$ 是采样间隔。**每个 DMD 模态对应一个单一频率和增长率**，这与
[功率谱](1216_ML_Tasks_TimeSeries_Math_Spectrum.md) 里"一个频率一个峰"的视角一致，但
DMD 同时给出**空间结构**与**衰减率**，并可做**预测**。

``` mermaid
flowchart LR
    S["高维快照矩阵 X 与 X 后移"] --> V["截断 SVD 降维 r"]
    V --> A["低维线性算子 A_tilde"]
    A --> E["特征分解 特征值 与 模态"]
    E --> R["每个模态 单一频率 衰减率 空间结构"]
    R --> F["重构 预测 控制 分析"]
```

图中：从快照矩阵出发，用 SVD 降到 $r$
维，在低维中求线性算子，再特征分解得到模态；每个模态含频率、增长率、空间形状；最终用于重构、预测和分析。结论：DMD
是**时间域的"傅里叶分析"的动力学推广**。

## 代码（PyDMD）

``` python
# pip install pydmd
import numpy as np
from pydmd import DMD

# X：形状 (n_features, n_snapshots)，每列是一个时刻的快照
dmd = DMD(svd_rank=10)                  # 截断秩 r=10；svd_rank=-1 自动选
dmd.fit(X)
print(dmd.eigs)                         # 特征值 lambda_j
print(dmd.frequency if hasattr(dmd, "frequency") else np.angle(dmd.eigs))
recon = dmd.reconstructed_data          # 重构
# 预测：延长时间轴（需要设置 dmd.dmd_time）
dmd.dmd_time["tend"] = 2 * dmd.dmd_time["tend"]
future = dmd.reconstructed_data
```

单变量时间序列可先做\*\*延迟嵌入（Hankel 矩阵）\*\*得到多维快照，即 **HAVOK /
Hankel-DMD**：$\\mathbf
x\_k=\[y\_k,y\_{k+1},\\dots,y\_{k+d-1}\]^{\\top}$，让一维序列也能被 DMD 处理，见
[滑窗与样本构造](1231_ML_Tasks_TimeSeries_Data_Windowing.md)。

## 与深度学习的关系

| 方法                                                                                                | 思路                                           |
| ------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| DMD / EDMD                                                                                        | 线性算子 + 手选字典（扩展 DMD 用多项式、径向基）                 |
| **深度 Koopman**（DeepKoopman）                                                                       | 用神经网络学习**编码器**把状态映射到使演化线性的潜空间，并学习线性算子        |
| [Koopa](0672_ML_Tasks_TimeSeries_Deep_Koopa.md)                                                   | 把 Koopman 思想用于**非平稳**时序预测：分解时变与时不变成分，用算子分别建模 |
| 状态空间模型（[S4](0642_ML_Tasks_TimeSeries_Deep_S4.md)、[Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)） | 同样是"潜空间中的线性递推"，另一条路线                         |
| [经典状态空间](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)                                        | 线性高斯，已知结构，DMD 是数据驱动的类比                       |

## 优势与局限

**优势**：

  - 可解释：给出频率、衰减率与空间模态；
  - 数据驱动，不需要显式方程；
  - 线性算子易于外推、做稳定性分析和控制设计；
  - 可处理高维数据（流场、神经记录、传感阵列）。

**局限**：

  - 对**强非线性、混沌**系统，有限维线性近似有限；
  - 对**噪声**敏感（标准 DMD 有偏），需要用 total-least-squares DMD、优化 DMD 或贝叶斯 DMD；
  - 要求数据**足够规则的采样**与相同的物理系统；
  - 模态数 $r$ 的选择（SVD 截断）影响很大；
  - 做长期预测时不稳定的特征值会指数发散，需要约束（如投影到单位圆内）。

## 应用

流体力学（尾流、涡）、电网振荡模态识别、神经科学、金融（市场动态）、视频背景/前景分离、机器人与控制。对时序预测而言，DMD/Koopman
提供了**可解释的线性动力学基线**与新的模型设计思路。

## Reference

  - [Schmid, Dynamic mode decomposition of numerical and experimental
    data (J. Fluid
    Mech., 2010)](https://doi.org/10.1017/S0022112010001217)
  - [Kutz, Brunton, Brunton, Proctor, Dynamic Mode Decomposition:
    Data-Driven Modeling of Complex Systems
    (SIAM, 2016)](https://epubs.siam.org/doi/book/10.1137/1.9781611974508)
  - [PyDMD](https://pydmd.github.io/PyDMD/)
  - [Koopa: Learning Non-stationary Time Series Dynamics with Koopman
    Predictors (arXiv 2305.18803)](https://arxiv.org/abs/2305.18803)
