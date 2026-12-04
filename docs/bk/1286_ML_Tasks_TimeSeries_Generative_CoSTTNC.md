-----

| Title     | ML Tasks TimeSeries Generative CoSTTNC                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:59:53Z`                                 |
| Updated @ | `2026-12-04T03:51:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1286) |

-----

# CoST 与 TNC

时间序列的**自监督表示学习**要解决：没有标签时，如何得到对分类、预测、异常检测都有用的表示？核心是设计**对比任务**——让"应相似"的片段靠近，"应不相似"的远离。**TNC**
利用**时间邻域的平稳性**定义正负样本；**CoST**
把表示拆成**趋势**与**季节**两部分，分别在**时域**与**频域**做对比，面向**预测**任务。同类方法见
[TS2Vec](0646_ML_Tasks_TimeSeries_Generative_TS2Vec.md)、[TF-C
时频一致性对比](1287_ML_Tasks_TimeSeries_Generative_TFC.md)。

> **延伸阅读**：TNC 的邻域定义与 PU 学习目标，见 [TNC
> 时间邻域编码](1349_ML_Tasks_TimeSeries_Generative_TNC.md)。

## 对比学习通用框架

对比损失（InfoNCE）：

$$ \\mathcal L=-\\log\\frac{\\exp\\bigl(\\text{sim}(\\mathbf z,\\mathbf
z^{+})/\\tau\\bigr)}{\\exp\\bigl(\\text{sim}(\\mathbf z,\\mathbf
z^{+})/\\tau\\bigr)+\\sum\_{j}\\exp\\bigl(\\text{sim}(\\mathbf
z,\\mathbf z^{-}\_j)/\\tau\\bigr)} $$

其中：

  - $\\mathbf z$：锚点（anchor）的表示；$\\mathbf z^{+}$：正样本；$\\mathbf
    z^{-}\_j$：负样本；
  - $\\text{sim}$：相似度（余弦）；$\\tau$：温度；
  - 目标：拉近正对、推远负对；
  - **关键问题**：时间序列中如何定义正/负样本？图像可用裁剪/翻转增强，序列的相邻片段可能相似（也可能不是），随意构造易引入**假负样本**。

## TNC：时间邻域一致性

**TNC**（Temporal Neighborhood Coding，Tonekaboni et al., ICLR 2021）：

  - 假设：**某个时刻附近的窗口属于同一"状态"**（平稳邻域），远处的窗口大概率状态不同；
  - 对窗口 $W\_t$ 定义**邻域** $\\mathcal N\_t$：用 **ADF
    检验**自适应确定使窗口仍近似平稳的范围（邻域宽度随数据而变）；
  - 正样本：邻域内的窗口；负样本：邻域外的窗口；
  - 因负样本可能恰好属于同一状态，把负样本视为**未标注（positive-unlabeled）**，用 PU 学习加权修正；
  - 训练一个判别器 $\\mathcal D(\\mathbf z\_t,\\mathbf z\_l)$，判断两窗口表示是否来自同一邻域。

**适用**：状态切换型数据（患者生理状态、设备工况）；隐含状态聚类、分类。

## CoST：趋势-季节解耦对比

**CoST**（Contrastive learning of Disentangled Seasonal-Trend
representations，Woo et al., ICLR
2022）观点：预测所需的表示可分解为**趋势**与**季节**两部分，应分别学习。

``` mermaid
flowchart TD
    X["输入序列 增强"] --> E["编码器 CNN 提取时间表示"]
    E --> T["趋势特征分支 因果卷积 自回归滤波"]
    E --> S["季节特征分支 傅里叶变换 取振幅和相位"]
    T --> LT["时域对比损失 InfoNCE"]
    S --> LS["频域对比损失 振幅与相位"]
    LT --> Z["拼接 趋势和季节 表示 用于下游预测"]
    LS --> Z
```

图中：编码器之后分为趋势与季节两条分支，分别用时域与频域对比损失训练，最后拼接作为表示。结论：解耦使表示对**预测**更有用（预测需要趋势外推与季节延续）。

| 分支     | 提取方式                                 | 对比                 |
| ------ | ------------------------------------ | ------------------ |
| **趋势** | 一组不同核大小的**因果卷积**（自回归滤波器）的加权平均，捕捉缓变成分 | 时域 InfoNCE         |
| **季节** | 对表示做**傅里叶变换**，按频率保留振幅与相位，经线性层        | **频域**对比：振幅与相位分别对比 |

