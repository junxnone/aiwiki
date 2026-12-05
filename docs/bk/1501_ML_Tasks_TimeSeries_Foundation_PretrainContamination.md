-----

| Title     | ML Tasks TimeSeries Foundation PretrainContamination   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:57:33Z`                                 |
| Updated @ | `2026-12-05T04:57:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1501) |

-----

# 污染与评估泄漏

基础模型的**零样本**成绩只有在**预训练数据不包含测试集**时才有意义。时序领域的污染比文本更隐蔽：公开数据集被反复转载（ETT、Electricity、Weather、M4），**同一条序列可能以不同名字、不同切分出现在预训练语料里**；而且时序有**时间重叠**——预训练里的"未来"可能恰好是评测里的"测试期"。本文给出污染类型与检查方法，与
[评估数据污染检查](1402_ML_Tasks_TimeSeries_Eval_Contamination.md) 配套阅读。

## 污染类型

| 类型     | 说明                  | 例子                          |
| ------ | ------------------- | --------------------------- |
| 数据集级重叠 | 评测数据集本身在预训练集中       | 把 ETT、Weather 同时放入预训练与评测    |
| 序列级重叠  | 不同数据集的序列是同一来源的副本或聚合 | 同一电网数据的不同整理版本               |
| 时间重叠   | 预训练覆盖了评测的**测试期**    | 用到 2023 年的数据预训练，却在 2022 年测试 |
| 派生重叠   | 重采样/聚合/平滑后的版本       | 小时数据与其日聚合同时出现               |
| 合成数据泄漏 | 合成先验被按评测集特点调参       | 针对基准的季节参数分布                 |

## 检测方法

$$ \\mathrm{ov}(a,b)=\\max\_{\\text{shift }s}\\
\\mathrm{corr}\\bigl(\\tilde a\_{\[i:i+L\]},\\ \\tilde
b\_{\[j+s:j+s+L\]}\\bigr)\\ \\ge\\ \\rho $$

其中：

  - $a,b$：预训练序列与评测序列；$\\tilde{\\cdot}$：标准化（去均值、除标准差）后的窗口；$L$：窗口长度
  - $s$：允许的偏移（对齐不同切分起点）；$\\mathrm{corr}$：皮尔逊相关
  - $\\rho$：阈值（如 0.99）；超过则视为疑似重复，需要人工核对。大规模时用哈希或
    [DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)/嵌入近邻加速

## 缓解与规范

1.  **按时间切**：评测的测试期必须**晚于预训练数据的截止时间**；报告模型的数据截止日期。
2.  **留出数据集**：为零样本评测显式排除这些数据集（GIFT-Eval 区分了训练泄漏的数据，见
    [GIFT-Eval](1347_ML_Tasks_TimeSeries_Foundation_GIFTEval.md)）。
3.  **报告污染程度**：给出模型在"干净子集"上的结果，而非只给总榜。
4.  **使用私有或新数据**做最终验证，见
    [零样本评估与基准](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)。
5.  评估污染的更广泛问题见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)，语料构成见
    [LOTSA](1496_ML_Tasks_TimeSeries_Foundation_LOTSA.md)。

## Reference

  - Aksu et al., *GIFT-Eval: A Benchmark For General Time Series
    Forecasting Model Evaluation*, 2024
  - Golchin & Surdeanu, *Time Travel in LLMs: Tracing Data Contamination
    in Large Language Models*, ICLR 2024
  - Ansari et al., *Chronos: Learning the Language of Time Series*, TMLR
    2024（对训练/评测数据的区分）
