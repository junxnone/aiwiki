-----

| Title     | ML Tasks TimeSeries Engineering FlinkKafka             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:32:35Z`                                 |
| Updated @ | `2026-12-05T05:32:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1614) |

-----

# 流处理 Flink 与 Kafka

当预测或检测要对**持续到达的事件**实时响应（秒级到分钟级），批处理就不够了。**Kafka**
是分布式**事件日志/消息队列**，负责可靠地**传递与缓存**数据流；**Flink**
是**有状态的流处理引擎**，在流上做**窗口聚合、特征计算、模型调用**。二者搭配构成了常见的实时时序流水线：**传感器 → Kafka →
Flink（特征 + 推理）→ Kafka/数据库 → 告警/服务**。

## 架构

``` mermaid
flowchart LR
    S["传感器 日志 交易"] --> K1["Kafka 主题 原始事件"]
    K1 --> F["Flink 作业 窗口 特征 状态"]
    F --> M["模型推理 内嵌 或 远程服务"]
    M --> K2["Kafka 主题 预测 告警"]
    K2 --> D["存储 仪表盘 告警系统"]
```

图中：原始事件进入 Kafka 主题，Flink 作业按窗口计算特征并保存状态，调用模型推理，再把预测或告警写回
Kafka，供存储、看板、告警消费。结论：Kafka 解耦生产与消费，Flink
负责有状态的实时计算。

## 关键概念

| 概念                 | 含义                                                     |
| ------------------ | ------------------------------------------------------ |
| 事件时间 vs 处理时间       | 事件**发生**的时间 vs 系统**处理**的时间；时序分析应以**事件时间**为准            |
| **水位线（watermark）** | 表示"事件时间 $t$ 之前的数据基本到齐"，用于触发窗口并容忍乱序                     |
| 窗口                 | 滚动（tumbling）、滑动（sliding）、会话（session）窗口                 |
| 状态与检查点             | 窗口内聚合、最近 $L$ 个点等**状态**由 Flink 管理，并周期性做检查点实现**故障恢复**    |
| 语义                 | at-least-once / exactly-once（需 Kafka 事务 + Flink 检查点配合） |

**水位线**的常见定义（允许最大乱序 $\\delta$）：

$$ W(t\_{\\text{proc}})=\\max\_{e\\in\\text{已到达}}\\
t\_e^{\\text{event}}-\\delta $$

其中：

  - $t\_e^{\\text{event}}$：事件 $e$ 的事件时间；$\\delta$：容忍的最大乱序延迟（需根据数据延迟分布设定）
  - 当水位线越过窗口结束时间，窗口被触发计算；**迟到数据**（事件时间小于水位线）可丢弃、写入侧输出流或用于更新
  - $\\delta$ 越大越准、延迟越高，是**准确性与延迟**的权衡

## 流式特征与推理

| 任务     | 做法                                                                                                                                           |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 滚动统计特征 | 滑动窗口的均值、标准差、计数、最大值（增量计算，避免重复遍历）                                                                                                              |
| 滞后特征   | 在**键控状态**里保存每个 `series_id` 最近 $L$ 个点（环形缓冲）                                                                                                   |
| 模型推理   | ① 内嵌轻量模型（ONNX/PMML）；② 异步调用远程服务，见 [预测服务 API 设计](1610_ML_Tasks_TimeSeries_Engineering_ServingAPI.md)                                           |
| 在线检测   | 流式异常检测算法，见 [流式异常检测 RRCF 与 HTM](1525_ML_Tasks_TimeSeries_Anomaly_StreamingRRCFHTM.md)、[控制图](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) |
| 在线更新   | 轻量模型增量更新，防遗忘，见 [持续预训练与遗忘](1499_ML_Tasks_TimeSeries_Foundation_ContinualPretrain.md)                                                          |

## 实践要点

1.  **训练-服务一致**：流上的特征计算逻辑要与训练时的批特征**一致**，否则出现偏差；使用特征存储复用，见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)。
2.  **乱序与迟到**：明确定义策略并监控迟到比例；乱序会让窗口特征与训练时不一致。
3.  **反压与扩缩**：监控消费延迟（lag）；按分区键（`series_id`）并行，保证同一序列有序。
4.  **回溯重算**：Kafka 保留历史，可**重放**用于回溯评估与修复，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。
5.  需要的延迟不严格时，**微批**（Spark Structured Streaming）或定时批处理更简单，先评估是否真需要实时，见
    [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)。

## Reference

  - Carbone et al., *Apache Flink: Stream and Batch Processing in a
    Single Engine*, IEEE Data Engineering Bulletin, 2015
  - Akidau et al., *The Dataflow Model: A Practical Approach to
    Balancing Correctness, Latency, and Cost in Massive-Scale,
    Unbounded, Out-of-Order Data Processing*, VLDB 2015
  - Kreps, Narkhede & Rao, *Kafka: a Distributed Messaging System for
    Log Processing*, NetDB 2011
