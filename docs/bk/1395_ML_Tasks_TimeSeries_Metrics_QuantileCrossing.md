-----

| Title     | ML Tasks TimeSeries Metrics QuantileCrossing           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:53:46Z`                                 |
| Updated @ | `2026-12-04T09:53:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1395) |

-----

# 分位数交叉与修正

用多个分位数模型（或多输出头）预测分位数时，常出现**分位数交叉**：本应单调不减的预测 $\\hat q\_{0.1}\\le\\hat
q\_{0.5}\\le\\hat q\_{0.9}$ 在某些样本上被违反（如 $\\hat q\_{0.9}\<\\hat
q\_{0.5}$）。这在逻辑上不合理（累积分布函数必须单调），会使区间反向、覆盖率计算失真、CRPS
异常、决策出错。本文说明交叉的成因、**度量方法**、**事后修正**与**训练时约束**，以及对评估的影响。训练背景见
[分位数回归与
NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)、[分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

## 成因

分位数函数 $Q(\\tau\\mid x)$ 对 $\\tau$ 必须**单调**。若每个分位水平**独立训练**（独立的 pinball
损失），各自的估计误差没有任何耦合，因此：

| 成因          | 说明                       |
| ----------- | ------------------------ |
| **独立训练**    | 每个 $\\tau$ 单独一个模型，没有相互约束 |
| 小样本/极端分位数   | 估计噪声大，易越界                |
| 模型容量与过拟合    | 不同分位数头过拟合到不同模式           |
| 分位数间距很小     | 如 0.50 与 0.55，微小噪声就能交叉   |
| 外推/分布外样本    | 模型对未见区域输出不稳定             |
| 多输出头的共享表示不足 | 头之间没有结构耦合                |

## 度量

| 指标      | 定义                                                                             |
| ------- | ------------------------------------------------------------------------------ |
| **交叉率** | 至少存在一对 $\\tau\_i\<\\tau\_j$ 使 $\\hat q\_{\\tau\_i}\>\\hat q\_{\\tau\_j}$ 的样本比例 |
| 平均交叉幅度  | 违反处 $(\\hat q\_{\\tau\_i}-\\hat q\_{\\tau\_j})\_+$ 的均值                         |
| 区间反向比例  | 上界 \< 下界的比例                                                                    |

表后说明：交叉率应**报告在评估表中**；若不为 0，要说明是否做了后处理。

## 事后修正（Rearrangement）

对每个样本的各分位数预测向量做**排序**：

$$ \\tilde q\_{\\tau\_{(k)}}=\\text{sort}\\bigl(\\hat
q\_{\\tau\_1},\\dots,\\hat q\_{\\tau\_K}\\bigr)\_{(k)} $$

其中把 $K$ 个预测值升序重排，第 $k$ 小的值分配给第 $k$ 个（按 $\\tau$
升序）分位水平。\*\*Chernozhukov-Fernández-Val-Galichon（2010）**证明：这种**重排（rearrangement）\*\*不会增加（通常降低）预测的损失，且无需重训。其他后处理：

| 方法                    | 做法                                                                             | 特点                |
| --------------------- | ------------------------------------------------------------------------------ | ----------------- |
| **排序（rearrangement）** | 如上                                                                             | 简单、有理论保证；**默认首选** |
| 等序回归（isotonic）        | 对 $(\\tau,\\hat q\_\\tau)$ 拟合单调函数（PAV）                                         | 平滑，保持总量           |
| 累积和重参数化               | 见下                                                                             | 训练期结构化            |
| 裁剪                    | 令 $\\tilde q\_{\\tau\_k}=\\max(\\hat q\_{\\tau\_k},\\tilde q\_{\\tau\_{k-1}})$ | 偏向高分位数            |
| 回退到参数分布               | 用点预测 + 方差估计                                                                    | 改变模型假设            |

## 训练时约束

**1. 增量参数化（单调保证）**：网络输出 $\\hat q\_{\\tau\_1}$ 与非负增量，再累加：

$$ \\hat q\_{\\tau\_1}=f\_0(x),\\qquad \\hat q\_{\\tau\_k}=\\hat
q\_{\\tau\_{k-1}}+\\text{softplus}\\bigl(f\_k(x)\\bigr),\\ \\ k\\ge2 $$

其中 $f\_k$ 为各头原始输出，softplus 保证增量
$\\ge0$；于是对任意输入都**单调**。注意：该参数化使中间分位数依赖更低分位数的误差累积，可从中位数向两侧展开以对称。

**2. 联合损失 + 交叉惩罚**：在 pinball 总损失上加 $\\lambda\\sum\_k\\max(0,\\hat
q\_{\\tau\_{k}}-\\hat q\_{\\tau\_{k+1}})$。需要调 $\\lambda$，不保证严格为 0。

**3. 单一模型输出分布参数**：如高斯/Student-t，分位数由参数得到，天然单调，见
[分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

**4. 单调神经网络对 $\\tau$**：把 $\\tau$ 作为输入（隐式分位数网络 IQN），网络对 $\\tau$ 单调。

**5. 联合分位数回归（线性）**：加约束的 LP/QP。

**6. GBDT**：LightGBM/XGBoost 的分位数目标独立训练，用后处理（排序）；CatBoost 的多分位数目标可联合训练。

``` mermaid
flowchart TD
    A["分位数预测 出现交叉"] --> B{"能否改训练"}
    B -- "能" --> C["增量参数化 或 分布头"]
    B -- "不能" --> D["事后排序 重排"]
    C --> E["仍然检查 交叉率与校准"]
    D --> E
```

图中：能改训练就用结构保证单调，否则事后排序。结论：**事后排序几乎零成本**，应作为管线的默认最后一步。

## 对评估与决策的影响

| 影响              | 说明                        |
| --------------- | ------------------------- |
| **覆盖率失真**       | 区间反向时覆盖率计算无意义             |
| **WQL/pinball** | 交叉预测通常使损失更大，重排会降低损失       |
| **CRPS**        | 用交叉的分位数积分得到的 CRPS 偏大      |
| **宽度**          | 宽度可能为负                    |
| **决策**          | 备货分位数 P90 \< P50 导致荒谬策略   |
| 对比公平性           | 比较模型前统一做重排，否则对"未处理"的模型不公平 |

## 实务建议

1.  评估前**统一执行排序后处理**并报告处理前后交叉率；
2.  训练时优先用**增量参数化**或分布头；
3.  极端分位数（0.01/0.99）更易交叉，也更不可靠，必要时用 EVT 外推，见 [极值理论 GEV 与
    GPD](1359_ML_Tasks_TimeSeries_Math_ExtremeValue.md)；
4.  修正单调后**仍要检查校准**（PIT/可靠性图），见 [PIT
    直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)；
5.  多个模型分位数平均（Vincentization）会天然保持单调，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## Reference

  - [Chernozhukov, Fernández-Val, Galichon, Quantile and Probability
    Curves Without Crossing
    (Econometrica, 2010)](https://doi.org/10.3982/ECTA7880)
  - [Bassett & Koenker, An Empirical Quantile Function for Linear Models
    with iid Errors
    (JASA, 1982)](https://doi.org/10.1080/01621459.1982.10477826)
  - [Dabney et al., Implicit Quantile Networks for Distributional
    Reinforcement Learning (ICML 2018,
    arXiv 1806.06923)](https://arxiv.org/abs/1806.06923)
  - [Tagasovska & Lopez-Paz, Single-Model Uncertainties for Deep
    Learning (NeurIPS 2019,
    arXiv 1811.00908)](https://arxiv.org/abs/1811.00908)
