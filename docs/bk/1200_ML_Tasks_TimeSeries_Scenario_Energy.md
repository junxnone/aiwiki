-----

| Title     | ML Tasks TimeSeries Scenario Energy                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:51:19Z`                                 |
| Updated @ | `2026-12-03T02:51:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1200) |

-----

# 能源负荷与新能源出力预测

电力系统要求**发电与用电实时平衡**，电力无法大规模经济存储，所以预测直接决定**调度、备用容量、电价、交易**。主要预测对象有：**用电负荷**（居民、工商业、区域总负荷）、**风电/光伏出力**、**电价**。它的特点是**多周期强季节、对气象敏感、对不确定性要求高**。任务背景见
[时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 预测对象与时间尺度

| 对象      | 典型粒度     | 主要驱动              | 难点             |
| ------- | -------- | ----------------- | -------------- |
| 系统/区域负荷 | 15 分钟、小时 | 日历（工作日、节假日）、气温、湿度 | 极端天气、节假日效应     |
| 户用/楼宇负荷 | 15 分钟到小时 | 居民行为、设备           | 单户波动大，更随机      |
| 风电出力    | 15 分钟到天  | 风速、风向、风机状态        | 对风速的三次方敏感，非线性强 |
| 光伏出力    | 15 分钟到天  | 太阳辐照度、云量、温度       | 云引起的快速变化；夜间为零  |
| 电价      | 小时       | 负荷、燃料价格、新能源占比     | 尖峰、负价格、结构突变    |

表后说明：各列依次为对象、粒度、驱动因素、难点。负荷由日历与气温主导；风光出力受气象决定，所以**数值天气预报（NWP）是关键的未来已知协变量**。

## 时间尺度与方法

| 尺度  | 范围            | 用途           | 常用方法                                                                                                        |
| --- | ------------- | ------------ | ----------------------------------------------------------------------------------------------------------- |
| 超短期 | 分钟\~数小时       | 实时调频、新能源爬坡预警 | 自回归、小型深度模型、基于卫星/天空图                                                                                         |
| 短期  | 日前（24\~72 小时） | 日前调度、电力现货交易  | GBDT + 日历 + 气象，[TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)、[N-HiTS](0629_ML_Tasks_TimeSeries_Deep_NHiTS.md) |
| 中期  | 周\~月          | 检修计划、燃料采购    | 回归 + 季节，分解                                                                                                  |
| 长期  | 年             | 规划、容量扩建      | 情景分析、计量经济，见 [短期 中期 长期预测](1197_ML_Tasks_TimeSeries_Intro_Horizon.md)                                         |

## 负荷预测的核心特征

``` mermaid
flowchart LR
    L["历史负荷 滞后一天 一周"] --> M["全局模型 GBDT 或 深度"]
    C["日历 星期 节假日 小时"] --> M
    W["气象 气温 湿度 NWP 预报值"] --> M
    S["静态 区域 用户类型"] --> M
    M --> Q["分位数 或 样本 概率预测"]
```

图中：输入包括历史负荷滞后、日历、气象（训练用历史气象，预测用预报）、静态属性；输出是**概率预测**。结论：负荷模型的上限由**气象预报质量**与**日历处理**决定，模型结构次之，见
[滞后 滚动 日历
傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)、[节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md)。

要点：

  - **多季节性**：日内（24 小时）、周内（7 天）、年内；用傅里叶项或多季节模型处理，见 [TBATS
    与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md)；
  - **气温与负荷是非线性（U 型）**：冷热都会使负荷上升，要用非线性模型或分段特征；
  - **预报替代实际**：训练时若用事后实际气象，上线时用的是有误差的预报，需用**历史预报数据**训练或评估，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 新能源出力

  - 光伏出力 ≈ 辐照度 × 面积 × 效率，加上温度修正；先预测**晴空模型**再预测"云修正系数"是常用结构，夜间直接置零；
  - 风电出力由风速通过**功率曲线**（切入、额定、切出风速）决定，是分段非线性；
  - 概率预测对备用容量决策尤其重要：需要高分位数（如 90%、99%）来保证供电安全，见
    [点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)；
  - 新能源渗透率上升使\*\*净负荷（负荷减去新能源出力）\*\*成为调度关注的核心量。

## 评估

  - 指标：MAPE（负荷很少为零，MAPE 在这里可用）、MAE、RMSE、分位数损失、覆盖率，见 [MAE MSE RMSE
    与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)、[MAPE
    sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)；
  - **峰值误差**往往比平均误差更重要（峰值决定装机和备用）；
  - 评估要覆盖**极端天气日、节假日**，并按小时分层；
  - 公开基准：ETT、Electricity（321 用户）等，见 [ETT Electricity Weather Traffic
    长期预测基准](1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks.md)。

## 工程要点

1.  数据质量：计量缺失、状态异常（停电、限电）要标记，不能当作正常负荷训练；
2.  预测要**滚动更新**：每个调度周期用最新数据重预测；
3.  与决策衔接：预测→机组组合/市场报价，见
    [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)；
4.  监控：气象预报偏差大时自动提示放大不确定性，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## Reference

  - [Hong et al., Probabilistic electric load forecasting: A tutorial
    review (IJF 2016)](https://doi.org/10.1016/j.ijforecast.2015.11.011)
  - [Global Energy Forecasting Competition (GEFCom)
    系列](https://www.sciencedirect.com/journal/international-journal-of-forecasting)
  - [Open Power System Data](https://open-power-system-data.org/)
