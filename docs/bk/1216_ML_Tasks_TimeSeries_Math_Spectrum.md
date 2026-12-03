-----

| Title     | ML Tasks TimeSeries Math Spectrum                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:09:35Z`                                 |
| Updated @ | `2026-12-03T03:09:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1216) |

-----

# 功率谱与周期图

时间域看序列的"形状"，**频域**看它由哪些**周期成分**组成。\*\*功率谱密度（PSD）\*\*描述序列的方差在各个频率上的分布：哪里有尖峰，就对应哪个周期。它能找出隐藏的季节周期、判断噪声颜色（白噪声、红噪声）、指导滤波器设计，也是
[TimesNet](0631_ML_Tasks_TimeSeries_Deep_TimesNet.md)、[FEDformer](0637_ML_Tasks_TimeSeries_Deep_FEDformer.md)
等模型使用频域信息的基础。数学背景见 [离散傅里叶变换与
FFT](https://junxnone.github.io/math/#/0102_信号与傅里叶变换_离散傅里叶变换与FFT)。

## 谱密度的定义

对弱平稳序列，自协方差 $\\gamma\_k$ 与**谱密度** $f(\\omega)$ 互为傅里叶变换对：

$$
f(\\omega)=\\frac{1}{2\\pi}\\sum\_{k=-\\infty}^{\\infty}\\gamma\_k,e^{-i\\omega
k},\\qquad \\gamma\_k=\\int\_{-\\pi}^{\\pi}f(\\omega),e^{i\\omega
k},d\\omega $$

其中：

  - $\\omega\\in\[-\\pi,\\pi\]$：角频率（弧度/采样间隔），周期 $P=2\\pi/\\omega$ 个采样点；
  - $\\gamma\_k$：自协方差，见
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)；
  - $f(\\omega)$：谱密度，表示方差在频率 $\\omega$ 附近的密度；
  - 积分 $\\int f(\\omega)d\\omega=\\gamma\_0$：总方差，即**各频率成分的方差之和**。

直观理解：**时域的自相关 ⟷ 频域的功率谱**，两者携带同样的二阶信息。

## 几类典型的谱形状

| 过程               | 谱形状                                    | 解释                                                                                 |
| ---------------- | -------------------------------------- | ---------------------------------------------------------------------------------- |
| 白噪声              | 平坦（所有频率相同）                             | 各频率能量相等，"白"的由来，见 [白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md) |
| AR(1)，$\\phi\>0$ | 低频高、高频低                                | 序列"平滑"、变化慢（红噪声）                                                                    |
| AR(1)，$\\phi\<0$ | 高频高                                    | 序列来回抖动                                                                             |
| 随机游走 / 强趋势       | 低频能量极大（趋于发散）                           | 非平稳，见 [平稳性](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)                         |
| 长记忆              | 0 频附近发散，$f(\\omega)\\sim\\omega^{-2d}$ | 见 [长记忆与分数差分](1213_ML_Tasks_TimeSeries_Math_LongMemory.md)                          |
| 含周期 $P$          | 在 $\\omega=2\\pi/P$（及谐波）处有尖峰           | 季节性                                                                                |

表后说明：各行依次为过程、谱形状、含义。**周期 → 谱尖峰**是用频谱找季节的依据，如小时数据在 $P=24$ 处有峰。

## 周期图（periodogram）

谱密度是理论量，数据上用**周期图**估计：

$$ I(\\omega\_j)=\\frac{1}{T}\\left|\\sum\_{t=1}^{T}y\_t,e^{-i\\omega\_j
t}\\right|^{2},\\qquad \\omega\_j=\\frac{2\\pi j}{T},\\
j=0,1,\\dots,\\lfloor T/2\\rfloor $$

其中：

  - $T$：样本长度；$y\_t$：（去均值后的）观测；
  - $\\omega\_j$：傅里叶频率，共约 $T/2$ 个；
  - $\\sum y\_te^{-i\\omega\_jt}$：序列的离散傅里叶变换（用 FFT 高效计算）；
  - $I(\\omega\_j)$：该频率的能量，取模平方。

周期图的问题：它是谱的**不一致估计**——样本再长，每个频率点的方差也不减小，图形"毛刺"很多。

### 改进：平滑估计

