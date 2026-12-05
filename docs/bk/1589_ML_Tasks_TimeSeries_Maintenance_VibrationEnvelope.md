-----

| Title     | ML Tasks TimeSeries Maintenance VibrationEnvelope      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:23:54Z`                                 |
| Updated @ | `2026-12-05T05:23:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1589) |

-----

# 振动分析 包络谱

旋转机械（轴承、齿轮）的故障会在振动信号里留下**周期性冲击**：滚动体划过轴承表面缺陷时产生一次冲击。这些冲击通常**微弱、淹没在强背景噪声与低频成分里**，且以**共振频带**被"调制"。**包络谱分析（Envelope
analysis / 解调）**通过**带通滤波 → 包络提取 → FFT**，从中找出**故障特征频率**，是**轴承故障诊断**的经典方法。

## 步骤

``` mermaid
flowchart LR
    X["原始振动信号"] --> BP["带通滤波 选共振频带"]
    BP --> H["希尔伯特变换 求包络"]
    H --> F["FFT 包络谱"]
    F --> P["对照故障特征频率 BPFO BPFI BSF FTF"]
```

图中：先在冲击激发的共振频带做带通滤波，用希尔伯特变换取包络（去掉高频载波，保留冲击的重复节奏），再对包络做
FFT，在包络谱里寻找与轴承几何和转速对应的故障特征频率。结论：故障信息在**包络谱的低频段**，而不是原始谱里。

## 公式

解析信号与包络，以及包络谱：

$$ z(t)=x\_{\\text{bp}}(t)+j,\\mathcal{H}{x\_{\\text{bp}}(t)},\\qquad
e(t)=|z(t)|=\\sqrt{x\_{\\text{bp}}^2+\\mathcal{H}{x\_{\\text{bp}}}^2},\\qquad
E(f)=\\bigl|\\mathrm{FFT}{e(t)-\\bar e}\\bigr| $$

其中：

  - $x\_{\\text{bp}}$：带通滤波后的信号；$\\mathcal{H}{\\cdot}$：希尔伯特变换；$z(t)$：解析信号
  - $e(t)$：包络（瞬时幅值）；$\\bar e$：包络均值，去掉直流项；$E(f)$：包络谱，峰值位置对应冲击重复频率
  - 若在 $E(f)$ 上看到 BPFO 及其谐波，说明外圈存在缺陷

## 轴承故障特征频率

设转频 $f\_r$、滚动体数 $N\_b$、滚动体直径 $d$、节圆直径 $D$、接触角 $\\phi$：

$$ \\mathrm{BPFO}=\\frac{N\_b f\_r}{2}\\Bigl(1-\\frac
dD\\cos\\phi\\Bigr),\\quad \\mathrm{BPFI}=\\frac{N\_b
f\_r}{2}\\Bigl(1+\\frac dD\\cos\\phi\\Bigr),\\quad
\\mathrm{FTF}=\\frac{f\_r}{2}\\Bigl(1-\\frac dD\\cos\\phi\\Bigr) $$

其中：

  - BPFO / BPFI：外圈 / 内圈缺陷的通过频率；FTF：保持架（基本）频率；滚动体自转故障频率 BSF 也有对应公式
  - 内圈故障常伴有以**转频 $f\_r$** 为间隔的**边带**（因缺陷随轴旋转而幅值被调制）

## 关键难点：选频带

最佳共振频带未知，常用 **谱峭度（Spectral Kurtosis）与快速峭度图（Fast
Kurtogram）**：对每个（中心频率，带宽）组合计算滤波后信号的峭度，选**峭度最大**的频带，因为冲击成分使信号"尖峰化"。

## 实践

1.  **采样率**要足够高（覆盖共振频带，通常数 kHz 到数十 kHz），见
    [采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)。
2.  变转速需要**阶次分析（order tracking）**，把时间域重采样到角度域，使特征频率固定在某一阶次。
3.  公开数据：CWRU、IMS/NASA、Paderborn
    轴承数据集；**不要把同一台设备的样本同时放进训练和测试**，否则深度模型的"高精度"是泄漏，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
4.  下游：用包络谱特征做
    [故障诊断与分类](1590_ML_Tasks_TimeSeries_Maintenance_FaultDiagnosis.md)，或构造
    [健康指标](1588_ML_Tasks_TimeSeries_Maintenance_HealthIndicator.md)。

## Reference

  - Randall & Antoni, *Rolling element bearing diagnostics—A tutorial*,
    Mechanical Systems and Signal Processing, 2011
  - Antoni, *Fast computation of the kurtogram for the detection of
    transient faults*, Mechanical Systems and Signal Processing, 2007
  - Smith & Randall, *Rolling element bearing diagnostics using the Case
    Western Reserve University data: A benchmark study*, Mechanical
    Systems and Signal Processing, 2015
