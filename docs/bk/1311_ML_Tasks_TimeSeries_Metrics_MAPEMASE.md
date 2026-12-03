-----

| Title     | ML Tasks TimeSeries Metrics MAPEMASE                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:14:29Z`                                 |
| Updated @ | `2026-12-03T04:14:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1311) |

-----

# MAPE sMAPE MASE

为了解决 MAE/RMSE 的**尺度依赖**，预测领域发展出一系列**无量纲**指标：基于百分比的
**MAPE、sMAPE**，以及基于缩放的 **MASE、RMSSE**。它们各自有明确的优缺点：MAPE
最直观但在零值附近崩溃且偏向低估；sMAPE 想修补但并不对称；**MASE 是目前被 Hyndman 等推荐的通用指标**。M3/M4/M5
等竞赛也分别采用 sMAPE、OWA、WRMSSE。尺度相关指标见 [MAE MSE RMSE
与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)，竞赛见 [M4 M5
竞赛复盘](1317_ML_Tasks_TimeSeries_Eval_MCompetitions.md)。

## MAPE

$$ \\text{MAPE}=\\frac{100%}{n}\\sum\_{t}\\Bigl\\lvert\\frac{y\_t-\\hat
y\_t}{y\_t}\\Bigr\\rvert $$

其中 $y\_t$ 为真实值，$\\hat y\_t$ 为预测，$n$ 为样本数；每点误差相对于**真实值**归一化再平均。

| 优点                     | 缺点                                                                              |
| ---------------------- | ------------------------------------------------------------------------------- |
| 直观（"平均偏差 8%"）；无量纲，可跨序列 | **$y\_t=0$ 时无定义，接近 0 时爆炸**（间歇、近零序列不可用）                                          |
| 业务人员易懂                 | **不对称**：高估的误差可无限大（预测 200、真值 100 → 100%），低估最多 100%（预测 0）。因此**最小化 MAPE 的预测系统性偏低** |
|                        | 对小值的误差权重大，易被个别小真值主导                                                             |
|                        | 要求数据有**有意义的零点**（温度摄氏度等不适用）                                                      |

## sMAPE

为缓解不对称，M3 竞赛引入**对称** MAPE：

$$ \\text{sMAPE}=\\frac{100%}{n}\\sum\_{t}\\frac{2,\\lvert y\_t-\\hat
y\_t\\rvert}{\\lvert y\_t\\rvert+\\lvert\\hat y\_t\\rvert} $$

其中分母用真实值与预测值绝对值的平均（×2 为习惯写法），值域 $\[0%,200%\]$。

| 优点       | 缺点                                                    |
| -------- | ----------------------------------------------------- |
| 值域有界     | **并不真正对称**：低估的惩罚仍大于高估（相同绝对误差下，预测偏低的 sMAPE 更大）         |
| 减缓爆炸     | $y\_t$ 与 $\\hat y\_t$ 同为 0 时 0/0 无定义；两者之一为 0 时恒为 200% |
| M3/M4 常用 | 缺乏理论基础，Hyndman 建议**不要使用**                             |

## MASE：平均绝对缩放误差

Hyndman & Koehler（2006）提出：用**训练集上朴素预测的 MAE**缩放：

$$ \\text{MASE}=\\frac{\\dfrac1h\\sum\_{j=1}^{h}\\lvert y\_{T+j}-\\hat
y\_{T+j}\\rvert}{\\dfrac{1}{T-m}\\sum\_{t=m+1}^{T}\\lvert
y\_t-y\_{t-m}\\rvert} $$

其中：

  - $h$：测试集（预测步数）；分子是测试集上预测的 MAE；
  - 分母：**训练集内**朴素预测（$m=1$ 为普通朴素，$m$ 为季节周期时是**季节朴素**）的平均绝对一步误差；
  - $T$：训练集长度；$m$：季节周期（无季节取 1）；
  - **解释**：MASE $\<1$ 表示优于（样本内）朴素预测；$=1$ 相当于朴素；$\>1$ 更差。

| 优点                  | 缺点                                |
| ------------------- | --------------------------------- |
| **无量纲、尺度无关**，可跨序列平均 | 分母为 0（训练集常数序列）时无定义                |
| 不受零值影响，**适用间歇需求**   | 相对**样本内**朴素，不是样本外基线               |
| 对称（线性惩罚），无偏好低估      | 序列间"朴素难度"不同会影响汇总（难预测序列分母大，MASE 小） |
| 解释清晰                |                                   |
| 有季节版本               |                                   |

## RMSSE 与 WRMSSE

M5 采用基于 **MSE** 的版本：

