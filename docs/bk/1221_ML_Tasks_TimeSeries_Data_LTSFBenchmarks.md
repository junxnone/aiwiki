-----

| Title     | ML Tasks TimeSeries Data LTSFBenchmarks                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:10:01Z`                                 |
| Updated @ | `2026-12-03T03:10:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1221) |

-----

# ETT Electricity Weather Traffic 长期预测基准

近几年深度时间序列预测论文（Informer、Autoformer、FEDformer、PatchTST、iTransformer
等）几乎都在同一批**多变量长期预测基准**上评测：**ETT、Electricity、Weather、Traffic、Exchange、ILI**。这批数据由
Informer / Autoformer 论文整理推广，被 Time-Series-Library
统一收录。熟悉它们的结构与默认协议，是复现论文和客观解读排名的前提。复现实操见
[进阶项目 多变量长期预测基准复现](1207_ML_Tasks_TimeSeries_Project_LTSF.md)，协议陷阱见
[长期预测基准协议 与 Drop-last
陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。

## 数据集一览

| 数据集               | 内容                       | 频率    | 变量数（通道） | 时间步数（约） |
| ----------------- | ------------------------ | ----- | ------- | ------- |
| ETTh1 / ETTh2     | 电力变压器的油温与 6 个负荷特征（两个变电站） | 小时    | 7       | 17,420  |
| ETTm1 / ETTm2     | 同上，更高频率                  | 15 分钟 | 7       | 69,680  |
| Electricity (ECL) | 321 个客户的用电量              | 小时    | 321     | 26,304  |
| Weather           | 气象站的 21 项气象指标（气温、气压、湿度等） | 10 分钟 | 21      | 52,696  |
| Traffic           | 旧金山高速公路 862 个传感器的道路占用率   | 小时    | 862     | 17,544  |
| Exchange          | 8 个国家的日汇率                | 日     | 8       | 7,588   |
| ILI               | 美国流感样疾病（ILI）周报数据         | 周     | 7       | 966     |

表后说明：各列依次为数据集、内容、采样频率、变量数、时间步数。数字来自常见整理版本的约值，不同版本略有差异，**以你使用的数据文件为准**。关键对比：ETT
通道少、数据短；Electricity/Traffic 通道多（几百），是"高维多变量"的代表。

## 各数据集的特点

| 数据集             | 特点与评测意义                                                                                                        |
| --------------- | -------------------------------------------------------------------------------------------------------------- |
| **ETT**         | 最常用；7 个通道里 `OT`（油温）是常见的单变量目标；强日周期；样本少，容易过拟合。ETTh2 的统计特性与 ETTh1 差别较大                                            |
| **Electricity** | 321 个用户的负荷，**周期性强、容易预测**；通道多，适合检验通道独立/混合策略，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md) |
| **Weather**     | 21 个气象变量，部分变量接近 0 值或非常平滑；10 分钟采样，序列长                                                                           |
| **Traffic**     | 862 个通道，**计算量最大**；强日、周周期；常用来测效率                                                                                |
| **Exchange**    | 汇率接近**随机游走**，几乎不可预测；朴素预测（最后一个值）很强，是检验"模型是否真的在学习"的试金石                                                           |
| **ILI**         | 样本极少、波动大；预测步长用 24~~60（周）而非 96~~720                                                                             |

Exchange 的结论很重要：当序列近似随机游走时，任何复杂模型都不会比"重复最后一个值"更好，见
[白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)。

## 标准协议

| 项        | 常见设定                                                 |
| -------- | ---------------------------------------------------- |
| 数据划分     | ETTh：12/4/4 个月（训练/验证/测试）；ETTm：同样时长；其他数据集 7:1:2 按时间切分 |
| 归一化      | 用**训练集**的均值和标准差做 z-score（对所有通道分别计算）                  |
| 输入窗口 $L$ | 96（统一设定）或对各模型搜索                                      |
| 预测长度 $H$ | ${96,192,336,720}$（ILI：${24,36,48,60}$）              |
| 任务设定     | 多变量→多变量（`M`）为主，也报单变量（`S`）                            |
| 指标       | **标准化后**的 MSE 与 MAE，对所有通道平均                          |

标准化尺度上的 MSE 对不同数据集不可比较（取值范围相对于各自方差），因此不同数据集之间的数字大小没有意义，只在同一数据集上比较模型，见
[MAE MSE RMSE 与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)。

## 加载与检查

``` python
import pandas as pd
df = pd.read_csv("ETTh1.csv", parse_dates=["date"])
print(df.shape, df["date"].min(), df["date"].max())
print(df.describe().T[["mean", "std", "min", "max"]])        # 查看各通道尺度
# 划分（ETTh：12 个月训练、4 个月验证、4 个月测试，每月 30 天）
n_train, n_val, n_test = 12*30*24, 4*30*24, 4*30*24
train, val, test = df.iloc[:n_train], df.iloc[n_train:n_train+n_val], df.iloc[n_train+n_val:n_train+n_val+n_test]
mean, std = train.iloc[:, 1:].mean(), train.iloc[:, 1:].std()    # 统计量只来自训练集
```

获取：Informer 仓库（ETT）、Autoformer 的整合包（含
Electricity/Traffic/Weather/Exchange/ILI）、**Time-Series-Library**
的数据下载链接；NeuralForecast 的 `datasetsforecast` 也提供其中一些。

## 局限与批评

1.  **数据集少、彼此相关**：ETT 的四个子集来自同一来源，不是独立证据；
2.  **标准化 MSE 差距很小**：很多模型在小数点后第二位上差异，常在随机种子方差内；
3.  **简单线性模型很强**：DLinear 在这些基准上与复杂 Transformer 竞争，说明基准中**可学习的结构有限**，见
    [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)、[MLP 与
    Transformer 之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)；
4.  **回看窗口不统一**：有的论文给每个模型搜索最佳窗口，有的固定 96，影响比较公平性，见
    [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)；
5.  **缺乏协变量与概率评估**：与业务预测相差较大，见
    [点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)；
6.  **测试集使用不当**（`drop_last`、测试集选 epoch）曾造成虚高；
7.  更新的基准如 **TFB**、**GIFT-Eval** 尝试提供更全面公平的评测，见 [零样本评估与基准
    GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)。

## 使用建议

  - 报告**多数据集、多步长、多种子**的均值与标准差；
  - 一定包含**朴素基线**与**线性基线**；
  - 不要把基准排名直接用作业务选型，见
    [模型选型决策树](1205_ML_Tasks_TimeSeries_Intro_ModelSelection.md)；
  - 配合真实业务数据（含协变量、概率评估）验证。

## Reference

  - [Informer (Zhou et al., AAAI 2021) 与 ETT
    数据集](https://github.com/zhouhaoyi/ETDataset)
  - [Autoformer (Wu et al.,
    NeurIPS 2021)](https://arxiv.org/abs/2106.13008)
  - [Time-Series-Library](https://github.com/thuml/Time-Series-Library)
  - [DLinear: Are Transformers Effective for Time Series Forecasting?
    (arXiv 2205.13504)](https://arxiv.org/abs/2205.13504)
