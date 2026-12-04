-----

| Title     | ML Tasks TimeSeries Anomaly PCAResidual                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:07:35Z`                                 |
| Updated @ | `2026-12-04T03:49:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1301) |

-----

# PCA 与残差方法

多变量时间序列的变量之间往往**强相关**（同一设备的多个传感器、同一服务的多个指标）。正常运行时，这些变量的联合取值落在一个**低维子空间**里；异常发生时，**相关结构被破坏**，数据点偏离该子空间。**PCA
残差方法**正是利用这一点：用 PCA 学习正常子空间，计算\*\*重构误差（SPE/Q 统计量）**与**子空间内的 Mahalanobis
距离（$T^2$）\*\*作为异常分数。它是工业过程监控（化工、半导体）的标准方法，也是深度重构方法的线性前身。PCA 基础见
[PCA](0731_ML_OML_PCA.md)。

## 原理

对中心化、标准化后的数据矩阵 $X\\in\\mathbb R^{N\\times d}$，协方差
$\\Sigma=\\tfrac1{N}X^{\\top}X$ 的特征分解 $\\Sigma=V\\Lambda V^{\\top}$。取前
$r$ 个主成分（载荷 $P=V\_{:,1:r}$）：

  - **主子空间**（模型空间）：由 $P$ 张成，包含大部分正常变化；
  - **残差子空间**：其余 $d-r$ 个方向，正常时只有噪声。

对新样本 $\\mathbf x$：

$$ \\hat{\\mathbf x}=PP^{\\top}\\mathbf x,\\qquad \\mathbf e=\\mathbf
x-\\hat{\\mathbf x}=(I-PP^{\\top})\\mathbf x $$

其中 $\\hat{\\mathbf x}$ 为重构（在主子空间的投影），$\\mathbf e$ 为残差向量。

``` mermaid
flowchart LR
    X["多变量窗口 x"] --> P["投影到主子空间 得分 t"]
    X --> R["残差空间 e"]
    P --> T2["T2 统计量 子空间内异常"]
    R --> Q["SPE 或 Q 统计量 相关结构异常"]
    T2 --> J["超过控制限则报警"]
    Q --> J
```

图中：样本被分解到主子空间和残差子空间，分别计算 $T^2$ 与 SPE。结论：**SPE 抓"相关性被破坏"，$T^2$
抓"在正常相关结构内的极端幅度"**。

## 两个统计量

$$ \\text{SPE}=\\lVert\\mathbf e\\rVert^2=\\mathbf
x^{\\top}(I-PP^{\\top})\\mathbf x,\\qquad T^2=\\mathbf
t^{\\top}\\Lambda\_r^{-1}\\mathbf t,\\quad \\mathbf t=P^{\\top}\\mathbf
x $$

其中：

  - $\\text{SPE}$（也叫 $Q$ 统计量）：残差平方和，对**偏离主子空间**的异常敏感（如变量间关系变化、传感器故障）；
  - $\\mathbf
    t$：主成分得分；$\\Lambda\_r=\\text{diag}(\\lambda\_1,\\dots,\\lambda\_r)$：前
    $r$ 个特征值；
  - $T^2$：得分的 Mahalanobis 距离，对**子空间内**幅度异常敏感（如整体负荷骤增）；
  - 控制限：$T^2$ 近似 $\\frac{r(N^2-1)}{N(N-r)}F\_{\\alpha}(r,N-r)$；SPE 用
    Jackson-Mudholkar 近似或经验分位数（如正常数据的 99% 分位）。

| 统计量         | 衡量                                                         | 典型异常                 |
| ----------- | ---------------------------------------------------------- | -------------------- |
| **SPE / Q** | 与主子空间的偏离                                                   | 传感器失效、变量相关关系变化、新类型故障 |
| **$T^2$**   | 主子空间内的极端程度                                                 | 工况幅度过大               |
| 组合指标        | $\\varphi=\\frac{\\text{SPE}}{\\delta}+\\frac{T^2}{\\tau}$ | 综合                   |

## 选择主成分数 $r$

| 方法                  | 说明                                          |
| ------------------- | ------------------------------------------- |
| **累计方差贡献率**         | 取累计 ≥ 90%\~95% 的最小 $r$                      |
| **碎石图（Scree）/ 肘部法** | 特征值陡降处                                      |
| **PRESS / 交叉验证**    | 留一重构误差最小                                    |
| **平行分析**            | 与随机数据的特征值比较                                 |
| 注意                  | $r$ 太小 → 正常变化被当残差，误报多；$r$ 太大 → 异常被吸收进子空间，漏报 |

