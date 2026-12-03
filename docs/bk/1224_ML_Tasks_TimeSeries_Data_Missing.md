-----

| Title     | ML Tasks TimeSeries Data Missing                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:10:18Z`                                 |
| Updated @ | `2026-12-03T03:10:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1224) |

-----

# 缺失值与不规则采样

现实数据几乎都有缺失：传感器掉线、网络丢包、系统维护、人为未记录。时间序列又多一层麻烦——**缺失破坏了规则的时间网格**，滞后特征、季节分解、卷积/递归模型都默认等间隔、无空洞。处理缺失的第一步不是"怎么填"，而是**弄清它为什么缺**：缺失本身可能就是信号。时间轴整理见
[重采样 对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)。

## 缺失机制

| 机制           | 含义               | 例子                   | 对处理的影响             |
| ------------ | ---------------- | -------------------- | ------------------ |
| MCAR（完全随机缺失） | 缺失与任何变量无关        | 网络随机丢包               | 简单填补通常安全           |
| MAR（随机缺失）    | 缺失概率依赖**已观测**的变量 | 夜间设备休眠，缺失与时间段有关      | 条件于协变量的填补可行        |
| MNAR（非随机缺失）  | 缺失依赖**未观测的值本身**  | 传感器在极端高温时失灵；病人病情重时才测 | 填补有偏，缺失本身有信息，要建模机制 |

表后说明：从上到下，缺失越来越"有意义"、越难处理。医疗化验往往是 MNAR——**医生因为怀疑才安排测量**，"没测"本身就是信息。

## 缺失的形态

``` mermaid
flowchart TD
    M["缺失"] --> P["单点缺失 偶发丢点"]
    M --> B["连续缺失块 掉线一段时间"]
    M --> S["结构性缺失 夜间 周末 休眠"]
    M --> I["不规则采样 事件驱动 无固定网格"]
    P --> P2["插值 即可"]
    B --> B2["块长决定 短块插值 长块模型填补或丢弃"]
    S --> S2["季节模型 或 作为特征"]
    I --> I2["聚合到网格 或 连续时间模型"]
```

图中：四类缺失对应不同处理。结论：**块越长越不能用简单插值**（插值只是在两端之间画线，会抹掉块内的真实动态）。

## 先标记，再填补

**永远保留一个缺失指示变量**，因为"缺失"可能信息量很大：

``` python
import pandas as pd, numpy as np
df["power_missing"] = df["power"].isna().astype(int)                    # 缺失指示（mask）
df["gap_len"] = (df["power"].isna().groupby((~df["power"].isna()).cumsum()).cumsum())   # 当前连续缺失长度
print(df["power"].isna().mean())                                         # 整体缺失率
```

## 常用填补方法

| 方法                 | 做法                                                                     | 优点                                                                                 | 缺点                            |
| ------------------ | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ----------------------------- |
| 前向填充（`ffill`）      | 用上一个有效值                                                                | 因果，适合状态量（价格、设备状态）                                                                  | 长缺口会长时间复用旧值                   |
| 线性/时间插值            | 两端点间线性                                                                 | 平滑量好用                                                                              | **使用了未来端点**，预测任务里要防泄漏         |
| 样条/多项式             | 平滑曲线                                                                   | 平滑                                                                                 | 缺口长时振荡                        |
| 季节性填补              | 用上一周/上一天同时刻的值，或 STL 季节项                                                | 利用周期                                                                               | 周期被破坏时不准                      |
| 滚动均值/中位数           | 邻域统计                                                                   | 简单                                                                                 | 平滑过度                          |
| 均值/零填充             | 固定值                                                                    | 极简                                                                                 | 偏差大；零填充对**销量**可能正确，对**温度**则错误 |
| 状态空间 + Kalman 平滑   | 模型内处理缺失，给出不确定度                                                         | **原生处理缺失**，见 [状态空间与 Kalman 滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md) | 需要建模                          |
| 多变量方法（回归/KNN/MICE） | 利用其他通道填补                                                               | 有相关通道时准                                                                            | 通道间关系变化时失效                    |
| **深度/生成式填补**       | [CSDI](0647_ML_Tasks_TimeSeries_Generative_CSDI.md)、BRITS、SAITS、GP-VAE | 复杂模式、给出概率填补                                                                        | 成本高，需验证                       |

