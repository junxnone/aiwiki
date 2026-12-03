-----

| Title     | ML Tasks TimeSeries ML Features                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:34:24Z`                                 |
| Updated @ | `2026-12-03T03:34:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1253) |

-----

# 滞后 滚动 日历与傅里叶特征

GBDT、线性模型等**不理解时间顺序**，只会看到一行行表格特征。要让它们预测时间序列，必须把时间结构**显式编码为特征**：过去的值（滞后）、过去的统计（滚动）、时间本身（日历）、周期（傅里叶）。**特征工程**在表格式时序预测里往往比换模型更重要——M5
竞赛的冠军方案几乎都是靠特征取胜。多步策略见
[滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)，GBDT
见 [GBDT 预测](0658_ML_Tasks_TimeSeries_ML_GBDT.md)。

## 特征类别总览

``` mermaid
flowchart LR
    Y["原始序列 y"] --> L["滞后特征 lag"]
    Y --> R["滚动统计 rolling"]
    Y --> E["差分与比率 diff ratio"]
    T["时间戳"] --> C["日历特征"]
    T --> F["傅里叶特征"]
    X["外生变量"] --> XF["价格 促销 天气 等"]
    L --> M["特征矩阵"]
    R --> M
    E --> M
    C --> M
    F --> M
    XF --> M
```

图中：四类来源汇入特征矩阵。结论：**目标自身的历史**、**时间属性**与**外生变量**三类信息缺一不可，其中前者必须严格防止前视。

## 滞后特征

滞后 $k$ 步的值 $y\_{t-k}$ 作为特征。

| 选择             | 说明                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------ |
| 近期滞后           | $1,2,3,\\dots$ 捕捉短期自相关（用 PACF 辅助，见 [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)）           |
| 季节滞后           | 周期 $m$ 的整数倍：日数据 $7,14,21,28$；小时数据 $24,168$                                                       |
| 年同期滞后          | $365$ 或 $52$ 周，对节假日有帮助                                                                           |
| **滞后不得小于预测步长** | 直接策略预测 $h$ 步时，只能用 $\\ge h$ 的滞后，否则**泄漏**（见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)） |

## 滚动统计特征

对窗口 $w$ 计算统计量，并**整体滞后**一步以避免包含当前值：

$$ \\text{roll\_mean}*w(t)=\\frac1w\\sum*{i=1}^{w}y\_{t-i},\\qquad
\\text{roll\_std}*w(t)=\\sqrt{\\frac1{w-1}\\sum*{i=1}^{w}\\bigl(y\_{t-i}-\\text{roll\_mean}\_w(t)\\bigr)^2}
$$

其中：

  - $w$：窗口宽度（如 $7,14,28$）；
  - 求和从 $i=1$ 开始，意味着**不含时刻 $t$ 自身**，这是防泄漏的关键；
  - 同理可构造滚动最大/最小/分位数、指数加权均值（EWM）、最近非零间隔、扩展均值（expanding）。

| 统计量       | 作用                                                                        |
| --------- | ------------------------------------------------------------------------- |
| 均值、中位数    | 水平                                                                        |
| 标准差、变异系数  | 波动，正态化                                                                    |
| 最大/最小、分位数 | 极端水平                                                                      |
| 滚动斜率      | 趋势方向                                                                      |
| 与同期历史的比率  | 当前相对季节基准                                                                  |
| 缺失/零的比例   | 间歇性，见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md) |

## 日历特征

| 特征         | 说明                         |
| ---------- | -------------------------- |
| 年、月、日、周数   | 低周期与趋势                     |
| 星期几、是否周末   | 周模式                        |
| 小时、分钟      | 日内模式                       |
| 月初/月末、季度末  | 财务周期                       |
| **节假日/调休** | 重要，含节前节后的**窗口特征**（距离节日的天数） |
| 促销、事件      | 外生变量                       |
| 时间索引（单调递增） | 趋势，但树模型**不能外推**，慎用         |

日历效应的更多细节见 [节假日 日历效应与特殊事件](1226_ML_Tasks_TimeSeries_Data_Calendar.md)。

**循环特征的编码**：小时 23 与 0 相邻，但数值上相距最远。用正弦/余弦：

$$ \\sin\!\\Bigl(\\frac{2\\pi,h}{24}\\Bigr),\\qquad
\\cos\!\\Bigl(\\frac{2\\pi,h}{24}\\Bigr) $$

其中 $h$ 是小时（0\~23），周期
24；两个分量联合表示在圆周上的位置，首尾相邻。树模型对离散编码也能工作，线性/神经模型则更依赖这种连续编码。

## 傅里叶特征

用若干个正弦/余弦项表示**长周期或多重季节**，比对每个位置用一个哑变量更省参数：

