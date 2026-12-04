-----

| Title     | ML Tasks TimeSeries Math SerialCorrelationTests        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T02:52:36Z`                                 |
| Updated @ | `2026-12-04T02:52:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1333) |

-----

# 序列相关与异方差检验

建模后要检验**残差是否干净**：是否还有**序列相关**（残差之间相关，说明均值结构没抓住）、**异方差**（残差方差随时间/水平变化，说明方差结构没抓住）、是否**正态**。[Ljung-Box
白噪声检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md)
是综合性的白噪声检验；本文介绍**针对性更强**的检验：Durbin-Watson、Breusch-Godfrey、McLeod-Li、ARCH-LM、Breusch-Pagan/White、Jarque-Bera
与 BDS，并给出何时用哪个、结果怎么处理。

## 检验地图

``` mermaid
flowchart TD
    R["模型残差 e_t"] --> A["均值结构 序列相关吗"]
    R --> B["方差结构 异方差吗"]
    R --> C["分布 正态吗"]
    R --> D["非线性 依赖吗"]
    A --> A1["Ljung-Box Box-Pierce"]
    A --> A2["Durbin-Watson 一阶"]
    A --> A3["Breusch-Godfrey 高阶 含回归元"]
    B --> B1["ARCH-LM 条件异方差"]
    B --> B2["McLeod-Li 平方残差自相关"]
    B --> B3["Breusch-Pagan White 与回归元相关的异方差"]
    C --> C1["Jarque-Bera Shapiro-Wilk"]
    D --> D1["BDS 检验"]
```

图中：四类问题对应不同检验。结论：**先看序列相关，再看异方差，最后看分布**，因为序列相关会让后两者的检验失真。

## 序列相关检验

### Durbin-Watson（DW）

检验残差**一阶**自相关：

$$
\\text{DW}=\\frac{\\sum\_{t=2}^{n}\\bigl(e\_t-e\_{t-1}\\bigr)^2}{\\sum\_{t=1}^{n}e\_t^{2}}\\
\\approx\\ 2\\bigl(1-\\hat\\rho\_1\\bigr) $$

其中 $e\_t$ 为残差，$\\hat\\rho\_1$ 为一阶样本自相关。**DW≈2 无自相关；\<2 正自相关；\>2
负自相关**。局限：仅一阶；回归元含**滞后因变量**时失效（偏向 2）；需查临界值表（含不确定区间）。

### Breusch-Godfrey（BG）

LM 检验，检验到**任意阶**自相关，且**允许含滞后因变量**。对辅助回归 $e\_t$ 对原回归元与
$e\_{t-1},\\dots,e\_{t-p}$ 回归，得 $R^2$：

$$ \\text{LM}=n,R^{2}\\ \\xrightarrow{d}\\ \\chi^{2}(p) $$

其中 $n$ 为样本数，$R^2$ 为辅助回归的决定系数，$p$ 为检验的滞后阶数。原假设：无 $p$ 阶以内的自相关。

### Box-Pierce 与 Ljung-Box

$$ Q\_{\\text{BP}}=n\\sum\_{k=1}^{m}\\hat\\rho\_k^{2},\\qquad
Q\_{\\text{LB}}=n(n+2)\\sum\_{k=1}^{m}\\frac{\\hat\\rho\_k^{2}}{n-k} $$

其中 $\\hat\\rho\_k$ 为残差滞后 $k$ 自相关，$m$ 为检验阶数；LB 对小样本更准。自由度要**减去已估计的 ARMA
参数个数**（$m-p-q$）。详见 [Ljung-Box
白噪声检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md)。

| 检验                     | 检验阶    | 能含滞后因变量  | 用途            |
| ---------------------- | ------ | -------- | ------------- |
| Durbin-Watson          | 1      | 否        | 经典回归          |
| Breusch-Godfrey        | 任意 $p$ | **是**    | 回归/SARIMAX 残差 |
| Box-Pierce / Ljung-Box | 任意 $m$ | 是（调整自由度） | ARMA 残差、通用    |
| Runs 游程检验              | 符号     | —        | 非参数，检验符号随机性   |

## 异方差检验

### ARCH-LM（Engle）

对残差平方做自回归，检验条件异方差：

$$
e\_t^{2}=\\alpha\_0+\\alpha\_1e\_{t-1}^{2}+\\dots+\\alpha\_qe\_{t-q}^{2}+u\_t,\\qquad
\\text{LM}=n,R^{2}\\sim\\chi^{2}(q) $$

其中 $q$ 为检验阶；原假设 $\\alpha\_1=\\dots=\\alpha\_q=0$（无 ARCH
效应）。显著意味着**波动聚集**，应建 GARCH，见 [ARCH 与 GARCH
波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)，或预测区间随条件方差变化。

### McLeod-Li

对**平方残差**做 Ljung-Box 检验：$e\_t^2$ 的自相关显著则存在非线性依赖/ARCH。与 ARCH-LM 近似，常同时看。

### Breusch-Pagan 与 White

检验方差是否**依赖于回归元或预测值**（横截面/回归场景）：

