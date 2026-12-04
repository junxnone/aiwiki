---
Title | ML Tasks TimeSeries Scenario Energy
-- | --
Created @ | `2026-12-03T02:51:19Z`
Updated @| `2026-12-04T02:58:45Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1200)

---
# 能源负荷与新能源出力预测

电力系统要求**发电与用电实时平衡**，电力无法大规模经济存储，所以预测直接决定**调度、备用容量、电价、交易**。主要预测对象有：**用电负荷**（居民、工商业、区域总负荷）、**风电/光伏出力**、**电价**。它的特点是**多周期强季节、对气象敏感、对不确定性要求高**。任务背景见 [时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 预测对象与时间尺度

| 对象 | 典型粒度 | 主要驱动 | 难点 |
| -- | -- | -- | -- |
| 系统/区域负荷 | 15 分钟、小时 | 日历（工作日、节假日）、气温、湿度 | 极端天气、节假日效应 |
| 户用/楼宇负荷 | 15 分钟到小时 | 居民行为、设备 | 单户波动大，更随机 |
| 风电出力 | 15 分钟到天 | 风速、风向、风机状态 | 对风速的三次方敏感，非线性强 |
| 光伏出力 | 15 分钟到天 | 太阳辐照度、云量、温度 | 云引起的快速变化；夜间为零 |
| 电价 | 小时 | 负荷、燃料价格、新能源占比 | 尖峰、负价格、结构突变 |

表后说明：各列依次为对象、粒度、驱动因素、难点。负荷由日历与气温主导；风光出力受气象决定，所以**数值天气预报（NWP）是关键的未来已知协变量**。

## 时间尺度与方法

| 尺度 | 范围 | 用途 | 常用方法 |
| -- | -- | -- | -- |
| 超短期 | 分钟~数小时 | 实时调频、新能源爬坡预警 | 自回归、小型深度模型、基于卫星/天空图 |
| 短期 | 日前（24~72 小时） | 日前调度、电力现货交易 | GBDT + 日历 + 气象，[TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)、[N-HiTS](0629_ML_Tasks_TimeSeries_Deep_NHiTS.md) |
| 中期 | 周~月 | 检修计划、燃料采购 | 回归 + 季节，分解 |
| 长期 | 年 | 规划、容量扩建 | 情景分析、计量经济，见 [短期 中期 长期预测](1197_ML_Tasks_TimeSeries_Intro_Horizon.md) |

## 负荷预测的核心特征

```mermaid
flowchart LR
    L["历史负荷 滞后一天 一周"] --> M["全局模型 GBDT 或 深度"]
    C["日历 星期 节假日 小时"] --> M
    W["气象 气温 湿度 NWP 预报值"] --> M
    S["静态 区域 用户类型"] --> M
    M --> Q["分位数 或 样本 概率预测"]
```

图中：输入包括历史负荷滞后、日历、气象（训练用历史气象，预测用预报）、静态属性；输出是**概率预测**。结论：负荷模型的上限由**气象预报质量**与**日历处理**决定，模型结构次之，见 [滞后 滚动 日历 傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)、[节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md)。

要点：

- **多季节性**：日内（24 小时）、周内（7 天）、年内；用傅里叶项或多季节模型处理，见 [TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md)；
- **气温与负荷是非线性（U 型）**：冷热都会使负荷上升，要用非线性模型或分段特征；
- **预报替代实际**：训练时若用事后实际气象，上线时用的是有误差的预报，需用**历史预报数据**训练或评估，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 新能源出力

- 光伏出力 ≈ 辐照度 × 面积 × 效率，加上温度修正；先预测**晴空模型**再预测"云修正系数"是常用结构，夜间直接置零；
- 风电出力由风速通过**功率曲线**（切入、额定、切出风速）决定，是分段非线性；
- 概率预测对备用容量决策尤其重要：需要高分位数（如 90%、99%）来保证供电安全，见 [点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)；
- 新能源渗透率上升使**净负荷（负荷减去新能源出力）**成为调度关注的核心量。

## 评估

- 指标：MAPE（负荷很少为零，MAPE 在这里可用）、MAE、RMSE、分位数损失、覆盖率，见 [MAE MSE RMSE 与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)、[MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)；
- **峰值误差**往往比平均误差更重要（峰值决定装机和备用）；
- 评估要覆盖**极端天气日、节假日**，并按小时分层；
- 公开基准：ETT、Electricity（321 用户）等，见 [ETT Electricity Weather Traffic 长期预测基准](1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks.md)。

## 工程要点

1. 数据质量：计量缺失、状态异常（停电、限电）要标记，不能当作正常负荷训练；
2. 预测要**滚动更新**：每个调度周期用最新数据重预测；
3. 与决策衔接：预测→机组组合/市场报价，见 [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)；
4. 监控：气象预报偏差大时自动提示放大不确定性，见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## 负荷与气象的关系

负荷对温度呈**V 形或 U 形**关系：气温低时取暖增加负荷，气温高时制冷增加负荷。常用**度日数**特征刻画：

$$
\text{HDD}_t=\max(0,\ T_{\text{base}}-T_t),\qquad \text{CDD}_t=\max(0,\ T_t-T_{\text{base}})
$$

其中 $T_t$ 为日（或小时）平均气温，$T_{\text{base}}$ 为舒适基准温度（常取 18℃ 或 65°F）；HDD 为取暖度日，CDD 为制冷度日。负荷的简化分解：

$$
L_t=L^{\text{base}}_t+\beta_h\,\text{HDD}_t+\beta_c\,\text{CDD}_t+\varepsilon_t
$$

其中 $L^{\text{base}}_t$ 为与温度无关的基础负荷（日、周、节假日模式），$\beta_h,\beta_c$ 为温度敏感系数。

| 气象特征 | 作用 | 注意 |
| -- | -- | -- |
| 温度及其滞后/滚动均值 | 建筑热惯性，影响延后 | 用温度**预报**而非实际值，回测要保留预报误差 |
| 湿度、体感温度 | 制冷负荷 | |
| 辐照度、云量 | 光伏出力 | 短时预测需卫星/天空图像 |
| 风速、风向 | 风电出力 | 功率曲线是三次非线性并有切入/切出风速 |
| 日出日落 | 照明负荷与光伏起止 | 可由日期与经纬度计算 |

表后说明：气象类协变量在预测时只能使用预报值，所以评估时要使用"当时发布的预报"，见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)。

## 尖峰与概率预测

电网容量按**峰值**配置，而非均值。因此需要对峰值日的预测与概率预测：

- 以分位数（P90/P95）评估峰值预测，见 [分位数损失 覆盖率 与 CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；
- 节假日与极端天气是误差的主要来源，要单独评估；
- 新能源出力的联合分布（多站点相关）需要样本路径，见 [概率预测评估 CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)。

## Reference

- [Hong et al., Probabilistic electric load forecasting: A tutorial review (IJF 2016)](https://doi.org/10.1016/j.ijforecast.2015.11.011)
- [Global Energy Forecasting Competition (GEFCom) 系列](https://www.sciencedirect.com/journal/international-journal-of-forecasting)
- [Open Power System Data](https://open-power-system-data.org/)

