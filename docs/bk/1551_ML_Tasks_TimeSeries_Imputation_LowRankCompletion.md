-----

| Title     | ML Tasks TimeSeries Imputation LowRankCompletion       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:10:48Z`                                 |
| Updated @ | `2026-12-05T05:10:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1551) |

-----

# 低秩与矩阵补全

多变量时序可以排成矩阵 $X\\in\\mathbb{R}^{N\\times T}$（$N$ 个变量/序列，$T$
个时间点）。许多真实数据（交通流量、电力用户、传感器网络）**近似低秩**：变量之间共享少数几个潜在模式。**矩阵补全**利用这一结构，从**部分观测的矩阵**恢复完整矩阵。它在**大面积缺失、变量数多**时比逐序列插值强得多。

## 低秩模型

设观测集合为 $\\Omega$，求秩 $r$ 的矩阵 $X=UV^{\\top}$ 拟合已观测项：

$$ \\min\_{U,V}\\
\\sum\_{(i,t)\\in\\Omega}\\bigl(X\_{it}-u\_i^{\\top}v\_t\\bigr)^2+\\lambda\\bigl(|U|\_F^2+|V|\_F^2\\bigr),\\qquad
U\\in\\mathbb{R}^{N\\times r},\\ V\\in\\mathbb{R}^{T\\times r} $$

其中：

  - $\\Omega$：已观测位置集合；$u\_i$：序列 $i$ 的潜因子（行因子）；$v\_t$：时刻 $t$ 的潜因子（列因子）
  - $r$：秩（潜在模式数），远小于 $\\min(N,T)$；$\\lambda$：Frobenius 范数正则（等价于核范数正则）
  - 缺失位置用 $\\hat X\_{it}=u\_i^{\\top}v\_t$ 补全；常用交替最小二乘（ALS）或奇异值阈值（SVT）求解

## 加入时间结构（TRMF）

普通矩阵补全把各时间点当作**无序**的列，忽略了时序平滑。**TRMF（Temporal Regularized Matrix
Factorization）**对时间因子加**自回归正则**：

$$ \\min\_{U,V,{w\_\\ell}}\\
\\sum\_{\\Omega}(X\_{it}-u\_i^{\\top}v\_t)^2+\\lambda\_V\\sum\_{t}\\Bigl|v\_t-\\sum\_{\\ell\\in\\mathcal{L}}w\_\\ell\\odot
v\_{t-\\ell}\\Bigr|^2+\\lambda\_U|U|\_F^2 $$

其中：

  - $\\mathcal{L}$：滞后集合（如 ${1,24,168}$ 对应邻近、日周期与周周期）；$w\_\\ell$：自回归系数向量
  - 第二项要求时间因子 $v\_t$ 服从线性自回归，使补全沿时间平滑并可**外推预测**
  - 所以同一模型既能补全也能预测

## 方法对比

| 方法                   | 结构                                                                           | 适用             |
| -------------------- | ---------------------------------------------------------------------------- | -------------- |
| 软阈值 SVD / SoftImpute | 迭代奇异值软阈值                                                                     | 通用，无时序结构       |
| ALS 矩阵分解             | 显式因子                                                                         | 大规模，可并行        |
| **TRMF**             | 因子 + 自回归                                                                     | 有时序依赖，可补全 + 预测 |
| 低秩张量分解               | 多模式（空间 × 时间 × 日期）见 [低秩与张量方法](1373_ML_Tasks_TimeSeries_Math_LowRankTensor.md) | 交通等有周期叠加的数据    |
| 深度矩阵分解 / 图方法         | 引入空间图                                                                        | 传感器网络          |

## 实践

1.  先**中心化/标准化**每条序列；秩 $r$ 用交叉验证（人为掩码）选，见
    [插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)。
2.  **整条序列缺失**（冷启动）时矩阵补全无法补，需要变量侧信息（图、属性）。
3.  缺口很长时低秩估计会过度平滑，与深度插补比较，见
    [SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md)。
4.  随机缺失下低秩补全有理论保证（需满足非相干性与足够观测），**块缺失**下保证减弱。

## Reference

  - Candès & Recht, *Exact Matrix Completion via Convex Optimization*,
    Foundations of Computational Mathematics, 2009
  - Mazumder, Hastie & Tibshirani, *Spectral Regularization Algorithms
    for Learning Large Incomplete Matrices*, JMLR, 2010
  - Yu, Rao & Dhillon, *Temporal Regularized Matrix Factorization for
    High-dimensional Time Series Prediction*, NeurIPS 2016
