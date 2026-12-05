-----

| Title     | ML Tasks TimeSeries Deep SparseTSF                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:45:30Z`                                 |
| Updated @ | `2026-12-05T04:45:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1457) |

-----

# SparseTSF

**SparseTSF** 把长期预测的参数量压到约 **1 千**量级：利用时序的**周期性**，先把序列按周期 $w$ **下采样**成
$w$ 条短子序列，再用**一个共享的线性层**在子序列上做预测，最后还原。核心思想叫**跨周期稀疏预测（Cross-Period Sparse
Forecasting）**：把"预测长序列"变成"预测周期之间的趋势"，显著降低了问题复杂度。

## 做法

设周期为 $w$（如小时数据取 24），回看 $L=m w$，预测 $H=n w$：

1.  把输入重排为 $w\\times m$ 矩阵：每一行是同一相位（如每天同一小时）的 $m$ 个点；
2.  对每一行用**同一个**线性层 $\\mathbb{R}^{m}\\to\\mathbb{R}^{n}$ 预测未来 $n$ 个点；
3.  重排回长度 $H$ 的序列。

$$ \\hat{Y}*{j,:}=W,X*{j,:}\\ \\ (j=1,\\dots,w),\\qquad
W\\in\\mathbb{R}^{n\\times m} $$

其中：

  - $X\_{j,:}$：第 $j$ 个相位的子序列（长度 $m$）；$\\hat Y\_{j,:}$：该相位的未来预测（长度 $n$）
  - $W$：所有相位共享的线性权重，参数量仅 $m\\times n$，与通道数、周期 $w$ 无关
  - 实际实现还包含滑动平均去趋势和一个小的 1D 卷积稀疏滤波，用于提取周期内的局部结构

## 对比

| 模型        | 参数量级   | 依赖                                                   |
| --------- | ------ | ---------------------------------------------------- |
| PatchTST  | $10^6$ | 注意力                                                  |
| DLinear   | $10^5$ | 趋势分解                                                 |
| FITS      | $10^4$ | 频域低通，见 [FITS](1456_ML_Tasks_TimeSeries_Deep_FITS.md) |
| SparseTSF | $10^3$ | **已知周期**                                             |

## 局限

  - 依赖**稳定且已知的周期**（需先做
    [周期检测](1391_ML_Tasks_TimeSeries_Data_PeriodDetection.md)）；周期漂移、多周期叠加时效果下降。
  - 对弱周期或事件驱动数据，轻量不等于更好；先用
    [基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md) 检查。
  - 参数共享使它非常适合
    [边缘与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)。

## Reference

  - Lin et al., *SparseTSF: Modeling Long-term Time Series Forecasting
    with 1k Parameters*, ICML 2024
  - Zeng et al., *Are Transformers Effective for Time Series
    Forecasting?*, AAAI 2023
