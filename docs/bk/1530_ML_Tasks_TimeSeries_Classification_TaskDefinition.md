-----

| Title     | ML Tasks TimeSeries Classification TaskDefinition      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:06:05Z`                                 |
| Updated @ | `2026-12-05T05:06:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1530) |

-----

# 分类 回归 聚类的任务定义

前面的预测与异常检测面向"**下一步会怎样**"，而**时序分类、回归、聚类**面向"**这一整段序列是什么**"：把**整条（或整段）序列**映射到一个**标签**、一个**数值**或一个**簇**。它们是时序分析的另一大任务族，对应
UCR/UEA 档案、医疗信号分类、设备状态识别等，任务总览见 [预测 异常检测 分类 填补
的任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 形式化

给定 $N$ 条序列 ${X\_i}\_{i=1}^{N}$，$X\_i\\in\\mathbb{R}^{C\\times T\_i}$（$C$
个变量、长度 $T\_i$）：

$$ \\text{分类：}\\ f:\\mathbb{R}^{C\\times T}\\to{1,\\dots,K},\\qquad
\\text{回归：}\\ f:\\mathbb{R}^{C\\times T}\\to\\mathbb{R},\\qquad
\\text{聚类：}\\ g:{X\_i}\\to{1,\\dots,K} $$

其中：

  - $C$：变量（通道）数，$C=1$ 为单变量，$C\>1$ 为多变量；$T$：序列长度（可以不等长）
  - $K$：类别数或簇数；分类与回归是**有监督**，聚类是**无监督**
  - 与预测的区别：输出不是未来值，而是**对整段序列的一个标量/类别**

## 三类任务对比

| 任务       | 输入 → 输出       | 典型应用           | 常用方法                                                                                                                                                                 |
| -------- | ------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 分类       | 序列 → 类别       | 心电分类、动作识别、故障类型 | [ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md)、[InceptionTime](1450_ML_Tasks_TimeSeries_Deep_InceptionTime.md)、[HIVE-COTE](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md) |
| 回归（TSER） | 序列 → 实数       | 剩余寿命、血压、能耗     | [时序外生回归 TSER](1539_ML_Tasks_TimeSeries_Classification_TSER.md)、深度回归                                                                                                  |
| 聚类       | 序列集合 → 簇      | 用户行为分群、模式发现    | DTW + k-medoids、[聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md)                                                                                                   |
| 早期分类     | 部分序列 → 类别（尽早） | 在线诊断           | [早期分类](1533_ML_Tasks_TimeSeries_Classification_EarlyClassification.md)                                                                                               |

## 关键差异与注意

1.  **不等长与缺失**：序列长度不一，需要截断/填充/池化；缺失见
    [缺失机制](1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism.md)。
2.  **划分**：同一对象（受试者、设备）的多条序列必须**同时落在同一划分**，否则泄漏，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
3.  **评估**：分类用准确率、F1、AUROC；类别不平衡时用
    [代价敏感](1534_ML_Tasks_TimeSeries_Classification_ImbalanceCostSensitive.md)
    指标；回归用 RMSE/MAE。
4.  **基线**：一定要先跑 1-NN + DTW 与 ROCKET，见 [kNN 与
    DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)。
5.  **基准与协议**：见 [UCR UEA
    评估协议](1531_ML_Tasks_TimeSeries_Classification_UCRUEAProtocol.md)、[UCR
    与 UEA 分类档案](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)。

## Reference

  - Bagnall et al., *The Great Time Series Classification Bake Off*,
    Data Mining and Knowledge Discovery, 2017
  - Ruiz et al., *The Great Multivariate Time Series Classification Bake
    Off*, Data Mining and Knowledge Discovery, 2021
  - Tan et al., *Time Series Extrinsic Regression*, Data Mining and
    Knowledge Discovery, 2021
