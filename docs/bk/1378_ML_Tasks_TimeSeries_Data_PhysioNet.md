-----

| Title     | ML Tasks TimeSeries Data PhysioNet                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:41:20Z`                                 |
| Updated @ | `2026-12-04T09:41:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1378) |

-----

# 医疗生理信号数据集 PhysioNet

医疗时序（心电 ECG、脑电 EEG、血压、血氧、ICU 监护）是时序分类、异常检测与预测的重要应用场景。**PhysioNet**
是最大的开放生理信号数据平台，附带 **WFDB
标准格式**与一系列**年度挑战赛**。本文介绍常用数据集、数据格式与标注、\*\*评估陷阱（受试者泄漏、类别不平衡、标注噪声）\*\*与伦理合规。场景背景见
[医疗信号 ECG EEG 分类](1204_ML_Tasks_TimeSeries_Scenario_Medical.md)。

## 平台与格式

| 项                      | 说明                                                              |
| ---------------------- | --------------------------------------------------------------- |
| PhysioNet / PhysioBank | 由 MIT 与合作者维护的开放生理数据与软件                                          |
| **WFDB 格式**            | 一条记录由头文件（`.hea`，采样率、通道、增益）、信号文件（`.dat`）与注释文件（`.atr` 等，标注点或区间）组成 |
| 访问                     | 开放集可直接下载；受限集（如 MIMIC）需**认证与数据使用协议**（含伦理培训）                      |
| 软件                     | Python `wfdb`、MATLAB WFDB toolbox                               |

关键元数据：**采样率**（ECG 常 250~~500 Hz；EEG 100~~256
Hz）、**导联/通道**、**幅度单位与增益**、**注释类型**。

## 心电（ECG）

| 数据集                                                   | 内容                           | 用途                     |
| ----------------------------------------------------- | ---------------------------- | ---------------------- |
| **MIT-BIH Arrhythmia Database**                       | 48 条 30 分钟双导联记录，逐搏标注         | 心律失常搏动分类的经典基准（AAMI 类别） |
| **MIT-BIH Atrial Fibrillation / Normal Sinus Rhythm** | 房颤与正常窦律                      | 房颤检测                   |
| **PTB / PTB-XL**                                      | 临床 12 导联，PTB-XL 约 2 万条、多标签诊断 | 多标签 ECG 分类，规模较大        |
| **PhysioNet/CinC Challenge 2017**                     | 单导联 AF 分类（正常、AF、其他、噪声）       | AF 筛查                  |
| **PhysioNet/CinC Challenge 2020/2021**                | 多导联、多机构 12 导联，27 类           | 多标签分类，**跨机构泛化**        |
| **China Physiological Signal Challenge（CPSC）**        | 12 导联                        | 分类                     |

## 脑电（EEG）与其他

| 数据集                                | 内容               | 用途              |
| ---------------------------------- | ---------------- | --------------- |
| **CHB-MIT Scalp EEG**              | 儿童癫痫头皮脑电，标注发作起止  | 癫痫发作检测与预测       |
| **Sleep-EDF**                      | 多导睡眠图，睡眠分期标注     | 睡眠分期（5 类）       |
| **TUH EEG Corpus**                 | 大规模临床 EEG        | 基础模型预训练、异常/发作检测 |
| **MIMIC-III / MIMIC-IV（Waveform）** | ICU 电子病历与波形      | 脓毒症、死亡率预测；需认证   |
| **eICU**                           | 多中心 ICU          | 同上              |
| **BIDMC PPG and Respiration**      | 呼吸与 PPG          | 呼吸率估计           |
| **PhysioNet/CinC Challenge 2019**  | ICU 早期脓毒症预测（小时级） | 事件早期预测          |
| **Wearable：WESAD、PPG-DaLiA**       | 可穿戴情绪/活动         | 压力检测、心率估计       |

## 任务与典型评估

