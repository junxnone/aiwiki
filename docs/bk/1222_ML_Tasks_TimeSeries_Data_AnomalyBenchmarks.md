-----

| Title     | ML Tasks TimeSeries Data AnomalyBenchmarks             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:10:06Z`                                 |
| Updated @ | `2026-12-04T03:50:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1222) |

-----

# 异常检测基准 SMD MSL SWaT UCR-Anomaly

> **异常检测评估与落地系列**：[异常检测基准 SMD MSL SWaT
> UCR-Anomaly](1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks.md)（数据集清单）→
> [基准 TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)（基准缺陷）→
> [点调整 PA 的陷阱与 VUS
> 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)（指标）→
> [阈值选择 POT
> 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)（阈值）→
> [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)（告警）。

时间序列异常检测论文通常在一批公开数据集上比较：**SMD、MSL、SMAP、SWaT、WADI、PSM、UCR Anomaly
Archive、NAB、Yahoo**
等。但这些基准**质量参差**——有的标签有缺陷、有的异常过于简单、评估又常用有缺陷的"点调整"协议——导致论文间的排名不太可靠。了解每个数据集的构成与问题，才能正确解读结果。相关评估问题见
[点调整 PA 的陷阱与 VUS
指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)、[基准
TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)。

## 数据集一览

| 数据集                                    | 来源              | 维度                 | 内容与标注                                   |
| -------------------------------------- | --------------- | ------------------ | --------------------------------------- |
| **SMD**（Server Machine Dataset）        | 某互联网公司服务器       | 28 台机器 × 38 维      | 5 周数据，前半训练后半测试，**运维人员标注**异常段，附带"异常维度"解释 |
| **MSL**（Mars Science Laboratory）       | NASA 火星车遥测      | 27 个实体，55 维（含命令信号） | 专家标注的异常事件（incident report）              |
| **SMAP**（Soil Moisture Active Passive） | NASA 卫星遥测       | 55 个实体，25 维        | 同上；与 MSL 同出自 Hundman et al.（KDD 2018）   |
| **SWaT**（Secure Water Treatment）       | 新加坡科技设计大学水处理试验台 | 51 个传感器/执行器        | 7 天正常 + 4 天含**真实攻击**；攻击期间 36 次攻击        |
| **WADI**（Water Distribution）           | 同上              | 123                | 比 SWaT 更大，16 天，15 次攻击                   |
| **PSM**（Pooled Server Metrics）         | eBay 服务器        | 25                 | 来自 Abdulaal et al.（KDD 2021）            |
| **UCR Anomaly Archive**                | Wu & Keogh 整理   | 单变量，250 条          | 每条序列**只有一个**经人工确认的异常                    |
| **NAB**（Numenta Anomaly Benchmark）     | 多来源（云指标、交通、社交）  | 单变量，58 条           | 时间窗口式标注，带评分机制                           |
| **Yahoo S5**                           | Yahoo           | 单变量，367 条          | 真实 + 合成，部分异常过于明显                        |

表后说明：各列依次为数据集、来源、维度、内容与标注。表中数字为常见描述，不同版本略有差异，请以数据集官方说明为准。\*\*多变量（SMD、MSL、SMAP、SWaT、WADI、PSM）**与**单变量（UCR、NAB、Yahoo）\*\*两大类评测的方法也不同。

## 各数据集的要点

### SMD、MSL、SMAP

这三个是**深度异常检测论文**最常用的（OmniAnomaly、Anomaly Transformer、TranAD
等）。结构：每个实体有训练集（假设近似正常）和带标注的测试集。

  - 评估通常**对每个实体分别训练**，再汇总指标；
  - MSL/SMAP 中很多"通道"是**离散的命令信号**，不是连续传感器，有些模型会因此获益；
  - 标注是**区间**（异常段），而模型输出逐点分数 → 才引出点调整问题。

### SWaT 与 WADI

工业控制系统（ICS）的**攻击检测**，攻击是人为注入的：

  - 数据包含**传感器与执行器**，攻击有因果结构（改变阀门状态导致水位变化）；
  - 训练期是正常运行；测试期混合正常与攻击；
  - 常见问题：开机初期的瞬态、攻击前后恢复期的标注边界，会影响指标。

### UCR Anomaly Archive

Wu & Keogh（"Current time series anomaly detection benchmarks are flawed
and are creating the illusion of progress"）针对前述数据集的缺陷，**重新整理**了一个高质量档案：

  - 250 条单变量序列，**每条恰好一个异常**，位置明确；
  - 训练段给出正常数据；
  - 评测指标简单：**预测的最高分位置是否落在异常区间附近**（"命中率"）。

