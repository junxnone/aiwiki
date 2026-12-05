-----

| Title     | ML Tasks TimeSeries Maintenance RULDeep                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:24:21Z`                                 |
| Updated @ | `2026-12-05T05:24:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1592) |

-----

# 深度 RUL 预测

深度方法把 RUL 视为**监督回归**：输入**多变量传感器时间窗**，输出**剩余寿命**（有时输出健康阶段）。它们**自动学习特征**，在
**C-MAPSS** 等数据集上显著超过传统方法，代表有
**CNN、LSTM、CNN-LSTM、Transformer、注意力与多尺度模型**。但需要大量失效轨迹，且**对评估设置极其敏感**。

## 基本流程

``` mermaid
flowchart LR
    S["多传感器序列"] --> N["标准化 按工况归一化"]
    N --> W["滑动窗口 长度 L"]
    W --> M["网络 CNN LSTM Transformer"]
    M --> R["RUL 回归头"]
    T["标签 分段线性 RUL"] --> L["损失 MSE"]
    R --> L
```

图中：传感器序列经标准化后切成固定长度窗口，送入深度网络，由回归头输出 RUL；训练标签通常采用**分段线性 RUL**，损失为
MSE。结论：模型的输入是窗口，标签的设计是影响性能的关键。

## 分段线性 RUL 标签

设备早期退化不明显，把早期 RUL 设为常数更合理（"健康期 RUL 恒为上限 $R\_{\\max}$"）：

$$ y\_t=\\min\\bigl(R\_{\\max},\\ T\_{\\text{fail}}-t\\bigr) $$

其中：

  - $T\_{\\text{fail}}$：该设备的失效时刻（训练轨迹已知）；$t$：当前时刻；$R\_{\\max}$：上限（C-MAPSS
    常取 125 或 130）
  - 未使用截断时，早期样本的真实 RUL 很大而特征几乎不变，模型会学成"噪声回归"；截断后训练更稳，也与实际的"早期不可预测"相符

## 常见架构

| 架构                     | 特点                                                                        |
| ---------------------- | ------------------------------------------------------------------------- |
| 1D-CNN / TCN           | 局部退化模式，见 [TCN](0626_ML_Tasks_TimeSeries_Deep_TCN.md)                      |
| LSTM/GRU               | 捕捉时间依赖                                                                    |
| CNN-LSTM / 注意力         | 先提局部特征再建模时序                                                               |
| Transformer（如 patch 化） | 长窗口，见 [PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)               |
| 多任务（RUL + 健康阶段）        | 共享表示，见 [课程学习与多任务训练](1447_ML_Tasks_TimeSeries_Deep_CurriculumMultiTask.md) |
| 域适应                    | 跨工况/跨设备迁移                                                                 |

## 评估：NASA 评分

不对称的评分函数，晚预测（$d\>0$）惩罚更重：

$$ d\_i=\\hat y\_i-y\_i,\\qquad
\\mathrm{Score}=\\sum\_{i}\\begin{cases}e^{-d\_i/13}-1,\&d\_i\<0\\
e^{d\_i/10}-1,\&d\_i\\ge0\\end{cases},\\qquad
\\mathrm{RMSE}=\\sqrt{\\tfrac1N\\sum\_id\_i^2} $$

其中：

  - $\\hat y\_i,y\_i$：第 $i$ 台测试设备（测试轨迹最后一点）的预测与真实
    RUL；$d\_i$：误差，正值表示**高估（晚预测）**
  - 分母 13 与 10：晚预测的指数增长更快，惩罚更重；分数越小越好
  - 报告时需同时给 RMSE 与 Score，且说明**是否只在每条测试轨迹的最后一个窗口评估**

## 常见陷阱

1.  **泄漏**：在整条轨迹上随机划分训练/验证，会让同一设备的相邻窗口落在两侧；必须**按设备划分**，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
2.  **标签口径不统一**：$R\_{\\max}$、窗口长度、是否只评最后窗口，会使论文之间不可比，见 [C-MAPSS
    基准复现](1594_ML_Tasks_TimeSeries_Maintenance_CMAPSSRepro.md)。
3.  **点估计不够**：需要不确定性，见 [RUL
    不确定性](1593_ML_Tasks_TimeSeries_Maintenance_RULUncertainty.md)；也要与
    [经典模型](1591_ML_Tasks_TimeSeries_Maintenance_RULClassical.md) 对比。
4.  **数据不足**：真实场景失效样本少，用仿真数据预训练 + 迁移，见
    [预训练迁移分类](1540_ML_Tasks_TimeSeries_Classification_PretrainTransfer.md)。

## Reference

  - Zheng et al., *Long Short-Term Memory Network for Remaining Useful
    Life Estimation*, ICPHM 2017
  - Babu, Zhao & Li, *Deep Convolutional Neural Network Based Regression
    Approach for Estimation of Remaining Useful Life*, DASFAA 2016
  - Saxena, Goebel, Simon & Eklund, *Damage Propagation Modeling for
    Aircraft Engine Run-to-Failure Simulation*, PHM 2008
