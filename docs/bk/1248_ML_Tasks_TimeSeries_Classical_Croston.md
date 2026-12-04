-----

| Title     | ML Tasks TimeSeries Classical Croston                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:33:56Z`                                 |
| Updated @ | `2026-12-04T03:50:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1248) |

-----

# 间歇需求 Croston 与 TSB

**间歇需求**（intermittent demand）指大部分时间需求为 0，偶尔出现一次非零需求：备件、慢销商品、长尾
SKU、故障事件。这类序列**不能用常规方法预测**：ETS/ARIMA 会预测一个小的正数（既不是
0，也不是需求的大小），MAPE/MSE 对它们也不适用。专门的方法——**Croston（1972）及其变体
SBA、TSB**——把"**需求多久来一次**"与"**来了多大**"分开建模。零售场景背景见
[零售与供应链需求预测](1199_ML_Tasks_TimeSeries_Scenario_Retail.md)。

## 间歇性的分类

用两个量描述：**平均需求间隔** ADI（average demand interval）与**需求量变异系数平方** CV²。

| 类型                   | ADI        | CV²        | 特点          |
| -------------------- | ---------- | ---------- | ----------- |
| 平滑（smooth）           | 小（\< 1.32） | 小（\< 0.49） | 需求稳定，可用常规方法 |
| 不规则（erratic）         | 小          | 大          | 需求规律但量波动大   |
| **间歇（intermittent）** | 大          | 小          | 间隔长，量相对稳定   |
| **块状（lumpy）**        | 大          | 大          | 最难：既稀少又大小不一 |

其中 ADI $=\\dfrac{\\text{总期数}}{\\text{非零需求次数}}$，CV²
是非零需求量的变异系数的平方（Syntetos-Boylan 分类阈值 1.32 与
0.49）。表后说明：右两列越大越难；**间歇与块状**才需要专门方法。

## Croston 方法

把序列拆成两条**只在有需求时才更新**的序列：

  - $z\_t$：非零需求的**量**；
  - $p\_t$：相邻两次非零需求的**间隔**（周期数）。

对两者分别做**简单指数平滑**（仅在 $y\_t\>0$ 时更新）：

$$ \\hat z\_t=\\hat z\_{t-1}+\\alpha,(z\_t-\\hat z\_{t-1}),\\qquad \\hat
p\_t=\\hat p\_{t-1}+\\alpha,(p\_t-\\hat p\_{t-1})\\quad(\\text{仅
}y\_t\>0\\text{ 时}) $$

预测的**每期需求率**：

$$ \\hat y\_{t+h\\mid t}=\\frac{\\hat z\_t}{\\hat p\_t} $$

其中：

  - $\\hat z\_t$：预测的非零需求量；$\\hat p\_t$：预测的需求间隔；
  - $\\alpha$：平滑系数（Croston 建议较小，如 0.1\~0.3）；
  - 比值 $\\hat z/\\hat p$ 即"每期平均需求"，是一条**平坦**的预测线。

<!-- end list -->

``` mermaid
flowchart TD
    Y["间歇序列 0 0 5 0 0 0 3 0"] --> Z["非零需求量序列 5 3 ..."]
    Y --> P["需求间隔序列 3 4 ..."]
    Z --> ZS["指数平滑 预测量 z"]
    P --> PS["指数平滑 预测间隔 p"]
    ZS --> F["预测需求率 z 除以 p"]
    PS --> F
```

图中：把序列分成"量"和"间隔"两条，各自平滑，预测为两者之比。结论：Croston **避免被大量零值拖偏**，每个非零点都更新信息。

### 局限与改进：SBA

Croston 的预测**有正偏差**（偏高）：因为 $\\mathbb E\[z/p\]\\ne\\mathbb
E\[z\]/\\mathbb E\[p\]$。**SBA**（Syntetos-Boylan Approximation）乘以修正因子：

$$ \\hat y^{\\text{SBA}}=\\Bigl(1-\\frac{\\alpha}{2}\\Bigr)\\frac{\\hat
z\_t}{\\hat p\_t} $$

其中 $\\alpha$ 同上；修正因子略小于 1，消除偏差。

## TSB 方法

Croston/SBA
只在**有需求时**更新，所以当需求**长期消失**（产品淘汰）时，预测**不会下降**——这对**陈旧（obsolescence）**问题是致命的。**TSB**（Teunter-Syntetos-Babai,
2011）改为**每期更新需求发生概率**：

