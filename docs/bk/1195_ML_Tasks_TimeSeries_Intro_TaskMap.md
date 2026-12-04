-----

| Title     | ML Tasks TimeSeries Intro TaskMap                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:50:51Z`                                 |
| Updated @ | `2026-12-04T02:58:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1195) |

-----

# 时间序列任务对照

时间序列（time
series）是按时间顺序排列的观测值。同一份数据可以服务于几类**目标截然不同**的任务：预测、异常检测、分类、填补、表示学习。任务不同，**输入输出形态、评估指标、可用模型、标注成本**都不同，选错任务定义往往比选错模型代价更大。本文给出五类任务的对照表，帮助在动手之前先把问题定义清楚。总览见
[时间序列模型](0603_ML_Tasks_TimeSeries.md)。

## 五类任务一览

| 任务                      | 输入 → 输出                    | 是否需要标签           | 典型指标              | 代表方法                                                                                                                                                                                                             |
| ----------------------- | -------------------------- | ---------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 预测（forecasting）         | 历史窗口（可带协变量）→ 未来 $H$ 步的值或分布 | 不需要（目标就是未来的值）    | MAE、MSE、MASE、CRPS | [ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)、[GBDT](0658_ML_Tasks_TimeSeries_ML_GBDT.md)、[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)、[Chronos](0660_ML_Tasks_TimeSeries_Foundation_Chronos.md) |
| 异常检测（anomaly detection） | 序列 → 每点或每窗的异常分数            | 通常无监督或半监督，真实标签稀缺 | AUROC、VUS、事件级 F1  | [Anomaly Transformer](0648_ML_Tasks_TimeSeries_Anomaly_AnomalyTransformer.md)、[TranAD](0649_ML_Tasks_TimeSeries_Anomaly_TranAD.md)                                                                               |
| 分类（classification）      | 整条序列 → 类别                  | 需要整条序列的类别标签      | 准确率、F1            | [ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md)                                                                                                                                                                  |
| 填补（imputation）          | 带缺失的序列 → 补全序列              | 可自监督（人为遮挡）       | 遮挡位置的 MAE/RMSE    | [CSDI](0647_ML_Tasks_TimeSeries_Generative_CSDI.md)                                                                                                                                                              |
| 表示学习（representation）    | 序列 → 向量                    | 自监督，下游再用少量标签     | 下游任务指标            | [TS2Vec](0646_ML_Tasks_TimeSeries_Generative_TS2Vec.md)                                                                                                                                                          |

表中各列依次是：任务名、输入输出形态、标签需求、常用指标、代表方法。读表要点：预测是"时间向前"的回归问题，几乎不需要额外标注；分类和异常检测的瓶颈常在**标签**；填补和表示学习更多是为下游任务服务。

## 它们之间的关系

同一个模型骨干往往可以被几个任务共用，只是**训练目标和输出头**不同：

``` mermaid
flowchart LR
    X["原始时间序列"] --> E["编码器 骨干 如 TCN Transformer"]
    E --> F["预测头 输出未来 H 步"]
    E --> A["重构头 输出异常分数"]
    E --> C["分类头 输出类别"]
    E --> I["填补头 输出缺失位置"]
```

图中：

  - 左侧是同一条输入序列；中间的编码器提取时序特征；右侧四个头分别对应预测、异常检测、分类、填补。
  - 结论：**任务统一的是骨干，不统一的是目标函数与评估**。[TimesNet](0631_ML_Tasks_TimeSeries_Deep_TimesNet.md)、[MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)
    等模型就是按这种思路在多个任务上同时评测。

## 如何选任务定义

| 业务问题            | 更合适的任务定义                                                                      | 容易犯的错误                 |
| --------------- | ----------------------------------------------------------------------------- | ---------------------- |
| "下周销量会是多少？"     | 预测，且往往需要概率预测（见 [点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)） | 只看点预测的 MSE，忽略库存决策需要分位数 |
| "这台设备是不是快坏了？"   | 异常检测，或把"几天后故障"定义成分类                                                           | 把没有标注的故障当成可以直接监督训练的分类  |
| "这段心电图属于哪种心律？"  | 分类                                                                            | 用预测模型去"预测下一个点"，目标与需求错位 |
| "传感器掉线了怎么办？"    | 填补，必要时用概率填补量化不确定性                                                             | 线性插值后当作真实值继续训练         |
| "没有标签，想先看看数据结构" | 表示学习 + 聚类                                                                     | 直接上监督模型                |

