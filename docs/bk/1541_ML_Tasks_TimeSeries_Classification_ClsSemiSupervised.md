-----

| Title     | ML Tasks TimeSeries Classification ClsSemiSupervised   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:08:32Z`                                 |
| Updated @ | `2026-12-05T05:08:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1541) |

-----

# 半监督分类

**半监督分类**同时利用**少量标注序列**与**大量未标注序列**。时序里未标注数据通常容易获取（设备日志、监护记录），标注却昂贵。半监督方法让未标注数据通过**一致性正则**、**伪标签**或**自监督任务**参与训练，在标注很少时显著提升性能。与异常检测中的
[半监督](1520_ML_Tasks_TimeSeries_Anomaly_SemiSupervised.md)
不同，这里的目标是**多类识别**。

## 主要思路

| 方法                | 做法                                         | 关键点                                                                      |
| ----------------- | ------------------------------------------ | ------------------------------------------------------------------------ |
| 伪标签（Pseudo-Label） | 用模型对未标注样本预测，高置信度的作为标签再训练                   | 置信阈值，防止**确认偏差**                                                          |
| 一致性正则             | 对同一样本的不同增强，要求预测一致（如 Mean Teacher、FixMatch） | 依赖合理的时序增强                                                                |
| 自监督 + 微调          | 先自监督预训练，再用少量标签微调                           | 见 [预训练迁移分类](1540_ML_Tasks_TimeSeries_Classification_PretrainTransfer.md) |
| 图/标签传播            | 在样本相似图上传播标签（用 DTW 构图）                      | 小规模有效                                                                    |

## 一致性 + 伪标签（FixMatch 式）

对未标注样本 $u$，弱增强得到伪标签，强增强上要求预测该伪标签：

$$ \\mathcal{L}=\\underbrace{\\tfrac1B\\sum\_{i}H\\bigl(y\_i,\\
p(x\_i)\\bigr)}*{\\text{标注样本}}+\\lambda\_u,\\underbrace{\\tfrac1{\\mu
B}\\sum*{j}\\mathbb{1}\\bigl\[\\max
p(\\alpha(u\_j))\\ge\\tau\\bigr\],H\\bigl(\\hat q\_j,\\
p(\\mathcal{A}(u\_j))\\bigr)}\_{\\text{未标注样本}} $$

其中：

  - $\\alpha(\\cdot)$：弱增强（如轻微抖动）；$\\mathcal{A}(\\cdot)$：强增强（如排列、时间扭曲）；$\\hat
    q\_j=\\arg\\max p(\\alpha(u\_j))$：伪标签
  - $\\tau$：置信阈值，只有预测足够确定的样本才参与；$\\lambda\_u$：无标注项权重；$H$：交叉熵
  - $B$：标注批大小；$\\mu$：无标注批相对标注批的倍数

## 时序特有的问题

1.  **增强必须保持标签**：时间扭曲、抖动、窗口切片适用；翻转等可能改变语义，见
    [分类数据增强](1542_ML_Tasks_TimeSeries_Classification_Augmentation.md)。
2.  **类别不平衡**会使伪标签偏向多数类，需要阈值按类调整，见
    [类别不平衡与代价敏感](1534_ML_Tasks_TimeSeries_Classification_ImbalanceCostSensitive.md)。
3.  **评估**：验证集必须是**真实标注**且按对象划分；报告不同标注比例下的结果与方差，见
    [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)。
4.  若标注含噪声或只有弱标签，见 [弱监督与 PU
    学习](1524_ML_Tasks_TimeSeries_Anomaly_WeakSupervisionPU.md)。

## Reference

  - Sohn et al., *FixMatch: Simplifying Semi-Supervised Learning with
    Consistency and Confidence*, NeurIPS 2020
  - Tarvainen & Valpola, *Mean teachers are better role models*, NeurIPS
    2017
  - Lee, *Pseudo-Label: The Simple and Efficient Semi-Supervised
    Learning Method for Deep Neural Networks*, ICML Workshop 2013