| 方法           | 做法                    | 特点          |
| ------------ | --------------------- | ----------- |
| **Welch 方法** | 把序列分成重叠段，加窗后对各段周期图取平均 | 降低方差，最常用    |
| Bartlett     | 不重叠分段平均               | 简单          |
| Daniell 平滑   | 在相邻频率上平均              | 平滑周期图       |
| 多窗谱（Thomson） | 用多个正交窗平均              | 偏差与方差折中好    |
| 参数谱          | 先拟合 AR 模型，再用其理论谱      | 分辨率高，依赖模型阶数 |
| 窗函数          | Hann、Hamming 等，减少谱泄漏  | 频率分辨率与旁瓣的权衡 |

``` python
import numpy as np
from scipy import signal

fs = 1.0                                                    # 采样频率：每个时间步 1 次
f, Pxx = signal.periodogram(y - y.mean(), fs=fs, window="hann")
f2, Pwelch = signal.welch(y - y.mean(), fs=fs, nperseg=256, noverlap=128)
# 找主周期：谱中最大峰对应的频率
k = np.argmax(Pwelch[1:]) + 1                                # 跳过 0 频
print("主周期 =", 1 / f2[k], "个时间步")
```

横轴常用频率 $f=\\omega/2\\pi$（周期的倒数），纵轴取对数；峰越高，对应周期的能量越大。

## 实际用途

| 用途         | 做法                                                                                                                                                  |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **发现季节周期** | 找周期图的显著峰，$P=1/f$；再用于季节差分、傅里叶项，见 [TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md)、[滞后 滚动 日历 傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md) |
| 判断噪声类型     | 谱斜率：平坦（白）、$-2$（布朗/随机游走）、介于之间（粉红）                                                                                                                    |
| 设计滤波器      | 看哪些频段是噪声，设计低通/带通，见 [滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)、[自适应滤波与平滑](1217_ML_Tasks_TimeSeries_Math_AdaptiveFilter.md)           |
| 判断可预测性     | 谱熵低（能量集中于少数频率）→ 易预测                                                                                                                                 |
| 模型里的频域模块   | TimesNet 用 FFT 找 top-k 周期再折叠二维；FEDformer 在频域做注意力；FreTS 做频域 MLP，见 [FreTS](0673_ML_Tasks_TimeSeries_Deep_FreTS.md)                                    |
| 异常检测       | 频谱突然变化 → 机械故障特征频率出现，见 [工业设备预测性维护](1202_ML_Tasks_TimeSeries_Scenario_Maintenance.md)                                                                 |

## 采样与混叠

采样频率 $f\_s$ 决定可观察的最高频率：**奈奎斯特频率**
$f\_s/2$。高于它的成分会**混叠**成低频，造成假周期。对时间序列的启示：

  - 如果日周期很强而你只有**日度**数据，则日内成分已被"折叠"进来；
  - 先**重采样**（聚合/降采样）可能改变频谱，见 [重采样
    对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)，原理见
    [采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)。

## 时频分析

周期图假设**平稳**。对频率随时间变化的信号，使用**短时傅里叶变换（STFT）**或**小波变换**得到时频图，见
[短时傅里叶与小波](https://junxnone.github.io/math/#/0105_信号与傅里叶变换_短时傅里叶与小波)。设备振动、心电、EEG
分析中常用。

## 注意事项

1.  去均值与去趋势后再算谱，否则 0 频被放大；
2.  周期不是整数倍采样间隔时会**谱泄漏**，加窗缓解；
3.  样本长度决定频率分辨率 $\\Delta f=1/T$：想区分接近的两个周期，需要足够长的序列；
4.  峰的显著性要检验（如 Fisher g 检验、与红噪声背景比较），不是所有高点都是真周期；
5.  多季节与非整数周期（如 365.25 天）要特别处理。

## Reference

  - [Shumway & Stoffer, Time Series Analysis and Its Applications -
    Spectral Analysis](https://www.stat.pitt.edu/stoffer/tsa4/)
  - [SciPy - signal.welch /
    periodogram](https://docs.scipy.org/doc/scipy/reference/signal.html)
  - [Forecasting: Principles and Practice - Fourier terms for
    seasonality](https://otexts.com/fpp3/useful-predictors.html)