$$ \\hat d\_t=\\hat d\_{t-1}+\\beta,(\\mathbb 1\[y\_t\>0\]-\\hat
d\_{t-1}),\\qquad \\hat z\_t=\\hat z\_{t-1}+\\alpha,(y\_t-\\hat
z\_{t-1})\\ \\ (\\text{仅 }y\_t\>0\\text{ 时}),\\qquad \\hat y\_{t+h\\mid
t}=\\hat d\_t,\\hat z\_t $$

其中：

  - $\\hat d\_t$：需求**发生概率**的估计，**每期都更新**（有需求则向 1 靠，无需求则向 0 衰减）；
  - $\\beta$：概率的平滑系数；$\\alpha$：量的平滑系数；
  - 预测 $=\\hat d\_t,\\hat z\_t$：概率乘以量，**长期无需求时概率衰减到 0，预测随之下降**——正确处理陈旧。

| 方法            | 更新时机         | 是否处理陈旧 | 偏差  | 说明            |
| ------------- | ------------ | ------ | --- | ------------- |
| Croston       | 仅需求时         | 否      | 正偏差 | 经典            |
| SBA           | 同上 + 修正      | 否      | 小   | 无偏版本          |
| **TSB**       | **每期（概率）**   | **是**  | 小   | 推荐用于可能淘汰的 SKU |
| ADIDA / iMAPA | 先**时间聚合**再预测 | 部分     | —   | 聚合到更长周期降低间歇性  |

## 代码

``` python
from statsforecast import StatsForecast
from statsforecast.models import CrostonClassic, CrostonSBA, CrostonOptimized, TSB, ADIDA, IMAPA

sf = StatsForecast(models=[CrostonClassic(), CrostonSBA(), TSB(alpha_d=0.2, alpha_v=0.2), ADIDA(), IMAPA()], freq="D")
fc = sf.forecast(df=Y_df, h=28)                       # Y_df: unique_id, ds, y（含大量 0）

# 计算 ADI 与 CV²
import numpy as np
nz = y[y > 0]
adi = len(y) / max(len(nz), 1)
cv2 = (nz.std() / nz.mean()) ** 2 if len(nz) > 1 else np.nan
```

## 评估间歇需求要用合适的指标

| 指标               | 问题                                                                                |
| ---------------- | --------------------------------------------------------------------------------- |
| MAPE / sMAPE     | 真值为 0 时无定义或爆炸，**不可用**                                                             |
| MSE / RMSE       | 被少数大需求主导                                                                          |
| MAE              | 零值多时，预测 0 就能获得很低的 MAE（"预测全 0 最优"）                                                 |
| **MASE、RMSSE**   | 用训练集朴素误差归一化，更合理，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md) |
| 偏差（ME/MPE）       | 检查系统性高估/低估                                                                        |
| **服务水平、库存成本**    | 业务指标：缺货率与持有成本的权衡                                                                  |
| **分位数损失 / 预测分布** | 间歇需求更需要**分布预测**（累积提前期需求分布）                                                        |

关键：**间歇需求的决策依赖整个需求分布**（提前期内的累计需求），点预测只提供均值。因此常用 **Tweedie 目标的 GBDT**（零膨胀
+ 右偏）、负二项/零膨胀分布、或对提前期累计需求做分位数预测，见 [LightGBM
全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)、[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)。

## 实务建议

1.  先**分类**（ADI/CV²），不同类型用不同方法；
2.  平滑/不规则类用 ETS/ARIMA/GBDT；间歇/块状用 SBA/TSB 或聚合方法；
3.  大量序列 + 协变量（价格、促销）时，\*\*全局 GBDT（Tweedie 目标）\*\*常常更强，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)；
4.  **时间聚合**（日→周）降低间歇性，再分解回日；
5.  评估用 MASE/RMSSE 与业务指标；
6.  区分**无需求**与**缺货/缺失**，见
    [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)；
7.  层级聚合（SKU → 品类）可借助上层的稳定性，见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。

## Reference

  - [Croston, Forecasting and stock control for intermittent demands
    (Operational Research
    Quarterly, 1972)](https://doi.org/10.1057/jors.1972.50)
  - [Syntetos & Boylan, The accuracy of intermittent demand estimates
    (IJF, 2005)](https://doi.org/10.1016/j.ijforecast.2004.10.001)
  - [Teunter, Syntetos, Babai, Intermittent demand: Linking forecasting
    to inventory obsolescence
    (EJOR, 2011)](https://doi.org/10.1016/j.ejor.2011.05.018)
  - [Nixtla statsforecast - Intermittent
    demand](https://nixtlaverse.nixtla.io/statsforecast/)
