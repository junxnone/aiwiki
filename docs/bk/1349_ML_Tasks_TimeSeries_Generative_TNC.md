-----

| Title     | ML Tasks TimeSeries Generative TNC                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:46:47Z`                                 |
| Updated @ | `2026-12-04T03:46:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1349) |

-----

# TNC 时间邻域编码

[CoST 与 TNC](1286_ML_Tasks_TimeSeries_Generative_CoSTTNC.md)
把两种自监督方法放在一起比较。本文专讲 **TNC（Temporal Neighborhood
Coding）**：一种面向**状态会切换的非平稳时序**（患者生理状态、设备工况、活动识别）的无监督表示学习方法。它的假设非常自然：**时间上相近的窗口大概率处于同一状态，应有相近的表示；相距很远的窗口则不一定**。难点在于"相近"到底多近、以及远处窗口里其实可能有同状态的窗口。TNC
用**平稳性检验**自适应地确定邻域，并用 \*\*PU 学习（正例-未标注学习）\*\*处理伪负样本。

## 动机：随机负样本会"误伤"

时间序列的对比学习常把"其他窗口"当负样本，但相隔很远的窗口**可能属于同一状态**（如病人反复进入同一睡眠阶段）。把它们当负样本推远，会破坏表示。另一种常见做法是用**固定宽度**的邻域，但不同数据的"状态持续时间"差别很大，固定宽度不合适。

TNC 的两个关键设计：

| 问题             | TNC 的解法                                                |
| -------------- | ------------------------------------------------------ |
| 邻域多宽           | 用 **ADF 平稳性检验**自适应确定：在窗口 $W\_t$ 附近扩展，只要扩展后的片段仍近似平稳，就继续 |
| 邻域外的窗口是否一定是"负" | 视为**未标注**（可能含正例），用 **PU 学习**加权校正                       |

## 邻域的定义

对中心窗口 $W\_t$（长度 $\\delta$），邻域 $N\_t$ 取为 $W\_t$ 附近、满足**平稳性**的一段：

$$ N\_t=\\bigl{W\_l:\\ \\lvert
l-t\\rvert\\le\\eta\\cdot\\delta\\bigr},\\qquad \\eta\\ \\text{由 ADF
检验自适应决定} $$

其中：

  - $W\_l$：位于时刻 $l$ 的窗口；$\\delta$：窗口长度；
  - $\\eta$：邻域半径（以窗口数计），由检验得到：从 $W\_t$ 出发逐步扩大范围，若合并后的片段通过平稳性检验（拒绝单位根，见
    [单位根检验 ADF 与
    KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)），则扩大，否则停止；
  - 正样本来自 $N\_t$；**非邻域**窗口 $\\bar N\_t$ 作为未标注样本。

这里"平稳"的含义是：一段时间内统计性质不变，可视作同一状态；状态转换处序列会表现出非平稳，从而结束邻域。

## 训练目标

训练编码器 $\\mathcal E$（把窗口映射到低维表示 $\\mathbf z$）与判别器 $\\mathcal
D$（输入一对表示，判断它们是否来自同一邻域）：

$$ \\mathcal L=-\\mathbb E\_{W\_t,,W\_l\\in N\_t}\\bigl\[\\log\\mathcal
D(\\mathbf z\_t,\\mathbf z\_l)\\bigr\]-\\mathbb E\_{W\_t,,W\_k\\in\\bar
N\_t}\\Bigl\[(1-w)\\log\\bigl(1-\\mathcal D(\\mathbf z\_t,\\mathbf
z\_k)\\bigr)+w\\log\\mathcal D(\\mathbf z\_t,\\mathbf z\_k)\\Bigr\] $$

其中：

  - 第一项：邻域内的对应判别为"同邻域"（正例）；
  - 第二项：对**未标注**窗口，以概率 $1-w$ 视为负例、概率 $w$ 视为正例（可能确实同状态）；
  - $w$：**正例先验**，即未标注样本中实际属于同一状态的比例；是需要设置的超参数（论文建议依据"状态数"估计，常
    0.05\~0.2）；
  - 这是 **PU 学习**的标准形式：不假设未标注样本全是负例，从而降低伪负样本的影响。

