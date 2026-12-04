-----

| Title     | ML Tasks TimeSeries Math HilbertTransform              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:39:59Z`                                 |
| Updated @ | `2026-12-04T09:42:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1370) |

-----

# 希尔伯特变换与包络

**希尔伯特变换**为实信号构造出对应的**解析信号**，从而定义**瞬时幅度（包络）**、**瞬时相位**与**瞬时频率**。它是振动分析（轴承故障的包络谱）、生理信号、通信解调、EMD
后的时频分析（Hilbert-Huang 变换）的核心工具。本文说明定义、性质、包络与瞬时频率的含义、实现注意事项，以及在时序场景中的应用。

## 定义

实信号 $x(t)$ 的希尔伯特变换：

$$ \\mathcal
H[x](t)=\\frac1\\pi,\\mathrm{p.v.}\!\\int\_{-\\infty}^{\\infty}\\frac{x(\\tau)}{t-\\tau},\\mathrm
d\\tau=x(t)\*\\frac{1}{\\pi t} $$

其中 p.v. 表示柯西主值。频域上它是一个理想的 **$-90°$ 相移器**：

$$ \\hat H(\\omega)=-j,\\mathrm{sgn}(\\omega) $$

其中 $\\mathrm{sgn}$ 为符号函数：正频率相移 $-90°$，负频率相移 $+90°$，幅度不变。例：$\\mathcal
H\[\\cos\\omega\_0t\]=\\sin\\omega\_0t$。

## 解析信号、包络与瞬时频率

构造复值**解析信号**：

$$ z(t)=x(t)+j,\\mathcal H[x](t)=A(t),e^{j\\phi(t)} $$

其中：

  - $A(t)=\\sqrt{x(t)^2+\\mathcal H[x](t)^2}$：**瞬时幅度（包络）**；
  - $\\phi(t)=\\arctan\\dfrac{\\mathcal H[x](t)}{x(t)}$：**瞬时相位**（需相位解缠）；
  - $f(t)=\\dfrac1{2\\pi}\\dfrac{\\mathrm d\\phi(t)}{\\mathrm
    dt}$：**瞬时频率**。

解析信号的频谱**只含正频率**（$Z(\\omega)=2X(\\omega)$ 对 $\\omega\>0$，否则为 0），这是用 FFT
实现的方法：对 $x$ 做 FFT，把负频率置零、正频率乘 2，再逆变换。

``` mermaid
flowchart LR
    X["实信号 x"] --> F["FFT"]
    F --> M["负频率置零 正频率加倍"]
    M --> I["逆 FFT 得 解析信号 z"]
    I --> A["取模 包络 A"]
    I --> P["取角 相位 phi"]
    P --> D["对时间求导 瞬时频率"]
```

图中：通过频域操作得到解析信号，再取模与相位。结论：**包络就是解析信号的模**，不依赖复杂的手工包络检测。

## 适用前提与误区

瞬时频率只有在信号是**窄带/单分量**时才有物理意义（即"每一时刻只有一个主频率"）。对宽带或多分量信号，瞬时频率可能出现负值或剧烈跳变。因此对复杂信号：

1.  先用**带通滤波**限制到目标频带，再取包络；
2.  或先用 EMD/VMD 分解成近似单分量的 IMF，再对每个 IMF 做希尔伯特变换（**Hilbert-Huang 变换**），见
    [经验模态分解 EMD 与 VMD](1367_ML_Tasks_TimeSeries_Math_EMDVMD.md)；
3.  边界处有端点效应（FFT 的周期延拓），需截断或延拓。

## 应用：包络分析与故障诊断

滚动轴承局部损伤产生**周期性冲击**，每次冲击激发高频共振，被调制到共振频带上。故障特征频率隐藏在**包络**里：

``` mermaid
flowchart LR
    A["振动信号"] --> B["带通 选共振频带"]
    B --> C["希尔伯特 包络"]
    C --> D["FFT 包络谱"]
    D --> E["谱峰对应 故障特征频率及其谐波"]
```

图中：带通 → 包络 → 频谱，得到**包络谱**。结论：包络谱把"高频共振的调制规律"转到低频，直接给出故障周期；细节见 [振动分析
包络谱](1589_ML_Tasks_TimeSeries_Maintenance_VibrationAnalysis.md)。

| 应用          | 说明                                 |
| ----------- | ---------------------------------- |
| **包络谱诊断**   | 轴承、齿轮故障特征频率                        |
| **EEG/ECG** | 脑电频段（α、β）的瞬时幅度与相位；相位同步度（PLV）衡量脑区耦合 |
| **通信解调**    | AM 的包络检测、FM 的瞬时频率                  |
| **特征工程**    | 包络的统计量（均值、峰度）、瞬时频率的变化              |
| **能量检测**    | 窄带能量随时间变化，用于活动/异常检测                |
| **相位分析**    | 两序列的相位差、领先-滞后关系                    |

**相位锁定值（PLV）**：

$$
\\text{PLV}=\\Bigl\\lvert\\frac1N\\sum\_{t=1}^{N}e^{,j,(\\phi\_1(t)-\\phi\_2(t))}\\Bigr\\rvert\\in\[0,1\]
$$

其中 $\\phi\_1,\\phi\_2$ 为两个信号（先带通）的瞬时相位；PLV 越接近 1，相位差越稳定，说明同步越强。

## 与其他方法比较

| 方法       | 得到         | 局限                                                              |
| -------- | ---------- | --------------------------------------------------------------- |
| 短时傅里叶    | 时间-频率能量    | 固定分辨率                                                           |
| 小波       | 多尺度时频      | 分辨率折中，见 [小波变换与多分辨率分析](1368_ML_Tasks_TimeSeries_Math_Wavelet.md) |
| **希尔伯特** | 瞬时幅度/相位/频率 | 要求单分量/窄带                                                        |
| 谱图       | 能量谱随时间     | 见 [谱图与时频图](1372_ML_Tasks_TimeSeries_Math_Spectrogram.md)        |

## 实务建议

1.  **先滤波再变换**：包络对带外噪声敏感；
2.  选带通频带时用谱峭度（kurtogram）等方法找共振带；
3.  对端点做窗函数或截去边缘；
4.  瞬时频率会很"毛躁"，常平滑后再用；
5.  在预测中，包络与瞬时频率可作为额外特征，但要保证**因果性**（实时处理时 FFT 法使用了未来数据，应使用因果近似），见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## Reference

  - [Gabor, Theory of communication (Journal of the
    IEE, 1946)](https://doi.org/10.1049/ji-3-2.1946.0074)
  - [Huang et al., The empirical mode decomposition and the Hilbert
    spectrum for nonlinear and non-stationary time series analysis
    (Proc. R. Soc. A, 1998)](https://doi.org/10.1098/rspa.1998.0193)
  - [Randall & Antoni, Rolling element bearing diagnostics—A tutorial
    (Mechanical Systems and Signal
    Processing, 2011)](https://doi.org/10.1016/j.ymssp.2010.07.017)
  - [Lachaux et al., Measuring phase synchrony in brain signals (Human
    Brain
    Mapping, 1999)](https://doi.org/10.1002/%28SICI%291097-0193%281999%298%3A4%3C194%3A%3AAID-HBM4%3E3.0.CO%3B2-C)
