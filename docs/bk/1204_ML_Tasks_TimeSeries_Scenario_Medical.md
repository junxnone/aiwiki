-----

| Title     | ML Tasks TimeSeries Scenario Medical                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:51:43Z`                                 |
| Updated @ | `2026-12-04T02:58:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1204) |

-----

# 医疗信号 ECG EEG 分类

医疗时间序列包括**心电图（ECG）、脑电图（EEG）、肌电（EMG）、PPG、血氧、呼吸、血糖、ICU
生命体征**。典型任务是**分类**（心律失常类型、癫痫发作、睡眠分期）、**检测**（房颤、R
波定位）、**异常监护**和**预测**（败血症预警）。特点是**样本小、个体差异大、标签昂贵且有噪声、类别极不平衡、可解释与安全要求高**。任务背景见
[时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 常见信号

| 信号           | 采样率（典型）      | 任务                | 特点                                                                 |
| ------------ | ------------ | ----------------- | ------------------------------------------------------------------ |
| ECG（心电）      | 250\~500 Hz  | 心律失常分类、房颤检测、R 波检测 | 波形结构明确（P、QRS、T），多导联                                                |
| EEG（脑电）      | 128\~1000 Hz | 癫痫发作检测、睡眠分期、脑机接口  | 信噪比低，多通道（10\~256），个体差异大                                            |
| EMG（肌电）      | 1 kHz 以上     | 手势识别、假肢控制         | 高频，易受运动伪迹影响                                                        |
| PPG（光电容积脉搏波） | 25\~100 Hz   | 心率、血氧、血压估计        | 可穿戴设备常见，运动伪迹严重                                                     |
| ICU 生命体征     | 分钟\~小时（不规则）  | 败血症、恶化预警          | 不规则采样、大量缺失，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md) |

表后说明：各行依次为信号、采样率、任务和特点。**采样率和通道数**决定了输入长度与计算量，也影响模型选择。

## 典型流程

``` mermaid
flowchart LR
    R["原始信号"] --> P["预处理 去基线漂移 工频滤波 重采样"]
    P --> W["切分窗口 按节拍或固定长度"]
    W --> F["特征或表示 手工特征 小波 深度编码"]
    F --> C["分类 或 检测"]
    C --> V["验证 按患者划分 跨设备评估"]
```

图中：原始信号先去除基线漂移与工频干扰，再切窗口；然后手工特征或深度表示；最后分类或检测；验证阶段要**按患者划分**。结论：医疗信号的预处理（滤波、质量控制）与**严格的数据划分**是关键。

