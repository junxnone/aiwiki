-----

| Title     | ML Tasks TimeSeries Eval SignificanceTest              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:20:35Z`                                 |
| Updated @ | `2026-12-04T03:51:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1315) |

-----

# 基线对比与显著性检验 Diebold-Mariano

模型 A 的平均 MAE 是 1.02，模型 B 是 1.05——A
真的更好吗？还是只是**这批测试数据上的随机波动**？预测误差在时间上**自相关、互相关、非正态**，朴素的
t
检验不适用。**Diebold-Mariano（DM）检验**（1995）专门用来比较**两个预测的精度是否有显著差异**，并考虑了误差序列的自相关与多步预测的重叠。本文介绍
DM 检验、改进（HLN 修正）、多模型比较（MCS、Friedman-Nemenyi）与基线对比的要求。回测见 [滚动起点回测
expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 为什么要检验

| 现象     | 说明                                                                                             |
| ------ | ---------------------------------------------------------------------------------------------- |
| 测试集有限  | 平均误差本身有抽样不确定性                                                                                  |
| 误差相关   | 相邻时间的预测误差相关（特别是 $h\>1$ 步预测的误差天然重叠，呈 MA($h-1$) 结构）                                              |
| 多模型多指标 | 挑选"表现最好的"本身就有选择偏差（数据窥探）                                                                        |
| 论文常见问题 | 差距在种子方差之内仍宣称"SOTA"，见 [MLP 与 Transformer 之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md) |

## DM 检验

设两个预测的损失（如平方误差或绝对误差）为 $L(e^{A}\_t)$ 与 $L(e^{B}\_t)$，定义**损失差**：

$$ d\_t=L\\bigl(e^{A}\_t\\bigr)-L\\bigl(e^{B}\_t\\bigr) $$

原假设 $H\_0:\\ \\mathbb E\[d\_t\]=0$（两者精度相同）。检验统计量：

$$ \\text{DM}=\\frac{\\bar d}{\\sqrt{\\hat V(\\bar d)}},\\qquad \\bar
d=\\frac1n\\sum\_{t=1}^{n}d\_t,\\qquad \\hat V(\\bar
d)=\\frac1n\\Bigl(\\hat\\gamma\_0+2\\sum\_{k=1}^{h-1}\\hat\\gamma\_k\\Bigr)
$$

其中：

  - $n$：测试样本数；$\\bar d$：平均损失差；
  - $\\hat\\gamma\_k$：$d\_t$ 的第 $k$ 阶样本自协方差（$\\hat\\gamma\_0$ 为方差），见
    [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)；
  - 对 $h$ 步预测，误差最多有 $h-1$ 阶相关，所以长期方差只取到 $h-1$ 阶；
  - 在 $H\_0$ 下 $\\text{DM}\\to\\mathcal N(0,1)$；$\\text{DM}\<0$ 表示 A
    的损失更小（A 更好），$\>0$ 表示 B 更好；双侧检验
    $\\lvert\\text{DM}\\rvert\>1.96$ 即 5% 水平显著。

| 变体                                        | 说明                                                                                                    |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **HLN 修正**（Harvey-Leybourne-Newbold 1997） | 对小样本偏差修正：$\\text{DM}^{\*}=\\text{DM}\\sqrt{\\dfrac{n+1-2h+h(h-1)/n}{n}}$，并用 $t\_{n-1}$ 分布。**小样本时应使用** |
| **单侧检验**                                  | $H\_1$: A 优于 B                                                                                        |
| **损失函数可选**                                | 平方误差、绝对误差、pinball、CRPS 等任意损失（**适当评分规则**）                                                              |
| **条件预测能力（Giacomini-White）**               | 检验在**条件信息**下的预测优劣，可用于预测方法（含估计窗口）的比较                                                                   |
| **嵌套模型（Clark-West）**                      | 若 B 嵌套 A（如 B 为加了变量的 A），DM 的渐近分布不再标准，用 CW 检验                                                           |

## 多模型比较

``` mermaid
flowchart TD
    A["两模型 A B"] --> B["DM 检验 HLN 修正"]
    C["多个模型 同一数据集"] --> D["Model Confidence Set MCS 筛选出 一组 最佳模型"]
    E["多个模型 多个数据集"] --> F["Friedman 检验 加 Nemenyi 事后 临界差异图"]
    G["多模型 对 一个基线"] --> H["多重检验校正 Bonferroni Holm"]
```

图中：针对不同比较场景选择检验。结论：**两两比较用 DM；多个模型用 MCS；多数据集用
Friedman-Nemenyi；与同一基线的多重比较要做校正。**

| 场景           | 方法                                                     | 要点                                                           |
| ------------ | ------------------------------------------------------ | ------------------------------------------------------------ |
| 两个模型，一条序列    | **DM（HLN）**                                            | 对时间序列误差差                                                     |
| 两个模型，多条序列    | 对每条序列的指标做 **Wilcoxon 符号秩检验**                           | 序列间独立假设                                                      |
| 多个模型，多个数据集   | **Friedman 检验 + Nemenyi 事后检验**，绘**临界差异图（CD diagram）**  | 按平均排名；Demšar 2006                                            |
| 多个模型，一条序列    | **MCS（Model Confidence Set，Hansen 2011）**              | 给出一个"与最佳统计上无法区分"的模型集合                                        |
| 多个候选 vs 一个基线 | **SPA / Reality Check（White 2000）**、Bonferroni/Holm 校正 | 控制数据窥探                                                       |
| 多个起点的预测      | 把各起点各步误差差序列合并后 DM，或用 block bootstrap                   | 注意相关性                                                        |
| 概率预测         | DM 应用于 CRPS/pinball 差；或用 PIT 检验校准                      | 见 [概率预测评估 CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md) |
| 深度模型的种子方差    | 多种子均值 ± 标准差，对均值差用 t 检验                                 | 种子是随机因素                                                      |

## 基线对比的要求

做模型对比时至少：

1.  **有强基线**：季节朴素、ETS/AutoARIMA/Theta、全局 GBDT，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
2.  **同一协议**：同样的回测起点、同样的数据版本、同样的指标，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
3.  **同等调参预算**，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
4.  **多种子**：深度模型报告均值±标准差；
5.  **检验显著性**，并报告**效应大小**（相对改善百分比与置信区间），而不只是 p 值；
6.  **控制多重比较**：比较的模型/指标越多，假阳性越多；
7.  **相对指标**：MASE、与基线的比值（几何平均），见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)。

