-----

| Title     | ML Tasks TimeSeries Classical Theta                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:25:50Z`                                 |
| Updated @ | `2026-12-04T03:50:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1240) |

-----

# Theta 方法

**Theta 方法**（Assimakopoulos & Nikolopoulos, 2000）是一个**看似极简、却在 M3
竞赛里表现突出**的预测方法。它的思想：把原序列通过改变**局部曲率**拆成两条"theta
线"，一条捕捉**长期趋势**，一条强调**短期波动**，分别外推后再组合。Hyndman &
Billah（2003）证明其**等价于带漂移的简单指数平滑**，让它有了清晰的统计解释。至今它仍是强大且几乎免调参的基线。排名背景见
[M3 M4 M5 预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)。

## Theta 线

对序列 $y\_t$ 的二阶差分 $\\Delta^2 y\_t$，引入系数 $\\theta$ 构造新序列：

$$ \\Delta^2 z\_t(\\theta)=\\theta,\\Delta^2 y\_t $$

其中：

  - $\\theta$：曲率系数；$\\theta\<1$ 压缩曲率（更平滑、更接近趋势直线），$\\theta\>1$
    放大曲率（强调短期波动）；
  - $z\_t(\\theta)$：第 $\\theta$ 条 theta 线；$\\theta=1$ 是原序列；
  - 二阶差分度量序列的"局部曲率"（弯曲程度）。

典型取两条：

| 线        | $\\theta$ | 含义                               | 外推方式          |
| -------- | --------- | -------------------------------- | ------------- |
| Theta(0) | 0         | 曲率为 0，即**线性趋势线**（对 $y\_t$ 做线性回归） | 直线外推          |
| Theta(2) | 2         | 曲率加倍，**放大短期波动**                  | 简单指数平滑（SES）外推 |

最终预测是两条线预测的**等权平均**（θ 线组合）。

## 标准 Theta 的计算

经典实现（也是 `statsforecast.Theta` / `forecast::thetaf`）简化为：

1.  若序列有季节，先做**季节调整**（乘法分解，季节性检验通过才用）；
2.  对（调整后的）序列拟合 **SES**，得到水平 $\\ell\_T$ 与平滑系数 $\\alpha$；
3.  拟合**线性趋势**的斜率 $b\_0$（回归系数）；
4.  预测：

$$ \\hat y\_{T+h\\mid
T}=\\ell\_T+\\frac{b\_0}{2}\\left\[(h-1)+\\frac{1}{\\alpha}-\\frac{(1-\\alpha)^{T}}{\\alpha}\\right\]
$$

其中：

  - $\\ell\_T$：SES 的末期水平；$\\alpha$：SES 系数；$T$：样本长度；$h$：预测步长；
  - $b\_0$：线性回归的斜率（整段趋势）；$b\_0/2$ 的"一半"来自两条 theta
    线等权平均（趋势线的斜率被另一条平坦线稀释）；
  - 括号内的项使预测等价于"SES + 一半的漂移"。

直观理解：**预测 = SES 的水平 + 全局趋势的一半**。这就是"Theta 等价于带漂移的 SES，漂移为线性趋势斜率的一半"。

``` mermaid
flowchart TD
    Y["原序列 季节调整后"] --> L0["Theta 0 线 线性趋势 直线外推"]
    Y --> L2["Theta 2 线 放大波动 SES 外推"]
    L0 --> C["等权平均"]
    L2 --> C
    C --> F["最终预测 乘回季节"]
```

图中：Theta(0) 提供长期趋势，Theta(2) 提供对近期水平的反应，等权平均得到预测，最后恢复季节。结论：Theta 是"**趋势 +
近期水平**"的稳健折中。

## 代码

``` python
from statsforecast import StatsForecast
from statsforecast.models import Theta, OptimizedTheta, DynamicTheta, DynamicOptimizedTheta, AutoETS, SeasonalNaive

sf = StatsForecast(models=[Theta(season_length=12), OptimizedTheta(season_length=12),
                           AutoETS(season_length=12), SeasonalNaive(season_length=12)], freq="MS")
fc = sf.forecast(df=Y_df, h=12, level=[80])          # level 给出预测区间

# darts
from darts.models import Theta as DartsTheta
m = DartsTheta(season_mode="multiplicative"); m.fit(series); pred = m.predict(12)
```

| 变体                                 | 说明                                  |
| ---------------------------------- | ----------------------------------- |
| **Standard Theta**                 | 上述 θ=0 与 θ=2 的组合                    |
| **Optimized Theta (OTM)**          | 优化 θ 值，而不固定为 2                      |
| **Dynamic Theta**                  | 趋势与水平在时间上自适应更新                      |
| **Dynamic Optimized Theta (DOTM)** | 两者结合；在 M4 的实验中表现很强（Fiorucci et al.） |
| 带协变量的 Theta                        | 与回归结合                               |

## 与其他模型对比

| 对比           | 说明                                                                                                                                                                          |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| vs SES       | Theta = SES + 半个线性漂移，对有趋势的序列更好                                                                                                                                              |
| vs Holt      | Theta 的趋势是**全局斜率的一半**（固定，稳健），Holt 的趋势随时间更新（灵活，噪声大）                                                                                                                          |
| vs ETS/ARIMA | 无需选阶，免调参，在**短、趋势平缓**的序列上常不输复杂模型，见 [简单 Holt Holt-Winters 指数平滑与 ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)、[ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md) |
| vs 深度模型      | 在小数据上强，常作为深度模型的对照基线，见 [模型选型决策树](1205_ML_Tasks_TimeSeries_Intro_ModelSelection.md)                                                                                           |

经验：Theta 与 ETS、ARIMA 做**预测组合**往往更稳，见
[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## 适用与局限

**适用**：

  - 月度/季度等**中短序列**；
  - 趋势平缓的经济/业务序列；
  - 大批量序列，需要**稳健自动**预测；
  - 作为基线或组合成员。

**局限**：

  - 趋势假设为**线性**（全局斜率）；强非线性趋势、拐点表现一般；
  - 单一季节周期；
  - 无协变量（原始版本）；
  - 对异常值与结构突变敏感，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
  - 区间依赖 SES 的状态空间解释，需要
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)
    检验。

## Reference

  - [Assimakopoulos & Nikolopoulos, The theta model: a decomposition
    approach to forecasting (International Journal of
    Forecasting, 2000)](https://doi.org/10.1016/S0169-2070%2800%2900066-2)
  - [Hyndman & Billah, Unmasking the Theta method (International Journal
    of
    Forecasting, 2003)](https://doi.org/10.1016/S0169-2070%2801%2900143-1)
  - [Fiorucci et al., Models for optimising the theta method and their
    relationship to state space models
    (IJF, 2016)](https://doi.org/10.1016/j.ijforecast.2016.02.005)
  - [Nixtla statsforecast -
    Theta](https://nixtlaverse.nixtla.io/statsforecast/)
