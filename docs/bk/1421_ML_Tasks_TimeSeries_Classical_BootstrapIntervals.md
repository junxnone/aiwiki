-----

| Title     | ML Tasks TimeSeries Classical BootstrapIntervals       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:14:34Z`                                 |
| Updated @ | `2026-12-04T10:14:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1421) |

-----

# 预测区间的 bootstrap

经典预测区间（ARIMA、ETS
的解析公式）建立在**残差高斯、白噪声、模型正确**之上，并且**不包含参数估计不确定性**。当残差厚尾、偏态、异方差，或模型含非线性（乘性误差、阈值、机器学习）时，解析区间失真。**Bootstrap
预测区间**通过**重抽样残差**模拟未来路径，得到经验分位数，**无需正态假设**，也适用于没有闭式方差的模型。本文介绍残差
bootstrap、多步路径模拟、计入参数不确定性（双 bootstrap）、块 bootstrap 与评估。理论基础见
[块自助法与时序自助法](1362_ML_Tasks_TimeSeries_Math_BlockBootstrap.md)。

## 为什么解析区间不够

| 问题                          | 解析区间     | Bootstrap          |
| --------------------------- | -------- | ------------------ |
| 残差非正态（偏态、厚尾）                | 对称高斯区间不准 | 从**经验残差分布**抽样，保留形状 |
| 模型非线性（乘性 ETS、TAR、GBDT 递归预测） | 无闭式      | 直接模拟路径             |
| 方差随时间变（GARCH）               | 常数方差不对   | 对标准化残差重抽样，用波动模型递推  |
| 参数不确定性                      | 通常忽略     | 双 bootstrap 可纳入    |
| 多步路径联合                      | 只给边际区间   | 保留路径相关性            |

## 残差 bootstrap：算法

以 ARIMA/ETS 等有"一步预测新息"的模型为例。

``` mermaid
flowchart TD
    A["拟合模型 得到 残差 e_t"] --> B["对残差 有放回抽样 e_star"]
    B --> C["用模型递推 在预测期 加入 e_star 得到 未来路径"]
    C --> D["重复 B 次 得到 B 条 未来路径"]
    D --> E["各步 取 分位数 得 区间"]
```

图中：拟合 → 抽残差 → 模拟路径 → 取分位数。结论：区间由**模拟样本的经验分位数**给出，路径之间的相关性自然保留。

步骤：

1.  拟合模型，得到**一步预测残差** $\\hat e\_t$（用 **ETS 的新息**或 ARIMA 的新息，注意用标准化形式）；
2.  对 $h=1,\\dots,H$：抽取 $e^{*}\_{T+h}$（从 ${\\hat e\_t}$ 有放回），用模型的递推式生成
    $y^{*}*{T+h}=\\hat f(y^{\*}*{T+h-1},\\dots)+e^{\*}\_{T+h}$；
3.  重复 $B$ 次（如 1000）得到 ${y^{\*(b)}\_{T+h}}$；
4.  对每个 $h$ 取分位数：$80%$ 区间为 $\[q\_{0.1},q\_{0.9}\]$。

区间：

$$ \\bigl\[,\\hat y\_{T+h\\mid T}^{*(\\alpha/2)},\\ \\hat y\_{T+h\\mid
T}^{*(1-\\alpha/2)},\\bigr\] $$

其中 $\\hat y^{\*(\\cdot)}$ 为 $B$ 条模拟路径在第 $h$
步的经验分位数。**注意**：模拟起点要用**真实历史**，不是平滑值。

## 计入参数不确定性

上面的做法只考虑了**未来新息**的不确定性，没有考虑**参数估计误差**。更完整的**双 bootstrap（sieve/parametric
bootstrap）**：

1.  对原序列做 bootstrap，生成**重抽样序列** $y^{\*}$（用拟合模型 + 残差抽样生成整条历史）；
2.  在 $y^{\*}$ 上**重新估计参数**；
3.  用新参数对**真实历史末端**做预测并模拟未来新息；
4.  汇总。

