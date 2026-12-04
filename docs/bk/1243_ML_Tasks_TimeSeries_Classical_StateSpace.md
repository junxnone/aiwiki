-----

| Title     | ML Tasks TimeSeries Classical StateSpace               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:26:06Z`                                 |
| Updated @ | `2026-12-04T02:54:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1243) |

-----

# 状态空间与 Kalman 滤波预测

**状态空间模型**（State Space
Model）把时间序列看作由一个**看不见的状态**演化而来：状态按动力学方程更新，观测是状态的带噪投影。它是**统一的框架**——ARIMA、指数平滑（ETS）、结构时间序列、回归与时变参数模型都能写成状态空间形式——并配有强大的算法
**Kalman 滤波**：递推估计状态、计算似然、处理缺失值、产生预测区间。**结构时间序列**（Structural Time
Series）则是直接用状态空间显式建模趋势、季节、周期、回归。相关滤波基础见
[自适应滤波与平滑](1217_ML_Tasks_TimeSeries_Math_AdaptiveFilter.md)。

## 线性高斯状态空间模型

$$ \\mathbf y\_t=\\mathbf Z\\boldsymbol\\alpha\_t+\\mathbf
d+\\boldsymbol\\varepsilon\_t,\\quad
\\boldsymbol\\varepsilon\_t\\sim\\mathcal N(0,\\mathbf H);\\qquad
\\boldsymbol\\alpha\_{t+1}=\\mathbf T\\boldsymbol\\alpha\_t+\\mathbf
c+\\mathbf R\\boldsymbol\\eta\_t,\\quad
\\boldsymbol\\eta\_t\\sim\\mathcal N(0,\\mathbf Q) $$

其中：

  - $\\boldsymbol\\alpha\_t$：隐状态（水平、斜率、季节、回归系数等的集合）；$\\mathbf y\_t$：观测；
  - 观测方程：$\\mathbf Z$ 把状态映射为观测，$\\mathbf H$ 是观测噪声协方差；
  - 状态方程：$\\mathbf T$ 是转移矩阵，$\\mathbf Q$
    是**状态噪声**协方差（状态本身随机演化的程度）；$\\mathbf
    R$ 选择噪声作用位置；
  - $\\mathbf d,\\mathbf c$：常数项。

**最简单的例子：局部水平模型**（$\\alpha\_t$ 是随机游走的水平，观测加噪声）：

$$ y\_t=\\mu\_t+\\varepsilon\_t,\\qquad \\mu\_{t+1}=\\mu\_t+\\eta\_t $$

其中 $\\mu\_t$ 是缓慢漂移的水平，$\\varepsilon\_t$ 观测噪声（方差
$\\sigma\_\\varepsilon^2$），$\\eta\_t$ 水平变化噪声（方差 $\\sigma\_\\eta^2$）。它的
Kalman 滤波稳态**等价于指数平滑**，平滑系数 $\\alpha$ 由信噪比
$\\sigma\_\\eta^2/\\sigma\_\\varepsilon^2$ 决定，见 [简单 Holt Holt-Winters
指数平滑与 ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)。

## Kalman 滤波

滤波按"**预测 → 更新**"递推：

$$ \\begin{aligned} \\text{预测：}\\ &
\\hat{\\boldsymbol\\alpha}*{t|t-1}=\\mathbf
T\\hat{\\boldsymbol\\alpha}*{t-1|t-1},\\quad \\mathbf
P\_{t|t-1}=\\mathbf T\\mathbf P\_{t-1|t-1}\\mathbf T^{\\top}+\\mathbf
R\\mathbf Q\\mathbf R^{\\top}\\ \\text{新息：}\\ & \\mathbf v\_t=\\mathbf
y\_t-\\mathbf Z\\hat{\\boldsymbol\\alpha}*{t|t-1},\\quad \\mathbf
F\_t=\\mathbf Z\\mathbf P*{t|t-1}\\mathbf Z^{\\top}+\\mathbf H\\
\\text{更新：}\\ & \\mathbf K\_t=\\mathbf P\_{t|t-1}\\mathbf
Z^{\\top}\\mathbf F\_t^{-1},\\quad
\\hat{\\boldsymbol\\alpha}*{t|t}=\\hat{\\boldsymbol\\alpha}*{t|t-1}+\\mathbf
K\_t\\mathbf v\_t,\\quad \\mathbf P\_{t|t}=(\\mathbf I-\\mathbf
K\_t\\mathbf Z)\\mathbf P\_{t|t-1} \\end{aligned} $$

其中：

  - $\\hat{\\boldsymbol\\alpha}*{t|t-1}$、$\\mathbf P*{t|t-1}$：用到 $t-1$
    的数据对状态的**预测均值与协方差**；
  - $\\mathbf v\_t$：**新息**（一步预测误差）；$\\mathbf F\_t$：新息协方差；
  - $\\mathbf K\_t$：卡尔曼增益，权衡"相信模型"与"相信新观测"；
  - $\\hat{\\boldsymbol\\alpha}*{t|t},\\mathbf P*{t|t}$：用到 $t$
    的数据的**滤波估计**。

关键性质：

| 性质                                                                                                                                                 | 意义                                     |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| **似然**：$\\ln L=-\\tfrac12\\sum\_t\\bigl(\\ln\\lvert\\mathbf F\_t\\rvert+\\mathbf v\_t^{\\top}\\mathbf F\_t^{-1}\\mathbf v\_t\\bigr)+\\text{const}$ | 通过新息分解得到，用于**最大似然估计**与 AIC/BIC         |
| **缺失值**                                                                                                                                            | 某时刻没观测，**跳过更新步**，只做预测，不确定性自然增大         |
| **预测**                                                                                                                                             | 滤波到 $T$ 后继续向前做"预测步"（不更新），得到 $h$ 步预测与方差 |
| **平滑**                                                                                                                                             | 反向 RTS 递推用全部数据估计过去状态，用于分解与填补           |
| **任意线性高斯结构**                                                                                                                                       | 同一套代码适用所有模型                            |

