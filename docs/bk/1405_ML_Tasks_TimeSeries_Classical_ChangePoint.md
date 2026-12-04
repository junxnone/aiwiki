-----

| Title     | ML Tasks TimeSeries Classical ChangePoint              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:01:10Z`                                 |
| Updated @ | `2026-12-04T10:01:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1405) |

-----

# 变点检测 PELT 与 BOCPD

**变点（change
point）**是序列统计性质（均值、方差、趋势、相关结构）发生**突变**的时刻。检测变点用于：**分段建模**（对每段单独拟合）、**监控**（发现过程改变）、**预测前的数据清洗**（截断旧段）、**事件分析**。方法分两大类：**离线（回顾式）**——给定整条序列，找出所有变点，代表算法
**PELT**；**在线（序贯式）**——数据到达时实时判断，代表
**BOCPD**（贝叶斯在线变点检测）。本文说明问题形式化、代价函数、PELT
的精确剪枝、BOCPD 的运行长度递推、选择与评估。评估见
[变点评估指标](1519_ML_Tasks_TimeSeries_Anomaly_ChangePointMetrics.md)，在线版本见
[在线变点检测 BOCPD](1517_ML_Tasks_TimeSeries_Anomaly_OnlineChangePoint.md)。

## 离线变点检测：问题形式

给定序列 $y\_{1:n}$，寻找 $m$ 个变点 $\\tau\_1\<\\dots\<\\tau\_m$（记
$\\tau\_0=0,\\tau\_{m+1}=n$），最小化**分段代价加惩罚**：

$$ \\min\_{m,\\boldsymbol\\tau}\\ \\sum\_{i=0}^{m}\\mathcal
C\\bigl(y\_{(\\tau\_i+1):\\tau\_{i+1}}\\bigr)+\\beta,m $$

其中：

  - $\\mathcal C(\\cdot)$：**段代价**，度量一段数据"不均匀"的程度（越小说明该段越同质）；
  - $\\beta\>0$：**惩罚**，控制变点个数（太小则过度分段）；
  - 常用 $\\mathcal C$：负对数似然、平方误差等。

**常见代价函数**

| 变化类型          | 代价 $\\mathcal C(y\_{a:b})$          | 说明        |
| ------------- | ----------------------------------- | --------- |
| 均值变化（高斯，方差已知） | $\\sum\_{t}(y\_t-\\bar y\_{a:b})^2$ | 平方误差和     |
| 均值+方差变化       | $(b-a+1)\\ln\\hat\\sigma^2\_{a:b}$  | 高斯对数似然（负） |
| 线性趋势变化        | 段内线性回归残差平方和                         | 分段线性      |
| 分布变化（非参数）     | 基于经验分布的 CROPS/ED 代价                 | 不假设分布     |
| 相关结构变化        | 协方差/自回归系数改变                         | 多变量       |
| 核方法           | 再生核 Hilbert 空间中的方差                  | 通用        |

$\\beta$ 的常用选择：**BIC 型** $\\beta=p\\ln n$（$p$ 为每段自由参数数）；**MBIC**；也可用
**CROPS** 在一系列 $\\beta$ 上求解并选择"肘部"。

## 算法

### 动态规划（Optimal Partitioning）

最优分段的递推 $F(t)=\\min\_{s\<t}{F(s)+\\mathcal C(y\_{s+1:t})+\\beta}$，时间
$O(n^2)$，精确。

### PELT（Pruned Exact Linear Time）

Killick 等（2012）在上式的基础上加**剪枝**：若存在常数 $K$ 满足 $\\mathcal
C(y\_{s+1:t})+\\mathcal C(y\_{t+1:u})+K\\le\\mathcal
C(y\_{s+1:u})$（成本可加性，对大多数似然代价成立），则当

$$ F(s)+\\mathcal C(y\_{s+1:t})+K\\ \\ge\\ F(t) $$

时，$s$ **永远不可能**成为后续任何 $u\>t$ 的最优最后变点，可以从候选集合中剔除。**当变点数随 $n$ 线性增长时，期望复杂度为
$O(n)$**，同时保持**精确最优**。

| 算法                        | 精确        | 复杂度             | 说明         |
| ------------------------- | --------- | --------------- | ---------- |
| 二分分割（Binary Segmentation） | 否（贪心）     | $O(n\\log n)$   | 快，但可能漏检/错位 |
| 窗口法（sliding window）       | 否         | $O(n)$          | 简单，对窗宽敏感   |
| 最优分割（OP）                  | 是         | $O(n^2)$        | 小数据        |
| **PELT**                  | **是**     | **$O(n)$（条件下）** | 离线首选       |
| FPOP、WBS（野生二分）            | 近似/精确     | 视情况             | 多尺度变化      |
| 核变点（KCP）                  | 是（给定 $m$） | $O(n^2)$        | 高维/非参数     |

