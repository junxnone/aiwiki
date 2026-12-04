-----

| Title     | ML Tasks TimeSeries Classical ConformalTimeSeries      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:44:38Z`                                 |
| Updated @ | `2026-12-04T03:44:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1339) |

-----

# 时序共形 ACI 与 EnbPI

[共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)
给出了分裂共形的基本形式，并指出：**经典共形要求数据可交换，而时间序列恰恰不可交换**（自相关、非平稳、分布漂移）。本文专门讨论针对时序的共形方法——**自适应共形推断（ACI）**、**EnbPI**、**加权共形**——它们各自放松了可交换性的哪一部分、提供什么保证、实际怎么用。

## 为什么经典保证会失效

经典共形的覆盖率保证 $P\\bigl(y\\in C(x)\\bigr)\\ge1-\\alpha$
依赖于：校准样本与测试样本**可交换**。时间序列中：

| 破坏可交换性的因素       | 后果                      |
| --------------- | ----------------------- |
| 自相关             | 校准残差与测试残差相关，经验分位数不再无偏   |
| 非平稳（趋势、季节、水平漂移） | 校准期残差分布与未来不同，区间偏窄或偏宽    |
| 异方差、波动聚集        | 误差大小随时间变，固定宽度区间在高波动期欠覆盖 |
| 多步预测            | 不同步长误差分布不同，且相互相关        |

结论：对时序**不能期望有限样本的边际覆盖保证**，只能追求**长期平均覆盖**或在较弱假设下的近似保证。

## 自适应共形推断（ACI）

**ACI**（Gibbs & Candès, 2021）不假设任何分布，用**在线反馈**调整目标错误率。设时刻 $t$ 使用的名义错误率为
$\\alpha\_t$，区间为 $C\_t(\\alpha\_t)$：

$$ \\text{err}*t=\\mathbb 1\\bigl\[y\_t\\notin
C\_t(\\alpha\_t)\\bigr\],\\qquad
\\alpha*{t+1}=\\alpha\_t+\\gamma\\bigl(\\alpha-\\text{err}\_t\\bigr) $$

其中：

  - $\\alpha$：目标错误率（如 0.1）；$\\alpha\_t$：当前实际使用的错误率；
  - $\\gamma\>0$：步长；
  - 若最近覆盖不足（$\\text{err}*t=1\>\\alpha$），$\\alpha*{t+1}$ 减小 →
    区间变宽；若覆盖过多则变窄；
  - **保证**：对**任意序列**（甚至对抗性），长期平均未覆盖率满足
    $\\bigl\\lvert\\frac1T\\sum\_{t}\\text{err}\_t-\\alpha\\bigr\\rvert\\le\\dfrac{\\max(\\alpha\_1,1-\\alpha\_1)+\\gamma}{\\gamma
    T}$，即**以 $O(1/(\\gamma T))$ 的速率收敛到 $\\alpha$**。

<!-- end list -->

``` mermaid
flowchart LR
    P["预测 与 分位数 q 按 alpha_t"] --> C["区间 C_t"]
    C --> O["观测 y_t 是否被覆盖"]
    O --> U["更新 alpha_t+1 等于 alpha_t 加 gamma 乘 alpha 减 err_t"]
    U --> P
```

图中：区间 → 观测 → 覆盖反馈 → 调整错误率 → 下一个区间。结论：ACI
是一个**控制回路**，用实际覆盖误差校正名义水平，不依赖模型是否正确。

| 参数          | 影响                                                                   |
| ----------- | -------------------------------------------------------------------- |
| $\\gamma$ 大 | 对漂移响应快，但区间宽度波动大                                                      |
| $\\gamma$ 小 | 稳定，适应慢                                                               |
| 推荐          | 先 $\\gamma\\approx0.005$，再按漂移速度调；也有**聚合多个 $\\gamma$ 的专家**（AgACI）自动选择 |

**局限**：保证的是**平均**覆盖，不保证每个时段或条件覆盖；区间宽度可能在调整期出现无穷（$\\alpha\_t\\le0$
时）或空区间，需截断。

## EnbPI

**EnbPI**（Ensemble batch Prediction Intervals，Xu & Xie,
2021）解决"没有独立校准集"的问题：

1.  对训练序列做 **block bootstrap** 得到 $B$ 个子样本，各训练一个预测器 $\\hat f^{b}$；
2.  对每个训练点 $i$，只用**没有包含该点**的预测器做**留出（out-of-bag）预测**，聚合得 $\\hat
    f\_{-i}$，得到残差 $\\hat\\varepsilon\_i=\\lvert y\_i-\\hat
    f\_{-i}(x\_i)\\rvert$；
3.  对新点，区间为聚合预测加减残差的 $(1-\\alpha)$ 分位数；
4.  **滑动更新**：新观测到达后，用新残差替换最老残差，保持残差集合的时效性。

区间形式（含对称与非对称版本）：

$$ C\_t=\\Bigl\[\\hat f\_t(x\_t)+\\hat q\_{\\beta},\\ \\ \\hat
f\_t(x\_t)+\\hat q\_{1-\\alpha+\\beta}\\Bigr\],\\qquad
\\beta=\\arg\\min\_{\\beta\\in\[0,\\alpha\]}\\bigl(\\hat
q\_{1-\\alpha+\\beta}-\\hat q\_{\\beta}\\bigr) $$

