-----

| Title     | ML Tasks TimeSeries Spatiotemporal TextTSFusion        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:21:02Z`                                 |
| Updated @ | `2026-12-05T05:21:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1583) |

-----

# 文本与时序融合

很多预测任务**除了数值，还有文本信息**：新闻与财报影响股价，公告与天气描述影响用电，产品描述与评论影响销量，临床笔记补充生理信号。**文本与时序融合**把这些**非结构化文本**转成可用特征，与时序一起建模。这与
[TimeCMA](1507_ML_Tasks_TimeSeries_Foundation_TimeCMA.md)
把"提示词"用于对齐不同；这里关注的是**真实的外部文本**作为**信息来源**。

## 融合方式

| 融合层次      | 做法                                                                                         | 优缺点             |
| --------- | ------------------------------------------------------------------------------------------ | --------------- |
| 早期融合（特征级） | 文本经编码器得到嵌入/情感分数，**拼接**为协变量                                                                 | 简单；文本与时序时间对齐是关键 |
| 中期融合      | 在模型中间层用**交叉注意力**让时序查询文本                                                                    | 表达力强；需要成对数据与训练  |
| 晚期融合      | 分别预测，再**加权/堆叠**                                                                            | 鲁棒，可独立迭代        |
| LLM 作为推理器 | 把时序摘要 + 文本放进提示让 LLM 判断，见 [提示设计与数值文本化](1509_ML_Tasks_TimeSeries_Foundation_PromptDesign.md) | 灵活；成本高，数值能力弱    |

## 对齐与建模

文本事件到达**不规则**，要映射到时序的时间轴。常见做法：为每个时间步聚合"该步之前的文本"的嵌入，并按**时间衰减**加权：

$$ e\_t=\\sum\_{j:\\ s\_j\\le t}\\gamma^{(t-s\_j)}\\
\\mathrm{Enc}(d\_j)\\Big/\\sum\_{j:\\ s\_j\\le
t}\\gamma^{(t-s\_j)},\\qquad \\hat y\_{t+h}=f\\bigl(x\_{t-L+1:t},\\
e\_t\\bigr) $$

其中：

  - $d\_j$：第 $j$ 条文本，发布时间 $s\_j$；$\\mathrm{Enc}$：文本编码器（句向量模型、金融/领域 BERT）
  - $\\gamma\\in(0,1)$：衰减因子，越旧的文本权重越小；**只使用 $s\_j\\le t$ 的文本**，避免前视泄漏
  - $e\_t$：时刻 $t$ 的文本摘要嵌入；$f$：把时序窗口与文本嵌入联合处理的预测器

## 应用

| 领域 | 文本           | 目标                                                                       |
| -- | ------------ | ------------------------------------------------------------------------ |
| 金融 | 新闻、研报、社交媒体情绪 | 波动率、收益、事件冲击，见 [金融基础模型](1505_ML_Tasks_TimeSeries_Foundation_FinanceFM.md) |
| 能源 | 天气预报文字、停电公告  | 负荷、新能源出力，见 [电力与能源基础模型](1502_ML_Tasks_TimeSeries_Foundation_EnergyFM.md)  |
| 医疗 | 临床笔记、诊断报告    | 病情恶化、再入院，见 [医疗信号基础模型](1504_ML_Tasks_TimeSeries_Foundation_MedicalFM.md)  |
| 零售 | 商品描述、评论      | 新品冷启动销量预测                                                                |

## 注意事项

1.  **时间泄漏**：文本**发布时间**必须早于预测起点；事后撰写的报告/修订版新闻会泄漏未来，是最常见的错误，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
2.  **增益要用消融证明**：去掉文本分支看精度是否下降；很多"多模态"收益来自时序本身，见 [LLM
    对时序预测有用吗](0661_ML_Tasks_TimeSeries_Foundation_LLMUseful.md)。
3.  **覆盖率问题**：大量时间点没有文本，模型要能处理"无文本"；文本稀疏时增益有限。
4.  **对齐与延迟**：文本从发生到发布存在延迟，应按**可获得时间**建模。
5.  基准与问答任务见
    [时序问答基准](1586_ML_Tasks_TimeSeries_Spatiotemporal_TSQABenchmark.md)。

## Reference

  - Liu et al., *Time-MMD: Multi-Domain Multimodal Dataset for Time
    Series Analysis*, NeurIPS Datasets and Benchmarks 2024
  - Xu & Cohen, *Stock Movement Prediction from Tweets and Historical
    Prices*, ACL 2018
  - Wang et al., *ChatTime: A Unified Multimodal Time Series Foundation
    Model Bridging Numerical and Textual Data*, AAAI 2025
