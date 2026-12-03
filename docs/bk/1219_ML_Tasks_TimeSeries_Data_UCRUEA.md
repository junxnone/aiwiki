-----

| Title     | ML Tasks TimeSeries Data UCRUEA                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:09:51Z`                                 |
| Updated @ | `2026-12-03T03:09:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1219) |

-----

# UCR 与 UEA 分类档案

**UCR 档案**（UCR Time Series Classification Archive）与 **UEA 档案**（UEA
Multivariate Time Series Classification
Archive）是时间序列**分类**任务的标准基准，类似图像分类里的
ImageNet 之于视觉。几乎所有 [ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md)
系、HIVE-COTE、深度分类器的论文都在它们上面评测。了解其结构与评测规范，才能读懂并复现分类类论文。总览见
[时间序列数据集](0623_Datasets_TS.md)。

## 概况

|      | UCR                       | UEA                 |
| ---- | ------------------------- | ------------------- |
| 类型   | **单变量**时间序列分类             | **多变量**时间序列分类       |
| 规模   | 2018 版含 128 个数据集（早期 85 个） | 2018 版含 30 个数据集     |
| 序列长度 | 从数十到上千点不等                 | 各数据集不同，通道数从 2 到数百   |
| 领域   | 传感器、运动、图像轮廓、光谱、心电、设备等     | 人体动作、语音、EEG、MEG、心电等 |
| 评测方式 | 每个数据集有**固定的训练/测试划分**      | 同上                  |

表后说明：两个档案各列依次为类型、规模、长度、领域和评测方式。核心特点是：**每个数据集都带官方的固定训练/测试集**，保证不同论文可比。规模数字以官方
2018 版本为准，后续可能更新。

## 数据格式

经典 UCR 文件：每行一条序列，第一列是类别标签，其余是时间点取值：

``` text
1.0000000e+00   -0.64  -0.58  -0.39  ...        ← 标签 1，后面是序列
2.0000000e+00    0.12   0.31   0.45  ...
```

UEA 使用 `.ts` 格式（sktime/aeon 的 `load_from_tsfile`），含元数据头（是否等长、是否有缺失、通道数）。

``` python
# aeon 加载（也可用 sktime）
from aeon.datasets import load_classification
X_train, y_train = load_classification("GunPoint", split="train")       # UCR 单变量
X_test,  y_test  = load_classification("GunPoint", split="test")
X_tr, y_tr = load_classification("BasicMotions", split="train")         # UEA 多变量
print(X_train.shape)        # (n_cases, n_channels, n_timepoints)

# 一个最小基线：MiniRocket + 岭回归分类器
from aeon.classification.convolution_based import MiniRocketClassifier
clf = MiniRocketClassifier().fit(X_train, y_train)
print("acc =", (clf.predict(X_test) == y_test).mean())
```

数据形状约定为 `(n_cases, n_channels, n_timepoints)`，单变量时 `n_channels=1`。算法见
[MiniRocket 与
MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)、[HIVE-COTE 与区间
字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md)。

## 评测规范

``` mermaid
flowchart TD
    A["每个数据集 官方 train test 划分"] --> B["训练集内部 交叉验证 调超参数"]
    B --> C["固定超参数 在测试集评估一次"]
    C --> D["汇总所有数据集的准确率"]
    D --> E["计算平均排名 Critical Difference 图 Wilcoxon 检验"]
```

