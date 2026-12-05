-----

| Title     | ML Tasks TimeSeries Generative TSTCC                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:51:19Z`                                 |
| Updated @ | `2026-12-05T04:51:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1478) |

-----

# TS-TCC 对比学习

**TS-TCC（Time-Series representation learning via Temporal and Contextual
Contrasting）**是面向**无标签时序**的自监督表示学习方法：对同一序列做**强、弱两种增强**，要求两个视图在时间维度上**互相预测**（时序对比），并在上下文向量上做**样本级对比**。学到的表示在少量标签下即可做分类。与
[TS2Vec](0646_ML_Tasks_TimeSeries_Generative_TS2Vec.md) 同属对比学习路线。

## 两个对比模块

| 模块                            | 做法                                               | 目的           |
| ----------------------------- | ------------------------------------------------ | ------------ |
| 时序对比（Temporal Contrasting）    | 一个视图的上下文去**预测另一视图未来的潜在表示**，用 InfoNCE 区分真正的未来与负样本 | 学习时间依赖，增强鲁棒性 |
| 上下文对比（Contextual Contrasting） | 同一样本的两个视图上下文拉近，不同样本拉远（NT-Xent）                   | 学习判别性、区分不同样本 |

增强采用**弱增强**（抖动与缩放）与**强增强**（排列与抖动）两路。

## 损失

$$
\\mathcal{L}*{\\text{InfoNCE}}=-\\log\\frac{\\exp\\bigl(\\mathrm{sim}(c\_t,z*{t+k})/\\tau\\bigr)}{\\sum\_{n\\in\\mathcal{N}}\\exp\\bigl(\\mathrm{sim}(c\_t,z\_n)/\\tau\\bigr)},\\qquad
\\mathcal{L}=\\lambda\_1(\\mathcal{L}*{TC}^{s}+\\mathcal{L}*{TC}^{w})+\\lambda\_2,\\mathcal{L}\_{CC}
$$

其中：

  - $c\_t$：由前 $t$ 步得到的上下文向量；$z\_{t+k}$：另一视图在 $t+k$
    步的潜在表示（正样本）；$\\mathcal{N}$：负样本集合
  - $\\mathrm{sim}$：余弦相似度；$\\tau$：温度系数
  - $\\mathcal{L}*{TC}^{s},\\mathcal{L}*{TC}^{w}$：强视图预测弱视图、弱视图预测强视图的时序对比损失；$\\mathcal{L}\_{CC}$：上下文对比损失；$\\lambda\_1,\\lambda\_2$：权重

## 使用建议

1.  **增强的选择决定表示的不变性**：对传感器类（HAR、EEG）数据，抖动与排列有效；对需要保留幅度的任务不宜缩放过强。
2.  评估用**线性探测与半监督微调**，见 [表示评估
    线性探测](1482_ML_Tasks_TimeSeries_Generative_LinearProbe.md)。
3.  与 [掩码重构](1288_ML_Tasks_TimeSeries_Generative_SimMTM.md)
    类方法互补；通用表示可参考 [TimesURL
    通用表示](1479_ML_Tasks_TimeSeries_Generative_TimesURL.md)。

## Reference

  - Eldele et al., *Time-Series Representation Learning via Temporal and
    Contextual Contrasting*, IJCAI 2021
  - Oord et al., *Representation Learning with Contrastive Predictive
    Coding*, 2018
  - Yue et al., *TS2Vec: Towards Universal Representation of Time
    Series*, AAAI 2022
