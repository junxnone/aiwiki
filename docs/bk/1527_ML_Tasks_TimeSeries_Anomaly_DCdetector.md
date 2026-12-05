-----

| Title     | ML Tasks TimeSeries Anomaly DCdetector                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:04:14Z`                                 |
| Updated @ | `2026-12-05T05:04:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1527) |

-----

# DCdetector 对比检测

**DCdetector（Dual attention Contrastive representation
learning）**针对重构类检测器的两个问题：**对异常也能重构得很好**（泛化过强）、以及需要**构造负样本**。它的做法是：**只用正样本对**，对同一序列构造**两个"视图"**（patch
内视图与 patch
间视图，即**双重注意力**），训练目标是让两个视图的表示**尽量一致**；正常点的两视图一致，异常点由于难以同时被两视图一致表示而出现**差异**，差异即异常得分。

## 结构

``` mermaid
flowchart LR
    X["输入窗口 切 patch"] --> A1["Patch 内注意力 局部 视图 1"]
    X --> A2["Patch 间注意力 全局 视图 2"]
    A1 --> R1["表示 1"]
    A2 --> R2["表示 2"]
    R1 --> D["对称 KL 差异"]
    R2 --> D
    D --> S["异常得分"]
```

图中：同一窗口切成 patch 后，一路在 patch 内部做注意力（关注局部点之间的关系），另一路在 patch
之间做注意力（关注片段之间的关系）；两路得到的表示做差异度量，差异越大越可能异常。结论：不需要重构和负样本，用两视图的一致性作为判据。

## 损失与得分

训练最小化两视图分布的对称 KL 散度（只拉近，不推远，通过 stop-gradient 防止塌缩）：

$$
\\mathcal{L}=-\\frac12\\Bigl\[\\mathrm{KL}\\bigl(P,|,\\mathrm{sg}(Q)\\bigr)+\\mathrm{KL}\\bigl(\\mathrm{sg}(Q),|,P\\bigr)+\\mathrm{KL}\\bigl(Q,|,\\mathrm{sg}(P)\\bigr)+\\mathrm{KL}\\bigl(\\mathrm{sg}(P),|,Q\\bigr)\\Bigr\]
$$

其中：

  - $P,Q$：patch 内与 patch
    间两个视图的（归一化）表示分布；$\\mathrm{sg}(\\cdot)$：stop-gradient，截断梯度以避免两分支一同塌缩成常数
  - 正常数据下 $P\\approx Q$；推理时用 $\\mathrm{KL}(P|Q)+\\mathrm{KL}(Q|P)$
    作为异常得分

## 特点与争议

| 方面   | 说明                                                                                                                                                                   |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 优点   | 无需重构、无需负样本；结构简洁；报告了很好的基准分数                                                                                                                                           |
| 评估争议 | 原论文使用\*\*点调整（PA）\*\*指标；在更严格的指标（VUS、无 PA 的 F1）下，其优势会缩小，见 [点调整的陷阱与 VUS](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)                                               |
| 建议   | 在 [TSB-AD](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md) 等统一基准下与简单基线对比                                                                                                  |
| 相关   | 同类的 [预测类与对比学习类](1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive.md)；[Anomaly Transformer](0648_ML_Tasks_TimeSeries_Anomaly_AnomalyTransformer.md) 的"关联差异"思路相近 |

## Reference

  - Yang et al., *DCdetector: Dual Attention Contrastive Representation
    Learning for Time Series Anomaly Detection*, KDD 2023
  - Chen & He, *Exploring Simple Siamese Representation Learning
    (SimSiam)*, CVPR 2021
  - Kim et al., *Towards a Rigorous Evaluation of Time-series Anomaly
    Detection*, AAAI 2022
