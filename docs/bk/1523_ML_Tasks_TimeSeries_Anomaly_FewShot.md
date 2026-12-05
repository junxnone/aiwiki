-----

| Title     | ML Tasks TimeSeries Anomaly FewShot                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:03:51Z`                                 |
| Updated @ | `2026-12-05T05:03:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1523) |

-----

# 少样本异常检测

**少样本异常检测**假设只有**极少数（几个到几十个）标注异常**或只有少量正常样本，要在**新设备、新指标、新领域**上快速部署检测器。思路是**迁移与元学习**：在大量相关任务上学习"如何检测异常"，遇到新任务时只用几个样本适配；或者借助**基础模型**，通过上下文或轻量适配实现零/少样本检测。

## 主要路线

| 路线          | 做法                                                                                     | 说明                                                              |
| ----------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| 度量/原型学习     | 学习一个嵌入空间，用少量支持样本构成原型，按距离判断                                                             | 类似小样本分类                                                         |
| 元学习（MAML 类） | 在多个任务上元训练，使模型对新任务经少量梯度步即适配                                                             | 见 [元学习与模型选择](1435_ML_Tasks_TimeSeries_ML_MetaLearning.md)       |
| 基础模型 + 轻量适配 | 用 [MOMENT](1528_ML_Tasks_TimeSeries_Anomaly_MOMENTAnomaly.md) 等预训练模型作为特征提取/重构器，只微调少量参数 | 零/少样本，见 [微调](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md) |
| 合成异常 + 少量真实 | 用 [合成异常注入](1522_ML_Tasks_TimeSeries_Anomaly_SyntheticInjection.md) 扩充，再用少量真实标注校准       | 实用                                                              |
| LLM 零样本     | 把序列文本化让 LLM 判断，见 [LLM 零样本异常检测](1305_ML_Tasks_TimeSeries_Anomaly_LLMZeroShot.md)        | 成本高、稳定性一般                                                       |

## 原型方法的形式

设有 $K$ 个支持样本 ${(x\_i,y\_i)}$，嵌入网络 $\\phi\_\\theta$；每类原型为该类嵌入的均值，查询样本 $q$
属于类 $c$ 的概率由距离的 softmax 给出：

$$ \\mathbf{p}*c=\\frac1{|S\_c|}\\sum*{(x\_i,y\_i)\\in
S\_c}\\phi\_\\theta(x\_i),\\qquad P(y=c\\mid
q)=\\frac{\\exp\\bigl(-d(\\phi\_\\theta(q),\\mathbf{p}*c)\\bigr)}{\\sum*{c'}\\exp\\bigl(-d(\\phi\_\\theta(q),\\mathbf{p}\_{c'})\\bigr)}
$$

其中：

  - $S\_c$：类别 $c$（正常/异常）的支持集；$\\mathbf{p}\_c$：类别原型
  - $d(\\cdot,\\cdot)$：距离（欧氏或余弦距离）；$q$：待判定的查询窗口
  - 由于异常通常只有极少样本，**以正常原型为中心**、用距离阈值判断更稳定

## 评估注意

1.  少样本评估**方差很大**：要在多个随机抽样的支持集上重复，并报告均值与标准差，见
    [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)。
2.  训练任务与测试任务要**领域分离**（如换设备类型），否则只测到记忆。
3.  对比基线：先看**完全无监督**的 [Isolation Forest](0733_ML_OML_IsolationForest.md)
    与
    [重构方法](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)；复杂方法需要显著超越。
4.  弱标注视角见 [弱监督与 PU
    学习](1524_ML_Tasks_TimeSeries_Anomaly_WeakSupervisionPU.md)。

## Reference

  - Snell, Swersky & Zemel, *Prototypical Networks for Few-shot
    Learning*, NeurIPS 2017
  - Finn, Abbeel & Levine, *Model-Agnostic Meta-Learning (MAML)*, ICML
    2017
  - Goswami et al., *MOMENT: A Family of Open Time-series Foundation
    Models*, ICML 2024
