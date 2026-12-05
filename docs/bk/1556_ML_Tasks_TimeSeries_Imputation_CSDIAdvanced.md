-----

| Title     | ML Tasks TimeSeries Imputation CSDIAdvanced            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:12:54Z`                                 |
| Updated @ | `2026-12-05T05:12:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1556) |

-----

# 扩散插补 CSDI 进阶

**CSDI**（Conditional Score-based Diffusion
Imputation）用**条件扩散模型**做**概率插补**：以**观测值为条件**，对**缺失值**逐步去噪生成，并用**时间与特征两个方向的
Transformer**建模依赖。基础介绍见
[CSDI](0647_ML_Tasks_TimeSeries_Generative_CSDI.md)；本文关注其**训练设计、采样加速与扩展**。

## 自监督训练与条件

CSDI 的关键技巧是**自监督掩码**：把已观测的部分再随机分成"条件观测"与"插补目标"，用目标作为扩散的真值：

$$
\\mathcal{L}=\\mathbb{E}*{k,\\epsilon,x\_0}\\Bigl|\\bigl(\\epsilon-\\epsilon*\\theta(x^{\\text{ta}}\_k,\\
k\\mid x^{\\text{co}})\\bigr)\\odot m^{\\text{ta}}\\Bigr|^2 $$

其中：

  - $x^{\\text{ta}}\_k$：目标部分（待插补的位置）在扩散第 $k$
    步的加噪版本；$x^{\\text{co}}$：条件观测（保持干净）
  - $m^{\\text{ta}}$：目标掩码；损失只在目标位置计算；$\\epsilon\_\\theta$：去噪网络（预测所加噪声）
  - 因为训练数据本身有缺失，真实缺失处没有真值，所以必须人为再掩码出监督目标，见
    [SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md) 的类似思路

## 改进与扩展

| 方向        | 方法                                                                              | 说明                                                                      |
| --------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| 采样加速      | DDIM、更少的步数、一致性/蒸馏                                                               | CSDI 默认 50 步，插补一条序列需多次采样取中位数，成本高                                        |
| 长序列效率     | 用 S4/Mamba 代替 Transformer，见 [SSSD](1485_ML_Tasks_TimeSeries_Generative_SSSD.md) | 注意力对长度平方增长                                                              |
| 更强条件      | 加入协变量、变量图                                                                       | 提升块缺失表现                                                                 |
| 预测 + 插补统一 | 把未来视作缺失，见 [TimeDiff](1484_ML_Tasks_TimeSeries_Generative_TimeDiff.md)           | 一个模型处理两类任务                                                              |
| 与下游联合     | 插补与分类联合训练                                                                       | 见 [插补对下游任务的影响](1548_ML_Tasks_TimeSeries_Imputation_DownstreamImpact.md) |

## 概率插补的评估

用 **CRPS** 衡量整个预测分布，并检查区间覆盖：

$$
\\mathrm{CRPS}(F,x)=\\int\_{-\\infty}^{\\infty}\\bigl(F(z)-\\mathbb{1}\[z\\ge
x\]\\bigr)^2dz\\ \\approx\\ \\frac1{S}\\sum\_{s}|\\hat
x^{(s)}-x|-\\frac1{2S^2}\\sum\_{s,s'}|\\hat x^{(s)}-\\hat x^{(s')}| $$

其中：

  - $F$：插补的预测分布；$x$：真值；$\\hat x^{(s)}$：第 $s$ 个采样（共 $S$ 个）
  - 右式是用样本估计 CRPS 的常用形式：第一项衡量样本与真值的偏差，第二项奖励样本分布的**锐度**；越小越好，见
    [CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)

## 使用建议

1.  采样多条取**中位数**作点估计，取分位数作区间，需检查
    [校准](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)。
2.  推理成本是主要短板，在线场景不适合；离线补全高价值数据更合适。
3.  与简单基线（[线性插值](1549_ML_Tasks_TimeSeries_Imputation_Interpolation.md)、[卡尔曼平滑](1550_ML_Tasks_TimeSeries_Imputation_KalmanSmoothing.md)）比较，见
    [掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)。

## Reference

  - Tashiro, Song, Song & Ermon, *CSDI: Conditional Score-based
    Diffusion Models for Probabilistic Time Series Imputation*, NeurIPS
    2021
  - Alcaraz & Strodthoff, *Diffusion-based Time Series Imputation and
    Forecasting with Structured State Space Models*, TMLR 2023
  - Song, Meng & Ermon, *Denoising Diffusion Implicit Models*, ICLR 2021
