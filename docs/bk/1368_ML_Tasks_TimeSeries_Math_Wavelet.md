-----

| Title     | ML Tasks TimeSeries Math Wavelet                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:34:20Z`                                 |
| Updated @ | `2026-12-04T09:34:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1368) |

-----

# 小波变换与多分辨率分析

傅里叶变换给出信号**含有哪些频率**，却不告诉你**这些频率何时出现**；短时傅里叶用固定窗口，时间与频率分辨率固定不变。**小波变换**用**可伸缩的短波**分析信号：高频处用窄窗口（时间分辨率高），低频处用宽窗口（频率分辨率高），特别适合**含瞬态与突变的非平稳信号**。\*\*多分辨率分析（MRA）**与**离散小波变换（DWT）\*\*把信号逐级分解成近似与细节，是去噪、压缩、特征提取与多尺度预测（如
WPMixer）的基础。基础可见
[短时傅里叶与小波](https://junxnone.github.io/math/#/0105_信号与傅里叶变换_短时傅里叶与小波)。

## 连续小波变换（CWT）

给定母小波 $\\psi(t)$（满足零均值、有限能量），其伸缩平移族
$\\psi\_{a,b}(t)=\\frac1{\\sqrt{a}}\\psi\\bigl(\\frac{t-b}{a}\\bigr)$：

$$ W\_x(a,b)=\\int\_{-\\infty}^{\\infty}x(t),\\frac{1}{\\sqrt
a},\\psi^{\*}\!\\Bigl(\\frac{t-b}{a}\\Bigr),\\mathrm dt $$

其中：

  - $a\>0$：**尺度**（与频率成反比，$f\\approx f\_c/a$，$f\_c$ 为小波中心频率）；
  - $b$：**平移**（时间位置）；$\\psi^{\*}$ 为共轭；
  - $W\_x(a,b)$：信号在尺度 $a$、时刻 $b$ 与小波的相似度；
  - 绘制 $\\lvert W\_x\\rvert$ 得到**尺度图（scalogram）**，横轴时间、纵轴尺度/频率。

常用母小波：

| 小波                  | 特点               | 常见用途      |
| ------------------- | ---------------- | --------- |
| Morlet              | 复数，高斯包络的正弦，频率定位好 | 时频分析、EEG  |
| Mexican hat（Ricker） | 实数，对称            | 边缘/峰检测    |
| Daubechies（dbN）     | 紧支撑，正交，消失矩 $N$   | DWT 去噪、压缩 |
| Symlets / Coiflets  | 近似对称的 Daubechies | 减少相位失真    |
| Haar                | 最简单，阶跃形          | 教学、阶梯信号   |

## 离散小波变换与多分辨率

DWT 取二进制尺度 $a=2^{j}$ 与位置 $b=k2^{j}$，用一对**滤波器**（低通 $h$、高通 $g$）逐级分解：

$$ a\_{j+1}\[k\]=\\sum\_{n}h\[n-2k\],a\_j\[n\],\\qquad
d\_{j+1}\[k\]=\\sum\_{n}g\[n-2k\],a\_j\[n\] $$

其中 $a\_j$ 为第 $j$ 级**近似系数**（低频，趋势），$d\_j$
为**细节系数**（高频，波动），$a\_0=x$；每级滤波后做
**2 倍下采样**，所以系数长度逐级减半。经 $J$ 级分解：

$$ x=a\_J+\\sum\_{j=1}^{J}d\_j\\ \\ (\\text{经上采样与合成滤波重构}),\\qquad
\\text{总系数个数}\\approx n $$

其中 $J$ 为分解级数；DWT 是**临界采样**的，无冗余、可完美重构。

``` mermaid
flowchart TD
    X["信号 x"] --> L1["低通 加 下采样"]
    X --> H1["高通 加 下采样"]
    L1 --> A1["近似 a1"]
    H1 --> D1["细节 d1 最高频"]
    A1 --> L2["低通 加 下采样"]
    A1 --> H2["高通 加 下采样"]
    L2 --> A2["近似 a2"]
    H2 --> D2["细节 d2"]
    A2 --> DOT["继续 直到 级数 J"]
```

图中：每一级把近似再分解成更低频的近似与新的细节。结论：**金字塔结构**使各级系数对应不同频带（$d\_1$ 最高频，约
$\[f\_s/4,f\_s/2\]$；$a\_J$ 最低频）。

| 变体                        | 说明                 | 用途                    |
| ------------------------- | ------------------ | --------------------- |
| **平稳小波变换（SWT / à trous）** | 不下采样，系数与原信号等长，平移不变 | 去噪、预测特征（避免 DWT 的平移敏感） |
| **小波包（WPT）**              | 对细节也继续分解，得到更细的频带划分 | 精细频带特征（故障诊断）          |
| MODWT                     | 最大重叠 DWT，任意长度，平移不变 | 金融/水文，方差分解            |
| 连续小波                      | 任意尺度               | 时频可视化                 |

## 应用

| 应用           | 做法                                                                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **去噪**       | 对细节系数做阈值（Donoho-Johnstone 通用阈值 $\\lambda=\\sigma\\sqrt{2\\ln n}$），再重构                                                                       |
| **多尺度特征**    | 各级系数的能量、方差、熵作为分类/回归特征                                                                                                                       |
| **多尺度预测**    | 各级系数分别预测，再逆变换，见 [WPMixer](0677_ML_Tasks_TimeSeries_Deep_WPMixer.md)；注意滚动分解防泄漏，见 [经验模态分解 EMD 与 VMD](1367_ML_Tasks_TimeSeries_Math_EMDVMD.md) |
| **突变/奇异点检测** | 细节系数的局部极大对应不连续点                                                                                                                             |
| **异常检测**     | 某尺度能量突增，见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)                                                             |
| **长记忆分析**    | 小波方差随尺度的缩放估计 Hurst 指数，见 [长记忆与分数差分](1213_ML_Tasks_TimeSeries_Math_LongMemory.md)                                                             |
| **压缩**       | 保留大系数                                                                                                                                       |

