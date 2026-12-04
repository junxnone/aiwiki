-----

| Title     | ML Tasks TimeSeries Eval LTSFProtocol                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:20:40Z`                                 |
| Updated @ | `2026-12-04T03:51:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1316) |

-----

# 长期预测基准协议 与 Drop-last 陷阱

> **时间切分与评估系列**：[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)（泄漏类型）→
> [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)（切分方法）→
> [滚动起点回测 expanding
> rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)（评估协议）→
> [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)（深度模型）→
> [长期预测基准协议 与 Drop-last
> 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)（基准协议）。

**长期时间序列预测（LTSF）**的主流评测沿用 Informer（2021）确立、Autoformer 与 PatchTST
等延续的**固定协议**：ETTh1/h2、ETTm1/m2、Weather、Electricity、Traffic、Exchange、ILI
等数据集，预测长度 $H\\in{96,192,336,720}$（ILI 为 ${24,36,48,60}$），指标为**标准化空间的
MSE/MAE**。2023 年以来，多项工作发现这套协议及其常见实现存在**不一致与陷阱**，其中最著名的是
**drop-last**：测试集 DataLoader 默认 `drop_last=True`，导致**不同 batch
size 评估的是不同的测试集**，使对比失真。本文总结协议、陷阱与规范做法。相关数据见 [LTSF
长期预测基准数据集](1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks.md)。

## 标准协议

| 项        | 常见设定                                                                      |
| -------- | ------------------------------------------------------------------------- |
| 数据集      | ETTh1、ETTh2、ETTm1、ETTm2、Electricity、Traffic、Weather、Exchange、ILI          |
| 划分       | ETT：12/4/4 个月；其他：7:1:2（ILI 7:1:2）；按时间顺序                                   |
| 回看长度 $L$ | 96（Informer 系、TimesNet、iTransformer 基准）或 336/512（PatchTST、DLinear 的"长回看"） |
| 预测长度 $H$ | 96, 192, 336, 720                                                         |
| 归一化      | 用**训练集**统计量做 z-score，评估在**标准化空间**                                         |
| 指标       | MSE、MAE（多变量时对所有通道与时间平均）                                                   |
| 汇总       | 对各 $H$ 的结果平均                                                              |

$$
\\text{MSE}=\\frac{1}{N,H,C}\\sum\_{i=1}^{N}\\sum\_{h=1}^{H}\\sum\_{c=1}^{C}\\bigl(\\hat
y^{(i)}*{h,c}-y^{(i)}*{h,c}\\bigr)^2 $$

其中 $N$ 为测试样本（滑窗）数，$H$ 为预测长度，$C$ 为通道数；所有量均为**标准化后**的值。注意：它与原尺度上的指标不可直接比较。

## Drop-last 陷阱

测试集的样本数 $N$ 通常**不是 batch size $B$ 的整数倍**。PyTorch 的 `DataLoader(...,
drop_last=True)` 会丢弃最后一个不足 $B$ 的 batch：

$$ N\_{\\text{used}}=B\\cdot\\Bigl\\lfloor\\frac{N}{B}\\Bigr\\rfloor $$

其中 $N\_{\\text{used}}$ 为实际参与评估的样本数。**被丢弃的是测试集最末尾的若干个样本**（最近的时间段），且丢弃量随
$B$ 变化：

``` mermaid
flowchart TD
    N["测试样本 N 个 按时间排序"] --> B1["batch 32 drop_last 丢弃 末尾 N mod 32 个"]
    N --> B2["batch 128 drop_last 丢弃 末尾 N mod 128 个"]
    B1 --> R1["评估集 A"]
    B2 --> R2["评估集 B"]
    R1 --> X["A 与 B 不同 结果不可比"]
    R2 --> X
```

图中：不同 batch size 在 `drop_last=True` 时评估的测试样本不同。结论：**甚至可以通过选择 batch size
来"挑选"更有利的测试子集**，导致不公平对比。

**危害**：TFB（Qiu et al., VLDB 2024）指出，在 `drop_last=True` 下，仅调整 batch size
就能显著改变部分数据集上的指标，使"SOTA"之争失去意义；一些论文的报告值与复现值之间的差距部分来自此。**例**：ETTh2 /
Traffic 等较小测试集影响更明显。

**规范做法**：

1.  **评估时 `drop_last=False`**（训练时可用 True）；
2.  评估使用**全部**测试样本；
3.  明确记录 batch size 与样本数；
4.  对比方法**统一重新运行**，不要直接引用不同设置下的论文数字。

