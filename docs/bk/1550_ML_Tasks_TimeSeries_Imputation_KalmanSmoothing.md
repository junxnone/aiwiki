-----

| Title     | ML Tasks TimeSeries Imputation KalmanSmoothing         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:10:42Z`                                 |
| Updated @ | `2026-12-05T05:10:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1550) |

-----

# 卡尔曼平滑插补

**状态空间模型**把观测序列看作由隐状态产生，**缺失观测只是该时刻没有观测更新**。因此
**卡尔曼滤波/平滑**天然处理缺失：缺失处**跳过测量更新**，只做状态预测；之后用**平滑（RTS）**同时利用前后观测，得到缺失位置的**最优估计与方差**。它是统计上最规范的插补方法之一，且自带**不确定性**。模型基础见
[状态空间与 Kalman 滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)。

## 模型与滤波

$$ \\alpha\_{t+1}=T\\alpha\_t+\\eta\_t,\\ \\
\\eta\_t\\sim\\mathcal{N}(0,Q);\\qquad
y\_t=Z\\alpha\_t+\\varepsilon\_t,\\ \\
\\varepsilon\_t\\sim\\mathcal{N}(0,H) $$

其中：

  - $\\alpha\_t$：隐状态（如水平、趋势、季节）；$T$：状态转移矩阵；$Q$：状态噪声协方差
  - $y\_t$：观测；$Z$：观测矩阵；$H$：观测噪声协方差
  - 若 $y\_t$ 缺失，则**不执行更新步**：滤波结果
    $a\_{t|t}=a\_{t|t-1}$，$P\_{t|t}=P\_{t|t-1}$（不确定性增大）

## 平滑与插补

**RTS 平滑**向后递推，利用全部观测给出缺失位置的估计：

$$
\\hat\\alpha\_{t|T}=a\_{t|t}+J\_t\\bigl(\\hat\\alpha\_{t+1|T}-a\_{t+1|t}\\bigr),\\quad
J\_t=P\_{t|t}T^{\\top}P\_{t+1|t}^{-1},\\qquad \\hat
y\_t=Z\\hat\\alpha\_{t|T},\\ \\ \\mathrm{Var}(\\hat
y\_t)=ZP\_{t|T}Z^{\\top}+H $$

其中：

  - $a\_{t|t},P\_{t|t}$：前向滤波的均值与协方差；$a\_{t+1|t},P\_{t+1|t}$：一步预测
  - $J\_t$：平滑增益；$\\hat\\alpha\_{t|T},P\_{t|T}$：给定全部 $T$ 个观测的平滑估计
  - $\\hat y\_t$：缺失处的插补值；方差 $\\mathrm{Var}(\\hat y\_t)$
    给出置信区间，**缺口越长越大**

## 特点

| 方面   | 说明                                                                                        |
| ---- | ----------------------------------------------------------------------------------------- |
| 不确定性 | 自带方差，长缺口自动变宽，比确定性插值诚实                                                                     |
| 参数估计 | 用极大似然/EM 估计 $T,Q,H$；缺失数据下的似然仍可精确计算                                                        |
| 多变量  | 可建模变量间相关（向量观测），缺失某些分量时只更新可观测分量                                                            |
| 局限   | 线性高斯假设；强非线性/重尾需用扩展卡尔曼、粒子滤波等                                                               |
| 实现   | `statsmodels` 的 `UnobservedComponents`、`SARIMAX`（`smoother` 输出）；R 的 `imputeTS::na_kalman` |

## 与其他方法的关系

  - 对比
    [线性与样条插值](1549_ML_Tasks_TimeSeries_Imputation_Interpolation.md)：卡尔曼平滑按**模型结构**插补，结构对时（趋势
    + 季节）效果好很多。
  - 与 [EM
    与多重插补](1552_ML_Tasks_TimeSeries_Imputation_EMMultipleImputation.md)
    的关系：状态空间 EM 本质是对缺失数据的最大似然。
  - 对强非线性或块缺失，考虑 [SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md)
    等深度插补。

## Reference

  - Durbin & Koopman, *Time Series Analysis by State Space Methods*, 2nd
    ed., Oxford University Press, 2012
  - Rauch, Tung & Striebel, *Maximum likelihood estimates of linear
    dynamic systems*, AIAA Journal, 1965
  - Moritz & Bartz-Beielstein, *imputeTS: Time Series Missing Value
    Imputation in R*, The R Journal, 2017
