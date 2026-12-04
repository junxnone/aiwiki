-----

| Title     | ML Tasks TimeSeries Math Spectrogram                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:40:46Z`                                 |
| Updated @ | `2026-12-04T09:40:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1372) |

-----

# 谱图与时频图

[功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)
回答"信号里有哪些频率"，却不说"这些频率什么时候出现"。对**非平稳信号**（语音、机械振动的启停、脑电的事件相关变化、网络流量周期漂移），需要**时频表示**——把能量画在"时间
× 频率"平面上。最基本的是**短时傅里叶变换（STFT）与谱图（spectrogram）**，进阶有**小波尺度图、Wigner-Ville
分布、同步压缩变换**。时频图还能作为二维图像输入 CNN，用于分类与异常检测。

## 短时傅里叶变换与谱图

对信号 $x(t)$ 加窗 $w(t)$ 滑动，做傅里叶变换：

$$ X(\\tau,f)=\\int x(t),w(t-\\tau),e^{-j2\\pi ft},\\mathrm dt,\\qquad
S(\\tau,f)=\\lvert X(\\tau,f)\\rvert^{2} $$

其中 $\\tau$ 为窗口位置，$f$ 为频率，$S$ 即**谱图**（时频能量密度的估计）。离散实现：窗长 $N\_w$、跳步
$H$，对每个窗口做 FFT。

**时间-频率分辨率的矛盾**（海森堡不确定性）：

$$ \\Delta t\\cdot\\Delta f\\ \\ge\\ \\frac1{4\\pi} $$

其中 $\\Delta t$、$\\Delta f$
为窗口的时间与频率宽度。**窗口越长，频率分辨率越高但时间分辨率越低**；反之亦然。无法两者同时任意精细。

``` mermaid
flowchart LR
    X["信号"] --> W["分帧 加窗 窗长 N 跳步 H"]
    W --> F["逐帧 FFT"]
    F --> M["取模平方 谱图 S"]
    M --> D["对数刻度 dB 绘图 时间乘频率"]
```

图中：分帧加窗 → FFT → 取能量 → 画图。结论：**窗长与窗函数是最重要的选择**，应与信号变化速度匹配。

| 参数             | 影响                         | 建议                        |
| -------------- | -------------------------- | ------------------------- |
| 窗长 $N\_w$      | 频率分辨率 $\\approx f\_s/N\_w$ | 以想分辨的最近频率为准；窗内应近似平稳       |
| 重叠（$1-H/N\_w$） | 平滑时间轴                      | 50%\~75%                  |
| 窗函数            | 旁瓣泄漏                       | Hann、Hamming 通用；Kaiser 可调 |
| 补零             | 频率轴插值（不增分辨率）               | 可视化用                      |
| 对数/dB          | 压缩动态范围                     | 绘图用 $10\\log\_{10}S$      |

## 其他时频表示

| 方法                    | 特点                                                                                                                                 | 局限            |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| **小波尺度图（CWT）**        | 多分辨率：低频宽窗、高频窄窗，见 [小波变换与多分辨率分析](1368_ML_Tasks_TimeSeries_Math_Wavelet.md)                                                           | 母小波选择；尺度-频率换算 |
| **Wigner-Ville 分布**   | 高时频聚集性                                                                                                                             | **交叉项干扰**，非线性 |
| Choi-Williams、平滑伪 WVD | 抑制交叉项                                                                                                                              | 分辨率折中         |
| **同步压缩变换（SST）**       | 对 CWT/STFT 结果重分配，使能量更集中                                                                                                            | 计算较复杂         |
| 希尔伯特-黄谱               | 数据自适应，见 [经验模态分解 EMD 与 VMD](1367_ML_Tasks_TimeSeries_Math_EMDVMD.md)、[希尔伯特变换与包络](1370_ML_Tasks_TimeSeries_Math_HilbertTransform.md) | 需单分量 IMF      |
| Mel 谱                 | 按人耳感知非线性划分频带                                                                                                                       | 语音/音频常用       |
| **恒 Q 变换（CQT）**       | 频率对数间隔，每个倍频程相同数量分箱                                                                                                                 | 音乐信号          |

## 在时序任务中的用途

| 用途          | 说明                                                                                                            |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| **可视化探索**   | 发现随时间漂移的周期、间歇的振荡、启停事件                                                                                         |
| **特征提取**    | 各频带能量随时间的序列、谱质心、谱熵、谱峭度                                                                                        |
| **图像化深度学习** | 把谱图作为单通道图像输入 CNN 做分类/检测（语音、心音、振动、脑电），见 [时序图像化 GAF 与 RP](1481_ML_Tasks_TimeSeries_Generative_ImageEncoding.md) |
| **异常检测**    | 谱图重构误差、频带能量异常，见 [重构类 USAD 与 LSTM-AE](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)                      |
| **周期漂移诊断**  | 发现季节长度变化，辅助 [周期检测与季节长度估计](1391_ML_Tasks_TimeSeries_Data_PeriodDetection.md)                                   |
| **事件相关分析**  | EEG 的事件相关谱扰动（ERSP）                                                                                            |

## 实务建议

1.  先用谱图做**探索性诊断**，再决定模型；
2.  窗长选择以"窗内平稳"为前提，对比两种窗长看结论是否稳健；
3.  用**对数能量**显示，使弱成分可见；
4.  预测特征使用谱图时要保证**因果**（窗口只覆盖过去），否则泄漏，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
5.  深度学习输入前做归一化（逐频带或全局），并做一致的预处理；
6.  采样率不同的数据要先统一，见
    [采样率转换与抗混叠](1385_ML_Tasks_TimeSeries_Data_SampleRateConversion.md)。

## Reference

  - [Allen & Rabiner, A unified approach to short-time Fourier analysis
    and synthesis (Proceedings of the
    IEEE, 1977)](https://doi.org/10.1109/PROC.1977.10770)
  - [Cohen, Time-Frequency Analysis (Prentice
    Hall, 1995)](https://www.pearson.com/en-us/subject-catalog/p/time-frequency-analysis/P200000003361)
  - [Daubechies, Lu, Wu, Synchrosqueezed wavelet transforms (Applied and
    Computational Harmonic
    Analysis, 2011)](https://doi.org/10.1016/j.acha.2010.08.002)
  - [Boashash, Time-Frequency Signal Analysis and Processing (Academic
    Press, 2015)](https://doi.org/10.1016/C2012-0-06065-3)
