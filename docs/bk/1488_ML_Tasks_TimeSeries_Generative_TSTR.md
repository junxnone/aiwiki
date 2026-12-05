-----

| Title     | ML Tasks TimeSeries Generative TSTR                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:52:16Z`                                 |
| Updated @ | `2026-12-05T04:52:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1488) |

-----

# 合成数据评估 TSTR

合成时序是否"好"，需要回答三个问题：**像不像（保真度）**、**有没有用（效用）**、**会不会泄露（隐私）**。\*\*TSTR（Train
on Synthetic, Test on Real）\*\*回答效用问题：**用合成数据训练下游模型，在真实测试集上评估**，并与
\*\*TRTR（真实训练、真实测试）\*\*比较。若 TSTR 接近 TRTR，说明合成数据保留了对任务有用的信息。

## 评估三维度

| 维度  | 方法                              | 说明                                                                         |
| --- | ------------------------------- | -------------------------------------------------------------------------- |
| 保真度 | 边缘分布、自相关、谱、t-SNE/PCA 可视化、判别式分类器 | 合成与真实是否可区分                                                                 |
| 效用  | **TSTR**、TRTS、TSTS              | 下游任务表现                                                                     |
| 隐私  | 最近邻距离、成员推断攻击、差分隐私预算             | 是否记忆/泄露真实样本，见 [差分隐私合成](1487_ML_Tasks_TimeSeries_Generative_DPSynthetic.md) |

## 指标

$$
\\text{效用比}=\\frac{\\mathrm{Metric}*{\\text{TSTR}}}{\\mathrm{Metric}*{\\text{TRTR}}},\\qquad
\\text{判别分数}=\\bigl|\\mathrm{Acc}\_{\\text{real vs. syn}}-0.5\\bigr| $$

其中：

  - $\\mathrm{Metric}*{\\text{TSTR}}$：合成训练、真实测试的下游指标（如预测 MAE
    的倒数、分类准确率）；$\\mathrm{Metric}*{\\text{TRTR}}$：真实训练的基线
  - 效用比接近 1 越好（对误差类指标需取反向比值）
  - 判别分数：训练一个分类器区分真实与合成，准确率越接近 0.5（不可区分）越好，该分数越接近 0

## 实践要点

1.  **划分**：真实数据先划分训练/验证/测试；生成模型**只用训练部分**训练，TSTR
    的测试集必须是**未参与生成模型训练**的真实数据，否则会高估效用。
2.  **下游任务要有代表性**：预测、分类、异常检测分别评估；选择一两个简单模型（线性、GBDT）和一个深度模型，避免对某个模型过拟合。
3.  仅用**平均指标**不够，需要检查**极端值、季节性、相关结构**是否被保留，见
    [Stationarity](1212_ML_Tasks_TimeSeries_Math_Stationarity.md) 与
    [ACF](1211_ML_Tasks_TimeSeries_Math_ACF.md)。
4.  与
    [条件生成与情景模拟](1486_ML_Tasks_TimeSeries_Generative_ConditionalGeneration.md)
    配合，用于验证情景样本的可用性；TimeGAN 论文提出了"判别 + 预测"两个常用分数。

## Reference

  - Yoon, Jarrett & van der Schaar, *Time-series Generative Adversarial
    Networks (TimeGAN)*, NeurIPS 2019
  - Esteban, Hyland & Rätsch, *Real-valued (Medical) Time Series
    Generation with Recurrent Conditional GANs*, 2017（TSTR 的提出）
  - Ang et al., *Tab-DDPM / Synthetic data evaluation* 相关综述，2023
