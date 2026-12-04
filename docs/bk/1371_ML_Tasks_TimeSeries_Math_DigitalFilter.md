-----

| Title     | ML Tasks TimeSeries Math DigitalFilter                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:40:40Z`                                 |
| Updated @ | `2026-12-04T09:40:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1371) |

-----

# 数字滤波器设计 FIR IIR

滤波是时间序列预处理的基础操作：**去噪、去趋势、提取频带、抗混叠、去工频干扰**。数字滤波器分两大类：**FIR（有限冲激响应）**与
**IIR（无限冲激响应）**。理解它们的性质（相位、稳定性、计算量）才能避免常见错误，例如**用非因果滤波造成泄漏**、**相位失真破坏事件时间**。基础概念见
[滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)、[拉普拉斯变换与 Z
变换](https://junxnone.github.io/math/#/0148_信号与傅里叶变换_拉普拉斯变换与Z变换)。

## 基本形式

输入 $x\[n\]$，输出 $y\[n\]$：

$$ \\text{FIR：}\\ y\[n\]=\\sum\_{k=0}^{M}b\_k,x\[n-k\],\\qquad
\\text{IIR：}\\
y\[n\]=\\sum\_{k=0}^{M}b\_k,x\[n-k\]-\\sum\_{k=1}^{N}a\_k,y\[n-k\] $$

其中 $b\_k$ 为前馈系数，$a\_k$ 为反馈系数。传递函数 $H(z)=\\dfrac{\\sum
b\_kz^{-k}}{1+\\sum a\_kz^{-k}}$。FIR 没有反馈（$a\_k=0$），冲激响应长度有限；IIR
有反馈，冲激响应理论上无限长。

| 特性        | FIR                       | IIR                       |
| --------- | ------------------------- | ------------------------- |
| 稳定性       | **永远稳定**                  | 极点需在单位圆内，可能不稳定            |
| 线性相位      | **可精确做到**（系数对称）           | 一般做不到（非线性相位）              |
| 达到同样陡峭的阶数 | 高（几十到几百阶）                 | 低（几阶）                     |
| 计算量       | 大                         | 小                         |
| 设计方法      | 窗函数法、频率采样、Parks-McClellan | 由模拟原型（Butterworth 等）双线性变换 |
| 群延迟       | 恒定（线性相位时）$(M)/2$ 个采样      | 随频率变化                     |

表后说明：**要求相位不失真**（保持波形与事件时间）选 FIR；**资源受限、要求陡峭截止**选 IIR。

## 常见滤波类型与指标

| 类型    | 通过              | 用途                    |
| ----- | --------------- | --------------------- |
| 低通    | $f\<f\_c$       | 去高频噪声、抗混叠             |
| 高通    | $f\>f\_c$       | 去基线漂移/趋势              |
| 带通    | $f\_1\<f\<f\_2$ | 提取频带（EEG 的 α 波，轴承共振带） |
| 带阻/陷波 | 阻止窄带            | 去 50/60 Hz 工频         |

设计指标：**通带截止、阻带截止、通带纹波、阻带衰减、过渡带宽**。过渡带越窄、衰减越大，所需阶数越高。

## IIR 原型

| 原型              | 通带   | 阻带  | 特点           |
| --------------- | ---- | --- | ------------ |
| **Butterworth** | 最大平坦 | 单调  | 无纹波，过渡带较宽    |
| Chebyshev I     | 等纹波  | 单调  | 过渡更陡         |
| Chebyshev II    | 单调   | 等纹波 |              |
| Elliptic（Cauer） | 等纹波  | 等纹波 | 同阶最陡，相位最差    |
| Bessel          | 平坦   | —   | 群延迟近似恒定，波形保持 |

Butterworth 低通幅度响应：

$$ \\lvert H(j\\Omega)\\rvert^{2}=\\frac{1}{1+(\\Omega/\\Omega\_c)^{2N}}
$$

其中 $\\Omega\_c$ 为截止（$-3$ dB）角频率，$N$ 为阶数；$N$ 越大过渡越陡。数字实现用**双线性变换**
$s=\\frac{2}{T}\\frac{1-z^{-1}}{1+z^{-1}}$ 映射，并做**频率预畸变**。

## 因果滤波与零相位滤波（关键）

| 方式                | 做法              | 相位            | 能否用于实时/预测        |
| ----------------- | --------------- | ------------- | ---------------- |
| **因果（单向）滤波**      | 只用当前与过去样本       | 有群延迟（IIR 非线性） | **可以**           |
| **零相位（filtfilt）** | 正向滤一遍，再把结果反向滤一遍 | 零相位，幅度响应平方    | **不可以**（用到了未来数据） |
| 中心化 FIR           | 输出对齐到窗口中心       | 线性相位，需要未来样本   | 离线分析可，预测不行       |

零相位滤波离线分析很方便（不移位事件），但**用在预测特征里会泄漏未来**：滤波后的值包含了未来观测的信息。预测与在线检测必须使用**因果滤波**，并接受延迟，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 与时序平滑方法的关系

  - 移动平均是最简单的 FIR 低通滤波器；指数平滑是一阶 IIR 低通：$y\[n\]=\\alpha
    x\[n\]+(1-\\alpha)y\[n-1\]$，见
    [移动平均与加权平滑](1234_ML_Tasks_TimeSeries_Classical_MovingAverage.md)；
  - Savitzky-Golay 滤波是局部多项式拟合的 FIR 形式，保留峰形；
  - Kalman 滤波是时变的最优滤波，见 [状态空间与 Kalman
    滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)；
  - 自适应滤波（LMS/RLS）按数据调整系数，见
    [自适应滤波与平滑](1217_ML_Tasks_TimeSeries_Math_AdaptiveFilter.md)。

## 采样率与混叠

滤波常与重采样配合：降采样前必须先低通（**抗混叠**），否则高频成分折叠进低频，见
[采样率转换与抗混叠](1385_ML_Tasks_TimeSeries_Data_SampleRateConversion.md)。

## 实务建议

1.  先看频谱再设计滤波器，见 [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)；
2.  预测/在线场景用**因果**滤波，离线分析可用零相位；
3.  设计后检查**频率响应与群延迟**，并用冲激/阶跃响应验证；
4.  高阶 IIR 用\*\*二阶节（SOS）\*\*级联实现，避免数值不稳定；
5.  边界处有瞬态（暂态响应），丢弃起始若干个点或做初始状态设置；
6.  事件时间敏感的任务（R 波检测）要避免非线性相位造成的位移。

## Reference

  - [Oppenheim & Schafer, Discrete-Time Signal Processing
    (Pearson, 2010)](https://www.pearson.com/en-us/subject-catalog/p/discrete-time-signal-processing/P200000003238)
  - [Smith, The Scientist and Engineer's Guide to Digital Signal
    Processing](https://www.dspguide.com/)
  - [Parks & McClellan, Chebyshev Approximation for Nonrecursive Digital
    Filters with Linear Phase (IEEE Transactions on Circuit
    Theory, 1972)](https://doi.org/10.1109/TCT.1972.1083419)
  - [Savitzky & Golay, Smoothing and Differentiation of Data by
    Simplified Least Squares Procedures (Analytical
    Chemistry, 1964)](https://doi.org/10.1021/ac60214a047)
