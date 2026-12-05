-----

| Title     | ML Tasks TimeSeries Maintenance FaultDiagnosis         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:24:09Z`                                 |
| Updated @ | `2026-12-05T05:24:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1590) |

-----

# 故障诊断与分类

**故障诊断**回答"**设备出了什么问题**"：检测是否异常（检测）、判断故障类型（分类）、定位故障部位（定位）、评估严重程度。它是
[时序分类](1530_ML_Tasks_TimeSeries_Classification_TaskDefinition.md)
在工业场景的应用，输入通常是**振动、电流、声发射、温度**等多通道信号，输出是**故障类别**（如正常、内圈故障、外圈故障、滚动体故障、不同严重度）。

## 方法路线

| 路线           | 做法                                                                                                                                | 特点        |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------- | --------- |
| 特征工程 + 经典分类器 | 时域/频域/包络谱特征 + SVM/随机森林/GBDT，见 [振动分析 包络谱](1589_ML_Tasks_TimeSeries_Maintenance_VibrationEnvelope.md)                               | 可解释，样本需求小 |
| 深度端到端        | 1D-CNN/ResNet/Transformer 直接从原始信号或时频图学习，见 [InceptionTime 与 ResNet 分类](1535_ML_Tasks_TimeSeries_Classification_InceptionResNet.md) | 精度高，样本需求大 |
| 时频图 + 2D CNN | STFT/小波/CWT 转图像，见 [时序图像化 GAF 与 RP](1481_ML_Tasks_TimeSeries_Generative_ImagingGAFRP.md)                                           | 借用图像模型    |
| 基于模型/残差      | 物理或状态模型的残差用于检测                                                                                                                    | 有机理时强     |
| 迁移/域适应       | 实验室数据 → 现场数据；变工况、变设备                                                                                                              | 工业的核心难点   |

## 现实挑战

1.  **故障样本稀少且类别不平衡**：正常数据多、故障少；见
    [类别不平衡与代价敏感](1534_ML_Tasks_TimeSeries_Classification_ImbalanceCostSensitive.md)、[半监督异常检测](1520_ML_Tasks_TimeSeries_Anomaly_SemiSupervised.md)。
2.  **变工况（转速/负载变化）**：训练与测试分布不同，导致精度骤降；用**域适应**对齐特征分布：

$$ \\min\_{\\theta}\\
\\mathcal{L}*{\\text{cls}}\\bigl(\\mathcal{D}*S\\bigr)+\\lambda,\\mathrm{MMD}^2\\bigl(\\phi*\\theta(X\_S),\\
\\phi*\\theta(X\_T)\\bigr) $$

其中：

  - $\\mathcal{D}*S$：源域（有标签）；$X\_S,X\_T$：源域与目标域的输入；$\\phi*\\theta$：特征提取器
  - $\\mathrm{MMD}$：最大均值差异，衡量两域特征分布的距离；$\\lambda$：对齐项权重；目标域**无标签**也可训练

<!-- end list -->

3.  **数据泄漏**：公开数据集（CWRU 等）常被**随机切片划分**，同一次采集的相邻片段同时出现在训练/测试 → 准确率接近 100%
    但**不能泛化**；应**按工况/设备/采集批次划分**，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
4.  **未知故障类型**：开放集问题——测试时出现训练中没有的新故障；需要
    [异常检测](0609_ML_Tasks_TimeSeries_Anomaly.md) 与开放集识别。
5.  **可解释性**：维修人员需要依据，见 [CAM
    与关键子序列](1543_ML_Tasks_TimeSeries_Classification_CAM.md)。

## 评估

| 指标           | 说明                        |
| ------------ | ------------------------- |
| 混淆矩阵         | 看哪些故障类型互相混淆（如内圈/外圈的不同严重度） |
| 宏平均 F1       | 类别不平衡时更可靠                 |
| 检测延迟 / 早期检出率 | 工业更关心"多早发现"               |
| 跨工况准确率       | 衡量泛化，**必报**               |

## 与 RUL 的关系

诊断给出"**现在是什么状态**"，预测给出"**还能用多久**"，二者串联：诊断出故障类型后，选择对应退化模型做 [RUL
预测](1591_ML_Tasks_TimeSeries_Maintenance_RULClassical.md)。

## Reference

  - Zhao et al., *Deep Learning Algorithms for Rotating Machinery
    Intelligent Diagnosis: An Open Source Benchmark Study*, ISA
    Transactions, 2020
  - Lei et al., *Applications of machine learning to machine fault
    diagnosis: A review and roadmap*, Mechanical Systems and Signal
    Processing, 2020
  - Li et al., *Domain adaptation for rotating machinery fault
    diagnosis: A survey*, 2021
