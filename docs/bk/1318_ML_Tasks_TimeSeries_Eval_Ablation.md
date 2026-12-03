-----

| Title     | ML Tasks TimeSeries Eval Ablation                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:20:50Z`                                 |
| Updated @ | `2026-12-03T04:20:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1318) |

-----

# 消融实验与超参数公平比较

论文里"我们的模型超越了所有基线"的结论，是否可信，取决于**对比是否公平**与**消融是否到位**。时间序列预测领域的反思（DLinear
之争、TFB
基准）显示：许多"进步"来自**基线没调好、超参预算不均、窗口不一致、单次种子**，而非模型本身。本文给出**消融实验的设计**与**公平比较的清单**。复现方法见
[Time-Series-Library
复现](1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary.md)，显著性检验见
[基线对比与显著性检验
Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## 消融实验：回答"哪个组件有用"

**消融（ablation）**：一次只**去掉或替换**模型的一个组件，保持其他不变，观察性能变化，以量化该组件的贡献。

``` mermaid
flowchart TD
    F["完整模型"] --> A1["去掉组件 A"]
    F --> A2["去掉组件 B"]
    F --> A3["替换 C 为 简单版本"]
    F --> A4["加入 基线缺失的 技巧 如 RevIN"]
    A1 --> R["比较 性能下降 贡献"]
    A2 --> R
    A3 --> R
    A4 --> R
```

图中：对每个声称的创新点单独关掉/替换，其余固定。结论：**只有性能显著下降的组件才算真正有贡献**。

### 设计原则

| 原则               | 说明                                                                                                                                                             |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **一次改一件事**       | 控制变量；组合消融需交叉设计                                                                                                                                                 |
| **每个创新点各有一条消融**  | 否则无法归因                                                                                                                                                         |
| **对比"加技巧的基线"**   | 如给基线加上 RevIN、更长回看、同样的学习率调度，否则"创新"可能只是技巧，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)、[学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md) |
| **多数据集多种子**      | 结论不是某个数据集的偶然                                                                                                                                                   |
| **报告均值±标准差**     | 差异大于标准差才可信                                                                                                                                                     |
| **替换而非仅删除**      | 去掉组件时用等容量的简单替代（如把注意力换成同参数的 MLP），避免容量变化混淆                                                                                                                       |
| **参数量/FLOPs 对齐** | 否则"更大"本身带来提升，见 [复杂度对比 RNN CNN 注意力 SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)                                                                            |
| **公布全部结果**       | 包括负结果                                                                                                                                                          |

## 超参数公平比较

| 常见不公平               | 后果      | 做法                                                                                      |
| ------------------- | ------- | --------------------------------------------------------------------------------------- |
| 自家模型大量调参，基线用默认值     | 差距被夸大   | **相同的搜索预算与搜索空间**，见 [超参数搜索与 Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)          |
| 基线用旧的/弱的实现          | 基线被低估   | 使用权威实现与官方推荐设置；基线也要调好                                                                    |
| 回看窗口不一致             | 长窗口自带优势 | 统一 $L$，或每个模型各自搜索 $L$ 并公布，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md) |
| 用测试集选超参/早停          | 泄漏      | **仅用验证集**，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)                    |
| 单次种子                | 差距在噪声内  | ≥ 3\~5 个种子，见 [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)               |
| 训练预算不同（epoch、早停）    |         | 对齐训练预算或都早停                                                                              |
| 数据预处理不同             |         | 统一归一化、划分、缺失处理                                                                           |
| 评估协议不同（drop-last 等） |         | 统一协议，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)         |
| 只选有利的数据集/预测长度       | 选择偏差    | 预先声明全部数据集与 $H$                                                                          |
| 指标选择性报告             |         | 预先声明主指标                                                                                 |

### 搜索预算的对齐

设每个模型允许 $B$ 次试验、同一验证协议，则**最优配置的期望性能**随 $B$ 增长而改善：

$$ \\mathbb E\\Bigl\[\\max\_{i\\le B},s\_i\\Bigr\]\\ \\text{随 }B\\text{
单调不减} $$

其中 $s\_i$ 为第 $i$
次随机超参配置在验证集上的得分。含义：给一个模型更多试验必然得到更好的最佳值，所以**必须对所有被比较的模型使用相同的
$B$**（或报告"验证性能 vs 预算"曲线，以比较**预算效率**）。

## 报告模板

| 项目     | 内容                          |
| ------ | --------------------------- |
| 数据与划分  | 数据集、划分比例/日期、归一化             |
| 协议     | 回看 $L$、预测 $H$、回测起点          |
| 搜索     | 搜索空间、预算、验证指标                |
| 种子     | 个数、均值±标准差                   |
| 基线     | 列表与实现来源；是否经过调参              |
| 参数量与算力 | 参数、FLOPs、训练/推理时间            |
| 显著性    | DM / Wilcoxon / Friedman 结果 |
| 消融     | 每个组件的贡献表                    |
| 失败案例   | 模型表现差的场景                    |

## 代码：多种子与预算对齐的实验骨架

``` python
import numpy as np, optuna

def run_experiment(model_name, build_fn, space_fn, data, n_trials=30, seeds=(0, 1, 2, 3, 4)):
    # 1) 在验证集上用相同预算搜索超参
    def objective(trial):
        cfg = space_fn(trial)
        return train_eval(build_fn, cfg, data, split="val", seed=0)
    study = optuna.create_study(direction="minimize", sampler=optuna.samplers.TPESampler(seed=42))
    study.optimize(objective, n_trials=n_trials)
    best = study.best_params
    # 2) 用最佳超参在多个种子上重训，测试集只评估一次
    scores = [train_eval(build_fn, best, data, split="test", seed=s) for s in seeds]
    return dict(model=model_name, mean=np.mean(scores), std=np.std(scores), params=best, n_trials=n_trials)

results = [run_experiment(n, b, s, data) for n, b, s in candidates]           # 所有模型同样 n_trials
# 消融：在 build_fn 里用开关 use_revin / use_attention 等，仅切换一个开关，其余沿用最佳配置
```

## 实务建议

1.  **先把强基线调好**（线性、季节朴素、LightGBM、PatchTST），再证明新模型的价值；
2.  提交/汇报时给出**预算-性能曲线**；
3.  优先**多数据集**验证，避免一个数据集的偶然；
4.  看**效应大小**与**成本**：提升 0.5% 但慢 10 倍是否值得，见
    [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)；
5.  在生产里，把"消融"当作**日常调试工具**：关掉某特征/模块看真实效果，见 [LightGBM
    全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)。

## Reference

  - [Zeng et al., Are Transformers Effective for Time Series
    Forecasting? (AAAI 2023,
    arXiv 2205.13504)](https://arxiv.org/abs/2205.13504)
  - [Qiu et al., TFB (VLDB 2024,
    arXiv 2403.20150)](https://arxiv.org/abs/2403.20150)
  - [Lipton & Steinhardt, Troubling Trends in Machine Learning
    Scholarship (2018,
    arXiv 1807.03341)](https://arxiv.org/abs/1807.03341)
  - [Hewamalage et al., Forecast evaluation for data scientists: common
    pitfalls and best practices (DMKD, 2023,
    arXiv 2203.10716)](https://arxiv.org/abs/2203.10716)
  - [Bouthillier et al., Accounting for Variance in Machine Learning
    Benchmarks (MLSys 2021,
    arXiv 2103.03098)](https://arxiv.org/abs/2103.03098)
