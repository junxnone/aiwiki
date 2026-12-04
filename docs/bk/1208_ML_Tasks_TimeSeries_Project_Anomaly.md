-----

| Title     | ML Tasks TimeSeries Project Anomaly                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:59:36Z`                                 |
| Updated @ | `2026-12-04T03:51:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1208) |

-----

# 工业项目 设备异常检测

用一个贴近工业现场的项目走完**时间序列异常检测**的落地流程：采集 → 清洗 → 基线 → 模型 → 阈值 → 评估 → 告警 →
运营。与学术基准的最大区别是：**没有（可靠）标签、工况多变、误报代价高、结果要能让运维人员信服**。场景背景见
[工业设备预测性维护](1202_ML_Tasks_TimeSeries_Scenario_Maintenance.md)，方法总览见
[时间序列异常检测](0609_ML_Tasks_TimeSeries_Anomaly.md)。

## 项目目标与约束

| 项  | 示例                                   |
| -- | ------------------------------------ |
| 对象 | 一批同型号泵或风机，每台 6\~20 个传感器（振动、温度、电流、压力） |
| 目标 | 提前发现退化，给出可用的提前量；每周误报不超过 N 次          |
| 数据 | 3\~12 个月历史，故障记录很少，工单时间不精确            |
| 约束 | 边缘网关算力有限；需要解释"哪个通道异常"                |

## 项目路线

``` mermaid
flowchart LR
    A["1 数据盘点 与 对齐工单"] --> B["2 清洗 工况标注"]
    B --> C["3 统计基线 控制图"]
    C --> D["4 无监督模型 重构 预测"]
    D --> E["5 阈值 与 告警规则"]
    E --> F["6 回放评估 事件级指标"]
    F --> G["7 试运行 反馈闭环"]
```

图中：七步先打基础（数据与工况），再从简单基线到复杂模型，最后用回放评估与试运行验证。要点：**统计基线必须先做**，它既是对照，也常常已满足需求。

### 1 数据盘点与对齐

  - 梳理传感器清单、采样率、单位、停机/维修记录；
  - 把工单（故障、检修）对齐到时间线，标出**已知故障前的窗口**用于评估，不用于训练；
  - 注意时钟漂移、时区，见 [重采样
    对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)。

### 2 清洗与工况标注

  - 去掉停机、启动、传感器掉线片段，见
    [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)、[异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
  - **工况**（转速、负载、环境温度）作为条件：同一工况内建基线，或把工况作为协变量；
  - 归一化：按设备或按工况做稳健标准化，见 [RevIN
    可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。

### 3 统计基线

  - 单通道 3σ/EWMA/CUSUM 控制图，见 [控制图 3σ CUSUM
    EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)；
  - 多通道 PCA 残差（T² 与 SPE 统计量），见 [PCA
    与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md)。

### 4 无监督深度/机器学习模型

| 方法                     | 说明                                                                                                                                      |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Isolation Forest / LOF | 窗口特征上的通用检测器，见 [Isolation Forest](0733_ML_OML_IsolationForest.md)、[距离与密度方法 LOF kNN](1300_ML_Tasks_TimeSeries_Anomaly_DistanceDensity.md) |
| 重构类                    | LSTM-AE、USAD，见 [重构类 USAD 与 LSTM-AE](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)                                                 |
| 预测类 / 关联类              | 预测误差，[TranAD](0649_ML_Tasks_TimeSeries_Anomaly_TranAD.md)、[Anomaly Transformer](0648_ML_Tasks_TimeSeries_Anomaly_AnomalyTransformer.md) |
| 子序列方法                  | Matrix Profile，见 [Matrix Profile 子序列异常](1302_ML_Tasks_TimeSeries_Anomaly_MatrixProfile.md)                                              |

建议只在基线不够时才引入深度模型，并保持**同一数据、同一阈值策略**对比。

### 5 阈值与告警规则

  - 阈值用**训练期（正常）分数分布**确定，如 POT/极值理论或分位数，见 [阈值选择 POT
    与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)；
  - 告警规则：连续 $k$ 个窗口超限才告警；多通道投票；冷却时间；
  - 降噪与根因提示，见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。

### 6 回放评估

用历史数据按时间顺序回放，计算：

| 指标       | 含义              |
| -------- | --------------- |
| 事件召回     | 已知故障中有多少在故障前被告警 |
| 提前量      | 首次告警到故障发生的时间    |
| 误报率      | 每台设备每周的无故障告警次数  |
| 精确率（事件级） | 告警中有多少对应真实问题    |

**不要用逐点 F1 加点调整（PA）**，它会严重高估性能，见 [点调整 PA 的陷阱与 VUS
指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)、[异常检测评估指标](0711_ML_Metrics_Anomaly.md)。

### 7 试运行与反馈

  - 影子模式运行（只记录不通知），统计误报来源；
  - 告警附带证据：异常通道、偏离幅度、对应时段曲线；
  - 运维反馈（是否真问题）回流为标签，逐步引入半监督；
  - 设备大修、工况变化后重建基线，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## 工程化

| 环节    | 要点                                                                                                                                                     |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 部署    | 边缘网关或云端；模型量化与导出见 [OpenVINO 部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md)、[边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md) |
| 监控    | 监控模型自身（分数分布漂移、告警量），见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)                                                                   |
| 数据管道  | 特征与基线的版本管理，见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)                                                                         |
| 数据集参考 | [异常检测基准 SMD MSL SWaT UCR-Anomaly](1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks.md)                                                                  |

## 常见坑

1.  把"工况切换"当异常，导致大量误报；
2.  用有故障的数据训练"正常模型"，污染基线；
3.  评估时阈值在测试集上调；
4.  只汇报召回，不汇报误报；
5.  没有留人工复核环节。

## 验收标准

| 检查项 | 达标线（建议）                                                                       |
| --- | ----------------------------------------------------------------------------- |
| 基线  | 控制图、孤立森林、PCA 残差或 Matrix Profile 中至少两种                                         |
| 评估  | 事件级 F1 与 VUS（不使用点调整），含检测延迟                                                    |
| 阈值  | 阈值只由正常期数据决定，不用测试标签                                                            |
| 误报  | 给出每日误报数，并与值班容忍度对比                                                             |
| 告警  | 有去抖、聚合和抑制策略，见 [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md) |
| 回溯  | 在历史故障上回放，给出提前量与漏报清单                                                           |

表后说明：异常检测项目最容易在"评估口径"上自我感觉良好，验收标准要对准真实运维成本。

## Reference

  - [SWaT / WADI
    水处理测试床数据](https://itrust.sutd.edu.sg/itrust-labs_datasets/)
  - [Kim et al., Towards a Rigorous Evaluation of Time-series Anomaly
    Detection (AAAI 2022,
    arXiv 2109.05257)](https://arxiv.org/abs/2109.05257)
  - [时间序列异常检测总览](0609_ML_Tasks_TimeSeries_Anomaly.md)
