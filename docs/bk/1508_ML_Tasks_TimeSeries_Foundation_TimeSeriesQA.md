-----

| Title     | ML Tasks TimeSeries Foundation TimeSeriesQA            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:58:16Z`                                 |
| Updated @ | `2026-12-05T04:58:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1508) |

-----

# 时序问答与推理

**时序问答**让用户用自然语言提问关于时间序列的问题，模型给出答案：**"过去一周负载最高在哪天？""这段心电是否异常？""如果促销结束，销量会怎样？"**。它涉及**数值感知、模式识别与推理**，是把
LLM 接入时序分析的主要入口。目前多模态 LLM 在这类任务上**表现仍较弱**：数值理解不稳定，复杂推理容易出错。

## 任务分类

| 类型     | 示例             | 难点                                                                        |
| ------ | -------------- | ------------------------------------------------------------------------- |
| 感知/检索  | 最大值、趋势方向、某时刻数值 | 长序列的数值读取                                                                  |
| 模式识别   | 是否有周期、是否有突变    | 需要理解形状                                                                    |
| 比较     | 两条序列哪个更平稳      | 多序列对齐                                                                     |
| 推理     | 因果原因、趋势外推      | 需要领域知识                                                                    |
| 预测/反事实 | 未来走势、假设情景      | 与 [条件生成](1486_ML_Tasks_TimeSeries_Generative_ConditionalGeneration.md) 相关 |

## 输入表示

$$ \\text{prompt}=\\bigl\[,\\text{问题};\\
\\text{序列的文本化/图像化/嵌入表示},\\bigr\] $$

其中：

  - **文本化**：把数值写进提示（简单，但长序列 token 消耗大），见
    [提示设计与数值文本化](1509_ML_Tasks_TimeSeries_Foundation_PromptDesign.md)
  - **图像化**：把序列绘成图交给视觉语言模型，见
    [时序图像化](1481_ML_Tasks_TimeSeries_Generative_ImagingGAFRP.md)
  - **嵌入输入**：用时序编码器产生嵌入作为"软 token"，对齐到 LLM，见
    [TimeCMA](1507_ML_Tasks_TimeSeries_Foundation_TimeCMA.md)

## 评测基准

时序问答基准仍在快速发展，常见思路是由模板自动生成问题 + 部分人工标注，覆盖感知、模式、推理三个层次，详见
[时序问答基准](1586_ML_Tasks_TimeSeries_Spatiotemporal_TSQABenchmark.md)。评测应注意：

1.  答案类型（数值、选择、开放式）不同，评分方式要匹配；
2.  数值答案容忍度设定要明确；
3.  预训练污染可能影响结果，见
    [污染与评估泄漏](1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination.md)。

## 现状与建议

  - 通用 LLM 直接读长数值序列**不可靠**；更稳妥的做法是 **LLM
    作为规划器，调用确定性工具**（统计函数、预测模型）完成计算，见
    [LLM Agent 预测](1511_ML_Tasks_TimeSeries_Foundation_LLMAgent.md)。
  - 输出需要**可核验**：给出使用的窗口、统计方法与图表，而不仅是结论。

## Reference

  - Kong et al., *Time-MQA: Time Series Multi-Task Question Answering
    with Context Enhancement*, 2025
  - Merrill et al., *Language Models Still Struggle to Zero-shot Reason
    about Time Series*, EMNLP Findings 2024
  - Cai et al., *TimeSeriesExam: A Time Series Understanding Exam*, 2024
