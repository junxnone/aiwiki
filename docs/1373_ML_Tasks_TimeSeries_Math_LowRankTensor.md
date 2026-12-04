---
Title | ML Tasks TimeSeries Math LowRankTensor
-- | --
Created @ | `2026-12-04T09:40:52Z`
Updated @| `2026-12-04T09:40:52Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1373)

---
# 低秩近似与张量分解

许多时间序列数据集本质上是**低维结构嵌在高维空间**：成千上万个门店的销量由少数几种"需求模式"驱动，成百上千传感器由少数物理因素控制，多元时序的轨迹矩阵秩远小于其维度。**低秩近似**利用这一点：用少数分量重建数据，实现**降维、去噪、补全与预测**。多个维度（时间 × 变量 × 实体）则用**张量分解**。本文覆盖矩阵 SVD 的最佳低秩近似、**时序矩阵分解（TRMF）**、张量分解（CP、Tucker）与它们在补全和预测中的用法。相关见 [奇异谱分析 SSA](1369_ML_Tasks_TimeSeries_Math_SSA.md)、[低秩与矩阵补全](1551_ML_Tasks_TimeSeries_Imputation_MatrixCompletion.md)。

## 最佳低秩近似

数据矩阵 $\mathbf X\in\mathbb R^{n\times T}$（$n$ 条序列、$T$ 个时刻）的 SVD：$\mathbf X=\mathbf U\boldsymbol\Sigma\mathbf V^{\top}$。**Eckart-Young 定理**：秩 $r$ 的最佳近似（Frobenius 范数意义）为截断 SVD：

$$
\mathbf X_r=\sum_{i=1}^{r}\sigma_i\,\mathbf u_i\mathbf v_i^{\top},\qquad \lVert\mathbf X-\mathbf X_r\rVert_F^{2}=\sum_{i>r}\sigma_i^{2}
$$

其中 $\sigma_i$ 为奇异值（降序），$\mathbf u_i,\mathbf v_i$ 为左右奇异向量。**选择 $r$**：累计方差贡献率（如 90%~95%）、碎石图拐点、交叉验证重构误差。分解后 $\mathbf U$ 的列是"跨序列的模式权重"，$\mathbf V$ 的列是"随时间变化的潜在因子"。

| 数据 | 低秩含义 |
| -- | -- |
| 多门店销量 | 少数需求模式（周周期、季节、促销） |
| 多传感器 | 少数物理自由度 |
| 交通路网 | 少数时空模式 |
| 基因表达时间序列 | 少数调控程序 |

## 时序矩阵分解（TRMF）

纯 SVD 把时间当作无序的列，没用到时间结构。**TRMF**（Yu, Rao, Dhillon 2016）把低秩分解与**时间正则**结合：

$$
\min_{\mathbf F,\mathbf X,\mathbf W}\ \sum_{(i,t)\in\Omega}\bigl(Y_{it}-\mathbf f_i^{\top}\mathbf x_t\bigr)^{2}+\lambda_f\lVert\mathbf F\rVert_F^{2}+\lambda_x\,\mathcal R_{\text{AR}}(\mathbf X;\mathbf W)
$$

其中：

- $\Omega$：观测位置集合（允许缺失）；$Y_{it}$ 为序列 $i$ 在时刻 $t$ 的值；
- $\mathbf f_i\in\mathbb R^{r}$：序列 $i$ 的**因子载荷**；$\mathbf x_t\in\mathbb R^{r}$：时刻 $t$ 的**潜在因子**；
- $\mathcal R_{\text{AR}}(\mathbf X;\mathbf W)=\sum_t\lVert\mathbf x_t-\sum_{l\in\mathcal L}\mathbf W_l\mathbf x_{t-l}\rVert^{2}$：要求潜在因子**服从自回归**（滞后集合 $\mathcal L$ 如 $\{1,7,24\}$）；
- 作用：因子 $\mathbf x_t$ 有了时间动态，就能**向前递推预测**，并在缺失处借助邻近时间补全。

预测：先预测未来的潜在因子 $\hat{\mathbf x}_{T+h}$（用学到的 AR），再乘以载荷 $\hat Y_{i,T+h}=\mathbf f_i^{\top}\hat{\mathbf x}_{T+h}$。这是一种**全局模型**——所有序列共享潜在动态，非常适合大规模序列（见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)）。

```mermaid
flowchart LR
    Y["矩阵 n 序列 乘 T 时刻 含缺失"] --> F["因子载荷 F n 乘 r"]
    Y --> X["潜在因子 X r 乘 T 带 AR 约束"]
    X --> P["向前预测 潜在因子"]
    F --> R["重构 与 预测 序列"]
    P --> R
