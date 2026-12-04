-----

| Title     | ML Tasks TimeSeries Data Hierarchy                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:19:26Z`                                 |
| Updated @ | `2026-12-04T03:50:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1232) |

-----

# 分层 分组序列的组织方式

> **层级预测系列**：[分层
> 分组序列的组织方式](1232_ML_Tasks_TimeSeries_Data_Hierarchy.md)（数据与汇总矩阵）→
> [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)（协调方法）→
> [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)（评估）。

现实中的时间序列常常**天然带有结构**：商品 → 品类 → 总量；门店 → 区域 → 全国；国家 → 省 →
市。这些序列之间存在**汇总关系**（子序列相加等于父序列），同时还能按多个维度交叉分组。如何**组织数据**（层次、分组、长表的
ID 设计）决定了后面能不能做**层级协调**、全局模型和一致性评估。预测协调方法见
[层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)，评估见
[分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)。

## 三种结构

| 结构                   | 含义                | 例子            | 汇总路径             |
| -------------------- | ----------------- | ------------- | ---------------- |
| **层次（hierarchical）** | 严格的树：每个节点只有一个父    | 全国 → 区域 → 门店  | 唯一               |
| **分组（grouped）**      | 多个维度**交叉**，没有唯一层次 | 产品类别 × 地区     | 多条（按产品聚合，或按地区聚合） |
| **时间层次（temporal）**   | 同一序列的不同时间粒度       | 日 → 周 → 月 → 年 | 时间聚合             |

``` mermaid
flowchart TD
    T["总量 Total"] --> A["区域 A"]
    T --> B["区域 B"]
    A --> A1["门店 A1"]
    A --> A2["门店 A2"]
    B --> B1["门店 B1"]
    B --> B2["门店 B2"]
```

图中：这是一个三层严格层次（总量、区域、门店）。结论：父节点等于其所有子节点之和（**汇总约束**），所以六个序列里只有 4
个叶子是"独立"的，其余由它们加总得到。

## 汇总矩阵

用**汇总矩阵 $\\mathbf S$** 描述所有序列与最底层序列的关系：

$$ \\mathbf y\_t=\\mathbf S,\\mathbf b\_t $$

其中：

  - $\\mathbf y\_t$：所有层级序列在 $t$ 时刻的值（长度 $n$，含总量、中间层与最底层）；
  - $\\mathbf b\_t$：最底层序列的值（长度 $m$，$m\\le n$）；
  - $\\mathbf S\\in{0,1}^{n\\times m}$：汇总矩阵，由 0/1 构成，第 $i$ 行表示节点 $i$
    包含哪些最底层序列。

对上图（叶子顺序 A1、A2、B1、B2）：

$$ \\mathbf S=\\begin{pmatrix} 1&1&1&1\\ 1&1&0&0\\ 0&0&1&1\\ 1&0&0&0\\
0&1&0&0\\ 0&0&1&0\\ 0&0&0&1 \\end{pmatrix} $$

其中前三行依次是总量、区域 A、区域 B 的汇总行，后四行是 $4\\times4$ 的单位阵（叶子自身）。**$\\mathbf S$
是层级协调（bottom-up、top-down、MinT）的基础**，库里通常由数据中的层次列自动生成。

## 数据组织：长表与 ID 设计

**长表**（每行一个"序列 ID × 时间"）是通用格式，层次/分组信息放在**静态属性列**里：

| unique\_id | ds         | y   | region | store | category |
| ---------- | ---------- | --- | ------ | ----- | -------- |
| A1\_food   | 2025-01-01 | 120 | A      | A1    | food     |
| A1\_food   | 2025-01-02 | 135 | A      | A1    | food     |
| A2\_toy    | 2025-01-01 | 40  | A      | A2    | toy      |

表后说明：`unique_id` 唯一标识最底层序列，`region/store/category`
是层次与分组维度；上层序列可以**由底层汇总生成**，而不是单独存储，这样能保证汇总一致。

用 `hierarchicalforecast` 生成汇总矩阵与各层序列：

``` python
# pip install hierarchicalforecast
from hierarchicalforecast.utils import aggregate

spec = [["region"], ["region", "store"], ["region", "store", "category"]]   # 层次
Y_df, S_df, tags = aggregate(df, spec)       # 生成包含所有层级的长表、汇总矩阵 S、各层 ID 标签
# 分组（交叉）结构：spec = [["category"], ["region"], ["category", "region"]]
```

## 设计数据组织的要点

1.  **最底层最干净**：底层数据应该是原始、可加的（销量、人数）；**比率、均价、占比不可加**，要通过"分子分母各自汇总"后再算；
2.  **一致的时间轴**：所有序列对齐到同一网格，缺失的序列-时间补零（销量无记录=0）还是 NaN 要明确，见 [重采样
    对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)、[缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)；
3.  **序列 ID 稳定**：门店关闭、新品上市导致序列起止不同，保留出生/死亡时间，处理**冷启动**与**终止**；
4.  **静态属性**：品类、地区、价位等作为静态协变量，供全局模型共享信息，见 [单变量 多变量
    与协变量](1198_ML_Tasks_TimeSeries_Intro_Variates.md)；
5.  **多个层次并存**：时间层次与截面层次可组合成**跨时间-截面**层次；
6.  **版本管理**：层次结构会变（门店拆分、品类重组），历史需按**当时的**结构或统一到最新结构，口径要固定；
7.  **分层抽样评估**：数据量巨大时，评估要覆盖各层级，不只看总量。

## 为什么要把结构显式组织

| 目的        | 说明                                                                                                 |
| --------- | -------------------------------------------------------------------------------------------------- |
| **预测一致性** | 各层级独立预测的结果加总后不相等（门店之和 ≠ 区域预测），需要协调，见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md) |
| 借用信息      | 底层噪声大、上层平滑；上层预测可以改善底层，反之亦然                                                                         |
| 全局模型      | 把层次属性作为特征，共享参数，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)                           |
| 评估        | 零售等业务需要按层级汇报，如 M5 的 12 个聚合层，见 [M3 M4 M5 预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)    |
| 业务沟通      | 总部关心总量，门店关心自己，需要各层互相一致                                                                             |

## 常见陷阱

  - 用"均价"、"转化率"做汇总，导致层级不一致；
  - 底层序列大量为零（间歇），汇总后平滑，不同层应使用不同方法，见 [间歇需求 Croston 与
    TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)；
  - 层次随时间变化却使用固定 $\\mathbf S$；
  - 忘了分组结构的**多条汇总路径**，只做了一条；
  - 时间层次聚合时周边界（周一/周日）与业务口径不符。

## Reference

  - [Forecasting: Principles and Practice - Forecasting hierarchical and
    grouped time series](https://otexts.com/fpp3/hierarchical.html)
  - [Nixtla
    hierarchicalforecast](https://nixtlaverse.nixtla.io/hierarchicalforecast/)
  - [Hyndman et al., Optimal combination forecasts for hierarchical time
    series (Computational Statistics & Data
    Analysis, 2011)](https://doi.org/10.1016/j.csda.2011.03.006)