``` mermaid
flowchart LR
    S0["上一步状态估计"] --> P["预测步 状态与不确定性 推进一步"]
    P --> I["新观测 y 到达"]
    I --> U["更新步 增益 K 修正 状态估计"]
    U --> S0
    I -.->|"y 缺失 则跳过更新"| S0
```

图中：每步先预测再用新观测更新；若观测缺失则直接进入下一步预测。结论：Kalman 滤波**天然处理缺失与不规则数据**，见
[缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)。

## 统一的视角：经典模型都是状态空间

| 模型     | 状态空间表示                                                                                                       |
| ------ | ------------------------------------------------------------------------------------------------------------ |
| ARIMA  | 将 AR/MA 写成状态空间（Harvey 形式），statsmodels 的 ARIMA 即用它计算似然，见 [ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md) |
| ETS    | 状态：水平、趋势、季节；见 [简单 Holt Holt-Winters 指数平滑与 ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)           |
| 结构时间序列 | 状态：局部水平、局部趋势、季节、周期、回归系数                                                                                      |
| 时变系数回归 | 状态：回归系数随机游走                                                                                                  |
| 动态因子   | 状态：潜在公共因子，见 [动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md)                                    |

## 结构时间序列（Structural Time Series）

显式把序列拆为可解释成分，每个成分是一个状态：

$$ y\_t=\\mu\_t+\\gamma\_t+c\_t+\\boldsymbol\\beta\_t^{\\top}\\mathbf
x\_t+\\varepsilon\_t $$

其中：

  - $\\mu\_t$：趋势（局部水平 / 局部线性趋势，状态随机演化）；
  - $\\gamma\_t$：季节（虚拟变量式或傅里叶式，可随时间缓慢变化）；
  - $c\_t$：周期（循环成分，如经济周期）；
  - $\\boldsymbol\\beta\_t^{\\top}\\mathbf x\_t$：回归项（系数可固定或时变）；
  - $\\varepsilon\_t$：观测噪声。

各成分的**噪声方差**（$\\sigma\_\\eta^2,\\sigma\_\\xi^2,\\sigma\_\\omega^2$）由最大似然估计，决定成分"变化多快"：方差为
0 即该成分固定。

> **延伸阅读**：各成分状态方程、扩散初始化、滤波与平滑，以及 BSTS 与 CausalImpact，见
> [结构时间序列](1336_ML_Tasks_TimeSeries_Classical_StructuralTS.md)。

``` python
import statsmodels.api as sm

mod = sm.tsa.UnobservedComponents(y, level="local linear trend", seasonal=12,
                                  autoregressive=1, exog=X)         # 局部线性趋势 + 12 期季节 + AR(1)
res = mod.fit(disp=False)
print(res.summary())
res.plot_components()                                               # 趋势、季节等成分的平滑估计
fc = res.get_forecast(steps=24, exog=X_future)
pred, ci = fc.predicted_mean, fc.conf_int(alpha=0.2)
filtered = res.filtered_state[0]; smoothed = res.smoothed_state[0]  # 滤波 vs 平滑
```

其他工具：`statsmodels.tsa.statespace.MLEModel`（自定义模型）、`pykalman`、`dynamax`（JAX）、`TensorFlow
Probability STS`、R 的 `KFAS`、`bsts`（贝叶斯结构时间序列，Google CausalImpact 使用）。

## 优势与局限

| 优势                    | 局限                                                                           |
| --------------------- | ---------------------------------------------------------------------------- |
| 统一框架，可解释分量            | 线性高斯假设；非线性/非高斯需扩展 Kalman（EKF、UKF）、粒子滤波                                       |
| 缺失值、不规则采样自然处理         | 多季节、长周期状态多，估计较慢                                                              |
| 时变参数（系数、波动）           | 方差参数的似然面可能多峰，需要好的初值                                                          |
| 给出完整的不确定性（滤波/平滑/预测方差） | 对强异常值敏感，需稳健版本                                                                |
| 可加入协变量，做因果影响分析        | 大批量序列比 ETS/ARIMA 慢                                                           |
| 滤波是**因果**的，适合在线       | 平滑结果用到未来数据，不能直接做预测特征，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md) |

## 应用

  - **缺失填补与分解**：平滑状态估计，见 [季节 趋势分解
    STL](1230_ML_Tasks_TimeSeries_Data_STL.md) 的对照；
  - **在线跟踪**：传感器融合、目标跟踪；
  - **异常检测**：新息 $\\mathbf v\_t$ 的标准化绝对值大 → 异常，见 [控制图 3σ CUSUM
    EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)；
  - **预测**：与 ETS/ARIMA 同类，可加协变量；
  - **因果推断**：预测反事实，评估干预效果（CausalImpact）。

## Reference

  - [Durbin & Koopman, Time Series Analysis by State Space Methods (2nd
    ed.,
    Oxford, 2012)](https://global.oup.com/academic/product/time-series-analysis-by-state-space-methods-9780199641178)
  - [Harvey, Forecasting, Structural Time Series Models and the Kalman
    Filter (Cambridge, 1989)](https://doi.org/10.1017/CBO9781107049994)
  - [Forecasting: Principles and Practice - ETS and state
    space](https://otexts.com/fpp3/ets.html)
  - [statsmodels -
    UnobservedComponents](https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.structural.UnobservedComponents.html)
