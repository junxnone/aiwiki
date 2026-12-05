-----

| Title     | ML Tasks TimeSeries Foundation TimeCMA                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:58:10Z`                                 |
| Updated @ | `2026-12-05T04:58:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1507) |

-----

# 文本与时序对齐 TimeCMA

大语言模型有强大的语义表示，时序数值本身缺少语义。**文本与时序对齐**的思路是：把时序用**提示词**描述（如"数据集、频率、起止时间、统计量"），让
LLM
产生**文本嵌入**，再与时序编码器的嵌入**对齐**，使时序表示带上语义与领域知识。**TimeCMA**（Cross-Modality
Alignment）是代表工作：用 LLM 的**最后一个 token** 嵌入作为"提示摘要"，通过**跨模态注意力**与时序分支对齐。

## 做法

``` mermaid
flowchart LR
    X["时序窗口"] --> TE["时序编码器 Transformer"]
    X --> P["构造提示词 含统计量"]
    P --> LLM["冻结 LLM"]
    LLM --> LT["最后一个 token 嵌入"]
    TE --> CA["跨模态注意力 对齐"]
    LT --> CA
    CA --> D["解码器"] --> Y["预测"]
```

图中：同一窗口走两条路——时序编码器得到时序嵌入；同时把数值写成提示词喂给冻结的 LLM，取最后一个 token
的嵌入作为文本侧表示；二者经跨模态注意力对齐，由解码器输出预测。结论：LLM
只提供语义"摘要"，主要预测仍由小型时序模型完成。

## 对齐公式

跨模态注意力把时序嵌入作为 query，文本嵌入作为 key/value：

$$
H=\\mathrm{softmax}\!\\Bigl(\\frac{(E\_{\\text{ts}}W\_Q)(E\_{\\text{txt}}W\_K)^{\\top}}{\\sqrt
d}\\Bigr)E\_{\\text{txt}}W\_V+E\_{\\text{ts}} $$

其中：

  - $E\_{\\text{ts}}$：时序分支的嵌入（每个变量/patch 一行）；$E\_{\\text{txt}}$：LLM
    对提示词的嵌入
  - $W\_Q,W\_K,W\_V$：投影矩阵；$d$：维度；残差 $+E\_{\\text{ts}}$ 保留原时序信息
  - 为降低成本，常**预先计算并缓存**文本嵌入，训练时 LLM 不参与反传

## 评价与争议

| 点    | 说明                                                                                                   |
| ---- | ---------------------------------------------------------------------------------------------------- |
| 收益来源 | 提示中的**统计量与元信息**可能是增益主因，而非 LLM 的"理解"                                                                  |
| 成本   | 即便缓存，也增加了额外组件；需要与小模型直接比较                                                                             |
| 争议   | 研究显示去掉 LLM 常常不损失精度，见 [LLM 对时序预测有用吗](0661_ML_Tasks_TimeSeries_Foundation_LLMUseful.md)                |
| 适用   | 真正有**外部文本**（新闻、事件描述、领域元数据）时更有意义，见 [文本与时序融合](1583_ML_Tasks_TimeSeries_Spatiotemporal_TextTSFusion.md) |

相关：[Time-LLM](0651_ML_Tasks_TimeSeries_Foundation_TimeLLM.md)、[提示设计与数值文本化](1509_ML_Tasks_TimeSeries_Foundation_PromptDesign.md)。

## Reference

  - Liu et al., *TimeCMA: Towards LLM-Empowered Multivariate Time Series
    Forecasting via Cross-Modality Alignment*, AAAI 2025
  - Jin et al., *Time-LLM: Time Series Forecasting by Reprogramming
    Large Language Models*, ICLR 2024
  - Tan et al., *Are Language Models Actually Useful for Time Series
    Forecasting?*, NeurIPS 2024
