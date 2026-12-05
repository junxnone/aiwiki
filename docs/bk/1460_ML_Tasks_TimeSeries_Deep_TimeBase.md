-----

| Title     | ML Tasks TimeSeries Deep TimeBase                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:45:48Z`                                 |
| Updated @ | `2026-12-05T04:45:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1460) |

-----

# TimeBase 极简基线

**TimeBase**
沿着"越简单越好"的路线继续走：认为长序列存在大量**冗余**，只需提取少量**基底（basis）**成分，再由基底的线性组合表示窗口与预测，从而把参数量压到几百量级、推理极快。它服务于**边缘设备与超低算力**场景，同时作为"复杂度必要性"的极端对照基线。相关思路见
[FITS](1456_ML_Tasks_TimeSeries_Deep_FITS.md) 与
[SparseTSF](1457_ML_Tasks_TimeSeries_Deep_SparseTSF.md)。

## 核心想法

把窗口 $x\\in\\mathbb{R}^{L}$ 与预测 $y\\in\\mathbb{R}^{H}$ 分别投影到一组低维基底：

$$ z=B\_{\\text{in}},x,\\qquad \\hat y=B\_{\\text{out}}^{\\top},(W
z),\\qquad z\\in\\mathbb{R}^{r},\\ r\\ll L $$

其中：

  - $B\_{\\text{in}}\\in\\mathbb{R}^{r\\times L}$：把输入压到 $r$ 维的基底提取矩阵；$r$
    为基底个数
  - $W\\in\\mathbb{R}^{r\\times
    r}$：在基底空间中的线性预测；$B\_{\\text{out}}\\in\\mathbb{R}^{r\\times
    H}$：把基底系数还原为预测
  - 所有通道共享这些矩阵，参数量与变量数无关；以上为概念性写法，具体结构与分段方式以论文为准

## 设计取舍

| 设计   | 目的                                                                                           |
| ---- | -------------------------------------------------------------------------------------------- |
| 低秩基底 | 过滤噪声与冗余，减少过拟合                                                                                |
| 通道共享 | 极少参数、可泛化到新变量                                                                                 |
| 线性结构 | 推理 FLOPs 与内存极小，便于量化与部署，见 [OpenVINO 部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md) |

## 如何评估

1.  与 [RLinear 与
    NLinear](1459_ML_Tasks_TimeSeries_Deep_RLinearNLinear.md)、[季节朴素](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)
    对比；若差距不显著，应选更简单者。
2.  报告**参数量、FLOPs、延迟**，而不仅是 MSE，见
    [成本与能耗核算](1615_ML_Tasks_TimeSeries_Engineering_CostEnergy.md)。
3.  在强非线性、强事件驱动数据上，极简线性模型存在上限，需要用 [Transformer
    预测的失败案例](1471_ML_Tasks_TimeSeries_Deep_TransformerFailure.md)
    的思路反向检查。

## Reference

  - Huang et al., *TimeBase: The Power of Minimalism in Efficient
    Long-term Time Series Forecasting*, ICML 2025
  - Zeng et al., *Are Transformers Effective for Time Series
    Forecasting?*, AAAI 2023
