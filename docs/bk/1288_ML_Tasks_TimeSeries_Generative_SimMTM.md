-----

| Title     | ML Tasks TimeSeries Generative SimMTM                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:00:04Z`                                 |
| Updated @ | `2026-12-03T04:00:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1288) |

-----

# SimMTM 掩码重构预训练

**掩码建模（Masked Modeling）**在
NLP（BERT）与视觉（MAE）中是最成功的自监督预训练方式。直接搬到时间序列却遇到困难：随机遮掉若干点后，**缺失的点常可由邻近点插值恢复**，任务过于简单；而遮掉大量点又会**破坏时间变化模式**，被遮后的序列语义被严重扭曲。**SimMTM**（Dong
et al., NeurIPS
2023）从**流形**视角解决：**不是从被破坏的序列直接重构，而是用多个"掩码后的邻居"在流形上的相似序列，加权聚合重建原序列**。相关见
[CoST 与 TNC](1286_ML_Tasks_TimeSeries_Generative_CoSTTNC.md)、[TF-C
时频一致性对比](1287_ML_Tasks_TimeSeries_Generative_TFC.md)。

## 为什么掩码建模在时序上难

| 问题     | 说明                                         |
| ------ | ------------------------------------------ |
| 局部可插值  | 时间序列是**连续、平滑**的，小比例随机掩码可由邻点线性插值还原，学不到高层语义  |
| 掩码破坏语义 | 大比例掩码后，序列的\*\*时间变化模式（周期、趋势）\*\*被破坏，重构目标不明确 |
| 重构偏重局部 | 模型倾向学习局部平滑而非全局模式                           |

## 核心思想：用邻居重构

``` mermaid
flowchart TD
    X["原序列 x"] --> M["多次随机掩码 得到 M 个被掩码序列"]
    M --> ENC["编码器 得到各序列点表示 和 序列表示"]
    X --> ENC
    ENC --> SIM["计算序列表示间相似度 构造 序列间相似图"]
    SIM --> AGG["按相似度加权聚合 点表示"]
    AGG --> DEC["解码器 重构 x"]
    ENC --> CON["流形约束 约束 相似度 拉近 原序列 与 其掩码 版本"]
    DEC --> LR["重构损失"]
    CON --> LC["约束损失"]
```

图中：对同一序列做多次掩码，在表示空间中比较它们的相似度，再用相似度加权聚合"邻居"的点表示重构原序列，同时约束原序列与其掩码版本在流形上接近。结论：**被掩码序列是原序列在流形外的"偏离点"，聚合多个邻居相当于把它们"投影"回流形**。

## 方法

1.  **多样掩码**：对输入 $x$ 生成 $M$ 个不同的掩码序列 ${\\bar
    x\_i}\_{i=1}^{M}$（随机掩码比例较大，如 50%）；
2.  **编码**：编码器分别处理 $x$ 与各 $\\bar x\_i$，得到**逐点表示** $\\mathbf s\_i$
    与整条序列的**序列级表示** $\\mathbf z\_i$；
3.  **相似度图**：计算 $x$ 与各掩码序列表示之间，及掩码序列相互之间的余弦相似度 $r\_{ij}$；
4.  **邻居聚合**：重构 $x$ 的点表示为：

$$ \\hat{\\mathbf
s}=\\sum\_{i=1}^{M}\\frac{\\exp(r\_{i}/\\tau)}{\\sum\_{j}\\exp(r\_{j}/\\tau)}\\
\\mathbf s\_i $$

其中：

  - $\\mathbf s\_i$：第 $i$ 个被掩码序列的逐点表示；
  - $r\_i$：该序列与目标序列表示的相似度；$\\tau$：温度；
  - 权重 softmax 归一化：**与目标更相似的"邻居"贡献更大**；
  - 聚合后的 $\\hat{\\mathbf s}$ 经解码器得重构序列 $\\hat x$。

<!-- end list -->

5.  **损失**：

$$ \\mathcal L=\\mathcal L\_{\\text{rec}}+\\mathcal
L\_{\\text{const}},\\qquad \\mathcal L\_{\\text{rec}}=\\lVert\\hat
x-x\\rVert\_2^2 $$

其中：

  - $\\mathcal L\_{\\text{rec}}$：重构误差；
  - $\\mathcal
    L\_{\\text{const}}$：**约束损失**（对比式），要求原序列与其掩码版本的表示相似度高于与其他序列的相似度（并让流形上相近的序列相似度更高），为聚合提供有意义的相似度图。

