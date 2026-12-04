-----

| Title     | ML Tasks TimeSeries Scenario Maintenance               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:51:32Z`                                 |
| Updated @ | `2026-12-04T02:58:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1202) |

-----

# 工业设备预测性维护

预测性维护（Predictive Maintenance,
PdM）用传感器时间序列（振动、温度、电流、压力、声音）判断设备**是否在退化、还能运行多久、该何时检修**。它介于"坏了再修"（事后维护）与"定期检修"（预防性维护）之间：目标是**在故障发生前、又不过早停机**。核心难点是**故障样本极少、工况多变、标签不可靠**。任务背景见
[时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 三类问题定义

| 问题            | 输出       | 标签需求          | 方法                                                     |
| ------------- | -------- | ------------- | ------------------------------------------------------ |
| 异常检测          | 当前是否偏离正常 | 只需正常数据（无监督）   | 见 [时间序列异常检测](0609_ML_Tasks_TimeSeries_Anomaly.md)      |
| 故障分类/诊断       | 属于哪种故障   | 每类故障的标注样本     | 序列分类，见 [ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md) |
| 剩余使用寿命（RUL）预测 | 距故障还有多久  | 全寿命周期的运行至失效数据 | 回归，见下                                                  |

表后说明：三类问题对数据的要求依次升高。现实中最先落地的是第一类，因为**不需要故障样本**；第三类需要完整的退化轨迹，数据最难获得。

## 数据与特征

``` mermaid
flowchart LR
    S["传感器 振动 温度 电流 压力 声学"] --> P["预处理 去噪 重采样 工况归一"]
    P --> F["特征 时域 频域 时频"]
    F --> M["模型 异常检测 分类 RUL 回归"]
    M --> D["决策 告警 检修计划 备件"]
```

图中：传感器信号经预处理（滤波、重采样、按工况归一）后提取特征，再进入模型，输出告警或检修计划。结论：**特征质量与工况处理**常比模型选择更重要。

常见特征：

| 域    | 特征                                                              | 说明                                                                |
| ---- | --------------------------------------------------------------- | ----------------------------------------------------------------- |
| 时域   | 均值、方差、RMS、峰度、峭度、波峰因子                                            | 峭度对冲击类故障敏感                                                        |
| 频域   | 频谱峰值、特征频率（轴承故障频率）、包络谱                                           | 机械故障对应特定频率，见 [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md) |
| 时频   | 短时傅里叶、小波                                                        | 非平稳信号（变速）                                                         |
| 学习特征 | 自编码器、[TS2Vec](0646_ML_Tasks_TimeSeries_Generative_TS2Vec.md) 表示 | 自监督，标注少时有用                                                        |

高频振动信号采样率可达 kHz 级，需先切成窗口提取特征，见
[滑窗与样本构造](1231_ML_Tasks_TimeSeries_Data_Windowing.md)。

## 主要挑战

1.  **故障样本稀少**：设备大多数时间正常，故障极少，监督分类难；需要**半监督/无监督**；
2.  **工况漂移**：转速、负载变化会改变信号基线，把"工况变化"误判为"故障"；需要按工况分组建基线或用工况作协变量，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)；
3.  **标签噪声**：故障时间点往往是维修记录而非真实开始时间；
4.  **传感器自身故障**：掉线、漂移会伪装成设备异常，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
5.  **个体差异**：同型号设备特性不同，需个体化基线；
6.  **可解释性**：维修人员需要知道"哪个通道、哪个频段异常"。

## 剩余使用寿命（RUL）预测

设设备在时刻 $t$ 的健康状态为 $h\_t$，当 $h\_t$ 首次低于阈值 $h\_{\\text{fail}}$ 时视为失效。RUL
定义为

$$ \\text{RUL}(t) = T\_{\\text{fail}} - t,\\qquad
T\_{\\text{fail}}=\\inf{\\tau: h\_\\tau \\le h\_{\\text{fail}}} $$

其中：

  - $t$：当前时刻；$\\tau$：任意时刻；
  - $h\_\\tau$：健康指标（可由传感器特征融合得到，或直接用模型估计）；
  - $h\_{\\text{fail}}$：失效阈值；$T\_{\\text{fail}}$：首次越过阈值的时刻；
  - $\\text{RUL}(t)$：当前到失效的剩余时间；训练标签常用"分段线性
    RUL"（早期取常数上限，后期线性下降），因为早期退化不可观测。

