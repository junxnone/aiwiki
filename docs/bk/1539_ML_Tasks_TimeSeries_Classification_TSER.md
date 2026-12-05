-----

| Title     | ML Tasks TimeSeries Classification TSER                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:08:20Z`                                 |
| Updated @ | `2026-12-05T05:08:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1539) |

-----

# 时序外生回归 TSER

**时序外生回归（Time Series Extrinsic
Regression，TSER）**：给定一条（多变量）时间序列，预测一个**与序列"外在相关"的连续值**，而**不是序列本身的未来值**。例如：由心电/PPG
信号估计**血压**，由传感器信号估计**设备剩余寿命**，由气象序列估计**作物产量**，由加速度估计**能量消耗**。它是分类的连续版本，也不同于预测——输出与输入之间是**整体映射**而非时间延续。

## 与相关任务的区别

| 任务       | 输出           | 例子              |
| -------- | ------------ | --------------- |
| 预测       | 同一序列的未来值     | 明日负荷            |
| 分类       | 离散类别         | 心律类型            |
| **TSER** | **一个实数（外生）** | 由信号估计血压、含水量、RUL |

## 形式化与指标

$$ f:\\mathbb{R}^{C\\times T}\\to\\mathbb{R},\\qquad
\\mathrm{RMSE}=\\sqrt{\\tfrac1N\\sum\_i(y\_i-\\hat y\_i)^2},\\qquad
R^2=1-\\frac{\\sum\_i(y\_i-\\hat y\_i)^2}{\\sum\_i(y\_i-\\bar y)^2} $$

其中：

  - $X\_i\\in\\mathbb{R}^{C\\times
    T}$：输入序列；$y\_i\\in\\mathbb{R}$：目标值；$\\hat
    y\_i=f(X\_i)$：预测
  - $\\bar y$：目标的均值；$R^2$ 衡量模型相对"总是预测均值"的改进，可为负
  - 常对比 RMSE 与基线（预测训练集均值）的比值，使不同数据集可汇总

## 基准与方法

Monash/UEA/UCR 团队整理了 **19 个 TSER 数据集**（含 BIDMC
生命体征、燃料含水量、苹果/小麦产量等）。常用方法：

| 方法                          | 说明                                                                                             |
| --------------------------- | ---------------------------------------------------------------------------------------------- |
| ROCKET/MultiROCKET + 岭回归    | 强基线，快，见 [Hydra 与 ROCKET 变体](1537_ML_Tasks_TimeSeries_Classification_HydraRocketVariants.md)    |
| InceptionTime / ResNet（回归头） | 深度基线，见 [InceptionTime 与 ResNet 分类](1535_ML_Tasks_TimeSeries_Classification_InceptionResNet.md) |
| 特征提取 + GBDT                 | [tsfresh 与 catch22](1263_ML_Tasks_TimeSeries_ML_TsfreshCatch22.md) 特征后用树模型                     |
| 预训练模型迁移                     | 见 [预训练迁移分类](1540_ML_Tasks_TimeSeries_Classification_PretrainTransfer.md) 的做法                   |

研究发现：**对许多 TSER 数据集，把时序回归转换为"分类器改回归头"的方法，能很快得到强结果**，并且 ROCKET
一类的卷积特征非常有效。

## 实践与应用

1.  **划分按对象**（如按受试者/设备），避免泄漏，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
2.  目标尺度差异大时对 $y$ 做标准化或取对数，并同时汇报原尺度指标。
3.  RUL 估计是 TSER 的重要应用，但需要考虑**截断与不确定性**，见 [深度 RUL
    预测](1592_ML_Tasks_TimeSeries_Maintenance_RULDeep.md)、[RUL
    不确定性](1593_ML_Tasks_TimeSeries_Maintenance_RULUncertainty.md)。
4.  更一般的任务定义见 [分类 回归
    聚类的任务定义](1530_ML_Tasks_TimeSeries_Classification_TaskDefinition.md)。

## Reference

  - Tan et al., *Time Series Extrinsic Regression: Predicting numeric
    values from time series data*, Data Mining and Knowledge Discovery,
    2021
  - Tan et al., *Monash University, UEA, UCR Time Series Extrinsic
    Regression Archive*, arXiv:2006.10996, 2020
  - Dempster et al., *ROCKET*, Data Mining and Knowledge Discovery, 2020
