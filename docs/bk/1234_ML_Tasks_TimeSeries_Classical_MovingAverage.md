-----

| Title     | ML Tasks TimeSeries Classical MovingAverage            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:19:38Z`                                 |
| Updated @ | `2026-12-03T03:19:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1234) |

-----

# 移动平均与加权平滑

**移动平均**（moving average,
MA）是时间序列里最古老、最常用的平滑工具：用窗口内的观测平均来代表局部水平，压制噪声、凸显趋势。它既是**数据探索**的工具，也是**特征**（滚动均值），还是更复杂模型（指数平滑、STL）的构件。要注意本文的"移动平均"指**数据平滑**，不是
ARMA 里的 MA（移动平均**模型**，见 [AR MA ARMA
的识别与估计](1235_ML_Tasks_TimeSeries_Classical_ARMA.md)）。信号处理视角见
[自适应滤波与平滑](1217_ML_Tasks_TimeSeries_Math_AdaptiveFilter.md)。

## 简单移动平均（SMA）

**尾随（因果）移动平均**，窗口 $w$：

$$ \\hat\\ell\_t=\\frac1w\\sum\_{i=0}^{w-1}y\_{t-i} $$

**居中移动平均**（用于分解，窗口 $2k+1$）：

$$ \\hat T\_t=\\frac1{2k+1}\\sum\_{j=-k}^{k}y\_{t+j} $$

其中：

  - $y\_t$：观测；$w$：窗口长度；$k$：半窗口；
  - $\\hat\\ell\_t$、$\\hat T\_t$：平滑后的水平/趋势估计；
  - 尾随版本只用过去，可用于实时与特征；居中版本对称、无相位滞后，但**需要未来数据**，只适合离线分析，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

| 特性      | 说明                                         |
| ------- | ------------------------------------------ |
| 窗口越大    | 越平滑，但响应越慢（滞后约 $(w-1)/2$ 步）                 |
| 窗口取季节周期 | 窗口长度等于周期 $m$ 时，季节成分被**整体抹平**，剩下趋势（经典分解的原理） |
| 端点      | 居中平滑在序列两端缺少完整窗口，结果缺失或用不完整窗口                |
| 偶数周期    | 需要 $2\\times m$ 移动平均使窗口居中                  |

``` python
import pandas as pd
sma  = y.rolling(window=7).mean()                          # 尾随：只用过去（含当前）
cma  = y.rolling(window=7, center=True).mean()             # 居中：用了未来，只离线用
sma_f = y.shift(1).rolling(7).mean()                       # 作为预测特征：先 shift，避免包含目标本身
```

## 加权移动平均与指数平滑

给近期观测更大权重：

$$ \\hat\\ell\_t=\\sum\_{i=0}^{w-1}a\_i,y\_{t-i},\\qquad \\sum\_i
a\_i=1,\\ a\_0\\ge a\_1\\ge\\cdots $$

其中 $a\_i$ 是第 $i$ 个滞后的权重，权重递减表示"越近越重要"。当 $a\_i$ 按**几何级数衰减**
$a\_i=\\alpha(1-\\alpha)^i$ 时就得到**指数加权移动平均（EWMA）**：

$$ \\hat\\ell\_t=\\alpha y\_t+(1-\\alpha)\\hat\\ell\_{t-1} $$

其中 $\\alpha\\in(0,1\]$ 是平滑系数：越大越重视新数据（响应快、噪声大），越小越平滑。这是指数平滑家族的起点，见 [简单
Holt Holt-Winters 指数平滑与
ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)。

| 方法                   | 权重形态        | 特点                                |
| -------------------- | ----------- | --------------------------------- |
| SMA                  | 窗口内等权，窗外为 0 | 简单；窗口边缘权重突变，旧点掉出窗口时会"跳变"          |
| WMA（线性加权）            | 线性递减        | 近期更重                              |
| **EWMA**             | 几何衰减，无限窗口   | **递推、$O(1)$ 内存**，在线友好             |
| Hull/三角/Henderson 滤波 | 精心设计的权重     | 保留趋势形状、减少滞后；Henderson 用于官方统计的趋势提取 |

``` python
ewma = y.ewm(alpha=0.2, adjust=False).mean()               # 指数加权
ewma_span = y.ewm(span=20, adjust=False).mean()            # span 与 alpha 的关系：alpha = 2/(span+1)
wma_w = np.arange(1, 8); wma = y.rolling(7).apply(lambda x: np.dot(x, wma_w) / wma_w.sum(), raw=True)
```

## 在各处的用途

``` mermaid
flowchart TD
    M["移动平均 加权平滑"] --> E["探索 看趋势 看水平"]
    M --> F["特征 滚动均值 滚动标准差 供 GBDT 深度模型"]
    M --> B["基线 移动平均预测 最近 w 点的均值"]
    M --> D["分解 经典分解 STL 的趋势估计"]
    M --> C["监控 EWMA 控制图 异常检测"]
    M --> I["深度模型内置分解 Autoformer DLinear"]
```

图中：移动平均有六类用途。结论：同一个工具，**因果与否**决定了它能不能做特征——探索与分解可以用居中版，特征与线上必须用尾随版。

  - **预测基线**：以最近 $w$ 点均值作为未来所有步的预测，适合围绕稳定水平波动的序列，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
  - **滚动特征**：滚动均值/标准差/最大最小，捕捉局部水平与波动，见 [滞后 滚动 日历
    傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
  - **经典分解**：趋势 = 周期窗口的居中移动平均，见 [季节 趋势分解
    STL](1230_ML_Tasks_TimeSeries_Data_STL.md)；
  - **监控**：EWMA 控制图检出小幅持续偏移，见 [控制图 3σ CUSUM
    EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)；
  - **深度模型**：[Autoformer](0636_ML_Tasks_TimeSeries_Deep_Autoformer.md)、[DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)
    用移动平均核做趋势-季节分解。

## 局限与陷阱

1.  **滞后**：尾随平均对趋势有系统性滞后，对拐点反应慢；趋势序列上，用 SMA 预测会**一直偏低/偏高**；
2.  **抹平短期结构**：窗口过大时真实的短期突变与周期被吞掉；
3.  **边界效应**：居中版本在端点不可靠；
4.  **Slutsky–Yule 效应**：对随机序列做移动平均会**制造出虚假的周期**，不要把平滑后的"周期"当成真实规律；
5.  **对异常值敏感**：均值受离群点影响，可用滚动**中位数**或 Hampel 替换，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
6.  **特征泄漏**：`rolling(...).mean()` 若包含当前目标行或未来窗口，就是泄漏，必须先 `shift`；
7.  **平滑后的序列不能再当原始观测评估**：指标要在原始观测上算。

## 窗口大小的选择

| 目标     | 窗口取法                       |
| ------ | -------------------------- |
| 去噪看趋势  | 取季节周期的整数倍（去除季节）或更大         |
| 监控小偏移  | EWMA $\\alpha$ 取 0.05\~0.3 |
| 作为预测基线 | 用滚动回测选 $w$                 |
| 特征     | 多个窗口并用（如 7、28、90），让模型自己选   |

## Reference

  - [Forecasting: Principles and Practice - Moving
    averages](https://otexts.com/fpp3/moving-averages.html)
  - [pandas - Windowing operations (rolling /
    ewm)](https://pandas.pydata.org/docs/user_guide/window.html)
  - [Roberts, Control chart tests based on geometric moving averages
    (Technometrics, 1959)](https://doi.org/10.1080/00401706.1959.10489860)
