-----

| Title     | ML Tasks TimeSeries Generative TFC                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:59:59Z`                                 |
| Updated @ | `2026-12-03T03:59:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1287) |

-----

# TF-C 时频一致性对比

**TF-C**（Time-Frequency Consistency，Zhang et al., NeurIPS
2022，"Self-Supervised Contrastive Pre-Training For Time Series via
Time-Frequency
Consistency"）提出一个简单而有力的自监督假设：**同一条序列的时域表示与频域表示，在潜在空间里应该彼此接近**。基于此，它能做**跨域预训练**——在一个数据集（如睡眠脑电）上预训练，迁移到传感器、心电、故障检测等差异很大的数据集。同类方法见
[CoST 与
TNC](1286_ML_Tasks_TimeSeries_Generative_CoSTTNC.md)、[TS2Vec](0646_ML_Tasks_TimeSeries_Generative_TS2Vec.md)。

## 动机

时间序列预训练难以跨领域迁移，原因：**不同领域的采样率、长度、幅度、时间动态差异巨大**，图像里"裁剪/翻转"这种通用增强在时序里不总是成立。**频域**提供一种相对**领域无关**的表示（频率成分），并与时域包含**互补信息**。TF-C
利用这一点：

$$ \\text{同一样本：}\\ \\ \\mathbf z^{T}\\ \\approx\\ \\mathbf z^{F} $$

其中 $\\mathbf z^{T}$ 是时域编码器的输出，$\\mathbf z^{F}$
是频域编码器的输出；同一样本两者应接近（在共同的潜在空间中），不同样本应远离。

## 方法

``` mermaid
flowchart TD
    X["原始序列 x"] --> XT["时域增强 x 的扰动"]
    X --> XF["频域变换 FFT 后增强 频谱扰动"]
    XT --> ET["时域编码器 G_T"]
    XF --> EF["频域编码器 G_F"]
    ET --> ZT["时域表示 z_T"]
    EF --> ZF["频域表示 z_F"]
    ZT --> PT["投影器 R_T"]
    ZF --> PF["投影器 R_F"]
    PT --> LC["时频一致性损失 L_C 拉近 同一样本的 z_T 与 z_F"]
    PF --> LC
    ZT --> LT["时域对比损失 L_T"]
    ZF --> LF["频域对比损失 L_F"]
```

图中：同一序列分别走时域与频域两条编码路径，三个损失共同训练：时域对比、频域对比、跨域一致性。结论：**对比学习不仅发生在域内，更发生在域间**。

### 组件

| 组件       | 说明                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------- |
| **时域分支** | 对原序列 $x$ 做时域增强（抖动、缩放、排列等）得到 $x^{T}$，经编码器 $G\_T$ 得 $\\mathbf h^{T}$，投影为 $\\mathbf z^{T}$                    |
| **频域分支** | 先 FFT 得谱 $x^{F}=\\text{FFT}(x)$，对**频谱**做增强（随机增删频率成分，调整幅度），经 $G\_F$ 得 $\\mathbf h^{F}$，投影为 $\\mathbf z^{F}$ |
| **投影器**  | 把时域/频域表示映射到共享潜在空间                                                                                          |
| 三个损失     | $\\mathcal L\_T$（时域内对比）、$\\mathcal L\_F$（频域内对比）、$\\mathcal L\_C$（跨域一致性）                                    |

总损失：

$$ \\mathcal L=\\lambda\\bigl(\\mathcal L\_T+\\mathcal
L\_F\\bigr)+(1-\\lambda),\\mathcal L\_C,\\qquad \\mathcal
L\_C=\\sum\_{i}\\max\\bigl(0,\\ \\delta+S\_i^{-}-S\_i^{TF}\\bigr) $$

其中：

  - $\\mathcal L\_T,\\mathcal L\_F$：时域、频域内的对比损失（同一样本的原始与增强视图为正对，其他样本为负）；
  - $\\mathcal L\_C$：一致性损失（带间隔 $\\delta$ 的三元组形式），要求同一样本的**时-频表示相似度**
    $S\_i^{TF}$ 高于**时域表示与其他样本频域表示**的相似度 $S\_i^{-}$ 至少 $\\delta$；
  - $\\lambda$：平衡系数；
  - 总体目标是学到**时域与频域共同刻画**的潜在特征。

### 频域增强

