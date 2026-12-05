-----

| Title     | ML Tasks TimeSeries Foundation TabPFNTS                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:54:49Z`                                 |
| Updated @ | `2026-12-05T04:54:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1493) |

-----

# TabPFN-TS

**TabPFN** 是针对**表格数据**的预训练
Transformer：在海量**合成的表格任务**上预训练，推理时把训练集作为**上下文**一次前向就给出预测（**上下文内学习**，无需梯度更新）。**TabPFN-TS**
的想法很直接：**把预测当成表格回归问题**——每个时间点是一行，特征是**时间戳派生特征**（趋势、周期的正弦余弦、日历）加协变量，目标是数值，从而直接复用
TabPFN。它参数量很小，却在 GIFT-Eval 等榜单上有竞争力。

## 做法

``` mermaid
flowchart LR
    S["历史序列 + 协变量"] --> F["构造特征 时间索引 日历 傅里叶 协变量"]
    F --> T["表格 行=时间点 列=特征 标签=数值"]
    T --> P["TabPFN 上下文内回归"]
    Q["未来时间点特征"] --> P
    P --> Y["预测 + 分布"]
```

图中：把序列转换为表格，历史行作为上下文，未来时间点作为待预测行；TabPFN
一次前向输出预测及分布。结论：不需要在时序数据上训练，只需要好的特征。

## 特征与模型

| 要素   | 说明                                                                                                                                         |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 时间索引 | 归一化的时间位置，捕获趋势                                                                                                                              |
| 周期特征 | 多个周期的 $\\sin/\\cos$ 项，见 [时间嵌入](1445_ML_Tasks_TimeSeries_Deep_TimeEmbedding.md) 与 [滞后/滚动/日历/傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md) |
| 协变量  | 已知未来协变量直接作为列                                                                                                                               |
| 输出   | TabPFN 给出预测分布，可取分位数                                                                                                                        |

上下文内学习的形式化：

$$ \\hat y\_*\\sim q\_\\theta\\bigl(y\\mid x\_*,\\
\\mathcal{D}*{\\text{ctx}}\\bigr),\\qquad
\\mathcal{D}*{\\text{ctx}}={(x\_i,y\_i)}\_{i=1}^{n} $$

其中：

  - $x\_\*$：待预测行的特征；$\\mathcal{D}\_{\\text{ctx}}$：上下文（历史行及其真值）
  - $q\_\\theta$：预训练的 Transformer，参数固定；对上下文的"拟合"发生在前向传播里

## 特点与局限

| 方面 | 说明                                                                                                                                   |
| -- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 优点 | 小模型、零训练；自然支持协变量；有分布输出                                                                                                                |
| 局限 | 上下文长度受限（行数）；特征工程决定上限；对复杂动态不如专用时序模型                                                                                                   |
| 建议 | 与 [LightGBM 全局预测](1257_ML_Tasks_TimeSeries_ML_LightGBM.md) 和 [Chronos-Bolt](1495_ML_Tasks_TimeSeries_Foundation_ChronosBolt.md) 同台比较 |

## Reference

  - Hoo et al., *From Tables to Time Series: Repurposing TabPFN for
    Forecasting (TabPFN-TS)*, 2025
  - Hollmann et al., *TabPFN: A Transformer That Solves Small Tabular
    Classification Problems in a Second*, ICLR 2023
  - Hollmann et al., *Accurate predictions on small data with a tabular
    foundation model*, Nature, 2025