预处理常见操作：

  - 带通滤波（ECG 约 0.5\~40 Hz）去除基线漂移与高频噪声，见
    [滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)；
  - 50/60 Hz 工频陷波；
  - 重采样到统一频率，见 [重采样
    对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)；
  - 质量评估，剔除电极脱落、运动伪迹片段；
  - 归一化：按个体或按窗口，见 [RevIN
    可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。

## 方法

| 方法                | 说明                                                                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 手工特征 + 经典分类器      | HRV 特征、小波系数、频带能量 + SVM/GBDT；可解释、数据少时稳健                                                                                                     |
| 时间序列分类器           | [ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md)、[MiniRocket 与 MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)：随机卷积核加线性分类，速度快、精度强   |
| 1D CNN / ResNet   | 端到端从波形学习，ECG 分类的主流（如 PhysioNet 挑战赛方案）                                                                                                      |
| RNN / Transformer | 建模长上下文，如睡眠分期的跨时段依赖                                                                                                                         |
| 自监督预训练            | 标注少时用对比或掩码重构学习表示，见 [TF-C 时频一致性对比](1287_ML_Tasks_TimeSeries_Generative_TFC.md)、[CoST 与 TNC](1286_ML_Tasks_TimeSeries_Generative_CoSTTNC.md) |
| 基础模型              | [MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md) 等在分类任务上评测过                                                                         |

## 关键陷阱

1.  **按患者划分，而非按片段随机划分**：同一患者的相邻片段高度相关，随机划分会让测试集泄漏训练信息，指标虚高；必须保证同一患者只出现在训练或测试之一，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
2.  **类别不平衡**：病理样本稀少；使用加权损失、重采样、分层划分，并以 **F1、AUPRC、敏感性/特异性**评估，不要只看准确率。
3.  **标签质量**：医生标注存在分歧（inter-rater variability）；用多专家共识或软标签。
4.  **跨设备/跨人群泛化**：不同设备采样、滤波特性不同；需要外部验证集。
5.  **可解释性与安全**：模型输出需要给出依据（显著波形、注意力），并保留人工复核。
6.  **隐私与合规**：医疗数据受严格监管，需脱敏、授权。

## 评估指标

| 任务       | 常用指标                      |
| -------- | ------------------------- |
| 多类心律分类   | 宏平均 F1、每类敏感性与特异性          |
| 房颤等二分类筛查 | 敏感性、特异性、AUROC、AUPRC       |
| 癫痫发作检测   | 事件级敏感性、每小时误报次数（FA/h）、检测延迟 |
| 睡眠分期     | Cohen's κ、宏 F1            |

事件级评估的思想与异常检测类似，见 [点调整 PA 的陷阱与 VUS
指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## 数据集

  - **PhysioNet / MIT-BIH 心律失常数据库**、PhysioNet/CinC 挑战赛 ECG 数据；
  - **TUH EEG（癫痫）**、CHB-MIT 头皮 EEG、Sleep-EDF 睡眠数据；
  - UCR/UEA 档案中的 ECG200、ECG5000 等小型分类数据，见 [UCR 与 UEA
    分类档案](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)。

## 信号预处理与关键特征

| 信号        | 有用频带                    | 常见预处理                            |
| --------- | ----------------------- | -------------------------------- |
| ECG（心电）   | 0.5–40 Hz               | 带通滤波、基线漂移去除、工频陷波（50/60 Hz）、R 波检测 |
| EEG（脑电）   | 0.5–45 Hz（δ θ α β γ 频段） | 带通、伪迹（眨眼、肌电）去除、重参考               |
| PPG（光电容积） | 0.5–8 Hz                | 运动伪迹去除                           |
| EMG（肌电）   | 20–450 Hz               | 整流、包络                            |

表后说明：不同信号频带不同，滤波器的设计应保留诊断信息的频段（见
[滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)）。

心率变异性（HRV）是 ECG 衍生的重要特征，基于相邻 R-R 间期 $RR\_i$：

$$
\\text{SDNN}=\\sqrt{\\frac{1}{N-1}\\sum\_{i}\\bigl(RR\_i-\\overline{RR}\\bigr)^{2}},\\qquad
\\text{RMSSD}=\\sqrt{\\frac{1}{N-1}\\sum\_{i}\\bigl(RR\_{i+1}-RR\_i\\bigr)^{2}}
$$

其中 $N$ 为间期个数，$\\overline{RR}$ 为平均间期；SDNN 反映总体变异，RMSSD 反映短期（副交感）变异。EEG
常用各频段功率（对功率谱积分），见
[功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。

## 评估必须按受试者划分

医疗数据中同一受试者的样本高度相关，如果随机划分，会造成**受试者泄漏**，使准确率虚高。应使用\*\*留一受试者（leave-one-subject-out）\*\*或受试者分组的交叉验证：

$$
\\text{Acc}*{\\text{LOSO}}=\\frac1S\\sum*{s=1}^{S}\\text{Acc}\\bigl(f\_{-s};\\
\\text{受试者 }s\\bigr) $$

其中 $S$ 为受试者数，$f\_{-s}$ 为不含受试者 $s$ 的训练集所训练的模型。另外类别通常不平衡（如房颤样本少），应报告宏
F1、AUC-PR，并按事件而非单个窗口汇报，见
[时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)、[时序评估指标](0610_ML_Tasks_TimeSeries_Metrics.md)。

## Reference

  - [PhysioNet](https://physionet.org/)
  - [Hannun et al., Cardiologist-level arrhythmia detection with
    convolutional neural networks (Nature Medicine, 2019,
    arXiv 1707.01836)](https://arxiv.org/abs/1707.01836)
  - [Dempster et al., ROCKET
    (arXiv 1910.13051)](https://arxiv.org/abs/1910.13051)
