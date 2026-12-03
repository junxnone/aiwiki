-----

| Title     | ML Tasks TimeSeries Data Calendar                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:18:54Z`                                 |
| Updated @ | `2026-12-03T03:18:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1226) |

-----

# 节假日与日历特征

时间序列的很多规律来自**日历**：一天中的小时、星期几、月份、节假日、发薪日、学期。把日历信息显式地变成特征，往往是
GBDT/深度模型提升最明显、成本最低的一步；统计模型则通过**季节项、回归项（假日哑变量）**处理它们。关键难点是**节假日不规则**——春节、复活节、斋月在公历中每年日期不同。协变量背景见
[单变量 多变量 与协变量](1198_ML_Tasks_TimeSeries_Intro_Variates.md)。

## 基础日历特征

| 特征             | 取值     | 捕捉的规律           | 编码建议          |
| -------------- | ------ | --------------- | ------------- |
| 小时             | 0\~23  | 日内模式            | 周期编码或类别       |
| 星期             | 0\~6   | 周内模式（工作日 vs 周末） | 类别（树模型）/ 周期编码 |
| 月、季度           | 1\~12  | 年内季节            | 周期编码          |
| 一年中的第几天/周      | 1\~366 | 年周期             | 周期编码          |
| 月内第几天 / 是否月初月末 | 1\~31  | 发薪、结账周期         | 数值 + 标志       |
| 是否周末 / 工作日     | 0/1    | 工作模式            | 标志            |
| 学期/寒暑假         | 标志     | 教育相关            | 区间标志          |

**周期特征的编码**：小时 23 和 0 在时间上相邻，但数值差很大。用正弦-余弦把周期变量映射到圆上：

$$ x\_{\\sin}=\\sin\!\\left(\\frac{2\\pi,t}{P}\\right),\\qquad
x\_{\\cos}=\\cos\!\\left(\\frac{2\\pi,t}{P}\\right) $$

其中：

  - $t$：周期内的位置（如小时 0\~23）；$P$：周期长度（24 小时、7 天、12 月、365.25 天）；
  - 两个分量共同确定圆上的唯一位置，使 23 点与 0 点距离很近；
  - 加上更高阶谐波 $k=2,3,\\dots$（$\\sin(2\\pi kt/P)$）可刻画更复杂的周期形状，这就是**傅里叶项**，见
    [滞后 滚动 日历 傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)。

树模型（GBDT）可以直接用整数的小时、星期，因为树能学任意切分；**线性模型和神经网络**更适合周期编码或类别嵌入。

``` python
import numpy as np, pandas as pd
idx = df.index
df["hour"] = idx.hour; df["dow"] = idx.dayofweek; df["month"] = idx.month
df["is_weekend"] = (idx.dayofweek >= 5).astype(int)
for k in (1, 2, 3):                                           # 24 小时周期的 3 阶傅里叶项
    df[f"h_sin{k}"] = np.sin(2*np.pi*k*idx.hour/24); df[f"h_cos{k}"] = np.cos(2*np.pi*k*idx.hour/24)
df["doy_sin"] = np.sin(2*np.pi*idx.dayofyear/365.25)
```

## 节假日的处理

节假日有三类特点：**固定公历日期**（元旦、国庆）、**按农历**（春节、中秋）、**浮动**（复活节、感恩节）。还有调休（中国"周末补班"）。

| 要点       | 做法                                                                                    |
| -------- | ------------------------------------------------------------------------------------- |
| 获取节假日表   | Python `holidays` 包、`chinese_calendar`（中国含调休）、`workalendar`；Prophet 内置国家节假日；业务自己维护的日历 |
| 假日标志     | 当天是否法定假日 / 是否调休补班                                                                     |
| **假日窗口** | 前后 $k$ 天的标志（节前购物潮、节后恢复）；"距下一个/上一个节假日的天数"                                              |
| 假日类型     | 各类假日效应不同，不要合并为一个标志                                                                    |
| 假期长度     | 长假的第 $n$ 天的位置特征                                                                       |
| 特殊事件     | 促销日（618、双 11、黑五）、体育赛事、天气异常                                                            |

``` python
# pip install holidays chinese_calendar
import holidays
cn = holidays.country_holidays("CN", years=range(2020, 2027))
hol = pd.to_datetime(sorted(cn.keys()))
df["is_holiday"] = df.index.normalize().isin(hol).astype(int)

import chinese_calendar as cc
df["is_workday"] = [cc.is_workday(d.date()) for d in df.index]           # 含调休

# 距下一个节假日的天数（向量化）
d = df.index.normalize().values
pos = np.searchsorted(hol.values, d)
nxt = np.where(pos < len(hol), hol.values[np.minimum(pos, len(hol)-1)], np.datetime64("NaT"))
df["days_to_next_holiday"] = (nxt - d).astype("timedelta64[D]").astype(float)
```

### 在统计模型里的处理

| 模型          | 方式                                                                                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ARIMA / ETS | 作为外生回归项（ARIMAX）；季节性用 SARIMA 或傅里叶项，见 [SARIMA 与 SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md)                                                    |
| **Prophet** | `add_country_holidays` 或自定义 `holidays` DataFrame，指定前后窗口（`lower_window`/`upper_window`），见 [Prophet 与可加模型](1242_ML_Tasks_TimeSeries_Classical_Prophet.md) |
| TBATS       | 多重季节，但不直接处理不规则节假日，见 [TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md)                                                                           |
| 深度模型（TFT 等） | 日历特征作为**未来已知协变量**输入，见 [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)                                                                                       |

## 未来已知：日历特征的优势

日历特征在预测起点就能**精确知道未来每一步的取值**（明年的春节日期是已知的），因此是最安全的未来协变量：

``` mermaid
flowchart LR
    C["日历 节假日表"] -->|"未来取值确定"| F["未来已知协变量"]
    W["气象预报"] -->|"未来取值有误差"| G["未来预报协变量"]
    H["历史观测"] -->|"未来不可得"| P["过去协变量"]
```

图中：三类协变量的"未来可得性"不同，日历最可靠，预报有误差，历史观测在未来不存在。结论：优先利用日历这类**确定的**未来信息；用到预报值时，训练时要用"当时的预报"，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 实用建议

1.  **时区与"一天"的边界**：日历特征要在业务所在时区计算，夏令时见 [重采样
    对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)；
2.  **多地区业务**：每个地区使用各自的节假日（用静态协变量标识地区）；
3.  **调休与桥接**：中国的补班日行为接近工作日，不要只看星期；
4.  **节假日窗口**：从数据里看节假日前后几天的偏离，再确定窗口宽度，不凭空设定；
5.  **节假日样本少**：一年只有一次春节，估计其效应不稳——可以让同类假日共享，或使用带先验的模型（Prophet 对假日效应有先验）；
6.  **移动假日的位置**：用"相对节日第几天"，而不是公历日期；
7.  **未来年份的日历**要提前获取，否则预测期的特征缺失；
8.  验证：画"假日 vs 非假日"的均值对比、残差按假日分组，检查是否仍有结构，见
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)。

## 季节性不止日历

日历特征描述**外生规律**。系统自身也有**周期**（设备维护周期、业务月结）；这些可以用傅里叶项或季节差分处理，周期长度可由
[功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md) 估计。

## Reference

  - [Prophet - Holidays and special
    events](https://facebook.github.io/prophet/docs/seasonality,_holiday_effects,_and_regressors.html)
  - [python-holidays](https://github.com/vacanza/python-holidays)
  - [Forecasting: Principles and Practice - Useful predictors (calendar,
    Fourier terms)](https://otexts.com/fpp3/useful-predictors.html)
