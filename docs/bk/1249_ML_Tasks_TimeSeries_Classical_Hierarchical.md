-----

| Title     | ML Tasks TimeSeries Classical Hierarchical             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:34:02Z`                                 |
| Updated @ | `2026-12-04T03:50:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1249) |

-----

# 层级预测与协调

> **层级预测系列**：[分层
> 分组序列的组织方式](1232_ML_Tasks_TimeSeries_Data_Hierarchy.md)（数据与汇总矩阵）→
> [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)（协调方法）→
> [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)（评估）。

当序列具有**汇总结构**（商品 → 品类 → 总量；门店 → 区域 →
全国）时，对每个节点**独立预测**，结果往往**互不一致**：各门店预测之和不等于区域预测。业务需要的是**一致（coherent）**的预测——**下层之和等于上层**。**层级预测协调**（forecast
reconciliation）先独立产生各层的"基础预测"，再用数学方法**调整**使它们满足汇总约束，通常还**提高精度**。数据组织见
[分层 分组序列的组织方式](1232_ML_Tasks_TimeSeries_Data_Hierarchy.md)，评估见
[分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)。

## 一致性约束

沿用汇总矩阵 $\\mathbf S$：所有节点序列 $\\mathbf y\_t=\\mathbf S\\mathbf b\_t$，其中
$\\mathbf b\_t$ 是最底层序列。**一致的预测**满足 $\\tilde{\\mathbf y}*{h}=\\mathbf
S\\tilde{\\mathbf b}*{h}$。独立预测得到的**基础预测** $\\hat{\\mathbf
y}\_h$（所有层）一般不满足。协调就是找 $\\tilde{\\mathbf y}\_h$：

$$ \\tilde{\\mathbf y}\_h=\\mathbf S,\\mathbf G,\\hat{\\mathbf y}\_h $$

其中：

  - $\\hat{\\mathbf y}\_h$：各节点独立得到的 $h$ 步基础预测（向量，长度 $n$）；
  - $\\mathbf G\\in\\mathbb R^{m\\times n}$：**映射矩阵**，把所有基础预测映射为一组最底层预测
    $\\tilde{\\mathbf b}\_h=\\mathbf G\\hat{\\mathbf y}\_h$；
  - $\\mathbf S\\in\\mathbb R^{n\\times m}$：汇总矩阵，再把底层预测汇总回所有层，保证一致；
  - 不同协调方法本质上是**不同的 $\\mathbf G$**。

## 经典方法

``` mermaid
flowchart TD
    B["基础预测 每个节点独立预测"] --> M{"选择协调方法"}
    M --> BU["自下而上 只用底层预测汇总"]
    M --> TD["自上而下 预测总量再按比例分摊"]
    M --> MO["中间层 向上汇总 向下分摊"]
    M --> OC["最优组合 MinT 用所有层信息 加权最小二乘"]
    BU --> C["一致预测"]
    TD --> C
    MO --> C
    OC --> C
```

图中：四种协调路线。结论：自下而上和自上而下**只用一层**的信息，MinT 最优组合**用所有层**的信息，通常最准。

| 方法                     | 做法                          | 优点              | 缺点                  |
| ---------------------- | --------------------------- | --------------- | ------------------- |
| **自下而上（Bottom-up）**    | 预测所有最底层，向上求和                | 保留底层细节，无信息损失    | 底层噪声大，预测难；累计后上层噪声叠加 |
| **自上而下（Top-down）**     | 预测总量，按历史比例（平均占比、占比的预测）分摊到下层 | 上层稳定、易预测        | 丢失底层动态；比例难估，下层精度差   |
| **中间向外（Middle-out）**   | 在某中间层预测，向上汇总、向下分摊           | 折中              | 选层有主观性              |
| **最优组合（OLS/WLS/MinT）** | 用**所有层**的基础预测通过回归/最小方差组合    | 最准，利用全部信息，可给出区间 | 需估计协方差              |

## MinT：最小迹协调

Wickramasuriya, Athanasopoulos, Hyndman (2019) 的 **MinT**（Minimum
Trace）选择 $\\mathbf G$ 使协调后预测的**误差协方差矩阵的迹最小**：

$$ \\mathbf G=\\bigl(\\mathbf S^{\\top}\\mathbf W\_h^{-1}\\mathbf
S\\bigr)^{-1}\\mathbf S^{\\top}\\mathbf W\_h^{-1} $$