$$
\\text{RMSSE}=\\sqrt{\\frac{\\dfrac1h\\sum\_{j=1}^{h}\\bigl(y\_{T+j}-\\hat
y\_{T+j}\\bigr)^2}{\\dfrac{1}{T-1}\\sum\_{t=2}^{T}\\bigl(y\_t-y\_{t-1}\\bigr)^2}}
$$

其中分子为测试集 MSE，分母为训练集一步朴素的 MSE。**WRMSSE** 对各序列/层级的 RMSSE
按**销售额占比**加权求和，使业务重要序列权重更大，见 [M3 M4 M5
预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)。

## 其他相关指标

| 指标                     | 定义/说明                                                                                                                                                |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **WAPE / wMAPE**       | $\\sum\\lvert e\\rvert/\\sum\\lvert y\\rvert$，总量加权，业务常用，对大序列加权                                                                                       |
| **OWA**（M4）            | $\\tfrac12\\bigl(\\tfrac{\\text{sMAPE}}{\\text{sMAPE}*{\\text{Naive2}}}+\\tfrac{\\text{MASE}}{\\text{MASE}*{\\text{Naive2}}}\\bigr)$：对 Naive2 相对化后平均 |
| **RelMAE / RelRMSE**   | 对某基准模型的比值（几何平均汇总）                                                                                                                                    |
| **MPE / ME（偏差）**       | 带符号平均，检测系统性高估/低估                                                                                                                                     |
| **MAAPE**              | 平均反正切绝对百分比误差，解决零值问题：$\\arctan(\\lvert e/y\\rvert)$                                                                                                   |
| **log accuracy ratio** | $\\ln(\\hat y/y)$，对称的乘性误差，要求 $y,\\hat y\>0$                                                                                                          |

## 指标选择速查

``` mermaid
flowchart TD
    A["需要跨序列比较"] --> B{"数据含零 或 近零"}
    B -- "是" --> C["MASE RMSSE WAPE 不要用 MAPE"]
    B -- "否" --> D{"业务需要百分比"}
    D -- "是" --> E["WAPE 优先 MAPE 需注意低估偏好"]
    D -- "否" --> F["MASE 通用 首选"]
    A --> G["竞赛 对标"]
    G --> H["M4 sMAPE MASE OWA  M5 WRMSSE"]
```

图中：按"是否含零、业务是否需要百分比"决定指标。结论：**含零/间歇 → MASE/RMSSE/WAPE；一般情形 → MASE
为首选；MAPE 只在数据远离零且业务要求时使用。**

## 代码

``` python
import numpy as np

def mape(y, p):
    mask = y != 0
    return 100 * np.mean(np.abs((y[mask] - p[mask]) / y[mask]))

def smape(y, p):
    denom = (np.abs(y) + np.abs(p)) / 2
    mask = denom != 0
    return 100 * np.mean(np.abs(y[mask] - p[mask]) / denom[mask])

def mase(y, p, y_train, m=1):
    scale = np.mean(np.abs(y_train[m:] - y_train[:-m]))
    return np.mean(np.abs(y - p)) / scale

def rmsse(y, p, y_train):
    scale = np.mean(np.diff(y_train) ** 2)
    return np.sqrt(np.mean((y - p) ** 2) / scale)

def wape(y, p): return np.abs(y - p).sum() / np.abs(y).sum()

# MAPE 的低估偏好示例：真值 100，预测 50 → MAPE=50%；预测 150 → MAPE=50%；
# 但真值 100，预测 0 → 100%，预测 200 → 100%，预测 300 → 200%（高估无上界）
```

## 实务建议

1.  **默认用 MASE**（季节数据用季节 MASE），同时报告 WAPE（业务可读）与偏差；
2.  间歇/含零数据**避免 MAPE/sMAPE**，见 [间歇需求 Croston 与
    TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)；
3.  汇总多序列时，说明是**算术平均**还是**几何平均**（对相对指标常用几何平均）；
4.  在多个回测起点与步长上报告，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
5.  概率预测请用分位数/CRPS，见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；
6.  与业务指标（缺货率、库存成本）联动，见
    [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)。

## Reference

  - [Hyndman & Koehler, Another look at measures of forecast accuracy
    (IJF, 2006)](https://doi.org/10.1016/j.ijforecast.2006.03.001)
  - [Makridakis, Spiliotis, Assimakopoulos, The M4 Competition: 100,000
    time series and 61 forecasting methods
    (IJF, 2020)](https://doi.org/10.1016/j.ijforecast.2019.04.014)
  - [Makridakis et al., M5 accuracy competition: Results, findings, and
    conclusions
    (IJF, 2022)](https://doi.org/10.1016/j.ijforecast.2021.11.013)
  - [Kim & Kim, A new metric of absolute percentage error for
    intermittent demand forecasts
    (IJF, 2016)](https://doi.org/10.1016/j.ijforecast.2015.12.003)
