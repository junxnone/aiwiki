-----

| Title     | ML Tasks TimeSeries Deep FITS                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:45:24Z`                                 |
| Updated @ | `2026-12-05T04:45:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1456) |

-----

# FITS 频域低参数模型

**FITS（Frequency Interpolation Time Series）**用不到 **1 万个参数**完成长期预测：先对输入做
FFT，**丢掉高频**，在频域用一个**复数线性层**把低频谱"插值"延长到覆盖预测窗口，再逆变换回时域。它的论点是：时序信息主要在低频，没必要用百万参数的网络。与
[DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)、[FreTS](0673_ML_Tasks_TimeSeries_Deep_FreTS.md)
同属轻量路线。

## 流程

``` mermaid
flowchart LR
    X["输入 L 点"] --> R["RevIN 归一化"] --> F["rFFT"]
    F --> LP["低通 保留前 K 个频率"]
    LP --> C["复数线性层 插值到更长谱"]
    C --> I["irFFT"] --> Y["输出 L+H 点 取后 H 点"]
```

图中：输入先归一化并做实数 FFT，低通后只保留前 $K$
个复频率；复数线性层把短频谱映射到长度更长的频谱，对应更长的时域序列；逆变换后截取预测部分。结论：频谱长度的"插值"等价于时域的"外推"。

## 公式

复数线性层把低频谱映射到更长的频谱：

$$
\\mathbf{X}*{\\text{out}}=\\mathbf{W},\\mathbf{X}*{\\text{low}},\\qquad
\\mathbf{W}\\in\\mathbb{C}^{K\_{\\text{out}}\\times
K\_{\\text{in}}},\\qquad K\_{\\text{out}}=\\Bigl\\lfloor
K\_{\\text{in}}\\cdot\\tfrac{L+H}{L}\\Bigr\\rfloor $$

其中：

  - $\\mathbf{X}*{\\text{low}}$：输入的前 $K*{\\text{in}}$
    个频率（复数）；$L$：回看长度，$H$：预测长度
  - $\\mathbf{W}$：复数权重（实部与虚部各一份参数），实现幅度缩放与相位旋转
  - 截止频率 $K\_{\\text{in}}$ 常按"谐波数"选择（例如覆盖日、周周期），它决定参数量和平滑程度

## 特点

| 方面  | 说明                                                                                                                 |
| --- | ------------------------------------------------------------------------------------------------------------------ |
| 参数量 | 约 $10^3$ 到 $10^4$，可跑在微控制器上                                                                                         |
| 性能  | 在 ETT、Electricity 等基准上与大模型相当                                                                                       |
| 局限  | 低通会丢掉突变与尖峰；对强非平稳序列不如带局部建模的模型                                                                                       |
| 相关  | 更极致的 [SparseTSF](1457_ML_Tasks_TimeSeries_Deep_SparseTSF.md)、[TimeBase](1460_ML_Tasks_TimeSeries_Deep_TimeBase.md) |

## Reference

  - Xu, Zeng & Xu, *FITS: Modeling Time Series with 10k Parameters*,
    ICLR 2024
  - Yi et al., *FreTS: Frequency-domain MLPs are More Effective Learners
    in Time Series Forecasting*, NeurIPS 2023
