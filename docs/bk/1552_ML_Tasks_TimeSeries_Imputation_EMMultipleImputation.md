-----

| Title     | ML Tasks TimeSeries Imputation EMMultipleImputation    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:10:54Z`                                 |
| Updated @ | `2026-12-05T05:10:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1552) |

-----

# EM 与多重插补

**单次插补**（填一个"最佳值"）会**低估不确定性**：下游分析把插补值当真实观测，标准误偏小、置信区间过窄。**多重插补（Multiple
Imputation，MI）**生成 $M$ 份**各不相同的合理插补数据集**，分别分析再按 **Rubin
规则**合并，使结果**包含插补带来的不确定性**。**EM
算法**则用于在缺失数据下做**最大似然估计**，常作为 MI 的参数估计步骤。机制背景见
[缺失机制](1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism.md)。

## EM 算法

设模型参数 $\\theta$，完整数据 $X=(X\_{\\text{obs}},X\_{\\text{mis}})$，EM 迭代：

$$ \\text{E 步：}\\
Q(\\theta\\mid\\theta^{(k)})=\\mathbb{E}*{X*{\\text{mis}}\\mid
X\_{\\text{obs}},\\theta^{(k)}}\\bigl\[\\log
p(X\\mid\\theta)\\bigr\],\\qquad \\text{M 步：}\\
\\theta^{(k+1)}=\\arg\\max\_{\\theta}Q(\\theta\\mid\\theta^{(k)}) $$

其中：

  - E 步：在当前参数下，对缺失部分求**条件期望**（对多元高斯就是用条件均值与协方差填补）；$\\theta^{(k)}$：第 $k$
    次迭代的参数
  - M 步：把 E 步得到的"期望完整数据"当作完整数据，更新参数（如均值与协方差）
  - 每次迭代使观测数据对数似然**不减**，收敛到局部极大；背景见 [EM
    算法](https://junxnone.github.io/math/#/0144_数理统计_点估计_EM算法)

## 多重插补流程

``` mermaid
flowchart LR
    D["含缺失的数据"] --> I1["插补 1"]
    D --> I2["插补 2"]
    D --> IM["插补 M"]
    I1 --> A1["分析 1 估计 Q1 方差 U1"]
    I2 --> A2["分析 2 估计 Q2 方差 U2"]
    IM --> AM["分析 M 估计 QM 方差 UM"]
    A1 --> P["Rubin 规则合并"]
    A2 --> P
    AM --> P
```

图中：同一份缺失数据生成 $M$
个插补版本，分别做相同分析，得到各自的估计与方差，最后合并。结论：合并后的方差同时包含"分析内方差"与"插补间方差"。

## Rubin 合并规则

$$ \\bar Q=\\frac1M\\sum\_{m=1}^{M}Q\_m,\\qquad T=\\bar
U+\\Bigl(1+\\frac1M\\Bigr)B,\\qquad \\bar U=\\frac1M\\sum\_m U\_m,\\ \\
B=\\frac1{M-1}\\sum\_m\\bigl(Q\_m-\\bar Q\\bigr)^2 $$

其中：

  - $Q\_m$：第 $m$ 个插补数据集上的估计量（如回归系数）；$U\_m$：对应的方差估计；$\\bar Q$：合并点估计
  - $\\bar U$：分析内方差的均值；$B$：插补间方差（反映缺失带来的额外不确定性）；$T$：总方差
  - $M$ 通常取 5 到 20，缺失率高时更大

## 时序中的做法

| 方法                  | 说明                                                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| MICE（链式方程）          | 逐变量建回归模型迭代插补；时序里加入**滞后项、时间趋势**作为预测变量                                                                                                 |
| 多元高斯 + EM（Amelia 式） | 用 EM 估计均值协方差，再从条件分布抽样；Amelia II 支持**时间趋势与滞后**                                                                                        |
| 状态空间模拟              | 从平滑分布抽样，见 [卡尔曼平滑插补](1550_ML_Tasks_TimeSeries_Imputation_KalmanSmoothing.md)                                                          |
| 深度生成插补              | VAE/扩散采样多条路径，见 [GP-VAE](1555_ML_Tasks_TimeSeries_Imputation_GPVAE.md)、[CSDI 进阶](1556_ML_Tasks_TimeSeries_Imputation_CSDIAdvanced.md) |

## 注意

1.  插补模型要**包含分析模型用到的所有变量**（含目标变量），否则会引入偏差。
2.  时序里不能随意打乱，需保留时间结构；评估见
    [插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)，下游使用见
    [插补对下游任务的影响](1548_ML_Tasks_TimeSeries_Imputation_DownstreamImpact.md)。

## Reference

  - Rubin, *Multiple Imputation for Nonresponse in Surveys*, Wiley, 1987
  - Dempster, Laird & Rubin, *Maximum Likelihood from Incomplete Data
    via the EM Algorithm*, JRSS B, 1977
  - van Buuren & Groothuis-Oudshoorn, *mice: Multivariate Imputation by
    Chained Equations in R*, Journal of Statistical Software, 2011
  - Honaker & King, *What to do about missing values in time-series
    cross-section data*, American Journal of Political Science, 2010
