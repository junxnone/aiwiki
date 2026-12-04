-----

| Title     | ML Tasks TimeSeries Math ADMM                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:41:09Z`                                 |
| Updated @ | `2026-12-04T09:41:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1376) |

-----

# ADMM 与凸优化

时序分析中的许多问题可以写成"**数据拟合项 + 结构正则项**"的凸优化：$\\ell\_1$ 趋势滤波、稀疏
VAR、总变差去噪、变分模态分解（VMD）、矩阵补全、稳健
PCA。它们的目标函数常含**不可微**项（$\\ell\_1$
范数、核范数），直接用梯度法不合适。**ADMM（交替方向乘子法）**把复杂问题**拆成几个容易的子问题交替求解**，是这类问题的"通用求解器"。本文介绍凸优化基础、**近端算子**与
ADMM 的推导和典型应用。

## 凸优化基础

标准形式：$\\min\_x f(x)$ s.t. $g\_i(x)\\le0,\\ h\_j(x)=0$，其中 $f,g\_i$
为凸函数、$h\_j$ 为仿射。性质：**局部最优即全局最优**；有成熟的理论（对偶性、KKT 条件）。

| 概念     | 含义                                                                 |
| ------ | ------------------------------------------------------------------ |
| 凸函数    | 弦在曲线上方：$f(\\theta x+(1-\\theta)y)\\le\\theta f(x)+(1-\\theta)f(y)$ |
| 次梯度    | 不可微点上的"梯度集合"，如 $\\lvert x\\rvert$ 在 0 处为 $\[-1,1\]$                |
| 拉格朗日对偶 | 把约束并入目标，得到下界与对偶问题                                                  |
| KKT 条件 | 最优性的必要（凸时也充分）条件                                                    |
| 强对偶    | 原问题与对偶问题最优值相等（凸 + Slater 条件）                                       |

## 近端算子

对凸函数 $g$，**近端算子**：

$$ \\text{prox}*{\\lambda
g}(v)=\\arg\\min*{x}\\Bigl{g(x)+\\frac{1}{2\\lambda}\\lVert
x-v\\rVert\_2^{2}\\Bigr} $$

其中 $\\lambda\>0$。它是"在 $v$ 附近找 $g$ 小的点"的折中，对许多 $g$ 有**闭式解**：

| $g(x)$                        | $\\text{prox}\_{\\lambda g}(v)$                     | 名称                |
| ----------------------------- | --------------------------------------------------- | ----------------- |
| $\\lVert x\\rVert\_1$         | $\\text{sign}(v)\\max(\\lvert v\\rvert-\\lambda,0)$ | **软阈值**           |
| $\\lVert x\\rVert\_2^2/2$     | $v/(1+\\lambda)$                                    | 岭收缩               |
| 指示函数 $I\_C(x)$                | 到集合 $C$ 的投影                                         | 投影                |
| $\\lVert X\\rVert\_{\*}$（核范数） | 奇异值软阈值                                              | 低秩                |
| $\\lVert x\\rVert\_2$         | $\\bigl(1-\\lambda/\\lVert v\\rVert\_2\\bigr)\_+v$  | 块软阈值（Group Lasso） |

## ADMM

考虑可拆分问题：

$$ \\min\_{x,z}\\ f(x)+g(z)\\quad\\text{s.t.}\\ \\ Ax+Bz=c $$

其中 $f,g$ 凸，各自"容易"优化。增广拉格朗日（惩罚参数 $\\rho\>0$，缩放对偶变量 $u$）：

$$ L\_\\rho(x,z,u)=f(x)+g(z)+\\frac\\rho2\\bigl\\lVert
Ax+Bz-c+u\\bigr\\rVert\_2^{2}-\\frac\\rho2\\lVert u\\rVert\_2^{2} $$

ADMM 迭代交替更新：

$$ x^{k+1}=\\arg\\min\_{x}L\_\\rho(x,z^{k},u^{k}),\\qquad
z^{k+1}=\\arg\\min\_{z}L\_\\rho(x^{k+1},z,u^{k}),\\qquad
u^{k+1}=u^{k}+Ax^{k+1}+Bz^{k+1}-c $$

其中前两步分别固定另一个变量求最小，第三步是**对偶上升**（累积约束违反量）。对
$g=\\lambda\\lVert\\cdot\\rVert\_1$ 的 $z$ 步就是软阈值，对 $f$ 为二次函数的 $x$
步是线性方程组。

