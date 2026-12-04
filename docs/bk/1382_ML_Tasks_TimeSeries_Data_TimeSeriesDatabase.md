-----

| Title     | ML Tasks TimeSeries Data TimeSeriesDatabase            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:47:10Z`                                 |
| Updated @ | `2026-12-04T09:47:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1382) |

-----

# 时序数据库 InfluxDB 与 TimescaleDB

当数据来自传感器、监控系统或交易系统，往往是**持续写入、按时间查询、极少更新**的海量数据。通用关系数据库在高写入吞吐、时间范围查询、降采样与保留策略上效率不高。\*\*时序数据库（TSDB）\*\*为此优化。本文介绍时序数据的存储特点、两类代表——**InfluxDB**（专用
TSDB）与 **TimescaleDB**（基于 PostgreSQL 的扩展）——以及选型、建模、降采样与与机器学习流程的衔接。

## 时序数据的负载特征

| 特征      | 含义           | 对数据库的要求           |
| ------- | ------------ | ----------------- |
| 写多读少    | 持续追加         | 高写入吞吐（每秒数十万\~百万点） |
| 按时间范围查询 | "最近一小时/某天"   | 时间分区与时间索引         |
| 基本不更新   | 数据只追加        | 追加友好的存储结构         |
| 高基数     | 设备/标签组合众多    | 标签索引不能爆炸          |
| 需要降采样   | 旧数据只保留粗粒度    | 自动汇总与保留策略         |
| 大量聚合    | 求均值、分位数、窗口函数 | 列式、压缩             |

## 数据模型

| 概念   | InfluxDB（v1/v2）            | TimescaleDB       |
| ---- | -------------------------- | ----------------- |
| 度量   | measurement                | 表（hypertable）     |
| 标签   | tag（索引，字符串）                | 普通列（可建索引）         |
| 字段   | field（数值，不索引）              | 普通列               |
| 时间   | 内置时间戳                      | 时间列（分区键）          |
| 查询语言 | InfluxQL / Flux（v3 倾向 SQL） | **标准 SQL** + 时序函数 |

**高基数问题**：标签组合数 $=\\prod\_{k}\\lvert\\text{tag}\_k\\rvert$。若把"请求
ID"这类高基数值作标签，索引爆炸、性能崩溃。应把高基数标识放字段而非标签，或使用能处理高基数的引擎。

## 两类代表

### InfluxDB

专用时序引擎，**TSM（Time-Structured Merge tree）**存储，按时间分片，压缩比高，写入快；提供**连续查询 /
任务**做降采样、\*\*保留策略（retention policy）\*\*自动过期。新版（v3）基于 Apache Arrow /
DataFusion / Parquet，支持 SQL 与更高基数。

### TimescaleDB

PostgreSQL 扩展：用 **hypertable** 自动按时间（可再按空间维度）把表切成 **chunk**，保留完整
SQL、事务、JOIN 与 PostgreSQL 生态；支持**列式压缩**（把旧 chunk
转为列存）、**连续聚合（continuous
aggregates）**（物化视图增量刷新）、**保留策略**。

``` mermaid
flowchart LR
    A["采集 设备 或 Agent"] --> B["写入 批量 异步"]
    B --> C["热数据 内存 与 近期 chunk"]
    C --> D["压缩 列式 chunk"]
    D --> E["降采样 连续聚合 1 分钟 1 小时 1 天"]
    E --> F["冷存储 Parquet 对象存储"]
    C --> G["查询 实时 看板 告警"]
    E --> H["查询 训练 与 分析"]
```

图中：数据由热到冷分级处理，并生成粗粒度聚合。结论：**降采样与保留策略**是控制成本的关键，同时要保证**训练所需的粒度**不被丢弃。

| 对比       | InfluxDB              | TimescaleDB            |
| -------- | --------------------- | ---------------------- |
| 本质       | 专用时序引擎                | PostgreSQL 扩展          |
| 查询       | InfluxQL/Flux（v3 SQL） | SQL                    |
| 关系型 JOIN | 弱                     | **强**（与业务表直接 JOIN）     |
| 写入吞吐     | 极高                    | 高                      |
| 生态       | Telegraf、Grafana      | PostgreSQL 全生态、PostGIS |
| 高基数      | v1/v2 弱，v3 改善         | 较好                     |
| 适合       | 纯监控/IoT 指标            | 时序 + 业务数据混合、需要 SQL 与事务 |

其他选项：**Prometheus**（监控指标拉取与告警，短期存储）、**VictoriaMetrics**、**ClickHouse**（列式分析，常用于大规模时序分析）、**Apache
IoTDB**、**TDengine**、云服务（Amazon Timestream 等）。

## 设计建议

1.  **模式设计**：标签用于过滤分组（设备、地区），字段用于数值；避免高基数标签；
2.  **写入**：批量写入、客户端缓冲；对乱序数据设置容忍窗口；
3.  **分区与保留**：按时间分块（如 1 天/1 周）；原始数据保留 N 天，聚合数据长期保留；
4.  **降采样**：保留均值/最大/最小/计数多种聚合，不要只留均值（会丢峰值），见
    [多尺度分解与特征](1392_ML_Tasks_TimeSeries_Data_MultiScaleFeatures.md)；
5.  **时间戳**：统一 UTC，毫秒/纳秒精度，注意设备时钟漂移，见 [重采样
    对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)；
6.  **缺失与乱序**：数据库不会替你补齐，查询后要做对齐与插补，见
    [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)。

## 与建模流程的衔接

| 环节     | 做法                                                                                               |
| ------ | ------------------------------------------------------------------------------------------------ |
| 训练数据抽取 | 按时间窗口与设备批量导出为 Parquet/CSV，见 [Parquet 与时序数据存储](1383_ML_Tasks_TimeSeries_Data_ParquetStorage.md)   |
| 特征计算   | 数据库端窗口函数/连续聚合先降维，减轻 Python 压力                                                                    |
| 在线推理   | 用最近窗口查询；缓存最近点                                                                                    |
| 回溯评估   | 保存预测值回写数据库，与实际对账，见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)               |
| 数据质量   | 监控缺失率、延迟，见 [数据质量评分与监控](1388_ML_Tasks_TimeSeries_Data_QualityScore.md)                            |
| 流式处理   | 与 Kafka/Flink 配合，见 [流处理 Flink 与 Kafka](1614_ML_Tasks_TimeSeries_Engineering_StreamProcessing.md) |

## 注意

  - 降采样后**不可逆**，需提前确定模型所需的最细粒度；
  - 查询返回的"最新值"可能因延迟到达而变化，回测要按**可得时间**取数；
  - 分布式部署与高可用需要额外规划；
  - 数据库不是特征存储，特征版本化见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)。

## Reference

  - [InfluxDB 文档](https://docs.influxdata.com/)
  - [TimescaleDB 文档](https://docs.timescale.com/)
  - [Jensen, Pedersen, Thomsen, Time Series Management Systems: A Survey
    (IEEE TKDE, 2017,
    arXiv 1710.01077)](https://arxiv.org/abs/1710.01077)
  - [Freedman et al., TimescaleDB: SQL made scalable for time-series
    data (white paper)](https://www.timescale.com/papers)
