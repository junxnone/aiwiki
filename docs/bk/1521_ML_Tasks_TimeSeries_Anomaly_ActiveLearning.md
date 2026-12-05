-----

| Title     | ML Tasks TimeSeries Anomaly ActiveLearning             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:01:20Z`                                 |
| Updated @ | `2026-12-05T05:01:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1521) |

-----

# 主动学习与标注

时序异常的标注成本很高：需要领域专家**逐段查看曲线**判断。**主动学习（Active
Learning）**让模型**主动挑选最值得标注的样本**交给专家，以最少标注获得最大性能提升。在异常检测里，由于异常极少，主动学习还能帮助**优先找到真正的异常**，而不是把标注预算浪费在大量正常样本上。

## 循环

``` mermaid
flowchart LR
    M["检测模型"] --> Q["查询策略 选出候选段"]
    Q --> E["专家标注 异常 or 正常"]
    E --> T["加入标注集"]
    T --> M
```

图中：模型先对未标注数据打分，查询策略挑出候选，专家给出标签，标签并入训练集后重新训练模型，循环往复。结论：每一轮的标注都针对模型当前最不确定或最可能异常的样本，提高标注效率。

## 查询策略

| 策略       | 选择什么              | 适用                   |
| -------- | ----------------- | -------------------- |
| 不确定性采样   | 模型最不确定（得分接近阈值）的样本 | 精修决策边界               |
| Top 异常得分 | 得分最高的样本           | **优先发现真异常**，常用于预算极少时 |
| 多样性采样    | 与已标注样本差异大的样本      | 覆盖不同类型异常             |
| 期望模型改变   | 预期对模型改变最大的样本      | 计算成本高                |
| 委员会分歧    | 多个模型意见不一致         | 需要多个检测器              |

不确定性可用预测熵度量：

$$ H(x)=-\\sum\_{y\\in{0,1}}p(y\\mid x)\\log p(y\\mid x),\\qquad
x^{\*}=\\arg\\max\_{x\\in\\mathcal{U}}H(x) $$

其中：

  - $p(y\\mid x)$：模型对"异常/正常"的概率（可由异常分数校准得到）；$H(x)$：熵，$p=0.5$ 时最大
  - $\\mathcal{U}$：未标注样本池；$x^{\*}$：本轮要查询标注的样本

## 时序里的实践

1.  **标注单位**：以"**时间段**"而不是单点为单位，段长要便于专家判断；
2.  **去重**：相邻窗口高度相关，避免连续选择相邻片段（用时间距离约束）；
3.  **反馈用法**：把标注当作验证集调阈值，也可以训练
    [半监督检测器](1520_ML_Tasks_TimeSeries_Anomaly_SemiSupervised.md)；
4.  **冷启动**：开始没有标签时用
    [合成异常注入](1522_ML_Tasks_TimeSeries_Anomaly_SyntheticInjection.md)
    或无监督分数；
5.  有标注后用 [阈值选择](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md) 与
    [TSB-AD](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md) 的指标评估。

## Reference

  - Settles, *Active Learning Literature Survey*, University of
    Wisconsin–Madison Technical Report, 2009
  - Das et al., *Incorporating Expert Feedback into Active Anomaly
    Discovery*, ICDM 2016
  - Trittenbach, Englhardt & Böhm, *An overview and a benchmark of
    active learning for outlier detection with one-class classifiers*,
    Expert Systems with Applications, 2021