其中 $\\hat q\_{\\cdot}$ 为残差（带符号）集合的经验分位数；选择 $\\beta$ 使区间**最窄**。

| 特点      | 说明                                        |
| ------- | ----------------------------------------- |
| 无需单独校准集 | 用 OOB 残差，数据利用高                            |
| 模型无关    | 任何预测器都可以作为 $\\hat f^{b}$                  |
| 保证      | 在平稳、强混合与残差估计误差较小的**弱条件**下，渐近条件覆盖；不是有限样本保证 |
| 开销      | 训练 $B$ 个模型，推理需聚合                          |
| 更新      | 滑动残差集适应缓慢漂移                               |

## 加权共形与其他

| 方法                                | 思路                           | 适用                                                                          |
| --------------------------------- | ---------------------------- | --------------------------------------------------------------------------- |
| **加权共形（Tibshirani et al., 2019）** | 对校准得分按与测试点的**似然比**加权，处理协变量漂移 | 已知或可估计的漂移                                                                   |
| **时间衰减权重**                        | 近期得分权重大（指数衰减）                | 缓慢漂移                                                                        |
| **NexCP（Barber et al., 2023）**    | 无需可交换，给出与权重和漂移量相关的覆盖间隙界      | 一般时序                                                                        |
| **共形 PID 控制**                     | 用 PID 控制器替代 ACI 的比例项，抑制振荡    | 区间宽度波动大时                                                                    |
| **分步长校准**                         | 每个预测步长 $h$ 单独得分与分位数          | 多步预测                                                                        |
| **共形分位数回归（CQR）**                  | 在分位数模型输出上加校准量，得到自适应宽度        | 异方差序列，见 [分位数回归与 NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md) |

加权共形的区间量化：设校准得分 $s\_1,\\dots,s\_n$ 与权重 $w\_i$，测试时分位数为

$$ \\hat
q=\\text{Quantile}*{1-\\alpha}\\Bigl(\\sum*{i=1}^{n}\\frac{w\_i}{\\sum\_jw\_j+w\_{n+1}},\\delta\_{s\_i}+\\frac{w\_{n+1}}{\\sum\_jw\_j+w\_{n+1}},\\delta\_{+\\infty}\\Bigr)
$$

其中 $\\delta\_s$ 为在 $s$ 处的点质量，$w\_{n+1}$ 为测试点权重，$\\delta\_{+\\infty}$
项保证保守；权重大的校准得分对区间影响更大。

## 方法选择

| 场景              | 推荐                                                                            |
| --------------- | ----------------------------------------------------------------------------- |
| 在线预测、分布可能随时间变化  | **ACI**（简单、保证长期覆盖）                                                            |
| 想要自适应宽度，又无独立校准集 | **EnbPI** 或 ACI + 归一化得分                                                       |
| 已知的协变量漂移（如季节事件） | 加权共形                                                                          |
| 区间宽度剧烈波动不可接受    | 共形 PID、较小的 $\\gamma$                                                          |
| 概率模型已有，仅需微调校准   | 分位数模型 + CQR                                                                   |
| 分层预测            | 先校准再协调，或协调后校准，见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md) |

## 评估时的注意

1.  评估**长期覆盖率**与**滚动窗口覆盖率**（如最近 100 步），看是否稳定在名义水平；
2.  **按步长、按时段（高/低波动）分组**的条件覆盖率；
3.  **区间宽度**（锐度）与覆盖率联合报告，见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；
4.  回测遵守滚动起点，校准得分只用起点之前的数据，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
5.  与高斯区间、bootstrap 区间对比，说明共形校准的收益。

## 实务建议

1.  先用分裂共形做**基线**，再上 ACI；若覆盖率随时间明显漂移，ACI 通常是最划算的修补；
2.  点预测模型质量决定区间宽度：共形只修正覆盖，不会让区间变窄，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)；
3.  区间需要**单调（上界 ≥ 下界）、必要时非负截断**；
4.  记录每次的 $\\alpha\_t$ 轨迹，它本身是**漂移的监控信号**，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)；
5.  多变量联合覆盖需要联合得分（如最大绝对得分），不能逐变量独立校准后假定联合覆盖。

## Reference

  - [Gibbs & Candès, Adaptive Conformal Inference Under Distribution
    Shift (NeurIPS 2021,
    arXiv 2106.00170)](https://arxiv.org/abs/2106.00170)
  - [Xu & Xie, Conformal prediction interval for dynamic time-series
    (ICML 2021, arXiv 2010.09107)](https://arxiv.org/abs/2010.09107)
  - [Tibshirani, Barber, Candès, Ramdas, Conformal Prediction Under
    Covariate Shift (NeurIPS 2019,
    arXiv 1904.06019)](https://arxiv.org/abs/1904.06019)
  - [Barber, Candès, Ramdas, Tibshirani, Conformal prediction beyond
    exchangeability (Annals of Statistics, 2023,
    arXiv 2202.13415)](https://arxiv.org/abs/2202.13415)
  - [Angelopoulos, Candès, Tibshirani, Conformal PID Control for Time
    Series Prediction (NeurIPS 2023,
    arXiv 2307.16895)](https://arxiv.org/abs/2307.16895)
