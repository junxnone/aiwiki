-----

| Title     | ML Tasks TimeSeries Classical StructuralTS             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T02:52:51Z`                                 |
| Updated @ | `2026-12-04T02:52:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1336) |

-----

# 结构时间序列

**结构时间序列（Structural Time
Series，STS）**把序列看作若干**可解释成分**之和——水平、趋势、季节、周期、回归项、不规则——每个成分用一个简单的**状态方程**描述，再整体放入状态空间并用
Kalman 滤波估计。它是 Harvey（1989）"基本结构模型"的传统，也是 Google 的 **BSTS /
CausalImpact** 的基础。相比 ARIMA 的"黑箱差分"，STS
的参数有直接含义（趋势变化多快、季节漂移多慢），适合**需要解释和分解**的场景。Kalman
滤波本身见 [状态空间与 Kalman
滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)。

## 成分组合

$$ y\_t=\\mu\_t+\\gamma\_t+c\_t+\\boldsymbol\\beta^{\\top}\\mathbf
x\_t+\\varepsilon\_t,\\qquad \\varepsilon\_t\\sim\\mathcal
N(0,\\sigma\_\\varepsilon^2) $$

其中：

  - $\\mu\_t$：**水平/趋势**；$\\gamma\_t$：**季节**；$c\_t$：**周期**（比季节更长且不固定的波动，如商业周期）；
  - $\\boldsymbol\\beta^{\\top}\\mathbf x\_t$：外生回归项（促销、天气）；
  - $\\varepsilon\_t$：不规则（观测噪声）；
  - 各成分的**扰动方差**是要估计的参数，决定该成分"变化得多快"。

<!-- end list -->

``` mermaid
flowchart LR
    Y["观测 y_t"] --> LL["水平 mu"]
    Y --> TR["趋势 斜率 nu"]
    Y --> SE["季节 gamma"]
    Y --> CY["周期 c"]
    Y --> RG["回归项 beta x"]
    Y --> EP["不规则 eps"]
```

图中：观测被拆成六类成分之和。结论：每个成分是独立的状态子模型，可单独设定、检查和外推。

## 常用成分的状态方程

| 成分                           | 状态方程                                                                                                                                                                                                                                                              | 含义                                 |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| **局部水平**（local level）        | $\\mu\_t=\\mu\_{t-1}+\\eta\_t$                                                                                                                                                                                                                                    | 随机游走水平；等价于 ETS(A,N,N)/ARIMA(0,1,1) |
| **局部线性趋势**                   | $\\mu\_t=\\mu\_{t-1}+\\nu\_{t-1}+\\eta\_t,\\ \\ \\nu\_t=\\nu\_{t-1}+\\zeta\_t$                                                                                                                                                                                    | 水平与斜率都随机漫步                         |
| **平滑趋势**（$\\sigma\_\\eta=0$） | 仅斜率随机                                                                                                                                                                                                                                                             | 趋势非常光滑（积分随机游走）                     |
| **虚拟变量季节**                   | $\\gamma\_t=-\\sum\_{j=1}^{m-1}\\gamma\_{t-j}+\\omega\_t$                                                                                                                                                                                                         | 一个周期内季节和约为 0，允许缓慢漂移                |
| **三角（傅里叶）季节**                | 各谐波 $\\begin{pmatrix}\\gamma\_{j,t}\\\\gamma^**{j,t}\\end{pmatrix}=\\begin{pmatrix}\\cos\\lambda\_j&\\sin\\lambda\_j\\-\\sin\\lambda\_j&\\cos\\lambda\_j\\end{pmatrix}\\begin{pmatrix}\\gamma*{j,t-1}\\\\gamma^**{j,t-1}\\end{pmatrix}+\\boldsymbol\\omega*{j,t}$ | 周期长时更省参数，$\\lambda\_j=2\\pi j/m$   |
| **随机周期**                     | 阻尼旋转，$\\rho\\in(0,1)$                                                                                                                                                                                                                                             | 准周期波动                              |
| **自回归**                      | $a\_t=\\phi a\_{t-1}+\\xi\_t$                                                                                                                                                                                                                                     | 短期相关                               |

其中 $\\eta\_t,\\zeta\_t,\\omega\_t,\\xi\_t$ 为各自独立的高斯扰动，方差
$\\sigma\_\\eta^2,\\sigma\_\\zeta^2,\\sigma\_\\omega^2,\\sigma\_\\xi^2$
是参数；方差为 0 表示该成分**确定性**（固定斜率、固定季节形状）。

## 估计与滤波

把各成分堆成状态向量 $\\boldsymbol\\alpha\_t$，得到线性高斯状态空间：

$$ y\_t=\\mathbf Z\_t\\boldsymbol\\alpha\_t+\\varepsilon\_t,\\qquad
\\boldsymbol\\alpha\_{t+1}=\\mathbf T\\boldsymbol\\alpha\_t+\\mathbf
R\\boldsymbol\\eta\_t $$

其中 $\\mathbf Z\_t$ 选取观测成分，$\\mathbf T$ 为转移矩阵，$\\mathbf R$ 为扰动加载矩阵。用
**Kalman 滤波**递推计算预测误差分解的似然，对方差参数做**极大似然**（或贝叶斯 MCMC）；之后：