$$ e\_t^{2}=\\delta\_0+\\boldsymbol\\delta^{\\top}\\mathbf
z\_t+u\_t,\\qquad \\text{LM}=n,R^{2}\\sim\\chi^{2}(\\dim\\mathbf z) $$

其中 $\\mathbf z\_t$ 为解释方差的变量（BP 取原回归元，White
取其平方与交叉项，不需指定形式）。时序里"方差随水平增大"（乘性季节）就是这种异方差，应对序列取对数或
Box-Cox，见 [差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)。

## 正态性与非线性

| 检验              | 统计量                                                                       | 说明                                                |
| --------------- | ------------------------------------------------------------------------- | ------------------------------------------------- |
| **Jarque-Bera** | $\\text{JB}=\\frac n6\\bigl(S^2+\\frac{(K-3)^2}{4}\\bigr)\\sim\\chi^2(2)$ | $S$ 为偏度，$K$ 为峰度；检验残差正态；厚尾时拒绝                      |
| Shapiro-Wilk    | 次序统计量                                                                     | 小样本更有效                                            |
| Q-Q 图           | 图形                                                                        | 看尾部偏离                                             |
| **BDS**         | 相关积分                                                                      | 检验残差是否 i.i.d.，对**非线性依赖**敏感（线性模型滤除后的残差仍显著 → 存在非线性） |

正态性检验对预测区间重要：厚尾残差使高斯区间覆盖不足，需分位数/共形校准，见
[共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)。

## 检验后怎么办

| 发现         | 含义     | 处理                                                                                   |
| ---------- | ------ | ------------------------------------------------------------------------------------ |
| 序列相关显著     | 均值结构不足 | 增加 AR/MA 阶、季节项、协变量，见 [AR MA ARMA 的识别与估计](1235_ML_Tasks_TimeSeries_Classical_ARMA.md) |
| 仅高阶/季节滞后相关 | 季节没建好  | 加季节项或傅里叶项，见 [SARIMA 与 SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md)         |
| ARCH 效应    | 波动聚集   | GARCH，或把区间宽度随条件方差变                                                                   |
| 方差随水平变化    | 乘性结构   | 对数/Box-Cox 变换                                                                        |
| 非正态/厚尾     | 区间不可靠  | t 分布、分位数方法、共形                                                                        |
| BDS 显著     | 非线性    | 门限/区制模型、机器学习模型                                                                       |
| 不得已保留相关    | —      | 用 HAC 标准误做推断，见 [遍历性与单条序列估计](1332_ML_Tasks_TimeSeries_Math_Ergodicity.md)             |

## 代码

``` python
import numpy as np
from statsmodels.stats.stattools import durbin_watson, jarque_bera
from statsmodels.stats.diagnostic import (acorr_ljungbox, acorr_breusch_godfrey, het_arch,
                                          het_breuschpagan, het_white)
from statsmodels.tsa.stattools import bds

e = res.resid                                             # 拟合模型的残差

print("DW:", durbin_watson(e))
print(acorr_ljungbox(e, lags=[10, 20], return_df=True))
# Breusch-Godfrey 需要 OLS 结果对象： acorr_breusch_godfrey(ols_res, nlags=12)
print("ARCH-LM:", het_arch(e, nlags=10)[:2])               # LM 统计量与 p 值
print("McLeod-Li:", acorr_ljungbox(e ** 2, lags=[10], return_df=True))
print("JB:", jarque_bera(e)[:2])
print("BDS:", bds(e, max_dim=3))
# 回归场景：het_breuschpagan(e, exog) / het_white(e, exog)
```

## 实务建议

1.  诊断顺序：**图（ACF/残差/Q-Q）→ 序列相关 → ARCH → 正态**；
2.  检验的**滞后阶**取 $\\min(10,n/5)$ 或季节周期的 2 倍；
3.  多重检验会有偶然显著，结合图判断，不要机械地追求全部不显著；
4.  样本很大时检验"过于灵敏"，微小偏离也显著，看**效应大小**（如 ACF 值）；
5.  诊断不过关的模型，区间不可信，要么改模型，要么校准区间；
6.  把残差诊断放进自动化流水线，见
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)。

## Reference

  - [Durbin & Watson, Testing for Serial Correlation in Least Squares
    Regression
    (Biometrika, 1950)](https://doi.org/10.1093/biomet/37.3-4.409)
  - [Breusch, Testing for Autocorrelation in Dynamic Linear Models
    (Australian Economic
    Papers, 1978)](https://doi.org/10.1111/j.1467-8454.1978.tb00635.x)
  - [Engle, Autoregressive Conditional Heteroscedasticity
    (Econometrica, 1982)](https://doi.org/10.2307/1912773)
  - [Brock, Dechert, Scheinkman, LeBaron, A test for independence based
    on the correlation dimension (Econometric
    Reviews, 1996)](https://doi.org/10.1080/07474939608800353)
  - [statsmodels - Regression
    diagnostics](https://www.statsmodels.org/stable/diagnostic.html)
