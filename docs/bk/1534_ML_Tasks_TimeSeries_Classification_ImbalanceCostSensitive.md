-----

| Title     | ML Tasks TimeSeries Classification ImbalanceCostSensitive |
| --------- | --------------------------------------------------------- |
| Created @ | `2026-12-05T05:06:29Z`                                    |
| Updated @ | `2026-12-05T05:06:29Z`                                    |
| Labels    | \`\`                                                      |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1534)    |

-----

# 类别不平衡与代价敏感

时序分类里类别不平衡极其常见：**故障只占 0.1%、房颤只占几个百分点、癫痫发作更是稀少**。此时准确率会误导（全部预测为多数类就能得
99%），而且**不同错误代价不同**：漏报一次心梗远比误报严重。处理方法分三层：**数据层、算法层（损失/阈值）、评估层**。

## 评估指标

| 指标                 | 说明                  | 适用        |
| ------------------ | ------------------- | --------- |
| 准确率                | 受多数类主导              | 不推荐单独使用   |
| 精确率 / 召回率 / $F\_1$ | 针对少数类               | 常用        |
| AUROC              | 排序质量，对不平衡较不敏感但可能偏乐观 | 通用        |
| **AUPRC**          | 对少数类更敏感             | 极度不平衡时优先  |
| 宏平均 / 平衡准确率        | 各类等权                | 多分类       |
| 代价矩阵加权             | 按业务代价计算期望损失         | **最贴近业务** |

**平衡准确率**与**期望代价**：

$$
\\mathrm{BA}=\\frac1K\\sum\_{k=1}^{K}\\frac{\\mathrm{TP}*k}{n\_k},\\qquad
\\mathrm{Cost}=\\sum*{i,j}C\_{ij},\\frac{n\_{ij}}{N} $$

其中：

  - $K$：类别数；$\\mathrm{TP}\_k$：类别 $k$ 被正确识别的样本数；$n\_k$：类别 $k$ 的真实样本数
  - $C\_{ij}$：把真实类别 $i$ 判为 $j$ 的**代价**（对角线为
    0）；$n\_{ij}$：这种情况的样本数；$N$：总样本数
  - 平衡准确率等于各类召回率的平均，不受类别比例影响

## 方法

| 层    | 做法                                                                                       | 注意                                                                         |
| ---- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 数据   | 欠采样多数类、过采样少数类（含时序 SMOTE、[数据增强](1542_ML_Tasks_TimeSeries_Classification_Augmentation.md)） | 重采样**只能作用于训练集**，否则泄漏                                                       |
| 损失   | 类别权重、Focal Loss：$\\mathrm{FL}=-(1-p\_t)^{\\gamma}\\log p\_t$                             | $\\gamma$ 越大越关注难例                                                          |
| 阈值   | 训练后在验证集上按代价/F1 调整决策阈值                                                                    | 简单有效，常比重采样更稳                                                               |
| 概率校准 | 温度缩放/等渗回归                                                                                | 使阈值有概率意义，见 [PIT 与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md) |
| 异常视角 | 把少数类当异常，用 [半监督检测](1520_ML_Tasks_TimeSeries_Anomaly_SemiSupervised.md)                    | 极少样本时                                                                      |

## 实践建议

1.  **划分要分层**（保持各类比例），且**按对象划分**，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
2.  先调阈值与损失权重，再考虑复杂的重采样。
3.  报告 AUPRC 与代价，不只报告 AUROC。
4.  医疗/工业场景的合规与阈值设定，见
    [医疗信号基础模型](1504_ML_Tasks_TimeSeries_Foundation_MedicalFM.md)、[维护策略与成本优化](1595_ML_Tasks_TimeSeries_Maintenance_MaintenancePolicy.md)。

## Reference

  - He & Garcia, *Learning from Imbalanced Data*, IEEE TKDE, 2009
  - Lin et al., *Focal Loss for Dense Object Detection*, ICCV 2017
  - Saito & Rehmsmeier, *The Precision-Recall Plot Is More Informative
    than the ROC Plot When Evaluating Binary Classifiers on Imbalanced
    Datasets*, PLOS ONE, 2015