| 输出                                                | 用途                              |
| ------------------------------------------------- | ------------------------------- |
| **滤波状态** $\\hat{\\boldsymbol\\alpha}\_{t\\mid t}$ | 在线、实时成分估计                       |
| **平滑状态** $\\hat{\\boldsymbol\\alpha}\_{t\\mid n}$ | 利用全样本的最佳成分分解（事后分析）              |
| **预测**                                            | 状态外推，$h$ 步预测分布含不确定性             |
| **缺失值**                                           | 缺失处跳过更新步，自然处理                   |
| **异常值/突变**                                        | 辅助残差（auxiliary residuals）诊断结构突变 |

**初始化**：状态初值未知时用**扩散先验**（diffuse initialization，方差设极大），让数据决定。

## 贝叶斯结构时间序列（BSTS）

BSTS（Scott & Varian, 2014）在 STS 上加两件事：

1.  **贝叶斯估计**：对方差参数和回归系数给先验，用 MCMC 采样得到后验；预测分布自然包含参数不确定性；
2.  **spike-and-slab 变量选择**：回归项的系数给"点质量 +
    宽平坦"先验，后验给出**每个协变量被包含的概率**，适合**大量候选协变量**（如搜索指数）自动选择。

**CausalImpact**（Brodersen et al., 2015）：用对照序列做回归项，在干预前拟合
BSTS，**外推反事实**，干预后实际与反事实之差即**因果效应**及其后验区间。典型应用是评估营销活动、功能上线的影响。其适用前提：对照序列**不受干预影响**、与目标的关系在干预前后稳定。

## 比较

| 方法                            | 解释性          | 灵活性       | 推断           | 典型用途                                                                     |
| ----------------------------- | ------------ | --------- | ------------ | ------------------------------------------------------------------------ |
| ARIMA                         | 低（差分与系数）     | 中         | 频率派          | 通用预测                                                                     |
| ETS                           | 中            | 中（成分固定组合） | 似然、AICc      | 自动预测，见 [ETS 状态空间框架](1335_ML_Tasks_TimeSeries_Classical_ETSStateSpace.md) |
| **STS（UnobservedComponents）** | **高**（成分与方差） | 高（自由组合）   | 极大似然         | 分解、解释、含缺失                                                                |
| **BSTS**                      | 高            | 高         | **贝叶斯、变量选择** | 因果影响、多协变量                                                                |
| Prophet                       | 高            | 中         | MAP/贝叶斯      | 业务快速预测，见 [Prophet 与可加模型](1242_ML_Tasks_TimeSeries_Classical_Prophet.md)  |

STS 与 Prophet 的思路相近（趋势+季节+节假日），区别：STS 的成分是**随时间随机演化**（自适应），Prophet
的趋势/季节通常是**确定性函数**加变点。

## 代码

``` python
import numpy as np
import statsmodels.api as sm

# 局部线性趋势 + 周季节(7) + 年季节(傅里叶，周期 365.25) + 回归项
mod = sm.tsa.UnobservedComponents(
    y, level="local linear trend",
    seasonal=7,
    freq_seasonal=[{"period": 365.25, "harmonics": 3}],
    exog=X,                                           # 外生变量（如促销）
)
res = mod.fit(disp=False, maxiter=200)
print(res.summary())                                   # 各扰动方差估计
res.plot_components(figsize=(10, 9))                  # 平滑后的成分图

fc = res.get_forecast(steps=28, exog=X_future)
pred, ci = fc.predicted_mean, fc.conf_int(alpha=0.2)

# 因果影响（Python：tfcausalimpact / pycausalimpact；R：CausalImpact）
# from causalimpact import CausalImpact
# ci = CausalImpact(data, pre_period=[0, 99], post_period=[100, 119]); print(ci.summary())
```

## 实务建议

1.  想**看懂**序列由什么构成、各成分怎么变化时用 STS；只要点预测精度时先用 ETS/GBDT 对比；
2.  方差参数估计不稳时，固定部分成分为确定性（方差=0），简化模型；
3.  用**平滑成分图 + 辅助残差**检查结构突变与异常值，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
4.  做因果影响分析要先检验**对照序列的有效性**，并检查干预前拟合质量；
5.  缺失多的数据首选状态空间类模型，见
    [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)；
6.  与 ARIMA/ETS 比较并组合，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## Reference

  - [Harvey, Forecasting, Structural Time Series Models and the Kalman
    Filter (Cambridge, 1989)](https://doi.org/10.1017/CBO9781107049994)
  - [Durbin & Koopman, Time Series Analysis by State Space Methods
    (Oxford, 2012)](https://doi.org/10.1093/acprof:oso/9780199641178.001.0001)
  - [Scott & Varian, Predicting the present with Bayesian structural
    time series
    (IJMMNO, 2014)](https://doi.org/10.1504/IJMMNO.2014.059942)
  - [Brodersen et al., Inferring causal impact using Bayesian structural
    time-series models (Annals of Applied
    Statistics, 2015)](https://doi.org/10.1214/14-AOAS788)
  - [statsmodels -
    UnobservedComponents](https://www.statsmodels.org/stable/statespace.html)
