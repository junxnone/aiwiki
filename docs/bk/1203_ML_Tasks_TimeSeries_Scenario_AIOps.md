-----

| Title     | ML Tasks TimeSeries Scenario AIOps                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:51:38Z`                                 |
| Updated @ | `2026-12-04T02:58:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1203) |

-----

# 云运维与容量规划

在云和互联网系统里，几乎所有运行状态都是时间序列：CPU、内存、QPS、延迟、错误率、磁盘、队列长度、日志计数。运维（AIOps）场景下的时序任务主要是：**容量预测与弹性伸缩、异常检测与告警、根因分析、事故预测**。特点是**数据量大、多周期季节明显（日、周）、业务事件（发布、促销）带来突变、对误报高度敏感**。任务背景见
[时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 任务与时间尺度

| 任务         | 时间尺度   | 输出        | 方法                                                           |
| ---------- | ------ | --------- | ------------------------------------------------------------ |
| 异常检测与告警    | 秒\~分钟  | 异常分数/告警   | 统计控制、重构/预测，见 [时间序列异常检测](0609_ML_Tasks_TimeSeries_Anomaly.md) |
| 短期预测与自动扩缩容 | 分钟\~小时 | 未来负载      | ETS、GBDT、轻量深度、基础模型                                           |
| 容量规划       | 周\~季度  | 资源需求、采购时间 | 趋势+季节分解、情景分析                                                 |
| 成本预测       | 天\~月   | 云账单       | 回归、分解                                                        |
| 根因分析       | 事故窗口   | 可疑指标/服务   | 多指标关联、因果推断                                                   |

## 数据的典型模式

| 模式           | 来源      | 处理                                                                                |
| ------------ | ------- | --------------------------------------------------------------------------------- |
| 日周期、周周期      | 用户作息    | 季节差分、多季节模型，见 [TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md)            |
| 趋势           | 业务增长    | 带趋势的 ETS/Prophet，见 [Prophet 与可加模型](1242_ML_Tasks_TimeSeries_Classical_Prophet.md) |
| 发布/变更引起的水平突变 | 部署、配置变更 | 突变点检测，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)                    |
| 促销、活动尖峰      | 运营事件    | 作为未来已知事件协变量                                                                       |
| 噪声、毛刺        | 采集抖动    | 平滑、聚合、中位数                                                                         |
| 缺失           | 采集或上报失败 | 见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)                           |

表后说明：左列是模式，中列是来源，右列是处理方式。运维数据与其他领域的最大区别是**变更事件与业务事件频繁**。

## 容量预测与弹性伸缩

目标是预测未来负载，提前准备资源，同时**避免过度配置**。

``` mermaid
flowchart LR
    M["监控指标 QPS CPU 内存"] --> F["预测 未来 H 分钟到小时负载 带分位数"]
    F --> P["容量策略 目标利用率 安全余量"]
    P --> S["扩缩容 预热实例 调度"]
    S --> M
```

图中：监控指标进入预测模块，输出带不确定性的未来负载；策略模块依据目标利用率和安全余量决定实例数；执行后产生新的指标形成闭环。要点：**用高分位数（如
95%）而不是均值做扩容决策**，因为欠配的代价（延迟升高、故障）通常高于多配的代价，见
[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)。

所需的资源量可近似表示为

$$ N = \\left\\lceil
\\frac{\\hat\\lambda\_{q}}{\\mu,\\rho}\\right\\rceil $$

其中：

  - $\\hat\\lambda\_q$：未来负载（如 QPS）的 $q$ 分位数预测；
  - $\\mu$：单个实例的处理能力（每秒可处理请求数）；
  - $\\rho\\in(0,1\]$：目标利用率（留出余量，例如 0.6\~0.7）；
  - $N$：需要的实例数，向上取整；$\\rho$ 越小越保守。

## 异常检测的现实问题

  - **告警疲劳**：误报多会让值班人员忽略真实告警，误报率比召回率更决定落地效果；
  - **阈值**：静态阈值无法适应周期与增长，需要动态阈值，见 [阈值选择 POT
    与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)；
  - **指标数量巨大**：每个服务数百指标，不能为每条人工调参，要靠**通用算法 + 自动化**；
  - **关联告警风暴**：一次故障触发大量指标同时异常，需要聚合与根因定位，见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)；
  - **评估**：看事件级的发现延迟与误报，而不是逐点，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## 方法选择