## 选择与注意

1.  **母小波**：平滑信号用高消失矩（db4\~db8），含阶跃用 Haar/短小波，需要对称性用 Symlets；
2.  **分解级数**：$J\\le\\log\_2(n/(L\_w-1))$，且使最低频带覆盖关心的最长周期；
3.  **边界处理**：边界延拓（对称、周期、零填充）影响端点系数，预测场景尤其要谨慎；
4.  **DWT 平移敏感**：信号平移一个点，系数可能大变，特征提取用 SWT/MODWT；
5.  **泄漏**：对全序列分解再切分会泄漏未来，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
6.  与傅里叶/STL 的选择：周期稳定用傅里叶/STL，瞬态与多尺度用小波。

## Reference

  - [Mallat, A Theory for Multiresolution Signal Decomposition: The
    Wavelet Representation (IEEE
    TPAMI, 1989)](https://doi.org/10.1109/34.192463)
  - [Daubechies, Ten Lectures on Wavelets
    (SIAM, 1992)](https://doi.org/10.1137/1.9781611970104)
  - [Percival & Walden, Wavelet Methods for Time Series Analysis
    (Cambridge, 2000)](https://doi.org/10.1017/CBO9780511841040)
  - [Donoho & Johnstone, Ideal spatial adaptation by wavelet shrinkage
    (Biometrika, 1994)](https://doi.org/10.1093/biomet/81.3.425)
  - [Torrence & Compo, A Practical Guide to Wavelet Analysis (Bulletin
    of the
    AMS, 1998)](https://doi.org/10.1175/1520-0477%281998%29079%3C0061%3AAPGTWA%3E2.0.CO%3B2)
