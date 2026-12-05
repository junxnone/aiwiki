-----

| Title     | ML Tasks TimeSeries Imputation GPVAE                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:12:48Z`                                 |
| Updated @ | `2026-12-05T05:12:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1555) |

-----

# GP-VAE

**GP-VAE** 把 **VAE**
与**高斯过程先验**结合用于**缺失数据时序插补**：每个时间步的观测由一个低维**潜变量**经解码器生成，而潜变量序列的**先验是高斯过程**，从而强制潜空间在时间上**平滑**。推理时，编码器只看**已观测**部分得到后验，缺失处由解码器生成。它给出**概率插补**，并有较好的时序平滑性。

## 模型

潜变量 $z\_{1:T}$ 的每个维度服从 GP，观测 $x\_t$ 条件于 $z\_t$：

$$ p(z\_{1:T})=\\prod\_{k=1}^{K}\\mathcal{GP}\\bigl(0,\\
\\kappa\_k(t,t')\\bigr),\\qquad p\_\\theta(x\_t\\mid
z\_t)=\\mathcal{N}\\bigl(g\_\\theta(z\_t),\\ \\sigma^2 I\\bigr) $$

其中：

  - $K$：潜空间维度；$\\kappa\_k$：第 $k$ 维的 GP 核（常用 Cauchy 核，使其对长短期相关都敏感）
  - $g\_\\theta$：解码器网络；$\\sigma^2$：观测噪声
  - GP 先验使潜轨迹平滑，因此缺失区间内的潜变量可由两侧推断，再由解码器还原

## 推断与目标

编码器 $q\_\\phi$ 只处理观测到的维度，并用**结构化的高斯后验**（带三对角精度矩阵）以兼顾时序相关与计算效率：

$$
\\mathcal{L}*{\\text{ELBO}}=\\sum*{t\\in\\mathcal{O}}\\mathbb{E}*{q*\\phi}\\bigl\[\\log
p\_\\theta(x\_t\\mid
z\_t)\\bigr\]-\\beta,\\mathrm{KL}\\bigl(q\_\\phi(z\_{1:T}\\mid
x\_{\\mathcal{O}})\\ |\\ p(z\_{1:T})\\bigr) $$

其中：

  - $\\mathcal{O}$：已观测的位置集合，重构项**只对观测位置求和**；$\\beta$：KL 权重
  - 三对角后验使 KL 与采样的计算复杂度对序列长度**线性**
  - 训练后，缺失位置的插补取 $\\mathbb{E}\[g\_\\theta(z\_t)\]$，也可采样得到多条合理路径

## 特点

| 方面   | 说明                                                                                                                             |
| ---- | ------------------------------------------------------------------------------------------------------------------------------ |
| 概率输出 | 可采样多重插补，见 [EM 与多重插补](1552_ML_Tasks_TimeSeries_Imputation_EMMultipleImputation.md)                                              |
| 平滑性  | GP 先验使插补沿时间连续，适合生理信号、气象                                                                                                        |
| 局限   | 平滑先验对**尖峰/突变**不友好；训练较复杂；不及扩散类模型的表达力                                                                                            |
| 对比   | 确定性方法 [SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md)；扩散类 [CSDI 进阶](1556_ML_Tasks_TimeSeries_Imputation_CSDIAdvanced.md) |

## 实践

1.  核与潜维度 $K$ 的选择影响大，可用
    [插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)
    做验证。
2.  对图像序列（如 Healing MNIST）与医疗时序有报告结果；用于一般工业数据时需重新调参。
3.  与 GP 基础见 [高斯过程回归预测](1430_ML_Tasks_TimeSeries_ML_GPR.md)；VAE 基础见 [VAE
    基础](1136_LM_Diffusion_VAE.md)。

## Reference

  - Fortuin, Baranchuk, Rätsch & Mandt, *GP-VAE: Deep Probabilistic Time
    Series Imputation*, AISTATS 2020
  - Kingma & Welling, *Auto-Encoding Variational Bayes*, ICLR 2014
