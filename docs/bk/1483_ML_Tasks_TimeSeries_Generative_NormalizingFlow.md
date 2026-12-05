-----

| Title     | ML Tasks TimeSeries Generative NormalizingFlow         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:51:47Z`                                 |
| Updated @ | `2026-12-05T04:51:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1483) |

-----

# 归一化流 Real NVP 与 MAF

**归一化流（Normalizing
Flow）**通过一串**可逆变换**把简单分布（如高斯）变成复杂分布，并且能**精确计算似然**。在时序预测中，它用来表示**多变量、非高斯、有相关性的预测分布**，同时可以采样。条件版本把历史信息作为条件，得到"给定历史的未来分布"。扩散模型见
[DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md)，VAE/GAN
见 [TimeVAE 与
TimeGAN](1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN.md)。

## 变量替换公式

$$ \\log p\_X(x)=\\log
p\_Z\\bigl(f^{-1}(x)\\bigr)+\\log\\Bigl|\\det\\frac{\\partial
f^{-1}(x)}{\\partial x}\\Bigr| $$

其中：

  - $f$：可逆变换（由多层耦合/自回归层组成）；$z=f^{-1}(x)$：把数据映射回基础分布的潜变量
  - $p\_Z$：基础分布（标准高斯）；雅可比行列式项补偿体积变化
  - 设计关键：让雅可比**三角化**，使行列式计算为 $O(d)$

## 两类常用结构

| 模型           | 变换                    | 采样      | 似然 |
| ------------ | --------------------- | ------- | -- |
| **Real NVP** | 仿射耦合层：一半维度不变，另一半做缩放平移 | 快（一次前向） | 快  |
| **MAF**      | 自回归仿射：每个维度的参数依赖前面维度   | 慢（逐维）   | 快  |
| IAF          | MAF 的反向               | 快       | 慢  |

Real NVP 的耦合层：

$$ y\_{1:k}=x\_{1:k},\\qquad
y\_{k+1:d}=x\_{k+1:d}\\odot\\exp\\bigl(s(x\_{1:k})\\bigr)+t(x\_{1:k}) $$

其中：

  - $s(\\cdot),t(\\cdot)$：由神经网络输出的缩放与平移；它们**不需要可逆**
  - 雅可比对角块为 $\\exp(s)$，所以 $\\log|\\det|=\\sum\_j s\_j(x\_{1:k})$

## 在时序里的使用

  - **条件流**：把 RNN 或 Transformer 的隐状态作为条件，对每个时间步的多变量向量建模，见 TempFlow / MAF
    形式的多变量预测。
  - 优势：可处理**非高斯与相关**的多变量分布，似然可直接训练；评估用
    [CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md) 与
    [能量得分](1396_ML_Tasks_TimeSeries_Metrics_EnergyScore.md)。
  - 局限：可逆性限制了结构；高维时训练不稳；近年扩散与流匹配更受关注，见
    [流匹配与时间序列](1291_ML_Tasks_TimeSeries_Generative_FlowMatching.md)。

## Reference

  - Dinh, Sohl-Dickstein & Bengio, *Density estimation using Real NVP*,
    ICLR 2017
  - Papamakarios, Pavlakou & Murray, *Masked Autoregressive Flow for
    Density Estimation*, NeurIPS 2017
  - Rasul et al., *Multivariate Probabilistic Time Series Forecasting
    via Conditioned Normalizing Flows*, ICLR 2021
