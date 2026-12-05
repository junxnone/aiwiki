-----

| Title     | ML Tasks TimeSeries Spatiotemporal TSQABenchmark       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:21:19Z`                                 |
| Updated @ | `2026-12-05T05:21:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1586) |

-----

# 时序问答基准

评估大模型的**时序理解与推理**，需要**专门的基准**：问题是自然语言，输入含时间序列，答案可以是选项、数值或文本。基准要覆盖**感知、模式识别、推理、预测**等层次，并避免**训练数据污染**。该领域仍在快速演化，以下按**设计维度**梳理，并给出**构建与使用基准**时的要点。任务背景见
[时序问答与推理](1508_ML_Tasks_TimeSeries_Foundation_TimeSeriesQA.md)。

## 基准的设计维度

| 维度   | 取值                                   | 说明             |
| ---- | ------------------------------------ | -------------- |
| 能力层次 | 感知（读数）→ 模式（趋势/周期/突变）→ 推理（因果/比较）→ 预测  | 难度递增，单一总分会掩盖差异 |
| 输入形式 | 文本化数值、图像（折线图）、嵌入                     | 不同模态的模型不可直接比较  |
| 答案形式 | 选择题、数值题、开放文本                         | 影响评分方式         |
| 数据来源 | **合成序列**（可控、有精确标签）vs **真实序列** + 专家标注 | 合成便于诊断，真实更贴近应用 |
| 领域   | 通用、金融、医疗、气象、工业                       | 领域知识要求不同       |

## 评分

选择题用准确率；数值题要定义**容差**；开放文本可用**规则匹配或 LLM 评审**（需验证评审一致性）：

$$ \\mathrm{Acc}=\\frac1N\\sum\_i\\mathbb{1}\[\\hat a\_i=a\_i\],\\qquad
\\mathrm{Acc}\_{\\text{num}}(\\epsilon)=\\frac1N\\sum\_i\\mathbb{1}\\Bigl\[\\frac{|\\hat
v\_i-v\_i|}{\\max(|v\_i|,\\delta)}\\le\\epsilon\\Bigr\] $$

其中：

  - $\\hat a\_i,a\_i$：模型答案与标准答案；$\\hat v\_i,v\_i$：数值预测与真值
  - $\\epsilon$：相对容差（如 5%）；$\\delta$：防止真值接近 0 时分母过小的下限
  - 需同时报告**随机/多数类基线**与**非 LLM 的程序化基线**（直接算统计量），否则无法判断难度

## 构建与使用要点

1.  **合成数据的可控性**：用程序生成含已知趋势/周期/突变位置的序列，自动产生**精确标签**，便于定位模型弱点；但需要补充**真实数据**避免过拟合合成分布。
2.  **污染**：真实公开序列可能已被训练；使用**新近数据或私有数据**，见
    [污染与评估泄漏](1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination.md)。
3.  **提示敏感性**：数值文本化方式（精度、分隔符）会改变成绩，要固定并报告，见
    [提示设计与数值文本化](1509_ML_Tasks_TimeSeries_Foundation_PromptDesign.md)。
4.  **按能力层次报告**，而不是单一总分；至少区分感知/模式/推理。
5.  **与专用模型对比**：问答里的"预测"类题，应与
    [基础模型](0608_ML_Tasks_TimeSeries_Foundation.md) 或统计基线对照，见
    [零样本评估与基准](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)。

## 已有工作（部分）

| 基准              | 特点（概述，具体以论文为准）                                                                         |
| --------------- | -------------------------------------------------------------------------------------- |
| TimeSeriesExam  | 面向 LLM 的时序理解"考试"，覆盖多类概念，含合成题                                                           |
| Time-MQA / TSQA | 多任务问答数据集，涵盖预测、异常检测、分类等任务                                                               |
| Time-MMD        | 多模态（文本 + 时序）预测数据集，见 [文本与时序融合](1583_ML_Tasks_TimeSeries_Spatiotemporal_TextTSFusion.md) |

## Reference

  - Cai et al., *TimeSeriesExam: A Time Series Understanding Exam*, 2024
  - Kong et al., *Time-MQA: Time Series Multi-Task Question Answering
    with Context Enhancement*, 2025
  - Merrill et al., *Language Models Still Struggle to Zero-shot Reason
    about Time Series*, EMNLP Findings 2024
