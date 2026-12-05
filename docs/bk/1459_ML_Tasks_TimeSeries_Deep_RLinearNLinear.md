-----

| Title     | ML Tasks TimeSeries Deep RLinearNLinear                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:45:42Z`                                 |
| Updated @ | `2026-12-05T04:45:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1459) |

-----

# RLinear 与 NLinear

两者都是**一层线性映射 +
一个简单的分布漂移处理**，却在长期预测基准上击败了大量复杂模型，是评估"复杂结构是否真有必要"的最小基线。**NLinear**
来自 DLinear 论文：减去窗口最后一个值再线性预测、最后加回去；**RLinear** 是线性层加 **RevIN** 实例归一化。

## 做法

$$ \\text{NLinear: }\\ \\hat y=W,(x-x\_L)+x\_L,\\qquad \\text{RLinear:
}\\ \\hat y=\\sigma\_x\\odot
W\\Bigl(\\frac{x-\\mu\_x}{\\sigma\_x}\\Bigr)+\\mu\_x $$

其中：

  - $x\\in\\mathbb{R}^{L}$：单变量输入窗口；$x\_L$：窗口最后一个点（NLinear 用它作为"锚点"）
  - $W\\in\\mathbb{R}^{H\\times L}$：线性权重，所有通道共享（通道独立）
  - $\\mu\_x,\\sigma\_x$：窗口内均值与标准差（RLinear 的 RevIN，实际还有可学习仿射参数）
  - 减去锚点/均值再加回，解决了**窗口间的水平漂移**，让线性层只需学习"形状"

## 对比

| 模型      | 归一化   | 分解      | 特点                                                             |
| ------- | ----- | ------- | -------------------------------------------------------------- |
| Linear  | 无     | 无       | 受水平漂移影响                                                        |
| NLinear | 减最后值  | 无       | 处理水平偏移，简单有效                                                    |
| RLinear | RevIN | 无       | 同时处理水平与尺度漂移，见 [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)  |
| DLinear | 无     | 趋势 + 季节 | 对强趋势序列有效，见 [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md) |

## 为什么重要

  - 它们说明**很多榜单收益来自归一化和长回看窗口**，而不是复杂的注意力结构，见 [MLP 与 Transformer
    之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)。
  - 实践中应先跑 NLinear/RLinear 与
    [季节朴素](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)，新模型要显著超越它们才有意义，见
    [显著性检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。
  - 局限：线性模型难以表达复杂非线性与变量间交互；更轻的变体见
    [FITS](1456_ML_Tasks_TimeSeries_Deep_FITS.md) 与
    [TimeBase](1460_ML_Tasks_TimeSeries_Deep_TimeBase.md)。

## Reference

  - Zeng et al., *Are Transformers Effective for Time Series
    Forecasting?*, AAAI 2023（NLinear、DLinear）
  - Li et al., *Revisiting Long-term Time Series Forecasting: An
    Investigation on Linear Mapping*, 2023（RLinear）
  - Kim et al., *Reversible Instance Normalization for Accurate
    Time-Series Forecasting against Distribution Shift*, ICLR 2022
