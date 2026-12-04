-----

| Title     | ML Tasks TimeSeries Classical Cointegration            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:33:40Z`                                 |
| Updated @ | `2026-12-04T03:50:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1245) |

-----

# 协整与 VECM

两条序列各自都**非平稳**（含单位根，像随机游走），但它们的某个**线性组合却是平稳的**——比如同一商品在两个市场的价格、现货与期货价格、两家同业公司的股价。这种"长期绑在一起、短期各自漂移"的关系叫**协整**（cointegration，Engle
& Granger, 1987）。协整让我们既能避免**伪回归**，又能利用长期均衡关系改进预测。VAR 的扩展模型
**VECM**（向量误差修正模型）正是为协整系统设计的。前置概念见
[白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)、[VAR
向量自回归](1244_ML_Tasks_TimeSeries_Classical_VAR.md)。

## 为什么需要协整

对两条独立的随机游走做回归，常得到"显著"的相关和很高的 $R^2$，这是**伪回归**（Granger & Newbold,
1974）。直接差分可以避免伪回归，但会**丢掉长期关系**。协整给出第三条路：

| 情形                 | 做法                     |
| ------------------ | ---------------------- |
| 各序列平稳              | 直接建 VAR                |
| 各序列 $I(1)$，**不协整** | 差分后建 VAR（长期关系不存在）      |
| 各序列 $I(1)$，**协整**  | **VECM**：同时建模短期动态与长期均衡 |

其中 $I(1)$ 表示"一阶单整"：一次差分后平稳，见 [单位根检验 ADF 与
KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)。

## 定义

若 $\\mathbf y\_t$ 的各分量都是 $I(1)$，且存在非零向量 $\\boldsymbol\\beta$ 使

$$ z\_t=\\boldsymbol\\beta^{\\top}\\mathbf y\_t\\ \\sim
I(0)\\quad(\\text{平稳}) $$

则称 $\\mathbf y\_t$ **协整**，$\\boldsymbol\\beta$ 为**协整向量**，$z\_t$
是**均衡误差**（偏离长期均衡的程度）。

其中：

  - $\\mathbf y\_t$：多个 $I(1)$ 序列组成的向量；
  - $\\boldsymbol\\beta$：协整向量（线性组合系数）；
  - $z\_t$：均衡误差，围绕 0 平稳波动；偏离大了会被"拉回"。

**直观**：想象一个人牵着一条狗遛弯，两者各自随机游走，但距离始终围绕牵绳长度波动——"距离"就是平稳的均衡误差。

``` mermaid
flowchart LR
    A["序列 x 随机游走"] --> C["线性组合 z 等于 y 减 beta x"]
    B["序列 y 随机游走"] --> C
    C --> D["z 平稳 围绕均值波动"]
    D --> E["偏离均衡后 x y 会向均衡回拉 误差修正"]
```

图中：两条各自非平稳的序列，经线性组合得到平稳的均衡误差；偏离后系统有回拉机制（误差修正）。结论：协整意味着**长期关系**，预测时可利用"回归均衡"的力量。

## VECM

对协整的 VAR($p$)，可改写为向量误差修正形式：

$$ \\Delta\\mathbf y\_t=\\boldsymbol\\Pi,\\mathbf
y\_{t-1}+\\sum\_{i=1}^{p-1}\\boldsymbol\\Gamma\_i,\\Delta\\mathbf
y\_{t-i}+\\boldsymbol\\mu+\\boldsymbol\\varepsilon\_t,\\qquad
\\boldsymbol\\Pi=\\boldsymbol\\alpha\\boldsymbol\\beta^{\\top} $$

其中：

  - $\\Delta\\mathbf y\_t$：差分（平稳）；$\\boldsymbol\\Gamma\_i$：短期动态系数矩阵；
  - $\\boldsymbol\\Pi=\\boldsymbol\\alpha\\boldsymbol\\beta^{\\top}$：长期影响矩阵，**秩
    $r$ 等于协整关系个数**（$0\<r\<K$）；
  - $\\boldsymbol\\beta$（$K\\times r$）：协整向量，定义长期均衡
    $\\boldsymbol\\beta^{\\top}\\mathbf y\_{t-1}$；
  - $\\boldsymbol\\alpha$（$K\\times
    r$）：**调整速度**（loading），描述各变量对均衡偏离的修正强度——$\\alpha\_j\<0$
    表示变量 $j$ 在偏离后会往回调整。

