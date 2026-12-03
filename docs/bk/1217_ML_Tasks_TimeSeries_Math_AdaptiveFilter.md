-----

| Title     | ML Tasks TimeSeries Math AdaptiveFilter                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:09:40Z`                                 |
| Updated @ | `2026-12-03T03:09:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1217) |

-----

# 自适应滤波与平滑

真实信号总带噪声。**滤波**（filtering）用到截至当前时刻的数据估计当前状态；**平滑**（smoothing）可以使用整段数据（包括"未来"）估计过去的状态。当信号统计特性**随时间变化**时，固定滤波器就不够用了，需要**自适应滤波**：滤波器参数随数据在线更新。本文覆盖指数加权平滑、卡尔曼滤波的直观、LMS/RLS
自适应滤波，以及 Savitzky-Golay、LOESS 等常见平滑器。基础见
[滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)、[卡尔曼滤波](https://junxnone.github.io/math/#/0147_信号与傅里叶变换_滤波器_卡尔曼滤波)。

## 滤波、平滑、预测的区别

| 概念                | 使用的数据     | 估计的时刻      | 例子        |
| ----------------- | --------- | ---------- | --------- |
| 预测（prediction）    | 到 $t$     | 未来 $t+h$   | 预报        |
| **滤波**（filtering） | 到 $t$     | 当前 $t$     | 实时去噪、在线跟踪 |
| **平滑**（smoothing） | 整段 $1..T$ | 过去的 $t\<T$ | 离线事后分析、分解 |

表后说明：三者差别仅在**用到哪些数据**。滤波是因果的（可实时），平滑不因果（用到了未来数据），**不能直接用来构造预测特征**，否则会造成数据泄漏，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 固定平滑：移动平均与指数平滑

**简单移动平均**（窗口 $w$）：$\\hat
s\_t=\\frac1w\\sum\_{i=0}^{w-1}y\_{t-i}$。**指数加权移动平均（EWMA）**：

$$ \\hat s\_t=\\alpha,y\_t+(1-\\alpha),\\hat s\_{t-1},\\qquad
0\<\\alpha\\le 1 $$

其中：

  - $y\_t$：当前观测；$\\hat s\_t$：平滑值（估计的水平）；
  - $\\alpha$：平滑系数，越大越相信新观测、响应快但噪声大，越小越平滑但滞后；
  - 展开后权重按 $(1-\\alpha)^k$ **几何衰减**，所以叫"指数"加权。

EWMA 是**一阶低通滤波器**，也是
[指数平滑](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md) 与控制图
EWMA 的基础，见 [控制图 3σ CUSUM
EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)、[移动平均与加权平滑](1234_ML_Tasks_TimeSeries_Classical_MovingAverage.md)。

## 自适应滤波：LMS 与 RLS

设希望用输入向量 $\\mathbf x\_t$ 的线性组合逼近目标信号 $d\_t$（例如消除回声、噪声抵消、系统辨识）：

$$ \\hat d\_t=\\mathbf w\_t^{\\top}\\mathbf x\_t,\\qquad e\_t=d\_t-\\hat
d\_t $$

\*\*LMS（最小均方）\*\*按误差的瞬时梯度更新权重：

$$ \\mathbf w\_{t+1}=\\mathbf w\_t+\\mu,e\_t,\\mathbf x\_t $$

其中：

  - $\\mathbf w\_t$：滤波器权重向量；$\\mathbf x\_t$：输入（如最近若干个参考信号样本）；
  - $d\_t$：期望信号；$e\_t$：估计误差；
  - $\\mu\>0$：步长，决定收敛速度与稳态误差；稳定性要求 $\\mu$ 小于
    $2/\\lambda\_{\\max}$（$\\lambda\_{\\max}$ 为输入自相关矩阵的最大特征值）。

| 算法              | 复杂度      | 收敛            | 特点                      |
| --------------- | -------- | ------------- | ----------------------- |
| LMS             | $O(n)$   | 较慢，依赖步长与输入条件数 | 简单、鲁棒，广泛用于噪声消除          |
| NLMS（归一化 LMS）   | $O(n)$   | 对输入功率变化稳健     | 步长按输入能量归一化              |
| **RLS（递归最小二乘）** | $O(n^2)$ | 快，对条件数不敏感     | 带遗忘因子 $\\lambda$ 跟踪时变系统 |
| 卡尔曼滤波           | 取决于状态维数  | 最优（线性高斯）      | 显式状态方程，见下               |

## 卡尔曼滤波视角

对线性高斯状态空间模型

$$ \\mathbf x\_t=\\mathbf F\\mathbf x\_{t-1}+\\mathbf w\_t,\\quad
\\mathbf w\_t\\sim\\mathcal N(0,\\mathbf Q);\\qquad \\mathbf
y\_t=\\mathbf H\\mathbf x\_t+\\mathbf v\_t,\\quad \\mathbf
v\_t\\sim\\mathcal N(0,\\mathbf R) $$

其中：

  - $\\mathbf x\_t$：隐状态（如水平、速度）；$\\mathbf y\_t$：观测；
  - $\\mathbf F$：状态转移矩阵；$\\mathbf H$：观测矩阵；
  - $\\mathbf Q$：过程噪声协方差（状态本身有多不确定）；$\\mathbf R$：观测噪声协方差（传感器有多嘈杂）。

卡尔曼滤波每一步做"**预测 + 更新**"，权衡对模型预测与新观测的信任：

$$ \\mathbf K\_t=\\mathbf P\_{t|t-1}\\mathbf H^{\\top}(\\mathbf
H\\mathbf P\_{t|t-1}\\mathbf H^{\\top}+\\mathbf R)^{-1},\\qquad
\\hat{\\mathbf x}*{t|t}=\\hat{\\mathbf x}*{t|t-1}+\\mathbf K\_t(\\mathbf
y\_t-\\mathbf H\\hat{\\mathbf x}\_{t|t-1}) $$

其中：

  - $\\hat{\\mathbf x}*{t|t-1}$、$\\mathbf P*{t|t-1}$：预测的状态与协方差；
  - $\\mathbf K\_t$：卡尔曼增益，$\\mathbf R$ 越大（观测越不可靠）增益越小，越相信模型；
  - $\\mathbf y\_t-\\mathbf H\\hat{\\mathbf
    x}\_{t|t-1}$：新息（innovation），观测与预测之差。

**自适应**体现在：增益 $\\mathbf K\_t$ 每步依据当前不确定性重新计算。若 $\\mathbf Q,\\mathbf R$
也未知，可用**自适应卡尔曼**（估计噪声协方差）或 EM。**局部水平模型**（$\\mathbf F=1$）的卡尔曼滤波稳态等价于
EWMA，见 [状态空间与 Kalman
滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)。

``` mermaid
flowchart LR
    X["上一步估计 x 与 P"] --> P["预测 x 的先验 P 增大"]
    P --> K["计算增益 K 依据 P 与 R"]
    Z["新观测 y"] --> U["更新 以新息修正"]
    K --> U
    U --> X
```

图中：每步先预测（不确定性增大），再用新观测更新（不确定性减小）；增益 $K$
在两者间权衡。结论：噪声大的传感器自动被"打折"，状态突变时增益会升高以更快跟上。

## 其他常用平滑器

| 方法             | 做法                           | 适用                                                                |
| -------------- | ---------------------------- | ----------------------------------------------------------------- |
| Savitzky-Golay | 滑动窗口内做低阶多项式最小二乘拟合            | 保留峰形（谱线、波形）的同时平滑                                                  |
| LOESS / LOWESS | 局部加权回归                       | STL 分解的趋势估计，见 [季节 趋势分解 STL](1230_ML_Tasks_TimeSeries_Data_STL.md) |
| 中值滤波           | 窗口内取中位数                      | 去除脉冲噪声（毛刺），保边                                                     |
| Hampel 滤波      | 与窗口中位数偏离超过 $k\\cdot$MAD 的点替换 | 离群点处理，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)    |
| 样条平滑           | 平滑样条/三次样条                    | 离线趋势提取                                                            |
| 高斯平滑           | 高斯核卷积                        | 图像与信号通用                                                           |