表后说明：左列是业务问题，中列是推荐的任务定义，右列是常见误区；核心是**先问决策需要什么，再定义任务**。

## 任务之间的转换

  - 预测 → 异常检测：把"预测误差大"当作异常信号（预测类方法，见
    [时间序列异常检测](0609_ML_Tasks_TimeSeries_Anomaly.md)）。
  - 填补 → 预测：把未来看作"全部缺失的片段"，可用同一生成模型处理（CSDI 的思路）。
  - 分类 → 预测：先对序列分类（工况、类型），再为每类建立专属预测模型。

## 数据与评估的差异

| 维度   | 预测                | 异常检测                | 分类                     |
| ---- | ----------------- | ------------------- | ---------------------- |
| 切分方式 | 按时间切分，训练集在前、测试集在后 | 按时间切分，且需保留带标签的测试段   | 常按序列条数随机切分（UCR 档案固定切分） |
| 泄漏风险 | 前视特征、统计量用了测试期     | 阈值在测试集上调            | 同一对象的多条序列分入训练与测试       |
| 基准   | ETT、M4、M5         | SMD、MSL、UCR-Anomaly | UCR/UEA 档案             |

数据集详见 [时间序列数据集](0623_Datasets_TS.md)，指标详见
[评估指标与协议](0610_ML_Tasks_TimeSeries_Metrics.md)。

## 一个端到端示例：同一份电表数据的五种任务

以一户居民的小时级用电量序列 $x\_1,\\dots,x\_T$ 为例，同一份数据可以定义出完全不同的任务：

| 任务   | 输入     | 输出            | 典型损失          | 典型指标         |
| ---- | ------ | ------------- | ------------- | ------------ |
| 预测   | 过去 7 天 | 未来 24 小时用电    | MSE / pinball | MASE、WQL     |
| 异常检测 | 当前窗口   | 每个点的异常分数      | 重构误差 / 预测误差   | VUS-PR、事件 F1 |
| 分类   | 一天的曲线  | 工作日 / 假日 / 空置 | 交叉熵           | 准确率、宏 F1     |
| 插补   | 含缺口的序列 | 缺失读数          | 被遮蔽点上的 MSE    | MAE、RMSE     |
| 聚类   | 多户的日曲线 | 用电模式类别        | 无（聚类目标）       | 轮廓系数         |

表后说明：输入输出的形状与损失不同，但使用的数据是同一份；这决定了**同一个表示模型**（如基础模型）可以被多任务复用。

### 统一视角：掩码建模

所有任务都可以写成"用被遮住一部分的序列，恢复被遮住的部分"：

$$ \\hat{\\mathbf x}=f\_\\theta\\bigl(\\mathbf x\\odot\\mathbf m,\\
\\mathbf m\\bigr),\\qquad \\mathcal L=\\bigl\\lVert(1-\\mathbf
m)\\odot(\\hat{\\mathbf x}-\\mathbf x)\\bigr\\rVert^{2} $$

其中：

  - $\\mathbf m\\in{0,1}^{T}$：掩码，1 表示可见、0 表示被遮；$\\odot$ 为逐元素乘；
  - **预测**：遮住序列**末尾**一段（$\\mathbf m$
    为前缀）；**插补**：遮住**中间随机段**；**异常检测**：遮住后看恢复误差（**重构类**，见
    [重构类 USAD 与
    LSTM-AE](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)）；
  - **分类/聚类**：从中间表示取 token 做下游头；
  - 这种统一就是 [MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md) 与
    [SimMTM 掩码重构预训练](1288_ML_Tasks_TimeSeries_Generative_SimMTM.md)
    等多任务预训练的出发点。

## 常见误区

1.  **把异常检测当二分类**：标签稀少且边界模糊，评估要用事件级指标，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)；
2.  **用分类的随机划分评估预测**：会造成时间泄漏，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
3.  **忽略任务之间的转换**：异常检测可用预测误差，分类可用预测模型的表示，见上文"任务之间的转换"。

## Reference

  - [时间序列模型总览](0603_ML_Tasks_TimeSeries.md)
  - [Forecasting: Principles and Practice (3rd
    ed.)](https://otexts.com/fpp3/)
  - [aeon - time series ML
    toolkit（分类、聚类、异常检测、预测的统一接口）](https://www.aeon-toolkit.org/)
