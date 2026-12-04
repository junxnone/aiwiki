---
Title | ML Tasks TimeSeries Data ParquetStorage
-- | --
Created @ | `2026-12-04T09:47:15Z`
Updated @| `2026-12-04T09:47:15Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1383)

---
# Parquet 与时序数据存储

做时序建模时，数据通常以 CSV 起步，规模一大就会遇到：**读写慢、占空间大、类型丢失（时间戳变字符串）、无法只读部分列**。**列式存储格式 Parquet**（及其生态 Arrow、Delta/Iceberg）解决了这些问题，是特征表、训练集、预测结果的事实标准。本文说明列式存储为什么适合时序、Parquet 的结构、**分区与排序设计**、压缩编码、与长/宽表的关系，以及可复现性。

## 为什么用列式

| 对比 | CSV | Parquet |
| -- | -- | -- |
| 存储 | 文本，行式 | **二进制，列式** |
| 体积 | 大 | 小（压缩 + 编码，常 3~10 倍） |
| 读取部分列 | 必须读全部 | **只读需要的列** |
| 类型 | 无，需推断 | 保留（时间戳、整型、浮点、类别） |
| 谓词下推 | 无 | 支持（行组统计信息过滤） |
| 嵌套结构 | 否 | 支持 |
| 读写速度 | 慢 | 快 |

时序训练常见查询："取 `unique_id`、`ds`、`y` 三列，限定时间范围"。列式格式只读这三列，并凭**行组的最小/最大统计**跳过不相关的行组。

## Parquet 结构

```mermaid
flowchart TD
    F["文件"] --> RG["行组 Row Group 例如 12 万 到 100 万 行"]
    RG --> CC["列块 Column Chunk 每列一块"]
    CC --> PG["页 Page 数据 压缩 编码"]
    F --> FT["文件尾 Footer schema 与 统计信息"]
```

图中：文件由行组组成，行组内按列存放，页是读写单位，文件尾记录元数据。结论：**行组大小与排序**决定谓词过滤能否跳过大量数据。

| 要素 | 说明 |
| -- | -- |
| 行组大小 | 大行组压缩好、顺序读快；小行组利于选择性读取；常 128 MB 级别 |
| 编码 | 字典编码（低基数 ID）、游程编码、**差分编码**（时间戳递增）、位压缩 |
| 压缩 | Snappy（快）、**Zstd**（压缩率与速度折中）、Gzip（高压缩慢） |
| 统计信息 | 每个列块的 min/max/null 数，用于过滤 |
| 模式演进 | 可新增列，向后兼容 |

## 时序数据的设计

### 长表 vs 宽表

| 形态 | 结构 | 适合 |
| -- | -- | -- |
| **长表** | 每行 (`unique_id`, `ds`, `y`, 协变量…) | 多序列、不等长、变量异质；预测库（Nixtla）约定 |
| 宽表 | 行为时间、列为变量 | 变量数固定、时间对齐的多变量序列（LTSF 数据） |

长表列数少，但需要高效的按序列取数——靠**排序与分区**实现。

### 分区与排序

- **按时间分区**（年/月/日目录）：便于增量追加与时间范围过滤；
- **按序列分区或按哈希**：训练时按序列分块并行读取；
- 文件内按 **(`unique_id`, `ds`)** 排序：同一序列连续存放，压缩更好，范围查询更快；
- 避免**过多小文件**（元数据开销）；定期**合并（compaction）**；
- 分区列选低基数。

分区目录示例：`data/year=2025/month=03/part-0001.parquet`。

### 类型选择

| 字段 | 建议 |
| -- | -- |
| 时间戳 | 时间戳类型（UTC，微秒/毫秒），**不要存字符串** |
| ID | 低基数用字典编码/类别 |
| 数值 | `float32` 足够时不用 `float64`（减半） |
| 缺失 | 用 null 而非 0，区分"缺失"与"真实 0"，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md) |
| 掩码/标志 | 布尔或小整型 |

## 生态

| 组件 | 作用 |
| -- | -- |
| **Apache Arrow** | 列式内存格式，零拷贝在系统间传递（pandas、Polars、DuckDB） |
| **DuckDB / Polars** | 直接对 Parquet 做 SQL/向量化查询，单机即可处理大数据 |
| **PyArrow / pandas** | 读写与过滤 |
| **Delta Lake / Apache Iceberg / Hudi** | 在 Parquet 上增加**事务、版本、时间旅行、模式演进** |
| 对象存储（S3/OSS） | 低成本存储，配合分区读取 |
| 数据湖 + 特征存储 | 离线特征落 Parquet，见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md) |

## 与时序数据库的分工

时序数据库适合**实时写入与查询**，Parquet/数据湖适合**训练与历史分析**。常见架构：TSDB 保存近期热数据，定期归档为 Parquet；训练从 Parquet 读取，见 [时序数据库 InfluxDB 与 TimescaleDB](1382_ML_Tasks_TimeSeries_Data_TimeSeriesDatabase.md)。

## 可复现性与版本

1. **不可变快照**：训练用的数据版本固定（日期分区 + 版本号），避免"数据悄悄变化"；
2. 保存**数据卡与 schema**；
3. 写入时记录**生成代码版本与参数**；
4. 对修订型数据保存多个**vintage**，回测按可得时间取用，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
5. 用校验和与行数检查完整性。

## 实务建议

1. 默认用 **Parquet + Zstd**；时间戳列排序；
2. 单机处理上亿行首选 DuckDB/Polars，而非把全部读入 pandas；
3. 长表按 `unique_id` 分块训练，按时间切分验证，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
4. 不要用 CSV 在系统之间传递大表；
5. 小文件合并，行组大小适中；
6. 数据质量检查见 [数据质量评分与监控](1388_ML_Tasks_TimeSeries_Data_QualityScore.md)。

## Reference

- [Apache Parquet 文档](https://parquet.apache.org/docs/)
- [Apache Arrow 文档](https://arrow.apache.org/docs/)
- [DuckDB 文档](https://duckdb.org/docs/)
- [Armbrust et al., Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores (PVLDB 2020)](https://doi.org/10.14778/3415478.3415560)