| 任务     | 标签                  | 指标                             |
| ------ | ------------------- | ------------------------------ |
| 心律失常分类 | 搏动类别（N、S、V、F、Q）     | 宏 F1、各类灵敏度/特异度（类别极不平衡）         |
| AF 检测  | 二分类/四分类             | F1、AUROC                       |
| 癫痫发作检测 | 发作区间                | **事件级**灵敏度、**每小时误报数**、延迟       |
| 睡眠分期   | 5 类（W、N1、N2、N3、REM） | 准确率、Cohen's κ、宏 F1             |
| ICU 预警 | 未来 $h$ 小时内事件        | AUROC、AUPRC、**提前量**、Utility 分数 |

## 评估陷阱

``` mermaid
flowchart TD
    A["医疗时序评估"] --> B["受试者泄漏"]
    A --> C["类别不平衡"]
    A --> D["标注噪声 与 不一致"]
    A --> E["机构 与 设备差异"]
    B --> B1["必须按受试者划分 留一受试者"]
    C --> C1["宏平均 AUPRC 事件级指标"]
    D --> D1["多专家标注 一致性 κ"]
    E --> E1["跨机构验证"]
```

图中：四类陷阱及对策。结论：医疗数据上**随机按片段划分的高准确率几乎不可信**。

| 陷阱               | 说明                            | 对策                                                                                |
| ---------------- | ----------------------------- | --------------------------------------------------------------------------------- |
| **受试者泄漏**        | 同一受试者的片段同时出现在训练与测试，模型学到的是"认人" | 按受试者分组划分（留一受试者/分组 K 折），见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md) |
| **类别不平衡**        | 异常极少，准确率虚高                    | 宏 F1、AUPRC、灵敏度/特异度、每小时误报                                                          |
| **逐窗评估 vs 事件评估** | 发作检测要看"是否发现一次事件"，窗口级指标会失真     | 事件级与延迟指标，见 [点调整 PA 的陷阱与 VUS 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)  |
| **标注噪声**         | 专家间不一致、边界不精确                  | 多标注者一致性，鲁棒损失                                                                      |
| **设备/机构偏移**      | 不同设备增益、滤波、采样率                 | 统一预处理，跨机构测试集                                                                      |
| **时间泄漏**         | 预测任务用了事件之后的信息                 | 严格以"预测时点"截断                                                                       |
| **预处理泄漏**        | 在全数据上标准化                      | 只用训练集统计量                                                                          |

## 预处理要点

1.  **重采样到统一采样率**，注意抗混叠，见
    [采样率转换与抗混叠](1385_ML_Tasks_TimeSeries_Data_SampleRateConversion.md)；
2.  带通去基线漂移与高频噪声、去工频，**使用因果滤波**用于实时场景，见 [数字滤波器设计 FIR
    IIR](1371_ML_Tasks_TimeSeries_Math_DigitalFilter.md)；
3.  分段（窗口长度与步长）：心搏级、30 秒（睡眠）、10 秒（AF）等；
4.  导联统一与缺失导联处理；
5.  逐记录归一化（z-score）。

## 伦理与合规

  - 数据多来自患者，**去标识化**是基本要求；受限集必须遵守使用协议，不得再分发；
  - 模型用于临床决策需要**监管验证**（前瞻研究）；
  - 报告结果时避免夸大，说明数据来源与局限，见
    [数据合规与审计](1619_ML_Tasks_TimeSeries_Engineering_ComplianceAudit.md)。

## Reference

  - [Goldberger et al., PhysioBank, PhysioToolkit, and PhysioNet
    (Circulation, 2000)](https://doi.org/10.1161/01.CIR.101.23.e215)
  - [Moody & Mark, The impact of the MIT-BIH Arrhythmia Database (IEEE
    EMB Magazine, 2001)](https://doi.org/10.1109/51.932724)
  - [Wagner et al., PTB-XL, a large publicly available
    electrocardiography dataset (Scientific
    Data, 2020)](https://doi.org/10.1038/s41597-020-0495-6)
  - [Reyna et al., Will Two Do? Varying Dimensions in
    Electrocardiography: The PhysioNet/Computing in Cardiology
    Challenge 2021](https://doi.org/10.22489/CinC.2021.001)
  - [Johnson et al., MIMIC-IV (Scientific
    Data, 2023)](https://doi.org/10.1038/s41597-022-01899-x)
