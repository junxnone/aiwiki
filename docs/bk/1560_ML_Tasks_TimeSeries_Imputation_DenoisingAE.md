-----

| Title     | ML Tasks TimeSeries Imputation DenoisingAE             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:13:16Z`                                 |
| Updated @ | `2026-12-05T05:13:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1560) |

-----

# 去噪自编码器

**去噪自编码器（Denoising
Autoencoder，DAE）**训练网络**从被破坏的输入重建干净输入**。在时序里，"破坏"可以是**加噪、随机掩码（缺失）、截断**，对应**去噪、插补、修复**三类任务。DAE
是一个统一的框架：**掩码去噪就是自监督插补**，也是 [掩码预训练
TST](1480_ML_Tasks_TimeSeries_Generative_MaskedPretrainTST.md) 与
[SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md) 的共同祖先。

## 目标

设干净序列 $x$，破坏过程 $\\tilde x\\sim q(\\tilde x\\mid x)$，编码器 $f\_\\phi$ 与解码器
$g\_\\theta$：

$$ \\min\_{\\phi,\\theta}\\ \\ \\mathbb{E}*{x}\\ \\mathbb{E}*{\\tilde
x\\sim q(\\cdot\\mid x)}\\ \\Bigl|x-g\_\\theta\\bigl(f\_\\phi(\\tilde
x)\\bigr)\\Bigr|^2 $$

其中：

  - $q(\\tilde x\\mid x)$：破坏分布，如加高斯噪声 $\\tilde
    x=x+\\sigma\\epsilon$，或按概率 $p$ 把点置零/掩码
  - $f\_\\phi$：编码器（1D
    卷积、LSTM、Transformer）；$g\_\\theta$：解码器；损失在**干净目标**上计算
  - 为了从破坏的输入恢复干净信号，网络必须学到数据的**结构**（相关性、周期），而不是恒等映射

## 任务与破坏方式

| 任务   | 破坏方式                | 说明                                                                |
| ---- | ------------------- | ----------------------------------------------------------------- |
| 去噪   | 加高斯/脉冲噪声            | 例如心电去基线漂移与肌电噪声                                                    |
| 插补   | 随机点/块掩码             | 见 [插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md) |
| 去伪影  | 合成伪影（运动、工频干扰）后让网络去除 | EEG/ECG 常用                                                        |
| 异常检测 | 用正常数据训练，异常难以重建      | 见 [重构类异常检测](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)   |
| 表示学习 | 重构过程中得到的中间表示        | 见 [表示评估 线性探测](1482_ML_Tasks_TimeSeries_Generative_LinearProbe.md) |

## 与经典方法比较

| 方法           | 特点                                                                                                                    |
| ------------ | --------------------------------------------------------------------------------------------------------------------- |
| 滤波器（低通、小波阈值） | 有理论保证，参数少，见 [滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)、[小波](1368_ML_Tasks_TimeSeries_Math_Wavelet.md) |
| 低秩/稀疏方法      | 无需训练，见 [稀疏与 Lasso](1374_ML_Tasks_TimeSeries_Math_SparseLasso.md)                                                      |
| DAE          | 数据驱动，能学复杂噪声结构；需要**与真实噪声匹配的训练破坏**                                                                                      |
| 扩散模型         | 去噪的"加强版"，见 [扩散插补 CSDI 进阶](1556_ML_Tasks_TimeSeries_Imputation_CSDIAdvanced.md)                                        |

## 实践与风险

1.  **噪声模型要匹配**：用高斯噪声训练的 DAE 对真实的突发/非平稳噪声可能失效；尽可能用真实噪声样本合成。
2.  **过度平滑**：MSE 目标倾向抹去真实的尖峰（如心电 R 波），需要用结构感知损失或限制感受野，并检查**下游任务**是否受损，见
    [插补对下游任务的影响](1548_ML_Tasks_TimeSeries_Imputation_DownstreamImpact.md)。
3.  **配对数据**：有"干净 + 带噪"配对时用监督去噪（Noise2Clean）；没有时可用 Noise2Noise 思想或自监督。
4.  评估：除 MSE 外要看**频谱**与**临床/业务关键特征**是否保留，见
    [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。

## Reference

  - Vincent et al., *Extracting and Composing Robust Features with
    Denoising Autoencoders*, ICML 2008
  - Vincent et al., *Stacked Denoising Autoencoders*, JMLR, 2010
  - Lehtinen et al., *Noise2Noise: Learning Image Restoration without
    Clean Data*, ICML 2018
