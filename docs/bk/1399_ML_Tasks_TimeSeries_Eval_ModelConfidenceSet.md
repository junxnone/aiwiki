-----

| Title     | ML Tasks TimeSeries Eval ModelConfidenceSet            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:54:09Z`                                 |
| Updated @ | `2026-12-04T09:54:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1399) |

-----

# 模型置信集 MCS

比较多个预测模型时，常用做法是"选误差最小的那个"。但样本有限，**最小的未必真的最好**——可能只是运气好。**DM
检验**一次只比两个模型；对一组 $K$
个模型两两检验，既繁琐又有**多重检验**问题。**模型置信集（Model
Confidence Set，MCS）**（Hansen, Lunde, Nason
2011）给出一个更诚实的答案：**一个模型子集，以给定置信水平包含"最佳模型"**——类似置信区间，但对象是模型集合。无法区分的模型都留在集合里，表现显著差的被淘汰。

## 问题设定

有 $K$ 个候选模型，在 $T$ 个样本上有损失 $L\_{i,t}$（平方误差、绝对误差、CRPS 等）。定义**两两损失差**：

$$ d\_{ij,t}=L\_{i,t}-L\_{j,t},\\qquad \\mu\_{ij}=\\mathbb
E\[d\_{ij,t}\] $$

其中 $d\_{ij,t}$ 为模型 $i$ 与 $j$ 在时刻 $t$ 的损失差，$\\mu\_{ij}$ 为期望差。**"最优模型集合"**
$\\mathcal M^{\\ast}={i:\\mu\_{ij}\\le0\\ \\forall
j}$（期望损失不高于任何其他模型）。MCS 的目标：以置信水平
$1-\\alpha$ 估计一个集合 $\\widehat{\\mathcal M}^{\\ast}\_{1-\\alpha}$，使得

$$ \\liminf\_{T\\to\\infty}P\\bigl(\\mathcal
M^{\\ast}\\subseteq\\widehat{\\mathcal
M}^{\\ast}\_{1-\\alpha}\\bigr)\\ge1-\\alpha $$

即真正最优的模型**以不低于 $1-\\alpha$ 的概率**被包含。

## 算法：逐步淘汰

``` mermaid
flowchart TD
    A["初始集合 全部 K 个模型"] --> B["检验 等预测能力 假设 所有模型 mu 差为 0"]
    B --> C{"p 值 小于 alpha"}
    C -- "否 无法拒绝" --> D["当前集合即 MCS 停止"]
    C -- "是 拒绝" --> E["剔除 最差模型"]
    E --> B
```

图中：反复检验"集合内所有模型等价"，拒绝则剔除最差者，直到不能拒绝。结论：MCS 是**序贯检验**；最后剩下的就是在置信水平
$1-\\alpha$ 下无法区分的"好模型"。

### 等预测能力检验

对集合 $\\mathcal M$ 内所有模型的损失差，常用统计量：

$$ T\_{R,\\mathcal M}=\\max\_{i,j\\in\\mathcal M}\\lvert
t\_{ij}\\rvert,\\qquad t\_{ij}=\\frac{\\bar
d\_{ij}}{\\sqrt{\\widehat{\\text{Var}}(\\bar d\_{ij})}} $$

其中 $\\bar d\_{ij}$ 为损失差的样本均值，方差用**块自助法**估计（考虑时序相关），见
[块自助法与时序自助法](1362_ML_Tasks_TimeSeries_Math_BlockBootstrap.md)；检验统计量的分布通过自助得到，避免正态近似。另一种统计量
$T\_{\\max}$ 基于每个模型相对集合平均的偏离。**淘汰规则**：剔除标准化损失偏离最大的模型。

每个模型得到一个 **MCS p 值**（模型被淘汰时的 p 值，取累积最大）：p 值 $\\ge\\alpha$ 的模型留在
$\\widehat{\\mathcal M}^{\\ast}\_{1-\\alpha}$ 中。**p 值越大越像"最优"**；通常报告
$\\alpha=0.10$ 的 MCS。

## 与其他比较方法的区别

| 方法                      | 回答的问题            | 局限                                                                                         |
| ----------------------- | ---------------- | ------------------------------------------------------------------------------------------ |
| **DM 检验**               | 两个模型哪个更好         | 只能成对；多个模型要校正多重检验                                                                           |
| **Reality Check / SPA** | 是否存在**优于基准**的模型  | 需要指定基准；回答"有没有"，不告诉"哪些"                                                                     |
| **MCS**                 | **哪些模型无法被区分为最优** | 序贯检验，计算量大；对 $K$ 大时功效下降                                                                     |
| Friedman + Nemenyi      | 多数据集上的平均排名差异     | 针对多个数据集，非单序列，见 [Friedman Nemenyi 与 CD 图](1400_ML_Tasks_TimeSeries_Eval_FriedmanNemenyi.md) |
| 单纯比较平均误差                | 谁最小              | 忽略不确定性                                                                                     |

表后说明：MCS
的好处是**不需要指定基准模型**，结果是一个集合：集合大说明数据**区分不出**这些模型（样本不足或模型本质相近）；集合只含一个模型说明它显著优于其余。

## 结果解读

| MCS 结果       | 含义                  |
| ------------ | ------------------- |
| 集合很大（含多数模型）  | 样本信息不足，或模型差异小       |
| 集合很小（1\~2 个） | 数据明显偏好这些模型          |
| 基线进入集合       | **复杂模型无显著增益**——重要结论 |
| 不同损失/指标下集合不同 | 模型优劣依赖评价准则，需要明确业务损失 |
| 不同预测步长集合不同   | 分步长报告               |

## 使用要点

1.  **损失函数**要与业务/适当评分规则一致（点预测用 MSE/MAE，概率预测用 CRPS 或 pinball）；
2.  **时序相关**：用块自助估计方差，块长按
    [块自助法与时序自助法](1362_ML_Tasks_TimeSeries_Math_BlockBootstrap.md)
    选取；
3.  **多步预测**：预测误差有 MA($h-1$) 结构，块长需覆盖；
4.  **样本量**：太小则集合过大；用更多滚动起点，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
5.  **候选数量**：$K$ 很大时先用简单筛选；
6.  区分**样本内选择**与**样本外评估**：MCS 应基于样本外损失；
7.  与数据窥探相关：MCS 本身不能纠正"在测试集上反复选模型"的偏差，见
    [回测框架与过拟合陷阱](1601_ML_Tasks_TimeSeries_Finance_BacktestOverfitting.md)。

## 实务建议

1.  论文/报告里用 MCS 表达"**哪些模型在统计上并列最优**"，而不是只列排名；
2.  把朴素基线与统计基线放进候选集合，用来判断"复杂模型是否值得"；
3.  与成本一起决定：MCS 内有多个模型时，选**最简单/最便宜**的；
4.  多数据集场景用 CD 图汇总，单序列场景用 MCS，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## Reference

  - [Hansen, Lunde, Nason, The Model Confidence Set
    (Econometrica, 2011)](https://doi.org/10.3982/ECTA5771)
  - [White, A Reality Check for Data Snooping
    (Econometrica, 2000)](https://doi.org/10.1111/1468-0262.00152)
  - [Hansen, A Test for Superior Predictive Ability (Journal of Business
    & Economic
    Statistics, 2005)](https://doi.org/10.1198/073500105000000063)
  - [Bernardi & Catania, The Model Confidence Set package for R
    (International Journal of Computational Economics and
    Econometrics, 2018)](https://doi.org/10.1504/IJCEE.2018.091037)