这个档案被认为比前面的多变量数据集更严格，也更难"刷分"。

## 已知的数据质量问题

| 问题                     | 说明                               |
| ---------------------- | -------------------------------- |
| **标注缺陷**               | 异常区间边界不准、漏标、错标；SMD/MSL 等部分段落标注存疑 |
| **"琐碎"异常（triviality）** | 一些异常用简单规则就能检出（如超过阈值），说明难度不高      |
| **运行至失效偏置**            | 异常常出现在序列的末尾，朴素地"偏向末尾"的方法就能得分     |
| **密度问题**               | 异常占比过高（如 20%\~30%）与真实场景（极稀少）不符   |
| **缺少一致的测试协议**          | 是否点调整、阈值如何定、是否用测试集调参，各论文不同       |
| **泄漏**                 | 在测试集上选阈值或最佳 epoch                |

这些问题的系统梳理见 [基准 TSB-AD
与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)；方法比较时务必统一协议，并参考
[异常检测评估指标](0711_ML_Metrics_Anomaly.md)。

## 常用的评估协议

``` mermaid
flowchart TD
    S["模型逐点异常分数"] --> T["阈值化 得到二值预测"]
    T --> P{"评估方式"}
    P -->|"逐点 F1"| A["严格 但与区间标注不匹配"]
    P -->|"点调整 PA"| B["区间内命中一点即整段判对 严重高估"]
    P -->|"事件级 F1 与 延迟"| C["更贴近运维需求"]
    S --> V["阈值无关 AUC-ROC AUC-PR VUS"]
```

图中：从逐点分数出发，可走阈值化（逐点 F1、PA、事件级）或阈值无关（AUC、VUS）两条路。结论：**点调整 PA
会让随机分数也能得到很高的 F1**，所以论文里的 PA-F1
不应被直接比较，推荐用阈值无关的 VUS 与事件级指标，见 [点调整 PA 的陷阱与
VUS 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## 获取与加载

``` python
# 方式一：TSB-AD / TSB-UAD 等基准库（含统一接口）
# 方式二：直接下载
#   SMD    https://github.com/NetManAIOps/OmniAnomaly
#   MSL/SMAP https://github.com/khundman/telemanom
#   SWaT/WADI  需向 iTrust 申请
#   UCR Anomaly  https://www.cs.ucr.edu/~eamonn/time_series_data_2018/UCR_TimeSeriesAnomalyDatasets2021.zip
import numpy as np
train = np.loadtxt("SMD/train/machine-1-1.txt", delimiter=",")      # (T, 38)
test  = np.loadtxt("SMD/test/machine-1-1.txt", delimiter=",")
label = np.loadtxt("SMD/test_label/machine-1-1.txt", delimiter=",") # 0/1 每点标签
```

Time-Series-Library 的 `anomaly_detection` 任务内置了 SMD/MSL/SMAP/SWaT/PSM
的数据加载，见 [Time-Series-Library
复现](1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary.md)。

## 使用建议

1.  **至少用两类数据集**：多变量（SMD/SWaT）+ 单变量（UCR）；
2.  **报告阈值无关指标**（AUC、VUS）与事件级指标，不要只报 PA-F1；
3.  **包含简单基线**：滚动 3σ、移动平均残差、Isolation Forest，见 [Isolation
    Forest](0733_ML_OML_IsolationForest.md)、[控制图 3σ CUSUM
    EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)；
4.  阈值只能由**训练/验证数据**确定，见 [阈值选择 POT
    与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)；
5.  数据归一化统计量只来自训练集；
6.  结论要放回业务语境：基准上的最优 ≠ 现场最优，见 [工业项目
    设备异常检测](1208_ML_Tasks_TimeSeries_Project_Anomaly.md)。

## Reference

  - [Hundman et al., Detecting Spacecraft Anomalies Using LSTMs and
    Nonparametric Dynamic Thresholding (KDD 2018,
    arXiv 1802.04431)](https://arxiv.org/abs/1802.04431)
  - [Su et al., Robust Anomaly Detection for Multivariate Time Series
    through Stochastic Recurrent Neural Network (KDD 2019,
    OmniAnomaly)](https://doi.org/10.1145/3292500.3330672)
  - [Wu & Keogh, Current Time Series Anomaly Detection Benchmarks are
    Flawed and are Creating the Illusion of Progress
    (arXiv 2009.13807)](https://arxiv.org/abs/2009.13807)
  - [Kim et al., Towards a Rigorous Evaluation of Time-series Anomaly
    Detection (arXiv 2109.05257)](https://arxiv.org/abs/2109.05257)
  - [iTrust - SWaT /
    WADI](https://itrust.sutd.edu.sg/itrust-labs_datasets/)
