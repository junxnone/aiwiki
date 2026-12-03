-----

| Title     | ML Tasks TimeSeries Data Resampling                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:10:13Z`                                 |
| Updated @ | `2026-12-03T03:10:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1223) |

-----

# 重采样 对齐与时区处理

真实时间序列很少"整整齐齐"：传感器各有各的采样频率、日志时间戳不规则、不同系统时区不同、夏令时让一天多出或少一个小时。建模之前必须先把**时间轴**整理好：统一频率（重采样）、对齐多条序列、处理时区。这一步出错，后面的季节性、滞后特征、回测都会悄悄出错。缺失值见
[缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)。

## 时间轴的几个概念

| 概念            | 含义                                        |
| ------------- | ----------------------------------------- |
| 采样频率          | 相邻观测的间隔：秒、分钟、小时、日、周、月                     |
| **规则采样**      | 间隔固定（可有缺失），模型多假设此情形                       |
| **不规则采样**     | 间隔不等（事件驱动、医疗化验）                           |
| 时间戳含义         | **区间起点**还是**终点**？（一天的销量记在 00:00 还是 24:00） |
| 时区（time zone） | 本地时间 vs UTC；夏令时（DST）会使本地时间不连续             |

两条黄金规则：**内部统一用 UTC 存储与计算**；明确每个时间戳代表的是区间的起点还是终点（统一标注，避免差一个周期）。

## 重采样：降频与升频

``` mermaid
flowchart LR
    H["高频 如 分钟"] -->|"降采样 聚合 sum mean last max"| L["低频 如 小时"]
    L -->|"升采样 插值 ffill 或 线性"| H2["高频 引入新的缺失"]
```

图中：\*\*降采样（downsampling）\*\*把高频聚合为低频，需要选合适的聚合函数；**升采样（upsampling）**从低频到高频，会产生新的空位，需要填充或插值。结论：聚合函数要与变量语义匹配，升采样**不增加信息**。

### 聚合函数怎么选

| 变量类型    | 聚合方式                   | 例子                         |
| ------- | ---------------------- | -------------------------- |
| 累积量（可加） | `sum`                  | 销量、降水量、用电量（kWh）、流量字节数      |
| 状态量/强度  | `mean`、`last`、`median` | 温度、功率（kW）、CPU 使用率          |
| 极值敏感    | `max`、`min`            | 峰值负载、最高温                   |
| 计数      | `count`                | 事件次数                       |
| 比率      | **先分别求和再相除**           | 转化率 = 总转化 / 总访问，不能直接对比率取平均 |

表后说明：左列是变量类型，中列是推荐聚合方式，右列是例子。错误的聚合（如对比率取平均）会产生偏差。

``` python
import pandas as pd
df = pd.read_csv("sensor.csv", parse_dates=["ts"], index_col="ts").sort_index()

hourly = df.resample("1h", label="left", closed="left").agg({"power": "mean", "energy": "sum", "temp": "last"})
daily  = df["energy"].resample("D").sum()
# 升采样 + 填充
up = hourly.resample("15min").ffill(limit=3)             # 限制最大填充步数，避免长期复用旧值
up_lin = hourly["temp"].resample("15min").interpolate("time")   # 按时间的线性插值
```

关键参数：`label`（结果索引取区间的哪一端）、`closed`（区间哪一端闭合）；月、季度、年频率有 `MS`（月初）与
`ME`（月末）的区别。

## 对齐多条序列

多个来源的序列（传感器 A、B；价格与销量）时间戳可能互不对齐：

| 方法                    | 说明                           | 适用            |
| --------------------- | ---------------------------- | ------------- |
| 统一到公共频率后 `join`       | 先各自重采样到同一个网格，再按时间索引合并        | 规则采样，最常用      |
| `merge_asof`（最近邻时间连接） | 对每个时间点取**不晚于**它的最近一条记录，可限制容差 | 不规则序列、事件与指标对齐 |
| 插值到公共时间轴              | 线性/样条插值                      | 平滑的物理量        |
| 前向填充（`ffill`）         | 状态在变化前保持不变                   | 价格、设备状态       |

