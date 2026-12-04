-----

| Title     | ML Tasks TimeSeries Deep TrainingSplit                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:48:17Z`                                 |
| Updated @ | `2026-12-04T03:50:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1274) |

-----

# 滚动起点训练与验证集划分

> **时间切分与评估系列**：[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)（泄漏类型）→
> [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)（切分方法）→
> [滚动起点回测 expanding
> rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)（评估协议）→
> [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)（深度模型）→
> [长期预测基准协议 与 Drop-last
> 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)（基准协议）。

深度模型需要**训练集 / 验证集 /
测试集**三段：训练集拟合参数，验证集用于早停与调参，测试集给出最终无偏评估。时间序列的划分必须**按时间顺序**，并且要处理好**窗口重叠、gap、归一化统计量、滚动重训练**等细节。本文是深度预测的划分与评估协议；通用的交叉验证方法见
[时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)，指标见 [滚动起点回测
expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 标准的三段划分

``` mermaid
flowchart LR
    A["训练 Train 时间最早"] --> B["验证 Val 居中 早停 调参"]
    B --> C["测试 Test 时间最晚 只评估一次"]
```

图中：三段按时间递增排列，验证与测试在训练之后。结论：**训练 \< 验证 \< 测试（时间）**，测试集不参与任何调参。

LTSF 基准的约定（需遵守以便与论文公平比较，见 [长期预测基准协议 与 Drop-last
陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)）：

| 数据集                             | 训练:验证:测试  | 说明                                                                  |
| ------------------------------- | --------- | ------------------------------------------------------------------- |
| ETTh1/ETTh2/ETTm1/ETTm2         | 12:4:4 个月 | 固定月数划分                                                              |
| Electricity、Traffic、Weather、ILI | 7:1:2     | 比例划分                                                                |
| M4 / M5                         | 官方给定      | 见 [M3 M4 M5 预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md) |

## 窗口边界与重叠

验证集与测试集的窗口需要**回看**部分历史作为输入，因此要把输入窗口"借自"前一段，**但标签（预测目标）必须在本段内**：

  - 验证集第一个样本的输入窗口可从训练集末尾 $L$ 步起，目标落在验证区间内；
  - 这样**输入借用**不是泄漏（输入是过去），只要目标不与训练期标签重叠；
  - 但在**训练样本的标签**与验证样本的**输入**之间有时间重叠，只要不同时用来训练和评估同一个标签即可；
  - 若特征含有跨越划分线的统计量（如滚动均值），需要加 **gap**，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)。

窗口起点集合：训练集 $t\\in\[L,\\ T\_{\\text{train}}-H\]$；验证集
$t\\in\[T\_{\\text{train}},\\ T\_{\\text{val}}-H\]$；测试集类似。

## 归一化与统计量

| 做法         | 说明                                                                                 |
| ---------- | ---------------------------------------------------------------------------------- |
| **训练集统计量** | 均值/标准差只在**训练段**计算，然后应用于验证与测试，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) |
| 每窗口实例归一化   | RevIN 按每个输入窗口自身的均值方差归一化，天然不依赖全局统计，对漂移更稳                                            |
| 勿对全数据 fit  | 在全数据上标准化会泄漏未来分布，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)            |
| 评估量纲       | 论文常在**归一化空间**报告 MSE/MAE；业务上要还原到原尺度                                                 |

## Drop-last 陷阱

测试集按 batch 迭代时若设置 `drop_last=True`，最后一个不满 batch 的样本会被丢弃——不同 batch
大小得到**不同的测试集**，造成结果不可比。评估时应使用 `drop_last=False`，见 [长期预测基准协议 与
Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。

## 滚动起点训练（rolling-origin）

**场景**：数据持续到达，模型需要定期更新。用多个**预测起点**模拟这种过程：

1.  在起点 $t\_1$ 之前训练，预测 $\[t\_1,t\_1+H\]$；
2.  起点前移到 $t\_2=t\_1+s$，用更多数据（或定长窗口）重新训练/微调，预测下一段；
3.  汇总所有起点的误差。

| 方式            | 做法          | 成本 | 说明                                                               |
| ------------- | ----------- | -- | ---------------------------------------------------------------- |
| **固定模型**（不重训） | 一次训练，滚动评估   | 低  | 反映模型"不更新"的性能，漂移时会退化                                              |
| **扩展窗口重训**    | 训练集不断增长     | 高  | 数据利用充分                                                           |
| **滑动窗口重训**    | 训练集固定长度     | 高  | 适应漂移，丢弃老数据                                                       |
| **微调更新**      | 在新数据上少量步数微调 | 中  | 折中，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md) |
| 在线学习          | 逐样本更新       | 低  | 需要稳定性控制                                                          |

多个起点的误差汇总方式（按步长汇总、各起点误差的分布、与基线的相对技能）见 [滚动起点回测 expanding
rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)，本文不重复。深度模型的特殊之处在于：**重训成本高**，因此上表的选择要与回测起点数、重训频率一起权衡。

## 多序列时的划分

  - **同一时间切分**所有序列（按时间，不按序列），避免"用其他序列的未来"；
  - 若要评估对**新序列**的泛化（冷启动），另外保留一部分序列完全不参与训练，称为**序列留出**，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)；
  - 基础模型零样本评估要保证测试数据**未出现在预训练语料**，见 [零样本评估与基准
    GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)。

## 代码

``` python
import numpy as np
from torch.utils.data import Dataset, DataLoader

class WindowDS(Dataset):
    def __init__(self, data, start, end, L, H):
        self.d, self.s, self.e, self.L, self.H = data, start, end, L, H
        self.n = end - start - L - H + 1
    def __len__(self): return max(self.n, 0)
    def __getitem__(self, i):
        a = self.s + i
        return self.d[a:a + self.L], self.d[a + self.L:a + self.L + self.H]

T = len(data)
n_tr, n_te = int(T * 0.7), int(T * 0.2)
n_va = T - n_tr - n_te
mean, std = data[:n_tr].mean(0), data[:n_tr].std(0)           # 仅用训练段统计量
z = (data - mean) / std

L, H = 336, 96
train = WindowDS(z, 0, n_tr, L, H)
val   = WindowDS(z, n_tr - L, n_tr + n_va, L, H)              # 输入借用训练尾部 L 步
test  = WindowDS(z, n_tr + n_va - L, T, L, H)
test_loader = DataLoader(test, batch_size=64, shuffle=False, drop_last=False)
```

## 实务建议

1.  严格 train \< val \< test 的时间顺序，测试集只用一次；
2.  归一化统计量**只来自训练段**；
3.  评估 `drop_last=False`，随机种子多次平均；
4.  生产用滚动起点回测，并对比"定期重训"与"不重训"，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)；
5.  最终模型常在"训练 + 验证"全部数据上用确定的超参重训后再测试；
6.  记录划分日期、窗口、统计量，保证可复现，见
    [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)。

## Reference

  - [Zhou et al., Informer (AAAI 2021,
    arXiv 2012.07436)](https://arxiv.org/abs/2012.07436)
  - [Qiu et al., TFB: Towards Comprehensive and Fair Benchmarking of
    Time Series Forecasting Methods (VLDB 2024,
    arXiv 2403.20150)](https://arxiv.org/abs/2403.20150)
  - [Tashman, Out-of-sample tests of forecasting accuracy: an analysis
    and review
    (IJF, 2000)](https://doi.org/10.1016/S0169-2070%2800%2900065-0)
  - [Forecasting: Principles and Practice - Evaluating forecast
    accuracy](https://otexts.com/fpp3/accuracy.html)