``` mermaid
flowchart LR
    X["更新 x 求解 f 的子问题"] --> Z["更新 z 近端算子 g"]
    Z --> U["更新 对偶变量 u 累积约束误差"]
    U --> C{"原残差 对偶残差 小于容差"}
    C -- "否" --> X
    C -- "是" --> E["收敛 输出 x z"]
```

图中：三步循环直到残差满足容差。结论：ADMM 把"非光滑 + 耦合"拆成**光滑子问题 + 近端算子**，实现简单。

| 参数/技巧        | 说明                                                                                       |
| ------------ | ---------------------------------------------------------------------------------------- |
| 惩罚参数 $\\rho$ | 太大收敛到可行点快但目标下降慢；太小反之；常用**残差平衡**自适应调整                                                     |
| 停止准则         | 原残差 $\\lVert Ax+Bz-c\\rVert$ 与对偶残差 $\\rho\\lVert A^{\\top}B(z^{k+1}-z^{k})\\rVert$ 都小于容差 |
| 收敛           | 凸问题保证收敛；一般 $O(1/k)$，精度中等（适合不需要极高精度的数据问题）                                                 |
| 并行           | 样本/特征拆分后可分布式                                                                             |

## 典型时序问题

**1. $\\ell\_1$ 趋势滤波**（去噪得分段线性趋势）：

$$ \\min\_{x}\\ \\frac12\\lVert y-x\\rVert\_2^{2}+\\lambda\\lVert
Dx\\rVert\_1 $$

其中 $D$ 为二阶差分算子。令 $z=Dx$，用 ADMM：$x$ 步解带状线性方程（快），$z$ 步软阈值。解的拐点对应趋势变点，见
[稀疏表示与 Lasso 路径](1374_ML_Tasks_TimeSeries_Math_SparseLasso.md)。

**2. 总变差去噪**：$\\lVert Dx\\rVert\_1$ 中 $D$ 为一阶差分，得到分段常数。

**3. VMD**：模态 $u\_k$ 与中心频率 $\\omega\_k$ 的交替更新就是 ADMM，见 [经验模态分解 EMD 与
VMD](1367_ML_Tasks_TimeSeries_Math_EMDVMD.md)。

**4. 稳健 PCA（低秩 + 稀疏）**：$\\min\\lVert L\\rVert\_\*+\\lambda\\lVert
S\\rVert\_1$ s.t. $Y=L+S$；$L$ 步奇异值阈值，$S$ 步软阈值，见
[低秩近似与张量分解](1373_ML_Tasks_TimeSeries_Math_LowRankTensor.md)。

**5. 稀疏 VAR、图 Lasso**：高维依赖结构估计。

**6. 共识优化**：把数据分块，各块独立优化再取共识，适用于大规模序列。

## 与其他求解器比较

| 方法               | 适用             | 特点               |
| ---------------- | -------------- | ---------------- |
| 梯度下降 / Adam      | 光滑目标           | 简单，深度学习标配        |
| 近端梯度（ISTA/FISTA） | 光滑 + 简单非光滑     | 无需解线性系统；FISTA 加速 |
| 坐标下降             | Lasso 类        | 高维稀疏回归首选         |
| **ADMM**         | 复合、有线性耦合约束、可拆分 | 灵活、可并行；精度中等      |
| 内点法              | 小中规模高精度        | 每步昂贵             |

## 实务建议

1.  先把问题写成 $f(x)+g(z)$ 的**可拆分形式**，确认两步子问题易解；
2.  对变量做**尺度归一**，再设 $\\rho$（常取与数据尺度同量级）；
3.  用自适应 $\\rho$ 与残差监控诊断收敛；
4.  要快速原型可用现成求解器（CVXPY、OSQP、SCS）；
5.  数据拟合项在时序任务里要使用**因果**窗口，避免未来信息，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## Reference

  - [Boyd & Vandenberghe, Convex Optimization
    (Cambridge, 2004)](https://web.stanford.edu/~boyd/cvxbook/)
  - [Boyd, Parikh, Chu, Peleato, Eckstein, Distributed Optimization and
    Statistical Learning via the Alternating Direction Method of
    Multipliers (Foundations and Trends in Machine
    Learning, 2011)](https://doi.org/10.1561/2200000016)
  - [Parikh & Boyd, Proximal Algorithms (Foundations and Trends in
    Optimization, 2014)](https://doi.org/10.1561/2400000003)
  - [Beck & Teboulle, A Fast Iterative Shrinkage-Thresholding Algorithm
    for Linear Inverse Problems (SIAM Journal on Imaging
    Sciences, 2009)](https://doi.org/10.1137/080716542)
