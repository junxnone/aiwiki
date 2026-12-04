-----

| Title     | ML Tasks TimeSeries Anomaly TSBAD                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:14:13Z`                                 |
| Updated @ | `2026-12-04T03:49:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1308) |

-----

# 基准 TSB-AD 与数据质量问题

> **异常检测评估与落地系列**：[异常检测基准 SMD MSL SWaT
> UCR-Anomaly](1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks.md)（数据集清单）→
> [基准 TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)（基准缺陷）→
> [点调整 PA 的陷阱与 VUS
> 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)（指标）→
> [阈值选择 POT
> 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)（阈值）→
> [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)（告警）。

要知道一个异常检测方法"到底好不好"，需要**可靠的基准**。然而，Wu & Keogh（TKDE
2021）的著名批评指出：**广泛使用的时序异常检测基准（Yahoo、NASA
SMAP/MSL、SMD、SWaT
等）存在严重缺陷——标注错误、"琐碎"到一行代码即可解决、异常密度不合理、运行偏置**——造成"进步的幻觉"。**TSB-UAD
/ TSB-AD**（Paparrizos、Liu 等）通过\*\*大规模、经过清洗与分类的基准 +
一致的评估协议（VUS）\*\*应对。本文总结常见基准、已知问题与评估注意事项。评估指标见
[点调整 PA 的陷阱与 VUS 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## 常见基准数据集

| 数据集                                  | 类型                                | 特点                     | 已知问题                        |
| ------------------------------------ | --------------------------------- | ---------------------- | --------------------------- |
| **NAB**（Numenta）                     | 单变量，58 条                          | 真实+人工，含时效评分            | 标注主观，有重复/弱异常                |
| **Yahoo S5**                         | 单变量，367 条                         | 真实+合成                  | 许多合成序列异常极其明显（琐碎）            |
| **KPI**（AIOps 2018）                  | 单变量                               | 互联网 KPI                | 标注含噪                        |
| **UCR / UCR Anomaly Archive**（Keogh） | 单变量，250 条                         | 每条**恰有一个**异常，精心设计      | 精确无歧义，但每条一个异常，较"合成"         |
| **NASA SMAP / MSL**                  | 多变量                               | 航天遥测                   | **标注区间过长、异常占比高**，许多是琐碎或标注错位 |
| **SMD**（Server Machine Dataset）      | 多变量（38 维）                         | 服务器指标                  | 异常区间长，PA 下易高分               |
| **SWaT / WADI**                      | 多变量                               | 水处理工业控制                | 攻击期间长、系统恢复期标注不一致            |
| **PSM、MSL、SKAB**                     | 多变量                               | 服务/工业                  | 同类问题                        |
| **TSB-UAD**                          | 单变量，**\~1980 条**，18 个公开数据集（含人工注入） | 统一格式、含合成异常变体           | 部分继承源数据问题                   |
| **TSB-AD**（NeurIPS 2024 D\&B）        | 单变量 + 多变量，**重新整理清洗**，约 1070 条     | 剔除问题序列，统一评估，含 40 种方法对比 | 仍有"真实标注偏差"，需关注              |

## Wu & Keogh 指出的四类缺陷

``` mermaid
flowchart TD
    A["现有基准缺陷"] --> B["琐碎 trivial 一行代码即可解决"]
    A --> C["不现实的异常密度 异常占比过高 或 区间过长"]
    A --> D["标注错误 偏移 不一致 假异常 漏标"]
    A --> E["运行偏置 run-to-failure bias 异常集中在末尾"]
    B --> F["复杂模型的优势被高估"]
    C --> F
    D --> F
    E --> F
```

图中：四类缺陷共同造成"复杂模型有进步"的假象。结论：**要先看数据，再信分数**。

| 缺陷                 | 说明                                                                       | 检验方法                            |
| ------------------ | ------------------------------------------------------------------------ | ------------------------------- |
| **琐碎（triviality）** | 许多序列只需 `diff` + 阈值或 `abs(x - mean) > k*std` 就能完美检出（Yahoo、NASA、NY-Taxi 等） | **先跑"一行代码基线"**：差分、MAD 阈值、简单滑动统计 |
| **异常密度**           | 异常占比过高（如 SMD、SWaT 异常点比例 5%\~35%），不符合"稀有"定义，且 PA 放大效应                     | 检查异常率与区间长度                      |
| **标注问题**           | 边界偏移、同类异常只标一个、明显异常未标、正常波动被标                                              | 人工抽样复核；VUS 缓解边界误差               |
| **运行偏置**           | 异常几乎都靠近序列末尾（run-to-failure），一个"预测末尾为异常"的随机策略就能得分                         | 检查异常位置分布                        |
| **训练集污染**          | "仅正常"训练集中仍含异常                                                            | 复核训练段                           |
| **测试泄漏**           | 超参数/阈值用测试标签调                                                             | 严格划分验证                          |

## TSB-AD 的设计要点

| 要点          | 说明                                                                                                                                        |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **数据清洗与分类** | 剔除标注可疑与琐碎序列，按特性（长度、异常类型、周期、异常率）分类；提供**可靠的单/多变量**子集                                                                                        |
| **统一评估**    | 以 **VUS-PR、VUS-ROC** 等**阈值无关、边界鲁棒**的指标为主，并报告 PA-free 的事件指标                                                                                |
| **方法覆盖**    | 统计（Matrix Profile、IForest、LOF、PCA、KNN、HBOS、OCSVM 等）、深度（AE、LSTM-AD、USAD、TranAD、Anomaly Transformer 等）、基础模型（MOMENT、Chronos、TimesFM 零样本）一起比较 |
| **主要发现**    | **简单统计方法（如 Sub-PCA、KShapeAD、Matrix Profile、孤立森林类）常优于复杂深度模型**；基础模型零样本较有竞争力但无一致优势                                                           |
| **开放**      | 代码与排行榜公开，可复现                                                                                                                              |

## 如何自己做可靠评估

1.  **先过"琐碎检验"**：每个数据集跑差分阈值、$\\mu\\pm3\\sigma$、MAD
    滑窗；如果这些基线就接近满分，数据集不足以区分方法；
2.  **检查异常统计**：异常率、区间长度分布、位置分布（是否集中在末尾）；
3.  **人工复核**：抽查若干条，画出标注区间；
4.  使用**多数据集 + 多种异常类型**，按类型分组汇报，不要只给均值；
5.  **划分训练/验证/测试**严格按时间；超参与阈值用验证集（可含少量合成异常）；
6.  主指标用 **VUS-PR / VUS-ROC**，辅以事件级 F1 与检测延迟，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)；
7.  基线清单：随机分数、全 1、**一行代码**基线、孤立森林、Matrix Profile、PCA、经典 SPC，见 [控制图 3σ
    CUSUM
    EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)、[Matrix
    Profile
    子序列异常](1302_ML_Tasks_TimeSeries_Anomaly_MatrixProfile.md)、[PCA
    与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md)；
