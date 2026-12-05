-----

| Title     | ML Tasks TimeSeries Generative TimesURL                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:51:24Z`                                 |
| Updated @ | `2026-12-05T04:51:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1479) |

-----

# TimesURL 通用表示

**TimesURL（Universal Representation Learning for time
series）**的目标是学出能同时服务**预测、分类、插补、异常检测、迁移**的**通用表示**。它在对比学习框架里解决了两个具体问题：**如何构造更好的正负样本**（尤其是保持时间结构的"频率混合"增强），以及**如何让表示同时包含局部与全局信息**（引入"双
Universum"与"时间重构"）。

## 关键设计

| 设计                        | 说明                                        |
| ------------------------- | ----------------------------------------- |
| 频率混合增强（Frequency Mixing）  | 把两条序列的**高、低频成分互换/混合**生成难负样本，保持时间结构的同时改变语义 |
| 双 Universum               | 构造"介于两类之间"的困难样本（实例级 + 时间级），让对比学习更难、更判别    |
| 时间重构（Time Reconstruction） | 同时加入对比与重构任务，使表示既判别又保留细节                   |
| 分层对比                      | 与 TS2Vec 类似，在多个时间尺度上做对比                   |

## 联合训练目标

$$
\\mathcal{L}=\\mathcal{L}*{\\text{contrast}}^{\\text{inst}}+\\mathcal{L}*{\\text{contrast}}^{\\text{temp}}+\\lambda,\\mathcal{L}\_{\\text{rec}}
$$

其中：

  - $\\mathcal{L}*{\\text{contrast}}^{\\text{inst}}$：**实例级**对比，区分不同序列；$\\mathcal{L}*{\\text{contrast}}^{\\text{temp}}$：**时间级**对比，区分同一序列不同时间点
  - $\\mathcal{L}\_{\\text{rec}}$：重构损失；$\\lambda$：权重
  - 各项在多个层级的池化表示上累加（分层对比）

## 评估方式

通用表示的检验要覆盖多任务：

| 任务   | 做法                                                                                   |
| ---- | ------------------------------------------------------------------------------------ |
| 分类   | 冻结编码器 + 线性/SVM 分类头，见 [表示评估 线性探测](1482_ML_Tasks_TimeSeries_Generative_LinearProbe.md) |
| 预测   | 表示 + 岭回归预测头                                                                          |
| 异常检测 | 表示的重构/对比差异                                                                           |
| 迁移   | 在源数据集预训练，目标集线性评估                                                                     |

局限：对比学习对增强敏感，增强若破坏语义会降低表示质量；与
[TS-TCC](1478_ML_Tasks_TimeSeries_Generative_TSTCC.md) 相比，TimesURL
更强调通用性与负样本质量。

## Reference

  - Liu & Chen, *TimesURL: Self-supervised Contrastive Learning for
    Universal Time Series Representation Learning*, AAAI 2024
  - Yue et al., *TS2Vec: Towards Universal Representation of Time
    Series*, AAAI 2022
  - Eldele et al., *TS-TCC*, IJCAI 2021
