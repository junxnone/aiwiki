-----

| Title     | ML Tasks TimeSeries Classical OrderSelection           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:25:34Z`                                 |
| Updated @ | `2026-12-03T03:25:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1237) |

-----

# 模型定阶 ACF PACF 与信息准则

ARIMA/SARIMA 的阶数 $(p,d,q)(P,D,Q)\_m$ 怎么选？两条路：**图形识别**（看 ACF/PACF）与**信息准则
+
搜索**（AIC、AICc、BIC）。二者配合最稳：图形缩小候选范围，信息准则在候选里挑选，最后用残差检验把关。本文说明各自的原理、适用与陷阱。模型见
[AR MA ARMA 的识别与估计](1235_ML_Tasks_TimeSeries_Classical_ARMA.md)、[SARIMA
与 SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md)。

## 图形识别

先用平稳化步骤确定 $d$ 与 $D$，再在平稳序列上看 ACF/PACF，见
[自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)：

| 现象                           | 提示                |
| ---------------------------- | ----------------- |
| ACF 缓慢线性衰减                   | 需要差分（$d\\ge1$）    |
| ACF 在季节滞后（$m,2m$）缓慢衰减        | 需要季节差分（$D=1$）     |
| PACF 在 $p$ 阶截尾，ACF 拖尾        | AR($p$)           |
| ACF 在 $q$ 阶截尾，PACF 拖尾        | MA($q$)           |
| 季节滞后上 ACF/PACF 有尖峰           | 季节 MA/AR（$Q$、$P$） |
| 差分后 ACF 滞后 1 为显著负值（约 $-0.5$） | 可能**过度差分**        |

局限：样本有限时 ACF/PACF 噪声大；混合 ARMA 两者都拖尾，难以读出阶数；大量序列无法逐一看图。

## 信息准则

信息准则在**拟合优度**与**模型复杂度**之间折中：参数越多，似然越高，但越易过拟合。

$$ \\text{AIC}=-2\\ln\\hat L+2k,\\qquad
\\text{AICc}=\\text{AIC}+\\frac{2k(k+1)}{T-k-1},\\qquad
\\text{BIC}=-2\\ln\\hat L+k\\ln T $$

其中：

  - $\\hat L$：模型的最大似然值；$\\ln\\hat L$ 越大拟合越好；
  - $k$：参数个数（含方差）；$T$：有效样本量；
  - $2k$ 与 $k\\ln T$：对复杂度的惩罚项；
  - AICc：AIC 的**小样本修正**，$T$ 不大（如 $T/k\<40$）时应使用；
  - **值越小越好**。

| 准则       | 惩罚                          | 倾向                  | 说明                  |
| -------- | --------------------------- | ------------------- | ------------------- |
| AIC      | $2k$                        | 偏预测，容许稍复杂           | 渐近等价于留一交叉验证的预测损失    |
| **AICc** | $2k+\\frac{2k(k+1)}{T-k-1}$ | 同 AIC，**小样本更稳**     | **预测任务首选**          |
| BIC      | $k\\ln T$                   | 偏简约；真模型在候选集内时**一致** | $T\>7$ 时惩罚更重，选的模型更小 |
| HQIC     | $2k\\ln\\ln T$              | 介于两者之间              | 较少使用                |

**关键规则**：只有**用同一份数据（相同的响应变量、相同的差分、相同的有效样本）拟合的模型**才能比较 AIC。**不同差分阶数 $d$
的模型 AIC 不可比**——差分改变了数据。所以先用单位根检验定 $d$、$D$，再在固定 $d,D$ 下比较 $p,q,P,Q$，见
[单位根检验 ADF 与 KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)。

## 自动搜索

``` python
import pmdarima as pm
auto = pm.auto_arima(y, start_p=0, max_p=3, start_q=0, max_q=3,
                     seasonal=True, m=12, start_P=0, max_P=2, start_Q=0, max_Q=2,
                     d=None, D=None,                         # None：用单位根检验自动定
                     information_criterion="aicc",
                     stepwise=True, trace=True, error_action="ignore", suppress_warnings=True)
print(auto.order, auto.seasonal_order, auto.aicc())
```

``` python
# 手工网格：固定 d,D，枚举 p,q
import itertools, statsmodels.api as sm
rows = []
for p, q in itertools.product(range(4), range(4)):
    try:
        r = sm.tsa.ARIMA(y, order=(p, 1, q)).fit()
        rows.append((p, q, r.aicc, r.bic))
    except Exception: pass
print(sorted(rows, key=lambda x: x[2])[:5])
```

| 搜索方式                                 | 说明                                                                                        |
| ------------------------------------ | ----------------------------------------------------------------------------------------- |
| 全网格                                  | 彻底但慢（$(p,q,P,Q)$ 的组合）                                                                     |
| **逐步搜索（stepwise，Hyndman-Khandakar）** | 从起点模型出发，邻域逐步增减，**快**，可能陷入局部最优                                                             |
| 并行 / 缩小范围                            | 先图形识别限定范围                                                                                 |
| `statsforecast.AutoARIMA`            | 同算法的快速实现，可批量，见 [statsforecast 与 NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md) |

## 流程：图形 → 准则 → 检验

``` mermaid
flowchart TD
    A["平稳化 确定 d D"] --> B["ACF PACF 缩小 p q P Q 范围"]
    B --> C["候选模型集合 3 到 10 个"]
    C --> D["AICc 比较 取前 2 到 3 名"]
    D --> E["残差诊断 白噪声 方差稳定"]
    E -->|"不通过"| C
    E -->|"通过"| F["样本外回测 与 基线比较"]
```

图中：最后一步强调**样本外回测**——信息准则只衡量样本内的似然，不等于预测好；AIC 最小的模型在回测上不一定最优，见
[滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)、[残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)。

## 使用提醒

1.  **信息准则差值才有意义**：$\\Delta\\text{AIC}\<2$ 视为差不多；$\>10$ 才明显偏好；
2.  **BIC vs AIC**：目标是预测用 AICc；目标是找"真实结构"（样本大）可用 BIC；
3.  **候选范围别过大**：搜索空间越大，**选择偏差**越严重（总能挑到"碰巧好"的模型）；
4.  **季节性模型比较**：保持相同 $m$；
5.  **模型错设是常态**：不存在"真模型"，目标是误差小而稳定；
6.  阻尼、收缩等做法（如
    [指数平滑](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)
    的阻尼趋势）是用偏差换方差，不一定被 AIC 选中；
7.  批量序列场景，对每条序列自动选阶并**汇总看分布**，别只信单条；
8.  对深度/ML 模型，用**验证集损失**而不是信息准则，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)。

## Reference

  - [Akaike, A new look at the statistical model identification (IEEE
    TAC, 1974)](https://doi.org/10.1109/TAC.1974.1100705)
  - [Hyndman & Khandakar, Automatic time series forecasting: the
    forecast package for R
    (JSS, 2008)](https://doi.org/10.18637/jss.v027.i03)
  - [Forecasting: Principles and Practice - Estimation and order
    selection](https://otexts.com/fpp3/arima-estimation.html)