## 贡献图（定位异常变量）

SPE 报警后，用**贡献图**找哪个变量贡献最大：

$$ c\_j=e\_j^2=\\bigl\[(I-PP^{\\top})\\mathbf x\\bigr\]\_j^2 $$

其中 $e\_j$ 为第 $j$ 个变量的残差；$c\_j$ 大表示变量 $j$ 偏离正常相关关系最多，可辅助**根因定位**，见
[告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。注意存在"**污染（smearing）效应**"：异常变量会使其他变量的残差也变大，需谨慎解读（可用重构贡献、迭代方法）。

## 扩展

| 方法                                      | 解决问题                                                                             |
| --------------------------------------- | -------------------------------------------------------------------------------- |
| **Dynamic PCA（DPCA）**                   | 对增广矩阵 $\[x\_t,x\_{t-1},\\dots,x\_{t-l}\]$ 做 PCA，捕捉**自相关**（动态过程）                  |
| **递归 PCA（RPCA）**                        | 在线更新协方差，适应**漂移**                                                                 |
| **移动窗口 PCA**                            | 用最近窗口重估                                                                          |
| **Kernel PCA**                          | 非线性相关                                                                            |
| **稳健 PCA（RPCA / PCP）**                  | 把数据分解为低秩 + 稀疏（异常），训练集含异常也能用                                                      |
| **Probabilistic PCA / Factor Analysis** | 有似然，可处理缺失                                                                        |
| **子空间 / SSA / DMD**                     | 时间序列的子空间与动力学分解，见 [动态模式分解 DMD](1218_ML_Tasks_TimeSeries_Math_DMDKoopman.md)       |
| **自编码器**                                | 非线性重构，见 [重构类 USAD 与 LSTM-AE](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md) |

## 代码

``` python
import numpy as np
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler
from scipy import stats

sc = StandardScaler().fit(X_normal)                         # 仅用正常期数据拟合
Z = sc.transform(X_normal)
pca = PCA(n_components=0.95).fit(Z)                         # 保留 95% 方差
r = pca.n_components_

def scores(X):
    Z = sc.transform(X)
    T = pca.transform(Z)
    Zh = pca.inverse_transform(T)
    spe = ((Z - Zh) ** 2).sum(1)
    t2 = (T ** 2 / pca.explained_variance_).sum(1)
    return spe, t2

spe_n, t2_n = scores(X_normal)
spe_lim, t2_lim = np.quantile(spe_n, 0.995), np.quantile(t2_n, 0.995)   # 经验控制限

spe, t2 = scores(X_test)
alarm = (spe > spe_lim) | (t2 > t2_lim)

# 贡献图
Z = sc.transform(X_test[alarm][:1]); e = Z - pca.inverse_transform(pca.transform(Z))
contrib = (e ** 2).ravel()
```

## 实务建议

1.  **只用正常期数据**拟合 PCA 与控制限，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
2.  过程有自相关时用 **DPCA** 或对残差再建时序模型；
3.  工况多变（负载不同）时按工况分别建模或加入工况变量；
4.  阈值用经验分位数 + 动态调整，见 [阈值选择 POT
    与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)；
5.  与 SPC 单变量图互补，见 [控制图 3σ CUSUM
    EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)；
6.  评估不要被点调整误导，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)；
7.  工业场景见
    [设备预测性维护与健康管理](1202_ML_Tasks_TimeSeries_Scenario_Maintenance.md)。

## Reference

  - [Jackson & Mudholkar, Control procedures for residuals associated
    with principal component analysis
    (Technometrics, 1979)](https://doi.org/10.1080/00401706.1979.10489779)
  - [Qin, Statistical process monitoring: basics and beyond (Journal of
    Chemometrics, 2003)](https://doi.org/10.1002/cem.800)
  - [Ku, Storer, Georgakis, Disturbance detection and isolation by
    dynamic principal component analysis (Chemometrics and Intelligent
    Laboratory
    Systems, 1995)](https://doi.org/10.1016/0169-7439%2895%2980060-M)
  - [Candès et al., Robust Principal Component Analysis? (JACM, 2011,
    arXiv 0912.3599)](https://arxiv.org/abs/0912.3599)