公开基准：NASA C-MAPSS 涡扇发动机退化数据集；方法从 LSTM/TCN 到 Transformer 都有应用。评估常用 RMSE
与非对称的 Score 函数（晚预测比早预测惩罚更重）。

## 落地建议

| 阶段   | 做法                                                                                                                                                 |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 起步   | 为每台设备/每类工况建正常基线，用简单统计控制图告警，见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)                                                 |
| 迭代   | 用无监督重构/预测模型（[TranAD](0649_ML_Tasks_TimeSeries_Anomaly_TranAD.md) 等）降低误报，见 [重构类 USAD 与 LSTM-AE](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md) |
| 积累标签 | 把运维工单与告警对齐，逐步形成半监督数据                                                                                                                               |
| 评估   | 关注**提前量与误报率**，而不是逐点 F1，见 [点调整 PA 的陷阱与 VUS 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)                                                     |
| 运营   | 告警降噪、根因提示，见 [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)                                                                        |

## 评估与价值

  - 业务价值 = 避免的停机损失 − 误报带来的检查成本；**误报率常比召回率更决定能否落地**；
  - 以**事件级**指标（提前多久、是否漏检）而非逐点指标评估；
  - 先在历史数据上回放（replay）验证，再小范围试运行。

项目化示例见 [工业项目 设备异常检测](1208_ML_Tasks_TimeSeries_Project_Anomaly.md)。

## 退化过程与剩余寿命

设设备健康指标 $X(t)$ 随时间劣化，用带漂移的**维纳过程**建模：

$$ X(t)=x\_0+\\mu,t+\\sigma B(t) $$

其中 $\\mu\>0$ 为退化速率（漂移），$\\sigma$ 为波动，$B(t)$ 为标准布朗运动。当 $X(t)$ 首次越过失效阈值
$w$ 时设备失效，**首次到达时间**（寿命）服从**逆高斯分布**：

$$
f\_T(t)=\\frac{w-x\_0}{\\sqrt{2\\pi\\sigma^{2}t^{3}}}\\exp\!\\Bigl(-\\frac{(w-x\_0-\\mu
t)^{2}}{2\\sigma^{2}t}\\Bigr),\\qquad \\mathbb
E\[T\]=\\frac{w-x\_0}{\\mu} $$

其中 $w-x\_0$ 为到阈值的距离，$\\mu$ 为漂移；均值寿命即距离除以速率。给定当前观测 $x\_t$，剩余寿命分布同形（把
$x\_0$ 换成 $x\_t$），因此 **RUL 是一个分布而不是一个数**，天然带不确定性。

## 维护决策：什么时候检修

设计划检修成本 $c\_p$，故障后修复成本 $c\_f\>c\_p$。当预测故障概率 $p(t)$ 满足：

$$ p(t),c\_f\>c\_p $$

时应提前检修。即**故障概率阈值**为 $c\_p/c\_f$：成本比越小，越早检修。这与
[预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)
中的阈值决策同构，也要求概率**经过校准**。

| 数据可得性      | 方法选择                                                                                                                                         |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 有大量全寿命周期数据 | 监督 RUL 回归（深度/GBDT）                                                                                                                           |
| 只有正常数据     | 异常检测，见 [PCA 与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md)、[重构类 USAD 与 LSTM-AE](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md) |
| 少量故障样本     | 退化模型（维纳/Gamma 过程）+ 贝叶斯更新                                                                                                                     |
| 多设备同型号     | 全局模型 + 设备静态特征，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)                                                                      |

表后说明：数据条件决定方法，且 RUL 评估要考虑**早预测与晚预测的不对称代价**。

## Reference

  - [Saxena et al., Damage propagation modeling for aircraft engine
    run-to-failure simulation (PHM 2008,
    C-MAPSS)](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)
  - [Lei et al., Machinery health prognostics: A systematic review
    (Mechanical Systems and Signal
    Processing, 2018)](https://doi.org/10.1016/j.ymssp.2017.11.024)
  - [Case Western Reserve University Bearing Data
    Center（轴承故障数据）](https://engineering.case.edu/bearingdatacenter)
