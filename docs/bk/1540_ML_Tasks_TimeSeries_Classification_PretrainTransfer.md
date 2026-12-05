-----

| Title     | ML Tasks TimeSeries Classification PretrainTransfer    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:08:26Z`                                 |
| Updated @ | `2026-12-05T05:08:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1540) |

-----

# 预训练迁移分类

标注数据少是时序分类的常态（医疗、工业）。**预训练 +
迁移**先在**大量无标注或其他领域数据**上学习通用表示，再用少量标注数据**微调**到目标分类任务。路线有三条：**自监督预训练**（掩码重构、对比学习）、**跨数据集迁移**（在
UCR 大数据集上预训练）、**基础模型特征提取**（直接用 MOMENT 等）。

## 三条路线

| 路线       | 做法                                                                     | 代表                                                                                                                                                                             |
| -------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 自监督预训练   | 在目标领域的无标注数据上掩码重构/对比学习，再微调                                              | [TST](1480_ML_Tasks_TimeSeries_Generative_MaskedPretrainTST.md)、[TS-TCC](1478_ML_Tasks_TimeSeries_Generative_TSTCC.md)、[TS2Vec](0646_ML_Tasks_TimeSeries_Generative_TS2Vec.md) |
| 跨领域监督预训练 | 在大数据集上监督训练，再迁移到小数据集                                                    | 在 UCR 子集上预训练 ResNet/FCN 再微调                                                                                                                                                    |
| 基础模型     | 冻结 [MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md) 等，抽特征 + 线性头 | 零/少样本分类                                                                                                                                                                        |

## 微调策略

| 策略       | 更新什么        | 适用                                                                     |
| -------- | ----------- | ---------------------------------------------------------------------- |
| 线性探测     | 仅分类头        | 标注极少，见 [表示评估 线性探测](1482_ML_Tasks_TimeSeries_Generative_LinearProbe.md) |
| 部分微调     | 最后若干层 + 分类头 | 中等标注量                                                                  |
| 全量微调     | 全部参数，学习率较小  | 标注较多                                                                   |
| 适配器/LoRA | 少量附加参数      | 防遗忘、节省存储，见 [微调](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)     |

分层学习率（越靠近输出越大）：

$$ \\eta\_\\ell=\\eta\_{0}\\cdot\\gamma^{,L-\\ell},\\qquad
\\ell=1,\\dots,L $$

其中：

  - $L$：网络层数；$\\ell$：层索引（1 为最靠近输入）；$\\eta\_0$：分类头/顶层学习率
  - $\\gamma\\in(0,1)$：衰减因子；靠近输入的底层更通用，用更小的学习率以保留预训练知识

## 注意事项

1.  **负迁移**：源域与目标域差异大时，预训练可能不如从头训练；要有"从头训练"的对照。
2.  **输入对齐**：采样率、通道数、归一化方式需要与预训练一致；医疗信号的导联差异见
    [医疗信号基础模型](1504_ML_Tasks_TimeSeries_Foundation_MedicalFM.md)。
3.  **划分与泄漏**：预训练数据不得包含目标测试集的对象，见
    [污染与评估泄漏](1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination.md)。
4.  **评估**：在多个标注量（1%、10%、100%）下比较，并按 [UCR UEA
    协议](1531_ML_Tasks_TimeSeries_Classification_UCRUEAProtocol.md)
    做统计检验。

## Reference

  - Ismail Fawaz et al., *Transfer learning for time series
    classification*, IEEE Big Data 2018
  - Zerveas et al., *A Transformer-based Framework for Multivariate Time
    Series Representation Learning*, KDD 2021
  - Goswami et al., *MOMENT*, ICML 2024