<!-- end list -->

``` mermaid
flowchart LR
    X["序列"] --> W["窗口 W_t"]
    W --> N["邻域 平稳性检验 确定 正样本"]
    W --> U["邻域外 窗口 未标注"]
    N --> D["判别器 D 同邻域 概率高"]
    U --> D2["判别器 D 以 1-w 为负 w 为正"]
    D --> E["编码器 E 学习表示"]
    D2 --> E
```

图中：邻域内窗口作正例，邻域外窗口按 PU 权重处理，判别器反向训练编码器。结论：TNC 没有手工增强，**只依赖时间局部性**这一假设。

## 与其他对比方法比较

| 方法      | 正样本           | 负样本        | 状态切换数据 | 备注                                                                     |
| ------- | ------------- | ---------- | ------ | ---------------------------------------------------------------------- |
| **TNC** | **邻域（自适应）**   | 邻域外（PU 加权） | **擅长** | 假设数据由若干平稳状态构成                                                          |
| CoST    | 同序列的不同增强      | 其他样本       | 预测任务   | 趋势-季节解耦，见 [CoST 与 TNC](1286_ML_Tasks_TimeSeries_Generative_CoSTTNC.md) |
| TS2Vec  | 层次化的上下文一致     | 其他序列/时间    | 通用     | 见 [TS2Vec](0646_ML_Tasks_TimeSeries_Generative_TS2Vec.md)              |
| TS-TCC  | 强弱增强的时间/上下文对比 | 批内其他       | 分类     |                                                                        |
| TF-C    | 时域-频域一致       | 其他         | 跨域迁移   | 见 [TF-C 时频一致性对比](1287_ML_Tasks_TimeSeries_Generative_TFC.md)           |

## 适用场景与评估

| 场景                          | 说明                                                           |
| --------------------------- | ------------------------------------------------------------ |
| **患者生理状态**（ICU 的心率、血压、睡眠分期） | 状态随时间切换，邻域假设成立                                               |
| **设备工况/行为识别**               | 同一工况内序列近似平稳                                                  |
| **状态聚类与分割**                 | 表示可直接聚类，见 [聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md) |
| 评估                          | 冻结编码器，在其上训练线性分类器/聚类，报告 AUPRC、AUROC、ARI；与监督基线对比               |

## 局限

  - 依赖"**局部平稳**"假设；渐变漂移或持续非平稳的数据，邻域难以界定；
  - ADF 检验对噪声和样本长度敏感，需要窗口长度与检验显著水平的选择；
  - 正例先验 $w$ 需要估计，估计错误会影响效果；
  - 对**预测任务**，TNC 学到的表示不一定保留趋势/季节信息，选 CoST 一类更合适；
  - 评估时务必按受试者/设备划分，避免泄漏，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)。

## 实务建议

1.  有明显"状态切换"且标签稀缺的数据，先用 TNC 或类似方法预训练，再少量标注微调；
2.  先画出序列的变点/状态结构，确认"局部平稳"成立，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
3.  与通用表示（TS2Vec）并列评估，选择在下游任务上更好的；
4.  当数据足够并有标签时，监督学习通常更强，见
    [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)。

## Reference

  - [Tonekaboni, Eytan, Goldenberg, Unsupervised Representation Learning
    for Time Series with Temporal Neighborhood Coding (ICLR 2021,
    arXiv 2106.00750)](https://arxiv.org/abs/2106.00750)
  - [Elkan & Noto, Learning Classifiers from Only Positive and Unlabeled
    Data (KDD 2008)](https://doi.org/10.1145/1401890.1401920)
  - [Yue et al., TS2Vec (AAAI 2022,
    arXiv 2106.10466)](https://arxiv.org/abs/2106.10466)
  - [Zhang et al., Self-Supervised Learning for Time Series Analysis:
    Taxonomy, Progress, and Prospects (2023,
    arXiv 2306.10125)](https://arxiv.org/abs/2306.10125)