$$ \\sum\_{k=1}^{K}\\Bigl\[a\_k\\sin\!\\Bigl(\\frac{2\\pi
k,t}{m}\\Bigr)+b\_k\\cos\!\\Bigl(\\frac{2\\pi k,t}{m}\\Bigr)\\Bigr\] $$

其中：

  - $m$：季节周期（如年季节日数据 $m=365.25$，周季节 $m=7$）；
  - $K$：傅里叶项阶数，$K$ 越大曲线越灵活（也越容易过拟合）；$K\\le m/2$；
  - 每个周期用 $2K$ 个特征，多重季节则叠加多个周期，见 [STL
    季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)、[多重季节
    TBATS](1241_ML_Tasks_TimeSeries_Classical_TBATS.md)；
  - 在线性回归/动态回归里即"傅里叶项 + ARIMA 误差"，见
    [Prophet](1242_ML_Tasks_TimeSeries_Classical_Prophet.md)（Prophet
    的季节项即傅里叶级数）。

## 外生与静态特征

| 类型       | 举例                  | 注意                                                               |
| -------- | ------------------- | ---------------------------------------------------------------- |
| **未来已知** | 日历、节假日、计划促销、价格计划    | 预测时可提供                                                           |
| **未来未知** | 天气（需用预报）、竞品价格、传感器实测 | 只能用历史或预报，勿用实际未来值                                                 |
| **静态**   | 商品类别、门店、地区          | 类别特征编码（目标编码需防泄漏）                                                 |
| 层级标识     | 所属品类、区域             | 配合全局模型，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md) |

## 代码

``` python
import numpy as np
import pandas as pd

df = df.sort_values(["unique_id", "ds"])
g = df.groupby("unique_id")["y"]

# 滞后（按序列分组，避免跨序列泄漏）
for k in [1, 7, 14, 28]:
    df[f"lag_{k}"] = g.shift(k)

# 滚动特征：先 shift(1) 再滚动，排除当前值
for w in [7, 28]:
    df[f"rmean_{w}"] = g.transform(lambda s: s.shift(1).rolling(w).mean())
    df[f"rstd_{w}"]  = g.transform(lambda s: s.shift(1).rolling(w).std())

# 日历
df["dow"] = df["ds"].dt.dayofweek
df["month"] = df["ds"].dt.month
df["is_weekend"] = (df["dow"] >= 5).astype(int)
df["hour_sin"] = np.sin(2 * np.pi * df["ds"].dt.hour / 24)
df["hour_cos"] = np.cos(2 * np.pi * df["ds"].dt.hour / 24)

# 傅里叶（年周期，K=3）
t = (df["ds"] - df["ds"].min()).dt.days.values
for k in range(1, 4):
    df[f"sin_y{k}"] = np.sin(2 * np.pi * k * t / 365.25)
    df[f"cos_y{k}"] = np.cos(2 * np.pi * k * t / 365.25)

# 或用 mlforecast 自动生成并保证防泄漏
# from mlforecast import MLForecast
# from mlforecast.lag_transforms import RollingMean, ExpandingMean
# fcst = MLForecast(models=[model], freq="D", lags=[1, 7, 28],
#     lag_transforms={1: [RollingMean(7)], 7: [RollingMean(28)]}, date_features=["dayofweek", "month"])
```

## 防泄漏检查清单

1.  **所有历史派生特征都必须 `shift` 后再计算**，窗口不能包含当前及未来；
2.  对测试期的特征只能用训练期之前或预测起点之前的信息；
3.  目标编码、标准化等**统计量只在训练集上拟合**，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
4.  递归预测时，滞后/滚动特征要用预测值重新计算；
5.  先画特征重要性与排列重要性，**过于强大的单个特征**往往是泄漏的信号；
6.  时序划分验证，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)。

## 选特征的建议

  - 从一小组：滞后（含季节滞后）、少量滚动均值/标准差、日历、节假日开始；
  - 通过**时序回测**增删特征，别只看随机划分的验证分数，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
  - 树模型对冗余特征较鲁棒，线性模型要注意共线；
  - 特征过多会拖慢训练与在线推理，保持线上线下特征一致（特征平台/共用代码）；
  - 深度模型通常直接学习这些模式，特征工程收益较小，但**日历与外生协变量**仍然有价值，见
    [深度学习预测方法](0606_ML_Tasks_TimeSeries_Deep.md)。

## Reference

  - [Forecasting: Principles and Practice - Useful
    predictors](https://otexts.com/fpp3/useful-predictors.html)
  - [Nixtla mlforecast - Features and lag
    transforms](https://nixtlaverse.nixtla.io/mlforecast/)
  - [Makridakis et al., M5 accuracy competition: Results, findings and
    conclusions
    (IJF, 2022)](https://doi.org/10.1016/j.ijforecast.2021.11.013)