## 其他不一致与陷阱

| 问题                | 说明                                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| **回看长度不统一**       | 有的论文用 $L=96$，有的用 $L=336/512$；长回看通常更好，不可混比                                                              |
| **超参数搜索不公平**      | 给自家模型大量调参，基线用默认；甚至**在测试集上选超参/早停**                                                                      |
| **早停用测试集**        | 以测试损失选最佳 epoch 会泄漏，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)                          |
| **标准化空间**         | 不同数据集/通道量级差异被抹平；少数通道主导的事实被掩盖                                                                           |
| **通道数/ILI 等小数据集** | 方差大，结果不稳；ILI 仅几百样本                                                                                     |
| **随机种子**          | 单次运行；差距常小于种子标准差，见 [基线对比与显著性检验 Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)      |
| **基线实现差异**        | 基线用旧版实现、未调好；如 LSTM/线性基线被弱化，见 [MLP 与 Transformer 之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md) |
| **数据集过于简单/同质**    | ETT、Weather 趋势季节显著，线性即可；不代表真实难度                                                                        |
| **滑窗重叠**          | 测试样本高度重叠，有效样本远少于 $N$                                                                                   |
| **统计量泄漏**         | 在全数据上标准化（含测试期），见 [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)                        |
| **评估 horizon 平均** | 用 4 个 $H$ 平均掩盖了在某些 $H$ 的退化                                                                             |

## 更公平的基准：TFB / TSLib / BasicTS

| 基准                             | 贡献                                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------------- |
| **TFB**（Qiu et al., 2024）      | 25 个多变量+8 个单变量数据集；统一评估管线，**指出并修复 drop-last**；覆盖统计、ML、深度方法；对每个方法**搜索超参**                     |
| **Time-Series-Library（TSLib）** | 统一实现多种模型与任务，见 [Time-Series-Library 复现](1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary.md) |
| **BasicTS**                    | 交通/多变量基准与统一训练评估                                                                             |
| **GIFT-Eval**                  | 基础模型综合基准，见 [零样本评估与基准 GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)   |

## 代码：避免 drop-last 与规范评估

``` python
import torch
from torch.utils.data import DataLoader

train_loader = DataLoader(train_ds, batch_size=32, shuffle=True,  drop_last=True)    # 训练可丢弃
test_loader  = DataLoader(test_ds,  batch_size=32, shuffle=False, drop_last=False)   # 评估必须保留全部

@torch.no_grad()
def evaluate(model, loader):
    model.eval(); se = ae = n = 0
    for x, y in loader:
        p = model(x)
        se += ((p - y) ** 2).sum().item(); ae += (p - y).abs().sum().item(); n += y.numel()
    return se / n, ae / n                                     # 标准化空间 MSE, MAE

# 验证：换不同 batch size，MSE/MAE 应只有数值误差级别的差异
for bs in (16, 32, 128):
    print(bs, evaluate(model, DataLoader(test_ds, batch_size=bs, shuffle=False, drop_last=False)))
# 若 drop_last=True，上面的结果会随 bs 变化——这就是陷阱
```

## 报告清单

1.  数据集、划分、回看 $L$、预测长度 $H$；
2.  标准化方式（训练集统计量）与指标空间（标准化/原尺度）；
3.  **`drop_last=False`**，测试样本数 $N$；
4.  超参数搜索范围与预算（对所有方法一致）；
5.  随机种子数与均值±标准差；
6.  基线包含**线性模型、季节朴素、统计方法**；
7.  早停与模型选择仅用验证集；
8.  开放代码与配置。

## Reference

  - [Qiu et al., TFB: Towards Comprehensive and Fair Benchmarking of
    Time Series Forecasting Methods (VLDB 2024,
    arXiv 2403.20150)](https://arxiv.org/abs/2403.20150)
  - [Zhou et al., Informer (AAAI 2021,
    arXiv 2012.07436)](https://arxiv.org/abs/2012.07436)
  - [Zeng et al., Are Transformers Effective for Time Series
    Forecasting? (AAAI 2023,
    arXiv 2205.13504)](https://arxiv.org/abs/2205.13504)
  - [Wu et al., TimesNet / Time-Series-Library (ICLR 2023,
    arXiv 2210.02186)](https://arxiv.org/abs/2210.02186)
  - [Hewamalage et al., Forecast evaluation for data scientists: common
    pitfalls and best practices (DMKD, 2023,
    arXiv 2203.10716)](https://arxiv.org/abs/2203.10716)