| 场景        | 建议                                                                                     |
| --------- | -------------------------------------------------------------------------------------- |
| 周期明显的单指标  | STL 分解 + 残差控制图，或 ETS                                                                   |
| 海量指标的通用检测 | 轻量统计 + 少量通用模型；基础模型零样本，见 [LLM 零样本异常检测](1305_ML_Tasks_TimeSeries_Anomaly_LLMZeroShot.md) |
| 需要概率区间    | 分位数 GBDT、共形预测，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)         |
| 多指标关联     | 多变量重构（[TranAD](0649_ML_Tasks_TimeSeries_Anomaly_TranAD.md)）或图方法                        |
| 业务事件已知    | 把事件日历作为协变量                                                                             |

## 工程要点

1.  先做**基线**（上周同时刻、季节朴素），很多容量场景它已足够，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
2.  预测要**每天/每小时滚动更新**，并监控预测误差，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)；
3.  发布变更后基线改变，需要触发重训或重置，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)；
4.  与决策衔接（扩缩容、采购），见
    [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)。

## 容量规划：利用率与延迟的非线性

服务延迟随利用率非线性上升。以最简单的 M/M/1 排队为例，平均响应时间为：

$$ W=\\frac{1}{\\mu-\\lambda}=\\frac{1/\\mu}{1-\\rho},\\qquad
\\rho=\\frac{\\lambda}{\\mu} $$

其中 $\\lambda$ 为到达率，$\\mu$ 为服务率，$\\rho$ 为利用率。$\\rho\\to1$
时延迟趋于无穷；$\\rho=0.5$ 时 $W=2/\\mu$，$\\rho=0.9$ 时
$W=10/\\mu$，$\\rho=0.95$ 时
$W=20/\\mu$。含义：**不能把容量刚好配到预测的峰值**，必须留出余量（headroom）。

容量需求的一个常用公式：

$$
C\_{\\text{need}}=\\frac{\\hat\\lambda\_{p}}{\\rho\_{\\text{target}}\\cdot\\mu\_{\\text{inst}}}
$$

其中 $\\hat\\lambda\_p$ 为预测流量的高分位数（如 P95），$\\rho\_{\\text{target}}$
为目标利用率（如 0.6\~0.7），$\\mu\_{\\text{inst}}$
为单实例处理能力。因此运维预测**必须输出高分位数**，而不是均值，见
[分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

## 弹性伸缩的控制环

``` mermaid
flowchart LR
    M["指标 流量 CPU"] --> P["预测 未来 5 至 60 分钟"]
    P --> D["决策 扩缩容 数量"]
    D --> A["执行 冷启动 延迟"]
    A --> M
```

图中：预测驱动的扩缩容形成闭环，执行存在冷启动延迟。结论：预测提前量必须**大于实例冷启动时间**，否则预测再准也来不及扩容；还要用**滞回与冷却**避免频繁抖动，见
[告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。

| 流量类型        | 预测要点                                                                      |
| ----------- | ------------------------------------------------------------------------- |
| 日/周周期       | 季节模型或全局 GBDT                                                              |
| 突发（促销、热点事件） | 事件日历 + 实时监控兜底                                                             |
| 缓慢增长        | 趋势外推，注意树模型不外推，见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md) |
| 发布/变更引起的台阶  | 变更事件特征，变点检测，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)      |

表后说明：不同流量形态对应不同的建模手段，任何预测都需要实时监控作为兜底。

## Reference

  - [Twitter - Introducing practical and robust anomaly detection in a
    time series
    (S-H-ESD)](https://blog.twitter.com/engineering/en_us/a/2015/introducing-practical-and-robust-anomaly-detection-in-a-time-series)
  - [Taylor & Letham, Forecasting at scale (The American
    Statistician, 2018)](https://doi.org/10.1080/00031305.2017.1380080)
  - [Google SRE Book - Monitoring Distributed
    Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
