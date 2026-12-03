-----

| Title     | ML Tasks TimeSeries Deep SmallData                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:48:12Z`                                 |
| Updated @ | `2026-12-03T03:48:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1273) |

-----

# 小数据与过拟合

时序预测里常见的现实是：**一条序列只有几百个点**（月度数据、几年的日数据），而深度模型有几十万到上亿参数。直接训练的后果是**训练集误差很小、测试集一塌糊涂**——过拟合。同时，多数
LTSF 基准里表现好的复杂 Transformer，在小数据上经常**输给朴素基线或 ETS**。本文讨论如何识别与缓解小数据过拟合。基线见
[朴素 季节朴素 漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)。

## 为什么时序更容易过拟合

| 原因           | 说明                                                                          |
| ------------ | --------------------------------------------------------------------------- |
| **有效样本数少**   | 滑窗样本相邻高度重叠，**独立信息远少于样本数**（$N$ 个窗口 ≠ $N$ 个独立样本）                              |
| **非平稳**      | 过去的规律未必延续，模型记住了特定时期                                                         |
| **噪声大**      | 信噪比低，模型拟合噪声                                                                 |
| **没有天然数据增强** | 不像图像可以翻转裁剪                                                                  |
| 模型过大         | 参数量 ≫ 有效样本                                                                  |
| **验证泄漏**     | 随机划分让验证集虚高，掩盖过拟合，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md) |

经验：当 **每条序列长度 \< 500** 且序列数量少时，**统计模型（ETS/ARIMA/Theta）常优于深度模型**，见
[ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)。

## 诊断

``` mermaid
flowchart LR
    A["训练损失持续下降"] --> C{"验证损失"}
    C -- "同步下降" --> OK["正常"]
    C -- "上升或停滞" --> OV["过拟合"]
    OV --> R["正则 数据 简化 早停"]
```

图中：训练损失持续下降而验证损失上升或停滞，是过拟合的典型信号。结论：必须**用时间上靠后的验证集**监控，并画学习曲线。

| 检查         | 说明                                                                                           |
| ---------- | -------------------------------------------------------------------------------------------- |
| 学习曲线       | 训练/验证误差随 epoch 与数据量变化                                                                        |
| 与基线比较      | 模型若不如季节朴素，几乎必是过拟合或设计问题                                                                       |
| 多次种子       | 方差大说明不稳                                                                                      |
| 回测多个起点     | 只在某个时段好 = 过拟合到该时段，见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md) |
| 参数量 / 有效样本 | 参数量应与可用信息相称                                                                                  |

## 缓解方法

| 类别           | 方法                                                                                                                                                                   | 说明                                                            |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **减小模型**     | 少层、小隐藏维度、线性模型                                                                                                                                                        | 最有效的第一步，如 [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md) |
| **正则化**      | Dropout、权重衰减、**早停**，见 [学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md)                                                                               | 常规手段                                                          |
| **扩充数据**     | 多序列联合训练（**全局模型**），见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)                                                                                          | 增加有效样本                                                        |
| **数据增强**     | 抖动、缩放、时间扭曲、窗口切片、混合（mixup），见 [合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)                                                                        | 注意不破坏时间结构                                                     |
| **预训练 / 迁移** | 自监督预训练（TS2Vec、SimMTM）、基础模型微调，见 [SimMTM 掩码重构预训练](1288_ML_Tasks_TimeSeries_Generative_SimMTM.md)、[微调 全参数 LoRA 线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md) | 小数据最有前途的方向                                                    |
| **零样本基础模型**  | 直接用预训练模型，无需训练，见 [零样本评估与基准 GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)                                                                       | 极小数据的首选基线                                                     |
| **结构先验**     | 季节-趋势分解、已知周期、物理约束                                                                                                                                                    | 把知识写进模型                                                       |
| **集成**       | 多种子/多模型平均，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)                                                                                                | 降方差                                                           |
| **简化输入**     | 缩短回看窗口，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)                                                                                                | 减少输入维度                                                        |
| **混合方法**     | 统计模型 + 神经网络（ES-RNN），见 [ES-RNN 统计与深度混合](1278_ML_Tasks_TimeSeries_Deep_ESRNN.md)                                                                                       | 统计模型提供稳健底座                                                    |

## 数据增强的做法

| 增强                  | 做法                                                                                        | 风险                                                     |
| ------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| **抖动（jitter）**      | 加小高斯噪声                                                                                    | 噪声幅度要小于信号                                              |
| **缩放（scaling）**     | 乘随机因子                                                                                     | 与归一化配合                                                 |
| **窗口切片 / 裁剪**       | 随机起点与长度                                                                                   | —                                                      |
| **时间扭曲（time warp）** | 平滑扭曲时间轴                                                                                   | 会破坏周期相位对齐                                              |
| **幅度扭曲**            | 乘平滑曲线                                                                                     | 慎用                                                     |
| **mixup**           | 样本凸组合                                                                                     | 对预测需谨慎                                                 |
| 分解重组                | 趋势/季节/残差分别重采样（STL + bootstrap）                                                            | 较自然，见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md) |
| 合成序列生成              | GAN/VAE/扩散生成，见 [TimeVAE 与 TimeGAN](1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN.md) | 要验证分布保真                                                |

## 代码

``` python
import numpy as np, torch

def augment(x, sigma=0.03, scale=0.1):
    x = x + np.random.normal(0, sigma * x.std(), x.shape)       # 抖动
    return x * np.random.normal(1.0, scale)                      # 缩放

# 早停 + 权重衰减 + dropout
opt = torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=1e-2)
best, patience, bad = 1e9, 10, 0
for epoch in range(200):
    train_one_epoch(model, opt)
    v = validate(model)
    if v < best - 1e-5: best, bad = v, 0; torch.save(model.state_dict(), "best.pt")
    else:
        bad += 1
        if bad >= patience: break

# STL + bootstrap 生成多条增强序列（用 statsmodels STL + 残差块 bootstrap）
```

## 实务建议

1.  **永远先放基线**：朴素/季节朴素/ETS/Theta，不如它们就别上深度；
2.  **小数据优先**：线性模型、统计模型、预训练模型零样本/微调；
3.  把深度模型的参数量写在报告里，并与有效样本数对照；
4.  多种子重复，报告均值与标准差；
5.  使用**时序**验证与最后一段保留的测试集，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
6.  生产里监控上线后的表现，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## Reference

  - [Zeng et al., Are Transformers Effective for Time Series
    Forecasting? (AAAI 2023,
    arXiv 2205.13504)](https://arxiv.org/abs/2205.13504)
  - [Iwana & Uchida, An empirical survey of data augmentation for time
    series classification with neural networks (PLOS
    ONE, 2021)](https://doi.org/10.1371/journal.pone.0254841)
  - [Wen et al., Time Series Data Augmentation for Deep Learning: A
    Survey (IJCAI 2021,
    arXiv 2002.12478)](https://arxiv.org/abs/2002.12478)
  - [Bergmeir, Hyndman, Benítez, Bagging exponential smoothing methods
    using STL decomposition and Box-Cox transformation
    (IJF, 2016)](https://doi.org/10.1016/j.ijforecast.2015.07.002)
