---
Title | ML Tasks TimeSeries Data MultiSourceFusion
-- | --
Created @ | `2026-12-04T09:47:20Z`
Updated @| `2026-12-04T09:47:20Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1384)

---
# 多源数据时间对齐与融合

真实项目的数据来自**多个来源**：不同传感器、不同系统、不同供应商，采样率、时钟、延迟、单位、缺失模式各异。要把它们喂给一个模型，必须先**对齐到统一时间轴**并合理**融合**。这一步做不好，会引入**错位、泄漏、伪相关**。本文覆盖：时钟与时间戳问题、对齐方法（重采样、as-of join、插值）、事件型与连续型数据的融合、延迟与可得时间、多传感器融合（滤波）与质量检查。基础见 [重采样 对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)。

## 典型的不一致

| 问题 | 例子 | 后果 |
| -- | -- | -- |
| 采样率不同 | 温度 1 Hz，振动 10 kHz，日志按事件 | 无法直接拼表 |
| 时钟偏差 | 设备时钟漂移、时区不一致 | 因果顺序错位 |
| 时间戳含义不同 | 区间开始 vs 结束；事件时间 vs 入库时间 | 前视或滞后 |
| 到达延迟 | 数据晚到、乱序 | 实时与离线口径不同 |
| 单位/量纲 | 摄氏/华氏、kW/MW | 融合错误 |
| 缺失模式不同 | 各源缺失时段不一致 | 联合缺失 |
| 粒度不同 | 日销量 vs 小时气象 | 需聚合或广播 |

## 统一时间轴

```mermaid
flowchart LR
    A["源 A 高频"] --> D["统一 UTC 时间戳"]
    B["源 B 低频"] --> D
    C["源 C 事件"] --> D
    D --> E["确定目标粒度"]
    E --> F["重采样 对齐 聚合 或 插值"]
    F --> G["融合表 含可得时间"]
```

图中：先统一时间戳与时区，再选择目标粒度对齐。结论：**目标粒度由建模任务决定**（预测粒度），而不是迁就最细或最粗的源。

### 对齐方法

| 情形 | 方法 | 注意 |
| -- | -- | -- |
| 高频 → 低频 | **聚合**（均值、最大、最小、求和、最后值、方差） | 聚合函数应保留任务相关信息；先低通再降采样，见 [采样率转换与抗混叠](1385_ML_Tasks_TimeSeries_Data_SampleRateConversion.md) |
| 低频 → 高频 | **前向填充**（保持上一个已知值）或插值 | 前向填充是**因果**的；双向插值使用未来值，会泄漏 |
| 不规则事件 → 规则网格 | 计数、求和、最近一次事件距今时间 | 事件型特征 |
| 异步多序列 | **as-of join**：每个目标时刻取其前最近一次观测 | 设容忍窗口（超过则置缺失） |
| 时钟偏差 | 用公共事件（同步脉冲、已知同步点）估计偏移并校正 | 偏移可能随时间漂移，需要分段 |
| 不同时区 | 统一转换为 UTC，再转本地用于日历特征 | 夏令时造成重复/缺失小时 |

**as-of join**（因果对齐）的形式：对目标时刻 $t$，源 $S$ 的取值为

$$
x_S(t)=x_S\bigl(\max\{s_k:\ s_k\le t-\delta_S\}\bigr)
$$

其中 $s_k$ 为源 $S$ 的观测时刻，$\delta_S$ 为该源的**可得延迟**（数据产生到可用的时间差）。含义：只使用在 $t$ 时刻**已经可得**的最近观测，保证训练与线上一致，见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)。

## 事件时间与可得时间

每个数据点有两个时间：

- **事件时间**：现象发生的时刻；
- **可得时间（处理/入库时间）**：系统实际能读到的时刻。

回测与训练必须以**可得时间**构造特征。例如昨日销量要到凌晨 2 点才汇总完成，那么今天 0 点的预测**不能**使用它。忽略这点是最常见的隐蔽泄漏，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 多传感器融合

当多个传感器测量**同一物理量**（冗余），可做**数据级融合**，得到更准、更稳的估计：

| 方法 | 说明 |
| -- | -- |
| 加权平均 | 权重 $w_i\propto1/\sigma_i^2$（逆方差加权最优） |
| **Kalman 滤波** | 对状态建模，把多源测量作为观测更新，处理不同噪声与采样率，见 [状态空间与 Kalman 滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md) |
| 互补滤波 | 低频用一源、高频用另一源（如陀螺仪+加速度计） |
| 粒子滤波 | 非线性非高斯 |
| 冗余校验 | 多源不一致时报警 |

逆方差加权融合两个独立测量 $z_1,z_2$：

$$
\hat x=\frac{z_1/\sigma_1^{2}+z_2/\sigma_2^{2}}{1/\sigma_1^{2}+1/\sigma_2^{2}},\qquad \sigma_{\hat x}^{2}=\Bigl(\frac1{\sigma_1^{2}}+\frac1{\sigma_2^{2}}\Bigr)^{-1}
$$

其中 $\sigma_i^2$ 为各传感器噪声方差；融合方差小于任一源，权重自动偏向更准的传感器。

## 特征级与模型级融合

当源**异质**（如指标 + 日志 + 文本）时，通常不在数据级融合，而在**特征级或模型级**融合：各自提特征后拼接，或用多分支网络，见 [日志 指标 追踪联合](1585_ML_Tasks_TimeSeries_Multimodal_MetricsLogsTraces.md)、[文本与时序融合](1583_ML_Tasks_TimeSeries_Multimodal_TextFusion.md)。

## 质量检查

1. 对齐前后**行数与时间覆盖**对比；
2. 对齐后各源的**缺失率**与连续缺失段；
3. 用**互相关**检查是否存在系统性时间偏移（峰值不在 0 滞后处）；
4. 单位与量级检查；
5. 抽样人工对账（同一事件在各源的时间）；
6. 记录对齐配置（粒度、聚合函数、容忍窗口）以便复现，见 [数据质量评分与监控](1388_ML_Tasks_TimeSeries_Data_QualityScore.md)。

## 实务建议

1. 先确定**建模粒度与预测时点**，再决定对齐方向；
2. 对低频到高频**只用前向填充**，不用双向插值；
3. 为每个源登记**延迟**与**更新频率**；
4. 缺失分两类：真实缺失（需要标记）与"尚未到达"（延迟），分别处理；
5. 对时钟偏差明显的设备先做校时再融合。

## Reference

- [Khaleghi et al., Multisensor data fusion: A review of the state-of-the-art (Information Fusion, 2013)](https://doi.org/10.1016/j.inffus.2011.08.001)
- [Hall & Llinas, An introduction to multisensor data fusion (Proceedings of the IEEE, 1997)](https://doi.org/10.1109/5.554205)
- [Kalman, A New Approach to Linear Filtering and Prediction Problems (Journal of Basic Engineering, 1960)](https://doi.org/10.1115/1.3662552)
- [pandas merge_asof 文档](https://pandas.pydata.org/docs/reference/api/pandas.merge_asof.html)