``` mermaid
flowchart TD
    A["序列"] --> B["选 代价函数 变化类型"]
    B --> C["选 惩罚 beta BIC 或 CROPS"]
    C --> D["PELT 求解 最优分段"]
    D --> E["变点位置 与 段参数"]
    E --> F["验证 残差 稳定性 业务含义"]
```

图中：离线变点检测的标准流程。结论：**代价函数（变化的种类）与惩罚**比算法本身更决定结果。

## 在线检测：BOCPD

**贝叶斯在线变点检测**（Adams & MacKay, 2007）维护**运行长度** $r\_t$（距上一个变点已经过的步数）的后验
$P(r\_t\\mid y\_{1:t})$。递推：

$$ P(r\_t,,y\_{1:t})=\\sum\_{r\_{t-1}}P(y\_t\\mid
r\_{t-1},y\_{(t-r\_{t-1}):t-1}),P(r\_t\\mid
r\_{t-1}),P(r\_{t-1},,y\_{1:t-1}) $$

其中：

  - $P(y\_t\\mid
    r\_{t-1},\\cdot)$：**预测概率**——用该运行长度对应的最近数据段（共轭先验得到的后验预测分布，如
    Student-t）评价新观测；
  - $P(r\_t\\mid r\_{t-1})$：**转移**（hazard）：以概率 $H$（常数
    $1/\\lambda$，$\\lambda$ 为期望段长）发生变点 $r\_t=0$，以概率 $1-H$ 增长
    $r\_t=r\_{t-1}+1$；
  - 变点概率即 $P(r\_t=0\\mid y\_{1:t})$；运行长度分布的"最大值突然回落到 0 附近"表示变点。

| 特性    | 说明                       |
| ----- | ------------------------ |
| 在线、实时 | 每步 $O(t)$（可截断为 $O(R)$）   |
| 输出概率  | 变点概率与不确定性，而非硬判决          |
| 需要模型  | 段内的概率模型（高斯、泊松、AR）与先验     |
| 参数    | hazard 率（段长先验）、先验超参数     |
| 缺点    | 对先验与 hazard 敏感；检测有**延迟** |

## 选择指南

| 需求                 | 推荐                                                                                        |
| ------------------ | ----------------------------------------------------------------------------------------- |
| 离线回顾，已知变化类型（均值/方差） | **PELT**（ruptures 等库）                                                                     |
| 在线监控、要给置信度         | **BOCPD**                                                                                 |
| 不假设分布              | 核变点、基于经验分布的代价                                                                             |
| 多变量                | 多变量代价（协方差）、核方法                                                                            |
| 变点数已知              | 动态规划 + 给定 $m$                                                                             |
| 大规模序列              | PELT/FPOP                                                                                 |
| 极早发现               | CUSUM 类序贯检验（见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)）通常更灵敏 |

## 评估与使用要点

1.  **评估**用容忍边界的指标（精确率/召回率，容差 margin）、检测延迟，见
    [变点评估指标](1519_ML_Tasks_TimeSeries_Anomaly_ChangePointMetrics.md)；
2.  变点**不等于异常**：异常是短暂偏离，变点是持久改变，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
3.  在预测中用变点**截断历史**，只用最近一段训练，或对每段建模，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)；
4.  对季节/趋势序列先**去季节、去趋势**再检测，否则季节被误当变点；
5.  自相关会使基于独立假设的代价过度分段，需先建模残差；
6.  结构突变的**检验**（Chow、Bai-Perron）给出统计显著性，见 [结构突变检验 Chow 与
    Bai-Perron](1406_ML_Tasks_TimeSeries_Classical_StructuralBreakTests.md)。

## Reference

  - [Killick, Fearnhead, Eckley, Optimal detection of changepoints with
    a linear computational cost (JASA, 2012,
    arXiv 1101.1438)](https://arxiv.org/abs/1101.1438)
  - [Adams & MacKay, Bayesian Online Changepoint Detection (2007,
    arXiv 0710.3742)](https://arxiv.org/abs/0710.3742)
  - [Truong, Oudre, Vayatis, Selective review of offline change point
    detection methods (Signal Processing, 2020,
    arXiv 1801.00718)](https://arxiv.org/abs/1801.00718)
  - [Aminikhanghahi & Cook, A survey of methods for time series change
    point detection (Knowledge and Information
    Systems, 2017)](https://doi.org/10.1007/s10115-016-1022-2)
  - [van den Burg & Williams, An Evaluation of Change Point Detection
    Algorithms (2020,
    arXiv 2003.06222)](https://arxiv.org/abs/2003.06222)