```

图中：矩阵分解为载荷与带时间动态的潜在因子，预测在低维空间进行。结论：**低秩 + 时间正则**同时提供降维、补全与预测。

## 张量分解

当数据有多个维度（例：地点 × 时间 × 指标），把它放成**张量** $\mathcal X\in\mathbb R^{I\times J\times K}$ 更自然，避免展平成矩阵丢失结构。

| 分解 | 形式 | 参数量 | 特点 |
| -- | -- | -- | -- |
| **CP（CANDECOMP/PARAFAC）** | $\mathcal X\approx\sum_{r=1}^{R}\mathbf a_r\circ\mathbf b_r\circ\mathbf c_r$ | $R(I+J+K)$ | 简洁，唯一性好，可解释 |
| **Tucker** | $\mathcal X\approx\mathcal G\times_1\mathbf A\times_2\mathbf B\times_3\mathbf C$ | 核心张量 + 因子矩阵 | 各模态秩可不同，更灵活 |
| Tensor Train（TT） | 链式小张量乘积 | 随维度线性 | 高阶张量 |
| 张量环、HOSVD | 变体 | | |

其中 $\circ$ 为外积，$\times_n$ 为模-$n$ 乘积，$\mathcal G$ 为核心张量，$\mathbf a_r,\mathbf b_r,\mathbf c_r$ 分别是三个模态上的因子。用法：

| 用途 | 说明 |
| -- | -- |
| 张量补全 | 缺失值多的时空数据（交通、气象） |
| 压缩 | 大规模序列集合 |
| 模式发现 | 因子向量对应地点模式、时间模式、指标模式 |
| 预测 | 时间模态的因子建 AR/RNN，再重构（如 TRMF 的张量版本、Temporal Regularized Tensor Factorization） |
| 深度模型中的低秩层 | 压缩参数（LoRA 即低秩更新） |

## 与其他方法的关系

| 方法 | 关系 |
| -- | -- |
| PCA | SVD 的统计解释：低秩近似 = 提取主成分 |
| 动态因子模型 | 潜在因子带时间动态，参数化为状态空间，见 [动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md) |
| SSA | 对**单条序列**的 Hankel 矩阵做低秩，见 [奇异谱分析 SSA](1369_ML_Tasks_TimeSeries_Math_SSA.md) |
| DMD | 低秩线性动力学，见 [动态模态分解 DMD 与 Koopman 视角](1218_ML_Tasks_TimeSeries_Math_DMDKoopman.md) |
| 稳健 PCA | 低秩 + 稀疏分解，异常看作稀疏部分，见 [PCA 与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md) |

## 局限与建议

1. **秩选择**影响大：用交叉验证（遮蔽部分观测，看恢复误差）；
2. 非凸优化，初始化与正则影响解；
3. 对强非线性、非平稳序列，线性低秩会失效，可换自编码器；
4. 缺失集中在整行/整列（冷启动）时补全失败（无信息可借）；
5. 预测时要评估潜在因子的 AR 是否稳定；
6. 用滚动回测检验，不要只看重构误差，见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

- [Eckart & Young, The approximation of one matrix by another of lower rank (Psychometrika, 1936)](https://doi.org/10.1007/BF02288367)
- [Yu, Rao, Dhillon, Temporal Regularized Matrix Factorization for High-dimensional Time Series Prediction (NeurIPS 2016)](https://papers.nips.cc/paper/2016/hash/85422afb467e9456013a2a51d4dff702-Abstract.html)
- [Kolda & Bader, Tensor Decompositions and Applications (SIAM Review, 2009)](https://doi.org/10.1137/07070111X)
- [Candès & Recht, Exact Matrix Completion via Convex Optimization (Foundations of Computational Mathematics, 2009)](https://doi.org/10.1007/s10208-009-9045-5)