频域损失的含义：同一序列不同增强版本在**频谱**上应一致。傅里叶变换：

$$ \\mathbf F\[k\]=\\sum\_{t=0}^{T-1}\\mathbf z\_t,e^{-2\\pi i kt/T} $$

其中 $\\mathbf z\_t$ 为时间表示，$k$ 为频率索引；$\\lvert\\mathbf F\[k\]\\rvert$
为振幅，$\\arg\\mathbf F\[k\]$ 为相位，见
[功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。

### 评估方式

训练表示后**冻结编码器**，在其上训练一个**岭回归**做预测（线性探测，见 [微调 全参数 LoRA
线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)）：表示的好坏用下游预测误差衡量。CoST
在 ETT、Electricity 等 LTSF 数据集上优于端到端 Transformer 与早期自监督方法（TS2Vec）。

## 比较

| 方法       | 正样本定义                | 负样本        | 特点               | 主要任务                                                                    |
| -------- | -------------------- | ---------- | ---------------- | ----------------------------------------------------------------------- |
| **TNC**  | 时间邻域（平稳窗口）           | 邻域外（PU 修正） | 自适应邻域            | 状态分类、聚类                                                                 |
| **CoST** | 同序列不同增强              | 其他序列/时刻    | **趋势-季节解耦，频域对比** | **预测**                                                                  |
| TS2Vec   | 层次化上下文一致（跨时间尺度、掩码裁剪） | 其他序列/时间    | 多尺度，任意粒度表示       | 分类、预测、异常检测                                                              |
| TF-C     | 时域与频域表示一致            |            | 跨域迁移             | 分类，见 [TF-C 时频一致性对比](1287_ML_Tasks_TimeSeries_Generative_TFC.md)         |
| SimMTM   | 掩码重构（非对比）            |            | 重构               | 预测、分类，见 [SimMTM 掩码重构预训练](1288_ML_Tasks_TimeSeries_Generative_SimMTM.md) |
| TS-TCC   | 强弱增强的时间与上下文对比        |            |                  | 分类                                                                      |

## 代码（对比损失的核心）

``` python
import torch, torch.nn.functional as F

def info_nce(z1, z2, tau=0.1):
    """z1, z2: (B, D) 同一批样本的两个视图（正对按位置对应）"""
    z1, z2 = F.normalize(z1, dim=-1), F.normalize(z2, dim=-1)
    logits = z1 @ z2.T / tau                              # (B, B)
    labels = torch.arange(z1.size(0), device=z1.device)
    return (F.cross_entropy(logits, labels) + F.cross_entropy(logits.T, labels)) / 2

def freq_contrast(h1, h2, tau=0.1):
    """h: (B, T, D)；对时间维做 rFFT，分别对比振幅和相位"""
    f1, f2 = torch.fft.rfft(h1, dim=1), torch.fft.rfft(h2, dim=1)
    amp = info_nce(f1.abs().mean(1), f2.abs().mean(1), tau)
    pha = info_nce(f1.angle().mean(1), f2.angle().mean(1), tau)
    return amp + pha
```

## 实务建议

1.  自监督表示的价值在于**标签少 + 数据多**，数据太少时不如直接监督，见
    [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)；
2.  增强要**不破坏语义**（抖动、缩放、随机裁剪），见
    [合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)；
3.  评估一律用**线性探测/冻结编码器**，并与监督基线对比；
4.  预训练语料与下游分布要接近，否则表示迁移差；
5.  最新的基础模型也可作为表示提取器，见
    [基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)；
6.  避免划分泄漏：预训练可用未标注测试期之前的数据，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## Reference

  - [Tonekaboni, Eytan, Goldenberg, Unsupervised Representation Learning
    for Time Series with Temporal Neighborhood Coding (ICLR 2021,
    arXiv 2106.00750)](https://arxiv.org/abs/2106.00750)
  - [Woo et al., CoST: Contrastive Learning of Disentangled
    Seasonal-Trend Representations for Time Series Forecasting
    (ICLR 2022, arXiv 2202.01575)](https://arxiv.org/abs/2202.01575)
  - [Yue et al., TS2Vec: Towards Universal Representation of Time Series
    (AAAI 2022, arXiv 2106.10466)](https://arxiv.org/abs/2106.10466)
