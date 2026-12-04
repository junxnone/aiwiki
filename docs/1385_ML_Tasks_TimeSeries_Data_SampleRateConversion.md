---
Title | ML Tasks TimeSeries Data SampleRateConversion
-- | --
Created @ | `2026-12-04T09:47:26Z`
Updated @| `2026-12-04T09:47:26Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1385)

---
# 采样率转换与抗混叠

不同来源的数据采样率不同，模型也常需要统一的采样率，因此要做**降采样**（降低采样率）与**升采样**（提高采样率）。但**不能直接丢点或插点**：降采样前不做低通会产生**混叠（aliasing）**——高频成分"折叠"到低频，污染信号；升采样不当会引入虚假高频。本文从**采样定理**出发，讲混叠的成因、抗混叠滤波、整数与有理数倍转换（多相滤波）、重采样在时序预测中的实务要点。采样定理基础见 [采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)。

## 采样定理与混叠

以采样率 $f_s$ 采样的信号，能无失真表示的最高频率为**奈奎斯特频率** $f_s/2$。若信号含有更高频率 $f>f_s/2$，采样后将**折叠**成表观频率：

$$
f_{\text{alias}}=\bigl\lvert f-k f_s\bigr\rvert,\qquad k=\text{round}(f/f_s)
$$

其中 $k$ 取使 $f_{\text{alias}}\in[0,f_s/2]$ 的整数。例：$f_s=10$ Hz，一个 8 Hz 信号被采成 $\lvert8-10\rvert=2$ Hz 的"假低频"。**混叠一旦发生就不可逆**，之后无法区分真假。

```mermaid
flowchart LR
    X["高采样率 信号"] --> L["抗混叠 低通 截止 小于 新奈奎斯特"]
    L --> D["降采样 每 M 点取 1"]
    D --> Y["低采样率 信号"]
```

图中：降采样的正确顺序是先低通，再抽取。结论：**"低通 → 抽取"不可颠倒**，否则高频折叠进有用频带。

## 降采样（抽取）

把采样率降为 $f_s/M$（$M$ 为整数）：

1. 设计低通滤波器，截止频率 $f_c\le\dfrac{f_s}{2M}$（留过渡带余量，如 $0.8\times\frac{f_s}{2M}$）；
2. 对信号滤波；
3. 每隔 $M$ 个点取一个。

| 做法 | 评价 |
| -- | -- |
| 直接每 $M$ 点取 1（无滤波） | **有混叠**，仅当信号本就带限时可用 |
| 块均值（$M$ 点平均） | 相当于简单的 FIR 低通（矩形窗），抗混叠较弱但常用于计数/流量等"累积量" |
| 窗函数 FIR 低通 + 抽取 | 抗混叠好，需线性相位时用 FIR |
| IIR + 抽取 | 省计算，相位非线性，见 [数字滤波器设计 FIR IIR](1371_ML_Tasks_TimeSeries_Math_DigitalFilter.md) |

## 升采样（插值）

提高采样率 $L$ 倍：

1. **零插入**：在原样本之间插 $L-1$ 个 0；
2. **低通滤波**（截止 $\approx f_s/2$）平滑，去除镜像成分，并乘 $L$ 补偿幅度。

等价于带限插值（sinc 插值的近似）。实务中常用：线性插值、三次样条、多相实现。**注意**：升采样**不会创造新信息**，只是重新表示；对预测任务，向高频广播低频变量应使用**前向填充**（因果），而不是对未来点做插值，见 [多源数据时间对齐与融合](1384_ML_Tasks_TimeSeries_Data_MultiSourceFusion.md)。

## 有理数倍转换与多相滤波

从 $f_1$ 转到 $f_2$，若 $f_2/f_1=L/M$ 为有理数：先升采样 $L$ 倍，再低通（截止 $\min(\pi/L,\pi/M)$），再降采样 $M$ 倍。**多相（polyphase）**实现把滤波器拆成 $L$ 个子滤波器，避免对零值的无效计算，效率高。例：44.1 kHz → 48 kHz：$L=160,M=147$。

## 非整数倍与不规则采样

| 情形 | 方法 |
| -- | -- |
| 任意比例 | 高阶插值（样条、Lanczos）+ 抗混叠 |
| 不规则时间戳 → 规则网格 | Lomb-Scargle、核平滑、状态空间模型，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md) |
| 对数据只做一次重采样 | 避免反复重采样累积失真 |

## 对不同类型量的聚合规则

时序重采样（如分钟 → 小时）**聚合函数必须与物理含义一致**：

| 变量类型 | 例子 | 聚合 |
| -- | -- | -- |
| **流量/累计量** | 销量、降雨、事件计数 | **求和** |
| **状态/强度量** | 温度、价格、利用率 | 均值（或最后值、OHLC） |
| **极值相关** | 峰值负荷、最大延迟 | 最大值（保留峰值） |
| 比率 | 错误率 | 用分子分母分别求和后相除，**不要对比率取均值** |
| 类别/标志 | 是否告警 | 众数/任一为真 |

错误例：对"每分钟错误率"取小时均值，权重忽略各分钟请求量，应为 $\sum\text{错误数}/\sum\text{请求数}$。

## 对预测与异常检测的影响

1. **降采样会抹去高频异常**（尖峰被平均掉），异常检测应在足够细的粒度上做，必要时保留最大/最小聚合，见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)；
2. **周期长度改变**：采样率改变后季节周期点数随之改变（日周期从 24 变 288）；
3. **粒度选择**：粒度过细噪声大，过粗丢信息；以业务决策周期为准，评估多粒度的预测，见 [多尺度分解与特征](1392_ML_Tasks_TimeSeries_Data_MultiScaleFeatures.md)；
4. 在不同采样率数据上训练的基础模型需要统一，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)；
5. 评估需在**同一粒度**进行，并避免对多个粒度的结果直接比较误差。

## 实务建议

1. 先看信号的功率谱，确认有用成分的最高频率，见 [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)，再决定目标采样率（至少为最高频率的 2.5~5 倍）；
2. 降采样前**必须低通**（或用适当聚合）；
3. 累计量用求和、状态量用均值/末值，不混用；
4. 重采样一次完成，记录参数；
5. 预测/回测场景所有操作要**因果**。

## Reference

- [Oppenheim & Schafer, Discrete-Time Signal Processing (Pearson, 2010)](https://www.pearson.com/en-us/subject-catalog/p/discrete-time-signal-processing/P200000003238)
- [Crochiere & Rabiner, Multirate Digital Signal Processing (Prentice Hall, 1983)](https://www.pearson.com/en-us/subject-catalog/p/multirate-digital-signal-processing/P200000003350)
- [Shannon, Communication in the Presence of Noise (Proceedings of the IRE, 1949)](https://doi.org/10.1109/JRPROC.1949.232969)
- [Smith, Digital Audio Resampling Home Page](https://ccrma.stanford.edu/~jos/resample/)

