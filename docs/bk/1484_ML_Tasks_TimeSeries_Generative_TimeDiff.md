-----

| Title     | ML Tasks TimeSeries Generative TimeDiff                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:51:53Z`                                 |
| Updated @ | `2026-12-05T04:51:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1484) |

-----

# TimeDiff 非自回归扩散

**TimeDiff** 是面向**时序预测**的**条件扩散模型**，目标是解决
[TimeGrad](0645_ML_Tasks_TimeSeries_Generative_TimeGrad.md)
这类**自回归扩散**的两个问题：逐步生成导致**误差累积与速度慢**。TimeDiff
改为**非自回归**：一次性生成整个预测窗口，并引入两个关键技术——**未来混合（future
mixup）**与**自回归初始化（autoregressive
initialization）**，让条件信息更有效地进入扩散过程。

## 扩散回顾

前向加噪与训练目标：

$$
x\_k=\\sqrt{\\bar\\alpha\_k},x\_0+\\sqrt{1-\\bar\\alpha\_k},\\epsilon,\\qquad
\\mathcal{L}=\\mathbb{E}*{k,x\_0,\\epsilon}\\bigl|\\epsilon-\\epsilon*\\theta(x\_k,k\\mid
c)\\bigr|^2 $$

其中：

  - $x\_0$：未来窗口的真实序列；$x\_k$：第 $k$ 步加噪结果；$\\bar\\alpha\_k$：累计噪声调度
  - $\\epsilon\_\\theta$：去噪网络；$c$：条件（历史窗口与协变量）
  - TimeDiff 里 $x\_0$ 是**整个预测窗口**，所以采样一次去噪链就得到完整预测

## 两个关键设计

| 设计     | 做法                           | 作用                  |
| ------ | ---------------------------- | ------------------- |
| 未来混合   | 训练时把真实未来与条件模型的预测按随机比例混合，作为条件 | 防止条件被忽略，也避免训练—推理不一致 |
| 自回归初始化 | 用一个简单的自回归预测作为起点，在其上继续去噪      | 提供强先验，加速并稳定扩散       |
| 条件网络   | 历史窗口经编码器给出条件                 | 与扩散主干联合训练           |

## 与相关方法比较

| 方法       | 生成方式                                                                 | 特点       |
| -------- | -------------------------------------------------------------------- | -------- |
| TimeGrad | 自回归，每步一个扩散                                                           | 慢，误差累积   |
| CSDI     | 掩码条件扩散，可预测也可插补，见 [CSDI](0647_ML_Tasks_TimeSeries_Generative_CSDI.md) | 通用但计算量大  |
| TimeDiff | 非自回归，一次生成窗口                                                          | 更快，长预测更稳 |
| SSSD     | S4 骨干的扩散，见 [SSSD](1485_ML_Tasks_TimeSeries_Generative_SSSD.md)       | 长序列效率更高  |

注意：扩散预测的**点精度**未必优于判别式模型，其价值在于**概率分布与采样**；评估用
[CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)，并检查
[校准](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)。

## Reference

  - Shen & Kwok, *Non-autoregressive Conditional Diffusion Models for
    Time Series Prediction*, ICML 2023
  - Rasul et al., *Autoregressive Denoising Diffusion Models for
    Multivariate Probabilistic Time Series Forecasting (TimeGrad)*, ICML
    2021
  - Ho, Jain & Abbeel, *Denoising Diffusion Probabilistic Models*,
    NeurIPS 2020
