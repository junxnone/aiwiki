-----

| Title     | ML Tasks TimeSeries Spatiotemporal EventSequence       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:20:56Z`                                 |
| Updated @ | `2026-12-05T05:20:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1582) |

-----

# 事件序列预测

**事件序列**是**带时间戳的离散事件流**：用户点击、设备告警、交易、医疗诊疗记录、日志。任务包括：**预测下一个事件的类型**、**预测何时发生**、**预测某类事件在未来窗口内是否发生/发生几次**。它与**固定间隔的时间序列**不同——时间间隔本身是信息，数据**稀疏而不规则**。模型基础见
[神经点过程](1581_ML_Tasks_TimeSeries_Spatiotemporal_NeuralPointProcess.md)、[Hawkes
过程](1580_ML_Tasks_TimeSeries_Spatiotemporal_Hawkes.md)。

## 任务与建模选择

| 任务        | 形式                                          | 方法                                                               |
| --------- | ------------------------------------------- | ---------------------------------------------------------------- |
| 下一事件类型    | 多分类 $P(k\_{i+1}\\mid\\mathcal{H}\_i)$       | 序列模型（LSTM/Transformer）、点过程                                       |
| 下一事件时间    | 回归/分布 $P(\\tau\_{i+1}\\mid\\mathcal{H}\_i)$ | 点过程、间隔分布（对数正态混合）                                                 |
| 窗口内发生计数   | 把事件**聚合成计数序列**后做常规预测                        | 泊松/负二项回归、[间歇需求方法](1248_ML_Tasks_TimeSeries_Classical_Croston.md) |
| 事件序列的风险预测 | "在未来 $\\Delta$ 内发生 X 的概率"（生存分析）             | 离散/连续时间生存模型                                                      |

**离散化为计数序列**是最实用的一步：把事件按固定时间桶聚合，得到 $n\_t=\#{\\text{窗口 }t\\text{
内事件数}}$，可套用常规预测，但会**丢失窗口内的时间细节**，桶宽需要折中。

## 概率评估

预测下一事件时间的分布与类型的联合对数似然，**时间部分**常用 **NLL**，分类用准确率与 Top-$k$：

$$ \\mathrm{NLL}*{\\text{time}}=-\\frac1N\\sum*{i}\\log
p\\bigl(\\tau\_i\\mid\\mathcal{H}*{i-1}\\bigr),\\qquad
\\mathrm{MAE}*{\\text{time}}=\\frac1N\\sum\_i|\\hat\\tau\_i-\\tau\_i| $$

其中：

  - $\\tau\_i=t\_i-t\_{i-1}$：第 $i$
    个事件间隔；$\\hat\\tau\_i$：预测的间隔（取分布的中位数或期望）
  - NLL 评估**整个分布**；MAE 对重尾间隔分布不稳定，常配合对数尺度或分位数指标

## 实践要点

1.  **时间特征**：小时、星期、距上次同类事件的间隔、滚动计数，是强特征，见
    [滞后/滚动/日历/傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)。
2.  **划分按时间**，并考虑**用户/设备级别**的泄漏，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
3.  **类别极度不平衡**：常见事件主导，评估要看稀有事件的召回，见
    [类别不平衡与代价敏感](1534_ML_Tasks_TimeSeries_Classification_ImbalanceCostSensitive.md)。
4.  **与异常/告警**：告警风暴是自激励现象，见
    [云运维基础模型](1506_ML_Tasks_TimeSeries_Foundation_AIOpsFM.md)；在线检测见
    [流式异常检测 RRCF 与
    HTM](1525_ML_Tasks_TimeSeries_Anomaly_StreamingRRCFHTM.md)。
5.  文本事件（日志）需先模板化，见 [日志 指标
    追踪联合](1585_ML_Tasks_TimeSeries_Spatiotemporal_LogMetricTrace.md)。

## Reference

  - Xue et al., *EasyTPP: Towards Open Benchmarking Temporal Point
    Processes*, ICLR 2024
  - Rizoiu et al., *Hawkes Processes for Events in Social Media*, 2017
  - Cox & Isham, *Point Processes*, Chapman & Hall, 1980