## 代码

``` python
import numpy as np
from scipy import stats

def dm_test(e1, e2, h=1, power=2, hln=True):
    """Diebold-Mariano：e1, e2 为两个模型的预测误差序列；power=1 绝对误差, 2 平方误差。"""
    d = np.abs(e1) ** power - np.abs(e2) ** power
    n, dbar = len(d), d.mean()
    gamma = lambda k: np.mean((d[k:] - dbar) * (d[:n - k] - dbar))
    var = (gamma(0) + 2 * sum(gamma(k) for k in range(1, h))) / n
    dm = dbar / np.sqrt(var)
    if hln:
        dm *= np.sqrt((n + 1 - 2 * h + h * (h - 1) / n) / n)
        p = 2 * stats.t.sf(abs(dm), df=n - 1)
    else:
        p = 2 * stats.norm.sf(abs(dm))
    return dm, p

dm, p = dm_test(err_A, err_B, h=7, power=1)         # 7 步预测，绝对误差
print(f"DM={dm:.3f}  p={p:.4f}  ({'A 更优' if dm < 0 else 'B 更优'}，显著={p < 0.05})")

# 多数据集：Friedman + Nemenyi
from scipy.stats import friedmanchisquare
stat, p = friedmanchisquare(*[scores_by_model[m] for m in models])   # scores: 各数据集上的误差
# 事后：scikit_posthocs.posthoc_nemenyi_friedman；临界差异图：autorank 包
```

## 实务建议

1.  小样本一律用 **HLN 修正 + t 分布**；
2.  $h\>1$ 的预测用 $h-1$ 阶的长期方差（Newey-West 核）；
3.  不显著时报告"**无显著差异**"，在成本/复杂度更低的模型之间优先选简单者；
4.  多数据集/多模型对比用 **CD 图**直观呈现；
5.  区间/概率预测的比较用适当评分规则的差，见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；
6.  在基准研究里**公开所有设置与种子**，见
    [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)。

## Reference

  - [Diebold & Mariano, Comparing Predictive Accuracy (Journal of
    Business & Economic
    Statistics, 1995)](https://doi.org/10.1080/07350015.1995.10524599)
  - [Harvey, Leybourne, Newbold, Testing the equality of prediction mean
    squared errors
    (IJF, 1997)](https://doi.org/10.1016/S0169-2070%2896%2900719-4)
  - [Hansen, Lunde, Nason, The Model Confidence Set
    (Econometrica, 2011)](https://doi.org/10.3982/ECTA5771)
  - [Demšar, Statistical Comparisons of Classifiers over Multiple Data
    Sets (JMLR, 2006)](https://jmlr.org/papers/v7/demsar06a.html)
  - [Giacomini & White, Tests of Conditional Predictive Ability
    (Econometrica, 2006)](https://doi.org/10.1111/j.1468-0262.2006.00718.x)
