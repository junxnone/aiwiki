-----

| Title     | ML Tasks TimeSeries Deep RetrievalAugmented            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:40Z`                                 |
| Updated @ | `2026-12-05T04:42:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1443) |

-----

# 检索增强时序预测

把大语言模型里的
**RAG（检索增强生成）**思路搬到时序：预测前先从**历史库或外部库**里检索与当前窗口**相似的片段**，把它们及其"后续走势"作为额外输入，帮助模型预测。动机是时序里有大量**重复出现的模式**（节假日、故障前兆、市场行情），参数化模型难以全部记住，而检索可以"按需调取"。

## 基本流程

``` mermaid
flowchart LR
    Q["当前窗口 query"] --> R["检索器 相似度搜索"]
    DB["历史片段库 窗口 + 后续值"] --> R
    R --> K["Top-k 相似片段 及其未来"]
    Q --> M["预测模型"]
    K --> M
    M --> Y["预测"]
```

图中：查询窗口先到片段库里按相似度取
Top-k，取回的不只是相似窗口，还有它们**之后的真实走势**；预测模型同时看到当前窗口与检索结果。结论：检索把"历史上类似情形后来怎样"显式地交给模型。

## 检索与融合

相似度可以用原始空间距离、DTW，或学习得到的嵌入余弦相似度：

$$ \\mathrm{sim}(q,s\_i)=\\frac{\\langle
g(q),g(s\_i)\\rangle}{|g(q)|,|g(s\_i)|},\\qquad \\hat y = f\\bigl(q,\\
{(s\_i,,y\_i)}\_{i\\in\\mathrm{Top}\\text{-}k}\\bigr) $$

其中：

  - $q$：当前输入窗口；$s\_i$：库中第 $i$ 个历史窗口；$y\_i$：$s\_i$ 之后的真实值
  - $g(\\cdot)$：编码器；$k$：检索条数，常取 5 到 20
  - $f$：融合模块，可以是对检索未来的加权平均（kNN 式）、交叉注意力，或把检索结果作为提示输入基础模型

## 代表工作与适用

| 方向        | 说明                                                                                               |
| --------- | ------------------------------------------------------------------------------------------------ |
| RAFT 等    | 在预测模型中加入检索模块，对 LTSF 基准有提升                                                                        |
| 基础模型 + 检索 | 为零样本模型提供领域内的相似样例（类似上下文学习，见 [上下文学习与时序](1510_ML_Tasks_TimeSeries_Foundation_InContextLearning.md)） |
| 经典对应      | analog forecasting（类比预测）、[kNN 与 DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md) 回归                      |

注意：检索库必须**只包含预测起点之前的数据**，否则会造成
[数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；周期性强且历史充足时收益最大，分布突变时收益有限。

## Reference

  - Han et al., *Retrieval Augmented Time Series Forecasting (RAFT)*,
    2025
  - Lewis et al., *Retrieval-Augmented Generation for
    Knowledge-Intensive NLP Tasks*, NeurIPS 2020
  - Lorenz, *Atmospheric predictability as revealed by naturally
    occurring analogues*, J. Atmos. Sci., 1969
