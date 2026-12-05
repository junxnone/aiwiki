-----

| Title     | ML Tasks TimeSeries Imputation FoundationImputation    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:13:00Z`                                 |
| Updated @ | `2026-12-05T05:13:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1557) |

-----

# 基础模型插补

预训练的时序基础模型也可以做**插补**：对**掩码重构预训练**的模型（如
[MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)），插补就是它的**预训练任务本身**；对**自回归/预测式**基础模型（Chronos、TimesFM），可以用**前向预测
+ 反向预测**或"把缺口视作未来"的方式补全。它们的优势是**零样本**、跨领域，无需为每个数据集训练插补模型。

## 两类做法

| 类型          | 做法                                              | 适用                  |
| ----------- | ----------------------------------------------- | ------------------- |
| 掩码重构模型      | 把缺失位置作为掩码 token，模型直接输出重构值                       | 点状/短块缺失；MOMENT 原生支持 |
| 预测式模型（前后向）  | 用缺口前的数据**正向预测**，缺口后的数据**反向预测（时间翻转）**，两者**加权融合** | 块缺失；结合两侧信息          |
| 预测式模型（滑窗迭代） | 把缺口视作未来，逐段预测并填入                                 | 简单，误差会累积            |

前后向融合，用距离加权让靠近哪一侧就更信哪一侧：

$$ \\hat x\_t=w\_t,\\hat x\_t^{,\\rightarrow}+(1-w\_t),\\hat
x\_t^{,\\leftarrow},\\qquad w\_t=\\frac{t\_e-t}{t\_e-t\_s} $$

其中：

  - 缺口为 $\[t\_s,t\_e\]$；$\\hat
    x\_t^{,\\rightarrow}$：由缺口之前数据正向预测的结果；$\\hat
    x\_t^{,\\leftarrow}$：把序列时间翻转后、由缺口之后数据预测得到的结果
  - $w\_t$：线性权重，靠近缺口起点（$t\\to t\_s$）时 $w\_t\\to1$，更信任正向预测；靠近终点时更信任反向预测
  - 这样既利用两侧信息，又避免预测式模型"只看过去"的局限；注意翻转时要保证模型对时间方向不敏感（多数预测模型需要实验验证）

## 优缺点

| 方面 | 说明                                                                                                  |
| -- | --------------------------------------------------------------------------------------------------- |
| 优点 | 零样本；无需训练；对不同领域有一定泛化；预测式模型可给分位数区间                                                                    |
| 缺点 | 通用模型对**领域特有的缺失结构**（如传感器卡死、饱和）不如专门训练的 [SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md)；固定输入长度限制 |
| 争议 | 在标准插补基准上，零样本基础模型**不一定**超过专门训练的深度插补，需要在统一协议下比较                                                       |

## 实践

1.  先用 [线性插值](1549_ML_Tasks_TimeSeries_Imputation_Interpolation.md) 与
    [SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md) 建立基线，再比较基础模型。
2.  评估严格遵守
    [插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)，并注意
    [预训练污染](1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination.md)——很多插补基准数据集也出现在预训练语料中。
3.  对高价值数据可用少量数据
    [微调](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)，使其适应本领域的缺失模式。
4.  通用的基础模型概览见 [基础模型总览](0608_ML_Tasks_TimeSeries_Foundation.md)。

## Reference

  - Goswami et al., *MOMENT: A Family of Open Time-series Foundation
    Models*, ICML 2024
  - Ansari et al., *Chronos: Learning the Language of Time Series*, TMLR
    2024
  - Das et al., *A decoder-only foundation model for time-series
    forecasting*, ICML 2024