好处：区间更宽、更贴近实际覆盖率（尤其短序列、参数不稳时）；代价：计算量 $B\\times$ 估计。

## 变体与适用

| 变体                         | 说明                                                                                                      | 适用                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------- |
| **残差 bootstrap**（i.i.d.）   | 假设残差无相关                                                                                                 | 模型充分，残差近似白噪声            |
| **块 bootstrap**（移动块/平稳块）   | 对残差按块抽样，保留残差相关                                                                                          | 残差仍有短相关                 |
| **Wild bootstrap**         | 残差乘以随机权重                                                                                                | 异方差                     |
| **标准化残差 bootstrap（GARCH）** | 抽标准化残差，用波动模型缩放                                                                                          | 波动聚集                    |
| **集成/分位数 bootstrap（机器学习）** | 对数据窗口自助训练多个模型，各自预测，取分位数                                                                                 | GBDT、神经网络；纳入模型不确定性（偏低估） |
| **bagging 式预测**            | STL 分解后对残差块 bootstrap 生成多序列，各自预测再平均，见 [合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md) | 提升点预测与区间                |

## 评估区间质量

不要想当然认为 bootstrap 区间是对的：

1.  **覆盖率**：滚动起点回测中名义 80% 区间的实际覆盖，按步长分，见 [PIT
    直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)；
2.  **宽度/锐度**与 **Winkler 评分**，见 [区间评分 Winkler 与
    MSIS](1397_ML_Tasks_TimeSeries_Metrics_WinklerMSIS.md)；
3.  与解析区间、共形区间比较，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
4.  **欠覆盖**常见原因：忽略参数不确定性、模型误设、结构变化。

经验：bootstrap
区间对**残差分布形状**有改善，但**对模型误设无能为力**——模型错了，区间依旧偏窄；此时需要**共形校准**补救，见
[时序共形 ACI 与
EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)。

## 实现要点

| 要点    | 说明                                                                                           |
| ----- | -------------------------------------------------------------------------------------------- |
| 抽样次数  | $B\\ge500$ 估计 95% 区间，分位数越极端需要越多                                                              |
| 残差中心化 | 先去均值，避免偏差引入                                                                                  |
| 乘性模型  | 对**相对残差**抽样，保持正值                                                                             |
| 非负约束  | 模拟值裁剪或在对数尺度模拟                                                                                |
| 随机种子  | 固定，保证可复现                                                                                     |
| 路径输出  | 保存样本路径，用于联合决策与能量得分评估，见 [多变量能量得分与 Variogram](1396_ML_Tasks_TimeSeries_Metrics_EnergyScore.md) |

## 实务建议

1.  残差明显偏态/厚尾时用 bootstrap 替代正态区间；
2.  短序列用**双 bootstrap**；
3.  把区间评估纳入回测流程，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
4.  对"覆盖仍不足"的情况加一层共形校准。

## Reference

  - [Efron & Tibshirani, An Introduction to the Bootstrap (Chapman &
    Hall, 1993)](https://doi.org/10.1201/9780429246593)
  - [Pascual, Romo, Ruiz, Bootstrap predictive inference for ARIMA
    processes (Journal of Time Series
    Analysis, 2004)](https://doi.org/10.1111/j.1467-9892.2004.01963.x)
  - [Thombs & Schucany, Bootstrap Prediction Intervals for
    Autoregression
    (JASA, 1990)](https://doi.org/10.1080/01621459.1990.10474974)
  - [Hyndman & Athanasopoulos, FPP3 - Bootstrapping and
    bagging](https://otexts.com/fpp3/bootstrap.html)
  - [Bergmeir, Hyndman, Benítez, Bagging exponential smoothing methods
    using STL decomposition and Box-Cox transformation
    (IJF, 2016)](https://doi.org/10.1016/j.ijforecast.2015.07.002)