8.  报告运行时间与资源，见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)。

## 业务数据的质量问题

真实的异常检测项目，数据质量常常比算法更重要：

| 问题              | 影响       | 对策                                                                                                                         |
| --------------- | -------- | -------------------------------------------------------------------------------------------------------------------------- |
| **缺失、重复、时间戳错位** | 窗口错位、假异常 | 先做时间对齐与重采样，见 [重采样与时间对齐](1223_ML_Tasks_TimeSeries_Data_Resampling.md)、[缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md) |
| **传感器漂移/更换**    | 基线移动     | 记录检修事件，分段建模                                                                                                                |
| **标注稀缺且噪声大**    | 难以评估     | 与领域专家协作，使用工单/故障记录，宁缺勿滥                                                                                                     |
| **正常模式多样（多工况）** | 单一模型误报   | 工况识别、分工况建模                                                                                                                 |
| **异常本身稀少**      | 无法统计评估   | 合成异常注入做**压力测试**，但要真实                                                                                                       |
| **事件定义不统一**     | 评估口径争议   | 事先与业务约定"事件"与"提前量"                                                                                                          |

合成异常注入常见类型：尖峰、水平突变、方差变化、趋势变化、频率变化、缺失/卡值。注入时要**随机位置与幅度**，并与真实异常的分布对比，避免"为方法量身定做"。

## 代码

``` python
import numpy as np

def trivial_baselines(x, y):
    from sklearn.metrics import average_precision_score
    d = np.abs(np.diff(x, prepend=x[0]))
    z = np.abs((x - np.median(x)) / (1.4826 * np.median(np.abs(x - np.median(x))) + 1e-8))
    return {"abs_diff": average_precision_score(y, d), "robust_z": average_precision_score(y, z)}

def label_stats(y):
    pos = np.flatnonzero(y == 1)
    runs = np.split(pos, np.flatnonzero(np.diff(pos) != 1) + 1) if len(pos) else []
    return {"anomaly_rate": y.mean(), "n_events": len(runs),
            "mean_len": np.mean([len(r) for r in runs]) if runs else 0,
            "center_of_mass": pos.mean() / len(y) if len(pos) else None}   # 偏向 1 说明运行偏置

# 若 trivial_baselines 的 AP 已很高、或 center_of_mass 接近 1，则该序列难以区分方法
```

## 实务建议

1.  论文复现与方法选型，优先看 **TSB-AD 榜单**而非各论文自报；
2.  自建数据集时，借鉴 UCR Anomaly Archive：异常清晰、位置随机、标注可验证；
3.  评估阶段保留一个**未触碰的时间段**，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
4.  对报警输出做降噪与根因，见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)；
5.  基础模型零样本异常检测须与强基线同台，见 [LLM
    零样本异常检测](1305_ML_Tasks_TimeSeries_Anomaly_LLMZeroShot.md)。

## Reference

  - [Wu & Keogh, Current Time Series Anomaly Detection Benchmarks are
    Flawed and are Creating the Illusion of Progress (TKDE 2021,
    arXiv 2009.13807)](https://arxiv.org/abs/2009.13807)
  - [Liu & Paparrizos, The Elephant in the Room: Towards A Reliable
    Time-Series Anomaly Detection Benchmark (TSB-AD, NeurIPS 2024
    Datasets and
    Benchmarks)](https://openreview.net/forum?id=R6kJtWsTGy)
  - [Paparrizos et al., TSB-UAD: An End-to-End Benchmark Suite for
    Univariate Time-Series Anomaly Detection
    (PVLDB 2022)](https://doi.org/10.14778/3529337.3529354)
  - [Schmidl, Wenig, Papenbrock, Anomaly Detection in Time Series: A
    Comprehensive Evaluation
    (PVLDB 2022)](https://doi.org/10.14778/3538598.3538602)
  - [Lai et al., Revisiting Time Series Outlier Detection: Definitions
    and Benchmarks (NeurIPS 2021 Datasets and
    Benchmarks)](https://openreview.net/forum?id=r8IvOsnHchr)
