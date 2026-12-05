-----

| Title     | ML Tasks TimeSeries Competition PhysioNetCases         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:35:57Z`                                 |
| Updated @ | `2026-12-05T05:35:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1625) |

-----

# PhysioNet 挑战案例

**PhysioNet/Computing in Cardiology Challenge**（自 2000
年起每年举办）是**生理信号与临床时序**领域最有影响力的公开挑战系列。题目覆盖**心电分类、脓毒症早期预测、死亡风险预测、心音分类、睡眠分期**等，数据来自真实临床。它们的价值在于：**提供了严谨的评估协议、隐藏的测试集与可复现的基线**，也暴露了医疗时序建模的典型难题。数据入口见
[PhysioNet 数据](1378_ML_Tasks_TimeSeries_Data_PhysioNet.md)。

## 代表性挑战

| 年份        | 题目             | 任务与特点                                                                                       |
| --------- | -------------- | ------------------------------------------------------------------------------------------- |
| 2012      | 预测 ICU 患者院内死亡  | 稀疏、不规则采样的多变量临床时序（48 小时），见 [GRU-D 与 BRITS](1553_ML_Tasks_TimeSeries_Imputation_GRUDBRITS.md) |
| 2017      | 从单导联心电识别房颤     | 短单导联 ECG（9 到 60 秒），4 类（正常/房颤/其他/噪声），类别不平衡                                                   |
| 2019      | 脓毒症的**早期预测**   | ICU 逐小时数据，要在发病前预测；**用时间加权的效用函数**评价                                                          |
| 2020/2021 | 多导联 ECG 的多标签分类 | 多个数据库、跨机构泛化、**多标签**与类别权重                                                                    |
| 2023      | 心脏骤停后的神经预后预测   | 脑电 + 临床变量，预后预测                                                                              |

## 评价设计

挑战往往用**任务相关**的评价而非通用准确率。例如 2019
的脓毒症预测按**预测时间**给分——**越早且正确，得分越高；晚预测或误报则被惩罚**。其思路是：

$$ U(t)=\\begin{cases}u\_{\\text{TP}}(t),&\\text{阳性预测且真阳性（随离发病时间而变化）}\\
u\_{\\text{FP}},&\\text{假阳性（负效用）}\\
u\_{\\text{FN}}(t),&\\text{漏报（随时间而惩罚）}\\
0,&\\text{真阴性}\\end{cases},\\qquad
\\text{归一化效用}=\\frac{U\_{\\text{model}}-U\_{\\text{inaction}}}{U\_{\\text{optimal}}-U\_{\\text{inaction}}}
$$

其中：

  - $u\_{\\text{TP}}(t)$：在最佳预警窗口内正确报警的得分，随报警早晚分段线性变化；$u\_{\\text{FP}},u\_{\\text{FN}}(t)$：误报与漏报的（负）得分
  - 归一化到"不预测"（inaction）与"最优预测"之间，便于跨数据集比较；设计依据是**临床价值**而非分类准确率
  - 与
    [早期分类](1533_ML_Tasks_TimeSeries_Classification_EarlyClassification.md)
    的准确率—及时性折中同源

## 案例中的共性问题与做法

| 问题            | 做法                                                                                                          |
| ------------- | ----------------------------------------------------------------------------------------------------------- |
| **稀疏与缺失**     | 缺失本身有信息（病情重则测得多）：把掩码与时间间隔作为输入，见 [缺失机制](1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism.md)             |
| **类别不平衡**     | 阈值调节、加权损失、以 AUPRC 与任务效用评估，见 [类别不平衡与代价敏感](1534_ML_Tasks_TimeSeries_Classification_ImbalanceCostSensitive.md) |
| **跨机构泛化**     | 训练集与隐藏测试集来自**不同医院/设备**，分布漂移显著；用域适应、数据增强，见 [分类数据增强](1542_ML_Tasks_TimeSeries_Classification_Augmentation.md) |
| **特征 vs 端到端** | 早期冠军多用**手工特征 + GBDT**，之后端到端深度（ResNet/Transformer）在大数据上占优                                                    |
| **标签噪声**      | 临床标注不一致，需要鲁棒训练                                                                                              |
| **泄漏**        | **必须按患者划分**；同一患者的多条记录不得跨训练/测试，见 [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)                            |

## 方法回顾（以 2017 房颤为例）

1.  **预处理**：重采样、去基线漂移（高通/小波）、归一化；
2.  **特征**：RR 间期的变异性（RMSSD、SDNN）、波形形态、频域特征，见 [振动分析
    包络谱](1589_ML_Tasks_TimeSeries_Maintenance_VibrationEnvelope.md)
    的频域思想；
3.  **模型**：GBDT + 手工特征，或 1D-CNN/ResNet + LSTM 的端到端；
4.  **集成**：多个模型投票，提升稳健性；
5.  可解释性：给医生看关键波段，见 [CAM
    与关键子序列](1543_ML_Tasks_TimeSeries_Classification_CAM.md)。

## 实践建议

1.  把**评分函数**当作任务定义的一部分来读，据此设计阈值与后处理。
2.  复现要用官方划分与官方评分脚本；报告多个随机种子，见
    [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)。
3.  医疗落地还要考虑合规与伦理，见
    [医疗信号基础模型](1504_ML_Tasks_TimeSeries_Foundation_MedicalFM.md)、[数据合规与审计](1619_ML_Tasks_TimeSeries_Engineering_Compliance.md)。

## Reference

  - Clifford et al., *AF Classification from a Short Single Lead ECG
    Recording: The PhysioNet/Computing in Cardiology Challenge 2017*,
    Computing in Cardiology, 2017
  - Reyna et al., *Early Prediction of Sepsis From Clinical Data: The
    PhysioNet/Computing in Cardiology Challenge 2019*, Critical Care
    Medicine, 2020
  - Silva et al., *Predicting In-Hospital Mortality of ICU Patients: The
    PhysioNet/Computing in Cardiology Challenge 2012*, Computing in
    Cardiology, 2012
  - Goldberger et al., *PhysioBank, PhysioToolkit, and PhysioNet*,
    Circulation, 2000
