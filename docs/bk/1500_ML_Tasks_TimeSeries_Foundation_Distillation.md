-----

| Title     | ML Tasks TimeSeries Foundation Distillation            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:55:30Z`                                 |
| Updated @ | `2026-12-05T04:55:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1500) |

-----

# 蒸馏与小型化

基础模型精度高但**推理贵、部署重**。许多业务只需要在**特定领域**达到相近精度，因此可以用**知识蒸馏**把大模型（教师）的能力迁移到小模型（学生），或用**剪枝、量化**压缩。实践中，**专门训练的小模型
+ 领域数据**常常能追平通用大模型的零样本结果，同时成本低一个数量级。

## 知识蒸馏

学生同时拟合真值与教师输出：

$$ \\mathcal{L}=\\alpha,\\ell\\bigl(y,\\hat
y\_S\\bigr)+(1-\\alpha),\\ell\\bigl(\\hat y\_T,\\hat y\_S\\bigr) $$

其中：

  - $y$：真实标签（未来真值）；$\\hat y\_T$：教师预测；$\\hat y\_S$：学生预测
  - $\\alpha\\in\[0,1\]$：平衡真值与教师的权重；$\\ell$：回归用 MSE/分位数损失，概率输出可用 KL
    散度匹配分布
  - 教师可以在**未标注的大量序列**上生成伪标签，从而扩大学生的训练数据

## 常见路线

| 路线        | 说明                                                                                                                 |
| --------- | ------------------------------------------------------------------------------------------------------------------ |
| 伪标签蒸馏     | 教师给领域内无标注序列生成预测，学生学习                                                                                               |
| 特征/中间层蒸馏  | 匹配教师隐表示，适合结构相近的模型                                                                                                  |
| 压缩到线性/树模型 | 学生用 [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md) 或 [LightGBM](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)，部署最轻 |
| 量化与剪枝     | 对模型直接压缩，见 [量化总览](0312_MO_Quantization.md)、[训练后量化 PTQ](0702_MO_Quantization_PTQ.md)                                 |
| 小型预训练模型   | 例如 [TTM](0655_ML_Tasks_TimeSeries_Foundation_TTM.md)，直接从小规模开始预训练                                                   |

## 实践注意

1.  **蒸馏上限**由教师决定；教师在该领域本身表现差则学生也差，先用
    [零样本评估](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)
    验证。
2.  蒸馏数据与评估数据要严格按时间切分，避免泄漏。
3.  部署时按 [成本与能耗核算](1615_ML_Tasks_TimeSeries_Engineering_CostEnergy.md)
    比较**精度/延迟/成本**；边缘设备见 [TinyML 与 MCU
    部署](1612_ML_Tasks_TimeSeries_Engineering_TinyML.md)。
4.  蒸馏同时降低了**集成**的推理成本，见
    [深度集成与不确定性](1441_ML_Tasks_TimeSeries_Deep_DeepEnsemble.md)。

## Reference

  - Hinton, Vinyals & Dean, *Distilling the Knowledge in a Neural
    Network*, 2015
  - Ekambaram et al., *Tiny Time Mixers (TTMs)*, NeurIPS 2024
  - Gou et al., *Knowledge Distillation: A Survey*, IJCV, 2021