图中：每个数据集在官方划分下训练、在测试集评一次；跨数据集的比较不是对准确率取平均，而是看**平均排名**，并用统计检验判断差异是否显著，画**Critical
Difference (CD) 图**。结论：要得到可信的比较，必须**多数据集 + 多次重采样 + 显著性检验**，见 [基线对比与显著性检验
Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

注意：

  - 调超参数**只能用训练集**（内部交叉验证），不能看测试集；
  - 许多算法有随机性（随机核、神经网络），应多次重复取均值；
  - 论文常用的"重采样"协议：把训练+测试合并后随机重新划分 30 次，降低固定划分的偶然性（aeon 的
    `resample_data`）；
  - 指标：**准确率**、对不平衡数据集用 **F1/AUROC**、对概率输出用 **对数损失**。

## 数据集的特点与陷阱

| 特点       | 说明                                                                              |
| -------- | ------------------------------------------------------------------------------- |
| **小样本**  | 很多数据集训练集只有几十条，深度网络容易过拟合，见 [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md) |
| 序列预先归一化  | 多数 UCR 数据集已做 z-score，使用前确认，避免二次归一化                                              |
| 等长、无缺失   | 经典 UCR 序列等长；UEA 个别数据集不等长或含缺失                                                    |
| 类别平衡不一   | 部分数据集严重不平衡                                                                      |
| 非时间的"序列" | 一些数据集是把图像轮廓、光谱当序列，**没有真实的时序因果结构**                                               |
| 对齐与相位    | 许多数据集的序列已经对齐，算法可利用"位置"信息                                                        |
| 数据泄漏     | 同一实体的多条序列可能分散在 train 与 test（具体看数据集说明）                                           |

表后说明：右列说明在评测与解释结果时要注意的点。最重要的是：**UCR 上的高分不等于真实场景分类也强**。

## 各方法的典型表现（定性）

  - **基线**：1-NN + DTW 曾是长期强基线，见 [kNN 与
    DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)；
  - **HIVE-COTE 2.0**：多种变换的集成，精度最高之一，但计算慢；
  - **ROCKET / MiniRocket / MultiRocket**：精度接近最优而速度快几个数量级，是现在的实用首选；
  - **深度模型**（InceptionTime、ResNet、Transformer）：在较大数据集表现好；小数据集上不一定优于
    ROCKET；
  - **预训练/基础模型**（[MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)
    等）：用冻结表示加线性头，在一些数据集有竞争力。

具体数字请以 Bagnall 等的 bake-off 论文和后续 aeon 的 benchmarking 结果为准，不在此给出未核实的具体分数。

## 其他档案与工具

| 资源                                 | 用途                                                                                                       |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
| aeon / sktime                      | 加载数据、统一的分类器接口与基准                                                                                         |
| tsai、tslearn                       | 深度分类与经典时序工具，见 [tsai 与 tslearn](1324_ML_Tasks_TimeSeries_Tools_tsaitslearn.md)                            |
| Time Series Classification Website | 官方站点：数据集列表、算法比较、结果下载                                                                                     |
| UCR Anomaly Archive                | 另一个档案，用于**异常检测**，见 [异常检测基准 SMD MSL SWaT UCR-Anomaly](1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks.md) |
| Monash TSER、Monash Forecasting     | 回归与预测档案                                                                                                  |

## 实践建议

1.  先跑 **MiniRocket + 岭回归** 当基线（几秒到几分钟）；
2.  报告多数据集的**平均排名**并做检验，而不是只贴几个数据集的准确率；
3.  数据归一化与增强要在训练集内进行；
4.  与真实场景对接时，另外准备**按个体/设备划分**的验证集，避免泄漏，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
5.  医疗等应用见 [医疗信号 ECG EEG
    分类](1204_ML_Tasks_TimeSeries_Scenario_Medical.md)。

## Reference

  - [The UCR Time Series Classification Archive (Dau et al.,
    arXiv 1810.07758)](https://arxiv.org/abs/1810.07758)
  - [The UEA multivariate time series classification archive, 2018
    (Bagnall et al.,
    arXiv 1811.00075)](https://arxiv.org/abs/1811.00075)
  - [Bagnall et al., The Great Time Series Classification Bake Off (Data
    Mining and Knowledge
    Discovery, 2017)](https://doi.org/10.1007/s10618-016-0483-9)
  - [aeon toolkit](https://www.aeon-toolkit.org/)
