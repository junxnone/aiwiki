-----

| Title     | ML Tasks TimeSeries Classical Diagnostics              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:25:39Z`                                 |
| Updated @ | `2026-12-03T03:25:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1238) |

-----

# 残差诊断

模型拟合完，第一件事不是看预测图，而是**检查残差**。残差 $e\_t=y\_t-\\hat y\_{t\\mid t-1}$
是模型"没解释掉的部分"。一个好模型的残差应当像**白噪声**：不含可预测的结构、方差稳定。如果残差里还有结构，说明模型有改进空间，**且预测区间也不可信**。本文列出诊断清单、读图方法与补救措施。统计检验细节见
[Ljung-Box 白噪声检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md)。

## 好残差的四个性质

| 性质            | 含义                            | 违反的后果                    |
| ------------- | ----------------------------- | ------------------------ |
| **零均值**       | $\\mathbb E\[e\_t\]=0$        | 预测系统性偏高/偏低，可以通过加常数改善     |
| **无自相关**      | 各滞后的 ACF 都近 0                 | 模型遗漏了可利用的信息，预测可进一步改善     |
| **方差稳定**（同方差） | $\\text{Var}(e\_t)$ 不随时间/水平变化 | 区间在某些时段偏窄/偏宽；需要变换或异方差模型  |
| **近似正态**      | 残差分布接近正态                      | 基于正态的预测区间不可靠；**点预测不受影响** |

前两条对**点预测**重要，后两条主要影响**预测区间**。

## 诊断四件套

``` python
res = sm.tsa.ARIMA(y, order=(1, 1, 1)).fit()
res.plot_diagnostics(figsize=(10, 8))      # 一次画出 4 张图
# 或自己画：
e = res.resid
# 1) 残差时序图  2) ACF  3) 直方图+核密度  4) QQ 图
```

``` mermaid
flowchart TD
    R["残差 e"] --> T["时序图 围绕 0 随机波动 无趋势 无周期"]
    R --> A["ACF 图 各滞后在置信带内"]
    R --> H["直方图 与 QQ 图 近似正态"]
    R --> V["残差平方 的 ACF 无波动聚集"]
    T --> F["结论 模型是否充分"]
    A --> F
    H --> F
    V --> F
```

图中：四个视角分别检验零均值与稳定性、自相关、正态性、异方差。结论：四项都通过，模型才"充分"；任何一项失败都指出具体的改进方向。

### 逐项解读与补救

| 现象                  | 说明         | 补救                                                                                     |
| ------------------- | ---------- | -------------------------------------------------------------------------------------- |
| 残差有趋势/水平漂移          | 趋势没捕捉      | 增加差分、趋势项，或改用带趋势的模型                                                                     |
| 残差有周期性（ACF 在季节滞后显著） | 季节没捕捉      | 加季节项/傅里叶项，见 [SARIMA 与 SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md)           |
| ACF 在低滞后显著          | AR/MA 阶数不足 | 增加 $p/q$，见 [模型定阶 ACF PACF 与信息准则](1237_ML_Tasks_TimeSeries_Classical_OrderSelection.md) |
| 方差随水平增大（喇叭形）        | 异方差（乘法效应）  | 对数/Box-Cox，见 [差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)             |
| 方差随时间聚集（波动聚集）       | ARCH 效应    | GARCH，见 [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)                |
| 个别大残差               | 异常值/事件     | 检查与处理，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)                         |
| QQ 图两端偏离直线          | 厚尾         | 用自助法或共形区间，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)             |
| 均值明显非零              | 偏差         | 加常数或偏差修正                                                                               |

## 统计检验

| 检验                         | 检验对象       | 看什么                                                                                          |
| -------------------------- | ---------- | -------------------------------------------------------------------------------------------- |
| Ljung-Box                  | 多个滞后的联合自相关 | p 值大 → 无自相关；注意扣除模型参数的自由度，见 [Ljung-Box 白噪声检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md) |
| ARCH-LM                    | 残差平方自相关    | 检测波动聚集                                                                                       |
| Jarque-Bera / Shapiro-Wilk | 正态性        | 样本大时过敏，结合 QQ 图                                                                               |
| 均值 t 检验                    | 零均值        |                                                                                              |
| Breusch-Pagan              | 异方差（回归残差）  |                                                                                              |

图与检验**互补**：图直观、能发现形态；检验给出量化依据，但样本大时对微小偏离也显著，应与"效应大小"一起看。

## 残差的几种定义

| 类型               | 定义                                        | 用途                     |
| ---------------- | ----------------------------------------- | ---------------------- |
| 创新残差（innovation） | $e\_t=y\_t-\\hat y\_{t\\mid t-1}$（一步预测误差） | 标准诊断对象                 |
| 标准化残差            | $e\_t/\\hat\\sigma\_t$                    | 比较尺度、识别异常值             |
| 变换尺度残差           | 变换后的尺度上的残差                                | 有 Box-Cox 时，诊断在变换尺度上进行 |
| 响应残差（response）   | 在原尺度上                                     | 解释业务误差                 |

对 ARMA/ETS 类模型，创新残差在模型正确时应为白噪声。

## 对机器学习与深度模型的残差诊断

GBDT、深度模型同样可以做：

1.  在\*\*验证集（时间上靠后）\*\*上计算一步/多步残差；
2.  看 ACF：**若残差仍有自相关**，说明还可利用的信息没被特征捕捉（缺滞后特征或季节），见 [滞后 滚动 日历
    傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
3.  看残差与特征/协变量的关系（散点），发现非线性或遗漏；
4.  分组（星期、小时、节假日）看残差均值：找系统性偏差，见
    [节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md)；
5.  看残差随预测值大小的变化：异方差；
6.  多步预测按 horizon 分别检查，见 [短期 中期
    长期预测](1197_ML_Tasks_TimeSeries_Intro_Horizon.md)。

## 残差诊断 ≠ 预测准确

通过残差检验只说明**模型形式合理**，不保证**样本外预测好**：

  - 复杂模型可以让样本内残差很"白"却过拟合；
  - 评估预测需要**样本外**滚动回测，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
  - 预测区间覆盖率要单独验证，见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)。

两者的关系：**先用残差诊断检查模型是否充分，再用回测评估预测性能**。

## 检查清单

1.  画残差时序图、ACF、直方图/QQ 图；
2.  Ljung-Box（正确的自由度）、ARCH-LM；
3.  方差是否稳定，必要时变换；
4.  标出个别大残差，核对原始数据与事件；
5.  若不通过，**一次只改一处**（加项、变换、处理异常），重新拟合再检查；
6.  通过后做回测并与基线比较，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)。

## Reference

  - [Forecasting: Principles and Practice - Residual
    diagnostics](https://otexts.com/fpp3/diagnostics.html)
  - [Box & Pierce, Distribution of residual autocorrelations in
    autoregressive-integrated moving average time series models
    (JASA, 1970)](https://doi.org/10.1080/01621459.1970.10481180)
  - [statsmodels -
    plot\_diagnostics](https://www.statsmodels.org/stable/generated/statsmodels.tsa.arima.model.ARIMAResults.plot_diagnostics.html)