其中：

  - $\\mathbf W\_h$：$h$ 步**基础预测误差**的协方差矩阵（$n\\times n$）；
  - 如果 $\\mathbf W\_h$ 取单位阵，退化为 **OLS** 协调；对角阵（按各节点误差方差加权）得到
    **WLS**；用估计的完整（收缩）协方差得到 **MinT-shrink**；
  - 该解在基础预测**无偏**的条件下，给出**无偏且方差最小**的一致预测。

| 变体              | $\\mathbf W\_h$ | 说明            |
| --------------- | --------------- | ------------- |
| OLS             | $\\mathbf I$    | 简单，等权         |
| WLS-struct      | 按节点包含的底层数       | 无需估计方差        |
| WLS-var         | 按各节点预测误差方差      | 常用            |
| **MinT-shrink** | 收缩估计的完整协方差      | 通常最准；维度高时需要收缩 |

效果：协调不仅保证一致，还**常常提高各层精度**，因为不同层的预测误差互补——这是"**组合预测**"思想在层级上的推广，见
[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## 代码

``` python
# pip install hierarchicalforecast statsforecast
import numpy as np, pandas as pd
from statsforecast import StatsForecast
from statsforecast.models import AutoETS, Naive
from hierarchicalforecast.utils import aggregate
from hierarchicalforecast.core import HierarchicalReconciliation
from hierarchicalforecast.methods import BottomUp, TopDown, MinTrace

spec = [["region"], ["region", "store"]]
Y_df, S_df, tags = aggregate(df, spec)                       # 生成所有层级序列与汇总矩阵

Y_train, Y_test = Y_df[Y_df.ds < "2025-01-01"], Y_df[Y_df.ds >= "2025-01-01"]
sf = StatsForecast(models=[AutoETS(season_length=7)], freq="D")
Y_hat = sf.forecast(df=Y_train, h=28, fitted=True)           # fitted=True：MinT 需要样本内残差
Y_fitted = sf.forecast_fitted_values()

hrec = HierarchicalReconciliation(reconcilers=[BottomUp(), TopDown(method="forecast_proportions"),
                                               MinTrace(method="mint_shrink")])
Y_rec = hrec.reconcile(Y_hat_df=Y_hat, Y_df=Y_fitted, S=S_df, tags=tags)   # 返回各方法的一致预测
```

R 的 `fable` + `reconcile()` 也是常用工具，见 FPP3 教材章节。

## 概率层级预测

不仅要点预测一致，**预测分布也应一致**：

  - 对基础预测**采样**（样本路径），对样本做协调再取分位数（如 Panagiotelis et al. 的概率协调）；
  - 用 **conformal** 方式为协调后预测提供区间，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
  - 层级评估：用 CRPS 等分布指标并按层汇报，见
    [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)、[概率预测评估
    CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)。

## 时间层级协调

同一序列在**不同时间粒度**（日 → 周 → 月）上也构成层次，可做**时间层级协调**（temporal
hierarchies，THieF），把不同聚合级的预测协调起来——高频预测善于短期，低频聚合更稳，组合后更准。可与截面（空间）层级结合成**跨时间-截面层次**。

## 实践要点

1.  **先把基础预测做好**：协调不能凭空变好，基础模型（ETS、GBDT）质量是前提；
2.  **基础预测要无偏**（MinT 理论前提），否则协调可能引入偏差；
3.  **非负约束**：销量不能为负，协调后可能出现负值，需用非负协调（NNLS）或后处理；
4.  **缩放/变换**：各层量级差异大时，协调前用相同的变换，见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)；
5.  **全局模型**可用同一个模型预测所有层，再协调，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)；
6.  **评估**：对协调前后的各层误差作对比，按层给出改善比例，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
7.  层次变化（新品、关店）要及时更新 $\\mathbf S$；
8.  间歇性底层序列的基础预测，见 [间歇需求 Croston 与
    TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)。

## Reference

  - [Wickramasuriya, Athanasopoulos, Hyndman, Optimal forecast
    reconciliation for hierarchical and grouped time series through
    trace minimization
    (JASA, 2019)](https://doi.org/10.1080/01621459.2018.1448825)
  - [Hyndman, Ahmed, Athanasopoulos, Shang, Optimal combination
    forecasts for hierarchical time series
    (CSDA, 2011)](https://doi.org/10.1016/j.csda.2011.03.006)
  - [Forecasting: Principles and Practice - Forecasting hierarchical and
    grouped time series](https://otexts.com/fpp3/hierarchical.html)
  - [Nixtla
    hierarchicalforecast](https://nixtlaverse.nixtla.io/hierarchicalforecast/)