``` python
# 事件（不规则）与指标（规则）对齐：每个指标时刻取"之前最近的事件"
out = pd.merge_asof(metrics.sort_index(), events.sort_index(),
                    left_index=True, right_index=True,
                    direction="backward", tolerance=pd.Timedelta("5min"))
```

`direction="backward"` 确保**只用过去的信息**，避免未来泄漏；`direction="nearest"`
会偷看未来，预测任务中要避免，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 时区与夏令时

``` python
ts = pd.to_datetime(df["time_str"])                  # 无时区（naive）
ts = ts.dt.tz_localize("Asia/Shanghai")              # 声明这是上海本地时间
utc = ts.dt.tz_convert("UTC")                        # 统一转 UTC
# 夏令时地区
ts_ny = pd.to_datetime(["2024-03-10 01:30", "2024-03-10 03:30"]).tz_localize("America/New_York")
# 秋季回拨时 01:30 出现两次：需 ambiguous 参数；春季跳过的 02:30 需 nonexistent 参数
ts_amb = pd.to_datetime(["2024-11-03 01:30"]).tz_localize("America/New_York", ambiguous="infer")
```

| 问题               | 表现                             | 处理                                                                               |
| ---------------- | ------------------------------ | -------------------------------------------------------------------------------- |
| 夏令时切换            | 某天只有 23 或 25 个小时，本地小时序列产生重复/缺口 | 存储用 UTC；做**日历特征**时再转本地时间，见 [节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md) |
| 混合时区的数据源         | 不同系统用不同时区                      | 入库时统一转换，保留原时区字段                                                                  |
| "时间戳是本地还是 UTC"不明 | 整体偏移几个小时                       | 对照已知事件（日出、业务高峰）核对                                                                |
| 跨午夜聚合            | "一天"的边界依赖时区                    | 按**业务所在时区**切日                                                                    |
| 闰秒、时钟漂移          | 极小偏差                           | 一般忽略；高频系统需同步（NTP/PTP）                                                            |

## 不规则序列的处理

事件式数据（医疗化验、日志）没有固定网格：

1.  **聚合到规则网格**：按小时/天聚合，缺失处标记为 NaN 并加**缺失指示变量**；
2.  **保留不规则性**：使用能处理连续时间的模型（Neural ODE、连续时间 RNN、GRU-D 在缺失间隔上衰减）或把时间间隔
    $\\Delta t$ 作为输入特征；
3.  **时间编码**：把绝对/相对时间戳作为位置编码输入 Transformer。

详见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)。

## 常见错误

| 错误                    | 后果                      |
| --------------------- | ----------------------- |
| 不排序时间索引               | `resample`、`shift` 结果错乱 |
| 重复时间戳                 | 滞后特征错位；需先去重或聚合          |
| 对累积量用 `mean`          | 数量级错误                   |
| 升采样后当作真实高频数据训练        | 模型学到插值的平滑假象             |
| 对齐时用 `nearest`/双向插值   | 使用了未来信息                 |
| 混用本地时间与 UTC           | 季节特征（小时）错位              |
| 月/周频率边界错误（周从周日还是周一开始） | 与业务口径不一致                |

## 与后续步骤的关系

重采样后的规则序列才能做滑窗、滞后特征、季节分解，见
[滑窗与样本构造](1231_ML_Tasks_TimeSeries_Data_Windowing.md)、[季节
趋势分解 STL](1230_ML_Tasks_TimeSeries_Data_STL.md)。**降频会改变频谱**（高频成分被混叠），见
[功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。预测的粒度还应与业务决策周期匹配，见
[短期 中期 长期预测](1197_ML_Tasks_TimeSeries_Intro_Horizon.md)。

## Reference

  - [pandas - Resampling / Time zone
    handling](https://pandas.pydata.org/docs/user_guide/timeseries.html)
  - [pandas -
    merge\_asof](https://pandas.pydata.org/docs/reference/api/pandas.merge_asof.html)
  - [Forecasting: Principles and Practice - Time series data and
    patterns](https://otexts.com/fpp3/tsibbles.html)