``` python
s = df["temp"]
s_ffill = s.ffill(limit=6)                               # 限制最长填充步数
s_lin   = s.interpolate(method="time", limit=6, limit_area="inside")
s_seas  = s.fillna(s.shift(24 * 7))                      # 用上周同时刻
# Kalman：statsmodels UnobservedComponents 对 NaN 原生支持
import statsmodels.api as sm
mod = sm.tsa.UnobservedComponents(s, level="local linear trend", seasonal=24).fit(disp=False)
s_smooth = mod.smoother_results.smoothed_state[0]        # 平滑后的水平
```

## 评估填补效果

不能在真缺失处评估（没有真值）。做法：**人为遮挡（mask）已知值**，用填补结果对比：

| 要点      | 说明                                                                                                         |
| ------- | ---------------------------------------------------------------------------------------------------------- |
| 遮挡模式要真实 | 随机遮挡单点 ≠ 真实的连续掉线块；应模拟实际的缺失块长度与结构                                                                           |
| 指标      | 遮挡位置的 MAE/RMSE；概率填补还要看覆盖率与 CRPS，见 [分位数损失 覆盖率 与 CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md) |
| 下游评估    | 填补后再做预测/检测，看**最终任务指标**是否变化                                                                                 |

## 预测任务里的特别注意

1.  **只能用因果填补**：线性插值使用未来端点，在训练特征里等同于泄漏；预测时刻的未来本来不可得。对"过去窗口"里的缺失，可以用因果方法（ffill、历史季节）；
2.  **训练与上线一致**：上线时缺失的处理方式必须与训练一致；
3.  **不要把填补值当真值评估**：评估预测时，在原始缺失位置**不计入误差**；
4.  **缺失率变化**：训练期缺失少、上线后缺失多，会造成性能下降，需监控，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)；
5.  GBDT 等模型**原生支持 NaN**（如 LightGBM），有时直接保留缺失比填补更好，见 [LightGBM
    全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)。

## 不规则采样

事件驱动数据（ICU 化验、日志、交易）没有固定网格。路线：

| 路线     | 做法                                                     |
| ------ | ------------------------------------------------------ |
| 聚合到网格  | 按小时/天聚合；缺失格子用 mask + 填补；最常见                            |
| 保留时间间隔 | 把 $\\Delta t$（距上次观测的时间）作为特征，GRU-D 让隐状态按 $\\Delta t$ 衰减 |
| 连续时间模型 | Neural ODE、Neural CDE、连续时间 Transformer                 |
| 点过程    | 事件发生时刻本身就是目标，如 Hawkes 过程                               |
| 时间编码   | 用连续时间的位置编码（如 Time2Vec）输入注意力                            |

医疗场景见 [医疗信号 ECG EEG 分类](1204_ML_Tasks_TimeSeries_Scenario_Medical.md)。

## 常见错误

  - 不看缺失机制就填补；
  - 缺失块很长仍用线性插值，生成"一条直线"；
  - 用全序列均值填补（均值包含未来）；
  - 把零当缺失或把缺失当零（销量里"0"与"缺货/未录入"含义不同）；
  - 先填补再划分训练/测试集，使统计量泄漏；
  - 没有记录缺失指示。

## Reference

  - [Rubin, Inference and missing data
    (Biometrika, 1976)](https://doi.org/10.1093/biomet/63.3.581)
  - [Che et al., Recurrent Neural Networks for Multivariate Time Series
    with Missing Values (GRU-D,
    arXiv 1606.01865)](https://arxiv.org/abs/1606.01865)
  - [Tashiro et al., CSDI
    (arXiv 2107.03502)](https://arxiv.org/abs/2107.03502)
  - [Forecasting: Principles and Practice - Missing values and
    outliers](https://otexts.com/fpp3/missing-outliers.html)