## 与掩码建模的区别

| 维度   | 标准掩码建模（如 MAE）   | SimMTM             |
| ---- | --------------- | ------------------ |
| 重构来源 | 单个被掩码序列的**邻近点** | **多个被掩码序列的加权聚合**   |
| 视角   | 填空              | **流形学习**：把偏离流形的点拉回 |
| 依赖   | 局部插值            | 序列间相似性             |
| 额外约束 | 无               | 序列相似度的约束损失         |
| 掩码比例 | 小比例即可简单还原       | 可用较大比例，仍有意义        |

## 结果与用途

  - 作为**预训练**：在大量未标注序列上预训练，然后**微调**到预测或分类，见 [微调 全参数 LoRA
    线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)；
  - 在**域内**和**跨域**（在源数据集预训练，迁移到目标数据集）的预测与分类任务上优于 TS2Vec、TF-C、PatchTST
    自身掩码预训练等；
  - 能在**低数据**（目标域仅有少量标注）场景下提高性能，见
    [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)。

## 与其他预训练范式的关系

| 范式       | 代表                                    | 目标                                                                                |
| -------- | ------------------------------------- | --------------------------------------------------------------------------------- |
| 对比       | TS2Vec、CoST、TF-C                      | 拉近正对、推远负对                                                                         |
| **掩码重构** | **SimMTM**、TST、PatchTST（掩码预训练）、MOMENT | 重构被遮部分，见 [MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)                  |
| 自回归      | GPT 风格基础模型（TimesFM、Lag-Llama、Chronos） | 预测下一段                                                                             |
| 生成       | TimeVAE、扩散模型                          | 学习分布，见 [TimeVAE 与 TimeGAN](1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN.md) |

基础模型 MOMENT 同样采用 patch 掩码重构，在多任务（预测、分类、异常检测、插补）上通用。

## 代码（核心流程）

``` python
import torch, torch.nn.functional as F

def simmtm_step(encoder, decoder, x, M=3, mask_ratio=0.5, tau=0.1):
    B, L, C = x.shape
    masked = []
    for _ in range(M):
        keep = (torch.rand(B, L, 1, device=x.device) > mask_ratio).float()
        masked.append(x * keep)
    inputs = torch.cat([x] + masked, 0)                              # ((M+1)B, L, C)
    s, z = encoder(inputs)                                           # s: 点表示 (., L, d)  z: 序列表示 (., d)
    s0, sm = s[:B], s[B:].view(M, B, L, -1)
    z0, zm = F.normalize(z[:B], dim=-1), F.normalize(z[B:], dim=-1).view(M, B, -1)

    r = (z0.unsqueeze(0) * zm).sum(-1)                               # (M, B) 与原序列相似度
    w = F.softmax(r / tau, dim=0)                                    # 权重
    s_hat = (w[:, :, None, None] * sm).sum(0)                        # 聚合邻居点表示
    rec = F.mse_loss(decoder(s_hat), x)
    # 约束：原序列与其掩码版本表示更近（简化的对比项）
    pos = r.mean()
    neg = (z0 @ z0.T).masked_fill(torch.eye(B, device=x.device).bool(), 0).mean()
    return rec + (neg - pos)
```

## 实务建议

1.  想用无标注数据提升**预测/分类**，且目标数据量少时，考虑 SimMTM 类掩码预训练；
2.  掩码**比例较大**（40%\~70%）+ patch 化更有效，见 [Token 化 点 token patch token 变量
    token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md)；
3.  预训练数据要与下游**分布接近**，否则迁移受限；
4.  评估以线性探测与微调两种方式对比，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)
    中的防泄漏要求；
5.  已有基础模型时，优先评估零样本/微调，见
    [基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)。

## Reference

  - [Dong et al., SimMTM: A Simple Pre-Training Framework for Masked
    Time-Series Modeling (NeurIPS 2023,
    arXiv 2302.00861)](https://arxiv.org/abs/2302.00861)
  - [Zerveas et al., A Transformer-based Framework for Multivariate Time
    Series Representation Learning (KDD 2021,
    arXiv 2010.02803)](https://arxiv.org/abs/2010.02803)
  - [Goswami et al., MOMENT: A Family of Open Time-series Foundation
    Models (ICML 2024,
    arXiv 2402.03885)](https://arxiv.org/abs/2402.03885)
  - [He et al., Masked Autoencoders Are Scalable Vision Learners
    (CVPR 2022, arXiv 2111.06377)](https://arxiv.org/abs/2111.06377)
