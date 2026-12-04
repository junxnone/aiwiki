-----

| Title     | ML Tasks TimeSeries Project Energy                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:59:25Z`                                 |
| Updated @ | `2026-12-04T03:51:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1206) |

-----

# 入门项目 电力负荷预测

用一个完整的小项目把时间序列预测的**流程**走一遍：取数据 → 探索 → 基线 → 统计模型 → GBDT → 深度模型 → 评估 →
汇报。电力负荷数据**周期规律清晰、公开数据多、气象协变量易取**，非常适合入门。本文是动手清单，各步骤的原理在对应文章里。场景背景见
[能源负荷与新能源出力预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)。

## 目标与数据

  - **目标**：预测未来 24 小时的小时级用电负荷（日前预测）；
  - **数据**：任选一个公开数据集——ETT（变压器温度与负荷）、Electricity（321 用户的用电）、UCI Household
    Power、各地区公开负荷（如 PJM），见 [ETT Electricity Weather Traffic
    长期预测基准](1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks.md)、[时间序列数据集](0623_Datasets_TS.md)；
  - **协变量**：日历（小时、星期、节假日）、气温（若有）。

## 项目步骤

``` mermaid
flowchart LR
    D["1 取数据 与 检查缺失"] --> E["2 探索 周期 趋势 异常"]
    E --> B["3 基线 季节朴素"]
    B --> S["4 统计 ETS ARIMA"]
    S --> G["5 GBDT 全局 特征"]
    G --> N["6 深度 NHiTS PatchTST"]
    N --> V["7 回测 评估 对比"]
    V --> R["8 汇报 与 复盘"]
```

图中：八步从数据到汇报，每一步都应该产出可检查的结果（图或表）。要点：**基线和评估放在前面**，深度模型最后才上。

### 1 取数据

``` python
import pandas as pd
df = pd.read_csv("load.csv", parse_dates=["ts"]).set_index("ts").asfreq("h")   # 强制规则频率，缺失处出现 NaN
print(df.isna().sum(), df.index.min(), df.index.max())
```

检查：时间戳是否连续、是否有重复、时区（夏令时跳变）、单位，见 [重采样
对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)、[缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)。

### 2 探索

  - 画整体曲线、按小时/星期的均值曲线（日内、周内模式）、箱线图；
  - 画 ACF（滞后 24、168 应有高峰），见
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)；
  - 识别节假日效应与异常（停电、计量故障），见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
  - 做 STL 分解看趋势与季节强度，见 [季节 趋势分解
    STL](1230_ML_Tasks_TimeSeries_Data_STL.md)。

### 3 基线

最关键的一步，所有后续模型都要和它比：

``` python
# 季节朴素：预测值 = 一周前同一时刻（周季节）或一天前
y_hat = df["load"].shift(168)
```

见 [朴素 季节朴素 漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)。

### 4 统计模型

用 statsforecast 或 statsmodels 拟合 ETS、SARIMA（季节周期 24 或 168，较大周期用傅里叶项），见
[简单 Holt Holt-Winters 指数平滑与
ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)、[SARIMA 与
SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md)、[statsmodels 与
pmdarima](1319_ML_Tasks_TimeSeries_Tools_statsmodels.md)。

### 5 GBDT

特征：滞后 1、24、48、168 小时，滚动均值，小时/星期/节假日，气温；LightGBM 直接预测未来 24 步（每个 horizon
一个模型或多输出包装），见 [滞后 滚动 日历
傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)、[LightGBM
全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)。

### 6 深度模型

用 NeuralForecast 训练 N-HiTS、PatchTST（回看 168\~336 小时，预测 24），先小规模跑通，见
[statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)、[N-HiTS](0629_ML_Tasks_TimeSeries_Deep_NHiTS.md)、[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)。

### 7 评估

  - **时间切分**：最后 N 天做测试，倒数前面做验证；严禁随机切分；
  - 滚动起点回测 + 分 horizon 汇报 MAE/MAPE，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)、[MAE
    MSE RMSE 与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)；
  - 加一个**分位数输出**并检查覆盖率，见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)。

## 汇报模板

| 模型                | MAE | MAPE | 训练时间   | 推理时间 | 备注        |
| ----------------- | --- | ---- | ------ | ---- | --------- |
| 季节朴素（168）         | —   | —    | 0      | 极快   | 基线        |
| ETS / SARIMA      | —   | —    | 秒\~分   | 快    | 可解释       |
| LightGBM          | —   | —    | 分钟     | 快    | 协变量       |
| N-HiTS / PatchTST | —   | —    | 分钟\~小时 | 中    | 需要 GPU 更快 |

表中数值留空，由你的实验填写；解读要点是：**每个模型相对基线提升多少，代价是什么**。

## 常见坑

1.  时区/夏令时导致某天 23 或 25 个点；
2.  把"未来实际气温"作为特征，上线时只有预报，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
3.  只看平均误差，不看峰值时段；
4.  训练集有异常段（停电）却不处理；
5.  深度模型没有和基线对比。

## 延伸

  - 换成多变量长期预测基准复现，见 [进阶项目
    多变量长期预测基准复现](1207_ML_Tasks_TimeSeries_Project_LTSF.md)；
  - 加概率预测与误差监控，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## 验收标准

| 检查项  | 达标线（建议）                     |
| ---- | --------------------------- |
| 数据划分 | 严格按时间，测试集未参与任何调参            |
| 基线   | 季节朴素（日/周）已计算并作为门槛           |
| 精度   | 在测试期 MASE 低于季节朴素，且改善通过显著性检验 |
| 概率预测 | 80% 区间覆盖率在 75%–85% 内        |
| 节假日  | 节假日与非节假日分别汇报，节假日误差有解释       |
| 可复现  | 固定种子、记录数据版本与特征列表            |

表后说明：验收标准在项目开始前约定，能避免"做完再找指标"的偏差。

## Reference

  - [UCI Electricity Load
    Diagrams](https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014)
  - [Nixtla statsforecast / neuralforecast
    教程](https://nixtlaverse.nixtla.io/)
  - [Forecasting: Principles and Practice](https://otexts.com/fpp3/)
