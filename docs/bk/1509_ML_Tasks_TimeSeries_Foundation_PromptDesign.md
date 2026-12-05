-----

| Title     | ML Tasks TimeSeries Foundation PromptDesign            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:58:22Z`                                 |
| Updated @ | `2026-12-05T04:58:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1509) |

-----

# 提示设计与数值文本化

让 LLM
直接处理时间序列，第一步是**把数值写成文本**。不同的**文本化方式**会明显影响效果与成本：数字的分词方式、小数位数、分隔符、缩放，都会改变模型"看到"的序列。**LLMTime**
给出一套被广泛引用的做法：对数值做缩放、固定小数位、按位拆分，让 LLM 把数字当作**逐位 token** 自回归预测。

## 数值文本化要点

| 要点    | 做法                             | 原因                                    |
| ----- | ------------------------------ | ------------------------------------- |
| 缩放    | 按分位数缩放到较小范围，如使 99% 的值落在 0 到 10 | 控制位数，减少 token                         |
| 固定小数位 | 如保留 2 位，去掉小数点                  | 避免小数点与位数不一致                           |
| 逐位分词  | 在数字之间加空格，使每位成为独立 token         | 防止分词器把多位数字并成不一致的 token（如 GPT-3 系列分词器） |
| 分隔符   | 时间步之间用逗号等固定分隔符                 | 让模型区分步与步                              |
| 上下文长度 | 长序列要截断或降采样                     | token 数与成本线性增长                        |

## 概率预测

LLM 输出的是 token 分布；对逐位 token 的概率相乘即可得到数值的分布，或直接采样多条未来序列得到经验分位数：

$$ p(y\_{t+1}=d\_1d\_2\\cdots d\_k)=\\prod\_{j=1}^{k}p\\bigl(d\_j\\mid
d\_{\<j},\\ \\text{历史文本}\\bigr) $$

其中：

  - $d\_1,\\dots,d\_k$：该数值的各位数字 token；$p(d\_j\\mid\\cdot)$：LLM 在前面所有
    token 条件下的 token 概率
  - 多次采样、取分位数，即可得到预测区间；这条路径把 LLM 当作**通用序列模型**使用

## 提示模板组成

1.  **背景描述**：数据集、变量含义、采样频率、单位；
2.  **统计摘要**：最大/最小/均值/趋势，见
    [TimeCMA](1507_ML_Tasks_TimeSeries_Foundation_TimeCMA.md)；
3.  **历史序列**（文本化）；
4.  **任务指令**：预测未来 $H$ 步，输出格式严格限定，便于解析。

## 注意

  - 文本化预测**成本高、速度慢**，且在多数基准上不如专用小模型，见 [LLM
    对时序预测有用吗](0661_ML_Tasks_TimeSeries_Foundation_LLMUseful.md)。
  - 作为**少样本零训练**方案或配合解释生成仍有价值；通用提示技巧见 [Prompt
    基础](1063_LM_Prompt_Basics.md)、[结构化输出](1068_LM_Prompt_StructuredOutput.md)。
  - 与上下文示例结合见
    [上下文学习与时序](1510_ML_Tasks_TimeSeries_Foundation_InContextLearning.md)；分词相关见
    [Tokenizer](0822_LM_Train_Tokenizer.md)。

## Reference

  - Gruver et al., *Large Language Models Are Zero-Shot Time Series
    Forecasters (LLMTime)*, NeurIPS 2023
  - Jin et al., *Time-LLM*, ICLR 2024
  - Xue & Salim, *PromptCast: A New Prompt-based Learning Paradigm for
    Time Series Forecasting*, IEEE TKDE, 2023