| 增强     | 做法                                |
| ------ | --------------------------------- |
| 增加频率成分 | 向谱中随机加入若干频率分量                     |
| 去除频率成分 | 随机把部分频率成分置零                       |
| 调整幅度   | 对频谱幅度加扰动                          |
| 优点     | 保持**周期结构**；对采样率变化更鲁棒；比时域增强更不易破坏语义 |

## 迁移设置

| 场景        | 预训练                     | 微调/评估                       |
| --------- | ----------------------- | --------------------------- |
| **一对一**   | 在源数据集（如 SleepEEG）无标签预训练 | 在不同领域目标数据集（手势、故障、心电）用少量标签微调 |
| 多对一       | 多个源数据集                  |                             |
| **零/少样本** | 预训练后只用少量标注              | 评估 F1/准确率                   |

论文报告：在一对一迁移上，TF-C 相比最强基线平均提升约 15
个百分点（F1），并在源/目标**特征差异大**（不同采样率、通道数、类别数）时仍有效。

## 与其他方法比较

| 方法       | 对比对象            | 跨域能力                                                                                 |
| -------- | --------------- | ------------------------------------------------------------------------------------ |
| TS-TCC   | 时域内强弱增强         | 较弱                                                                                   |
| TNC      | 时间邻域            | 域内                                                                                   |
| CoST     | 时域趋势 + 频域季节（同域） | 预测，域内                                                                                |
| TS2Vec   | 层次一致            | 域内为主                                                                                 |
| **TF-C** | **时域 vs 频域一致**  | **强（设计目标）**                                                                          |
| SimMTM   | 掩码重构            | 预训练预测，见 [SimMTM 掩码重构预训练](1288_ML_Tasks_TimeSeries_Generative_SimMTM.md)              |
| 基础模型     | 大规模预训练          | 零样本，见 [零样本评估与基准 GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md) |

## 代码（核心思想）

``` python
import torch, torch.nn as nn, torch.nn.functional as F

class TFC(nn.Module):
    def __init__(self, enc_t, enc_f, d_h, d_z=128):
        super().__init__()
        self.Gt, self.Gf = enc_t, enc_f
        self.Rt = nn.Sequential(nn.Linear(d_h, d_z), nn.ReLU(), nn.Linear(d_z, d_z))
        self.Rf = nn.Sequential(nn.Linear(d_h, d_z), nn.ReLU(), nn.Linear(d_z, d_z))
    def forward(self, xt, xf):                                  # xt: 时域视图, xf: 频域视图（FFT 幅度）
        ht, hf = self.Gt(xt), self.Gf(xf)
        return ht, hf, F.normalize(self.Rt(ht), dim=-1), F.normalize(self.Rf(hf), dim=-1)

def nt_xent(a, b, tau=0.2):
    logits = a @ b.T / tau
    return F.cross_entropy(logits, torch.arange(a.size(0), device=a.device))

def tfc_loss(zt, zt_aug, zf, zf_aug, lam=0.2):
    Lt, Lf = nt_xent(zt, zt_aug), nt_xent(zf, zf_aug)           # 域内对比
    Lc = nt_xent(zt, zf)                                        # 跨域一致性（简化版）
    return lam * (Lt + Lf) + (1 - lam) * Lc

# 频域输入：torch.fft.rfft(x).abs()；频域增强：随机置零/加入若干频率
```

## 实务建议

1.  想**跨领域迁移**或**标注极少**时考虑 TF-C；单一领域数据多时直接监督/微调更省事；
2.  序列**周期结构明显**时频域一致性假设更成立；
3.  频谱输入通常取**幅度**（可加相位），长度对齐后送编码器；
4.  与基础模型对比：基础模型预训练规模更大，TF-C 在小规模预训练的"特殊领域"仍有价值，见
    [基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)；
5.  评估使用线性探测与少样本微调，见 [微调 全参数 LoRA
    线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)。

## Reference

  - [Zhang et al., Self-Supervised Contrastive Pre-Training For Time
    Series via Time-Frequency Consistency (NeurIPS 2022,
    arXiv 2206.08496)](https://arxiv.org/abs/2206.08496)
  - [Eldele et al., Time-Series Representation Learning via Temporal and
    Contextual Contrasting (IJCAI 2021,
    arXiv 2106.14112)](https://arxiv.org/abs/2106.14112)
  - [Zhang et al., Self-Supervised Learning for Time Series Analysis:
    Taxonomy, Progress, and Prospects (2023,
    arXiv 2306.10125)](https://arxiv.org/abs/2306.10125)
