-----

| Title     | ML Tasks TimeSeries Deep Bidirectional                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:45:13Z`                                 |
| Updated @ | `2026-12-05T04:45:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1454) |

-----

# 双向模型与填补

预测只能使用过去，但**填补（插补）与离线分析**可以同时利用缺失位置**前后两侧**的信息。\*\*双向 RNN（BiRNN）\*\*与双向
Transformer
正是为此设计：正向与反向各读一遍，再合并表示。因此"双向"几乎是缺失值填补、异常检测中重构模型的默认选择，而不适用于严格的未来预测。

## 双向 RNN

$$ \\overrightarrow{h}*t=f(\\overrightarrow{h}*{t-1},x\_t),\\quad
\\overleftarrow{h}*t=f(\\overleftarrow{h}*{t+1},x\_t),\\quad
h\_t=\[\\overrightarrow{h}\_t;\\ \\overleftarrow{h}\_t\] $$

其中：

  - $\\overrightarrow{h}\_t$：正向状态，只含 $t$
    及之前的信息；$\\overleftarrow{h}\_t$：反向状态，只含 $t$ 及之后的信息
  - $h\_t$：拼接后的表示，同时看到两侧上下文，用来估计位置 $t$ 的缺失值

## 为什么能用于填补

| 任务          | 能否使用未来信息        | 是否适合双向  |
| ----------- | --------------- | ------- |
| 预测          | 不能              | 否，会造成泄漏 |
| 缺失值填补       | 可以（"未来"是已观测的右侧） | 是       |
| 离线异常检测（重构式） | 可以              | 是       |
| 在线/实时检测     | 不能              | 需要因果版本  |

## 代表模型

  - **BRITS**：双向 RNN 直接在缺失位置回归估计，并联合学习多变量相关性，见 [GRU-D 与
    BRITS](1553_ML_Tasks_TimeSeries_Imputation_GRUDBRITS.md)。
  - **SAITS**：用自注意力做双向，掩码重构训练，见
    [SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md)。
  - **掩码预训练**：BERT 式双向 Transformer 在时序上做掩码重建，见 [掩码预训练
    TST](1480_ML_Tasks_TimeSeries_Generative_MaskedPretrainTST.md)。

## 注意

评估必须用**人为掩码**协议，并保证掩码位置的真值不进入输入，见
[插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)。若把双向模型误用于预测，验证分数会虚高，属于典型的
[数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## Reference

  - Schuster & Paliwal, *Bidirectional Recurrent Neural Networks*, IEEE
    TSP, 1997
  - Cao et al., *BRITS: Bidirectional Recurrent Imputation for Time
    Series*, NeurIPS 2018
  - Du, Côté & Liu, *SAITS: Self-Attention-based Imputation for Time
    Series*, Expert Systems with Applications, 2023