直观：**当期变化 = 对上期偏离均衡的修正 + 短期惯性**。若 $r=0$ 无协整（退化为差分 VAR）；若 $r=K$ 则
$\\mathbf y\_t$ 本身平稳（退化为水平 VAR）。

## 检验协整

| 方法                    | 适用             | 做法                                                                                               |
| --------------------- | -------------- | ------------------------------------------------------------------------------------------------ |
| **Engle-Granger 两步法** | 两个变量           | ① 用 OLS 回归 $y\_t=\\beta x\_t+u\_t$；② 对残差 $\\hat u\_t$ 做单位根（ADF）检验；残差平稳 → 协整。注意要用 EG 的临界值而非普通 ADF |
| **Johansen 检验**       | 多变量（$K\\ge2$）  | 基于 $\\boldsymbol\\Pi$ 的秩，用迹统计量（trace）与最大特征值统计量判断协整个数 $r$；能检出多个协整关系                               |
| ARDL 边界检验             | 混合 $I(0)/I(1)$ | Pesaran 等                                                                                        |

``` python
from statsmodels.tsa.stattools import coint, adfuller
from statsmodels.tsa.vector_ar.vecm import coint_johansen, VECM, select_coint_rank, select_order

# Engle-Granger（两变量）
t_stat, pval, crit = coint(y1, y2, trend="c")
print(pval)                                              # p<0.05 → 存在协整

# Johansen
jres = coint_johansen(df[["a", "b", "c"]], det_order=0, k_ar_diff=2)
print(jres.lr1, jres.cvt)                                # 迹统计量 vs 临界值

# VECM 估计与预测
k = select_order(df, maxlags=8).aic
rank = select_coint_rank(df, det_order=0, k_ar_diff=k, method="trace").rank
vecm = VECM(df, k_ar_diff=k, coint_rank=rank, deterministic="ci").fit()
print(vecm.summary()); print(vecm.alpha, vecm.beta)
fc = vecm.predict(steps=10, alpha=0.2)
```

## 应用：配对交易（统计套利）

金融里的经典应用：找协整的两只股票 $x,y$，价差 $z\_t=y\_t-\\beta x\_t$
平稳；价差**显著偏离均值**时做"多低估、空高估"，价差回归时平仓。

1.  用**训练期**估计 $\\beta$ 与价差的均值、标准差；
2.  价差标准化为 $z$ 分数，超过 $\\pm2$ 开仓，回到 0 平仓；
3.  **关键风险**：协整关系可能**断裂**（结构变化），需要持续检验与止损；样本内显著的协整在样本外常失效，必须严格回测，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)、[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)、[金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md)。

## 其他应用

| 领域   | 例子                                                                                 |
| ---- | ---------------------------------------------------------------------------------- |
| 宏观经济 | 消费与收入、货币需求、购买力平价                                                                   |
| 价格   | 同一商品不同市场、现货与期货                                                                     |
| 能源   | 不同燃料价格的联动                                                                          |
| 运维   | 相关指标（请求量与 CPU）的稳定关系，偏离即异常，见 [云运维与容量规划](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md) |

## 注意事项

1.  **先确认各序列阶数**：都是 $I(1)$ 才有协整的标准讨论；
2.  **确定性项**（常数、趋势）的设定影响检验，选错结论会变；
3.  **样本要足够长**：协整是长期性质，短样本检验功效低；
4.  **结构突变**会让协整检验失效，也会让协整关系失效；
5.  **选滞后阶数**：影响 Johansen 检验与 VECM；
6.  **协整向量不唯一**（有 $r\>1$ 时）：识别需约束；
7.  协整检出 ≠ 可交易/可预测：还要看均衡误差的回归速度与交易成本；
8.  高维用因子方法或收缩，见
    [动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md)。

## Reference

  - [Engle & Granger, Co-integration and error correction:
    representation, estimation, and testing
    (Econometrica, 1987)](https://doi.org/10.2307/1913236)
  - [Johansen, Statistical analysis of cointegration vectors
    (JEDC, 1988)](https://doi.org/10.1016/0165-1889%2888%2990041-3)
  - [Granger & Newbold, Spurious regressions in econometrics (Journal of
    Econometrics, 1974)](https://doi.org/10.1016/0304-4076%2874%2990034-7)
  - [statsmodels - VECM /
    Johansen](https://www.statsmodels.org/stable/vector_ar.html)