``` python
import numpy as np
from scipy.signal import savgol_filter, medfilt
y_sg  = savgol_filter(y, window_length=21, polyorder=3)      # 窗口必须是奇数
y_med = medfilt(y, kernel_size=5)
y_ew  = pd.Series(y).ewm(alpha=0.2, adjust=False).mean()
# 卡尔曼：pykalman / statsmodels.tsa.statespace.UnobservedComponents
```

## 用途与注意事项

1.  **特征构造**：平滑得到的趋势/水平常用于特征，但必须用**因果滤波**（EWMA、滚动均值），不能用双侧平滑，见 [滞后 滚动 日历
    傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
2.  **预处理**：去毛刺（Hampel/中值）后再建模；
3.  **延迟 vs 平滑度**：滤波器越平滑滞后越大，实时告警要权衡；
4.  **边界效应**：序列两端缺乏足够邻域，平滑结果不可靠；
5.  **不要过度平滑**：会抹掉真实的短期结构与突变，影响异常检测；
6.  自适应算法需要**调步长/遗忘因子**，并监控稳定性；
7.  信号处理背景见 [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。

## Reference

  - [Haykin, Adaptive Filter Theory (5th
    ed.)](https://www.pearson.com/en-us/subject-catalog/p/adaptive-filter-theory/P200000003440)
  - [Kalman, A New Approach to Linear Filtering and Prediction Problems
    (1960)](https://doi.org/10.1115/1.3662552)
  - [Savitzky & Golay, Smoothing and differentiation of data by
    simplified least squares procedures (Analytical
    Chemistry, 1964)](https://doi.org/10.1021/ac60214a047)
