-----

| Title     | ML Tasks TimeSeries Foundation MedicalFM               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:57:51Z`                                 |
| Updated @ | `2026-12-05T04:57:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1504) |

-----

# 医疗 ECG EEG 基础模型

医疗生理信号（心电 ECG、脑电 EEG、光电容积 PPG
等）具有**高采样率、多导联、标注昂贵、个体差异大**的特点，非常适合**自监督预训练**：先用海量无标注信号学习通用表示，再用少量标注微调到心律失常分类、睡眠分期、癫痫检测等。**医疗信号基础模型**就是这条路线的产物。场景见
[医疗信号 ECG EEG 分类](1204_ML_Tasks_TimeSeries_Scenario_Medical.md)，数据见
[PhysioNet](1378_ML_Tasks_TimeSeries_Data_PhysioNet.md)。

## 常见预训练方式

| 方式       | 做法                                                                 | 代表                                                                                        |
| -------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| 掩码重构     | 掩掉信号片段，重构原信号                                                       | BIOT、LaBraM（EEG）等，见 [掩码预训练 TST](1480_ML_Tasks_TimeSeries_Generative_MaskedPretrainTST.md) |
| 对比学习     | 同一信号的不同增强/不同导联为正样本                                                 | CLOCS、TS-TCC 一类，见 [TS-TCC](1478_ML_Tasks_TimeSeries_Generative_TSTCC.md)                  |
| 跨模态对齐    | 信号与诊断报告/文本对齐                                                       | 信号—文本多模态预训练                                                                               |
| 通用时序模型迁移 | 直接用 [MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md) 等做特征提取 | 作为基线                                                                                      |

## 医疗信号的特殊处理

1.  **导联与电极布局差异**：不同设备导联数不同，需要对**通道**做可变数目的处理（通道嵌入或空间位置编码），见
    [变量位置编码](1470_ML_Tasks_TimeSeries_Deep_VariablePE.md)。
2.  **采样率不一致**：先重采样到统一采样率，再 patch 化，见
    [重采样与对齐](1223_ML_Tasks_TimeSeries_Data_Resampling.md)。
3.  **按受试者划分**：训练/测试必须**按患者划分**，否则同一人的信号泄漏会使指标虚高，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
4.  **类别不平衡**：异常事件稀少，需要 AUROC/AUPRC 与代价敏感，见
    [类别不平衡与代价敏感](1534_ML_Tasks_TimeSeries_Classification_ImbalanceCostSensitive.md)。

## 评估

$$ \\mathrm{AUPRC}=\\sum\_{k}(R\_k-R\_{k-1}),P\_k $$

其中：

  - $P\_k,R\_k$：把预测分数按阈值从高到低排列，第 $k$ 个阈值对应的精确率与召回率
  - 在阳性样本很少时，AUPRC 比 AUROC 更能反映模型对少数类的效果

**合规与伦理**：医疗数据涉及隐私，需要去标识与审计，见
[数据合规与审计](1619_ML_Tasks_TimeSeries_Engineering_Compliance.md)；临床落地还需要不确定性与可解释性，见
[CAM 与关键子序列](1543_ML_Tasks_TimeSeries_Classification_CAM.md)。

## Reference

  - Kiyasseh, Zhu & Clifton, *CLOCS: Contrastive Learning of Cardiac
    Signals Across Space, Time, and Patients*, ICML 2021
  - Yang, Westover & Sun, *BIOT: Biosignal Transformer for Cross-data
    Learning in the Wild*, NeurIPS 2023
  - Jiang et al., *Large Brain Model for Learning Generic
    Representations with Tremendous EEG Data in BCI (LaBraM)*, ICLR 2024
