-----

| Title     | ML Tasks TimeSeries Classical Prophet                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:26:01Z`                                 |
| Updated @ | `2026-12-03T03:26:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1242) |

-----

# Prophet 与可加模型

**Prophet** 是 Facebook（现 Meta）2017 年开源的预测工具（Taylor & Letham,
*Forecasting at
Scale*），定位是**让分析师不需要深厚时间序列功底，也能得到合理的业务预测**。它把序列写成**可加模型**——趋势
+ 季节 + 节假日 + 噪声——并把预测视为**曲线拟合**问题（而不是 ARIMA
式的自相关建模）。它对缺失、异常值、趋势突变相对稳健，参数可解释，易于加入业务知识。注意它的优势主要在**易用性与可解释性**，在严格的基准评估中并不总是最准，见下文。

## 模型

$$ y(t)=g(t)+s(t)+h(t)+\\varepsilon\_t $$

其中：

  - $g(t)$：**趋势**，分段线性（或饱和增长的逻辑斯蒂）函数，允许在若干**变点**（changepoint）处改变斜率；
  - $s(t)$：**周期性（季节）**，用傅里叶级数表示，可以同时含年、周、日周期；
  - $h(t)$：**节假日与事件效应**，每个节假日一个回归系数（可含前后窗口）；
  - $\\varepsilon\_t$：误差，假设为正态。

由于是**对时间 $t$ 的函数拟合**（而非递推），Prophet 对不规则时间戳、缺失天数天然友好，并可对一段长历史快速拟合（用 Stan
做 MAP 或 MCMC）。

### 趋势

分段线性趋势（含 $S$ 个变点 $s\_j$）：

$$ g(t)=\\bigl(k+\\mathbf
a(t)^{\\top}\\boldsymbol\\delta\\bigr),t+\\bigl(m+\\mathbf
a(t)^{\\top}\\boldsymbol\\gamma\\bigr) $$

其中：

  - $k$：初始增长率；$m$：偏移量；
  - $\\boldsymbol\\delta\\in\\mathbb R^{S}$：各变点处的增长率**变化量**，先验为 Laplace
    分布 $\\delta\_j\\sim\\text{Laplace}(0,\\tau)$（稀疏，大多数变点不起作用）；
  - $\\mathbf a(t)$：指示向量，第 $j$ 个分量为 $\\mathbb 1\[t\\ge s\_j\]$；
  - $\\boldsymbol\\gamma$：保证趋势连续的修正项；
  - $\\tau$：变点先验尺度（`changepoint_prior_scale`），**越大趋势越灵活**，越小越平滑。

另有**饱和增长**（逻辑斯蒂）：设承载量 $C(t)$（需用户指定上限，如市场容量）。

### 季节性

周期为 $P$ 的季节用 $N$ 阶傅里叶级数：

$$ s(t)=\\sum\_{n=1}^{N}\\Bigl\[a\_n\\cos\!\\Bigl(\\frac{2\\pi n
t}{P}\\Bigr)+b\_n\\sin\!\\Bigl(\\frac{2\\pi n t}{P}\\Bigr)\\Bigr\] $$

其中 $P$ 为周期（年 365.25、周 7），$N$ 控制灵活度（年默认 10，周默认 3），$a\_n,b\_n$ 为系数。这与
[TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md) 的傅里叶季节同源，区别是
Prophet 的系数**固定不随时间变化**。季节可以设为**乘法**（季节幅度随趋势增大）。

## 使用

``` python
# pip install prophet
from prophet import Prophet
import pandas as pd

df = pd.DataFrame({"ds": dates, "y": values})              # 列名必须是 ds 与 y
m = Prophet(
    growth="linear",                                       # 或 "logistic"（需 cap 列）
    changepoint_prior_scale=0.05,                          # 趋势灵活度
    seasonality_mode="multiplicative",
    yearly_seasonality=10, weekly_seasonality=True, daily_seasonality=False,
    interval_width=0.8,
)
m.add_country_holidays(country_name="CN")                  # 内置节假日，见 节假日与日历特征
m.add_seasonality(name="monthly", period=30.5, fourier_order=5)   # 自定义周期
m.add_regressor("price")                                   # 外生回归变量（需未来已知）
m.fit(df)
future = m.make_future_dataframe(periods=90)               # 若有 regressor，需补充未来值
fcst = m.predict(future)                                   # yhat, yhat_lower, yhat_upper, trend, ...
m.plot(fcst); m.plot_components(fcst)                      # 分量图：趋势、周、年、假日
```

交叉验证（滚动起点）：

``` python
from prophet.diagnostics import cross_validation, performance_metrics
cv = cross_validation(m, initial="730 days", period="90 days", horizon="30 days")
print(performance_metrics(cv)[["horizon", "mae", "mape", "coverage"]])
```

## 优势

| 优势          | 说明                                                                  |
| ----------- | ------------------------------------------------------------------- |
| **易用**      | 少量直观参数，输出分量图便于向业务解释                                                 |
| **稳健**      | 对缺失值、异常值、趋势变化相对不敏感；时间戳可不规则                                          |
| **节假日**     | 一等公民，可设前后窗口，见 [节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md) |
| **可加入业务知识** | 变点位置、增长上限、自定义季节与回归项                                                 |
| **不确定性**    | 预测区间（趋势不确定 + 观测噪声）                                                  |
| **快速上手**    | 适合"每天几百个业务指标"的分析师场景                                                 |

## 局限与争议

1.  **不建模自相关**：不像 ARIMA/ETS 利用近期误差；短期（几步）预测常不如统计基线，见
    [ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)、[简单 Holt
    Holt-Winters 指数平滑与
    ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)；
2.  **基准评估不占优**：多项独立比较显示 Prophet 在默认设置下**并不稳定优于**简单的
    ETS/ARIMA/Theta，甚至季节朴素；应作为候选之一并用回测验证，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
3.  **季节固定**：不如 TBATS 能随时间演化；
4.  **趋势外推**：分段线性的长期外推可能不稳，变点太多会过拟合；
5.  **默认参数不一定好**：`changepoint_prior_scale`、季节阶数要调；
6.  外生变量必须未来已知；
7.  依赖 Stan，安装有时麻烦；计算在大批量序列上较慢；
8.  项目维护节奏变化，生产使用时关注版本与替代（如 **NeuralProphet**、**statsforecast**、基于 GBDT
    的方案）。

## 何时用

``` mermaid
flowchart TD
    A["有节假日 强季节 趋势变化 业务可解释需求"] --> B["Prophet 很合适"]
    A --> C{"追求最高精度"}
    C -->|"是"| D["与 ETS ARIMA GBDT 一起回测 做组合"]
    A --> E{"超大批量 低延迟"}
    E -->|"是"| F["statsforecast 或 全局 GBDT"]
```

图中：Prophet 最适合"需要可解释、有节假日、数据不规则"的业务；追求精度则与其他模型一起回测、做组合；大批量场景选择更快的工具。结论：把
Prophet 当作**强可解释的候选**，而不是默认赢家，见
[模型选型决策树](1205_ML_Tasks_TimeSeries_Intro_ModelSelection.md)、[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## Reference

  - [Taylor & Letham, Forecasting at Scale (The American
    Statistician, 2018)](https://doi.org/10.1080/00031305.2017.1380080)
  - [Prophet 官方文档](https://facebook.github.io/prophet/)
  - [Triebe et al., NeuralProphet
    (arXiv 2111.15397)](https://arxiv.org/abs/2111.15397)
