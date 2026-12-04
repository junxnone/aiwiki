-----

| Title     | ML Tasks TimeSeries Classical VAR                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:26:12Z`                                 |
| Updated @ | `2026-12-04T03:50:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1244) |

-----

# VAR 向量自回归

前面的模型大多处理**单条**序列。当多个变量**相互影响**（销量与价格、GDP
与利率、多个传感器），就需要**多变量**模型。**VAR**（Vector
AutoRegression，Sims
1980）是最基础的多变量时间序列模型：**每个变量都对所有变量的过去值做回归**。它简单、灵活，既能预测，也能分析变量之间的**动态影响**（格兰杰因果、脉冲响应、方差分解）。变量有长期均衡关系时，进一步用
[协整与 VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)。

> **延伸阅读**：脉冲响应函数、识别问题与预测误差方差分解，见 [VAR
> 脉冲响应与方差分解](1340_ML_Tasks_TimeSeries_Classical_VARImpulseResponse.md)。

## 模型

$K$ 个变量的 VAR($p$)：

$$ \\mathbf y\_t=\\mathbf c+\\mathbf A\_1\\mathbf
y\_{t-1}+\\cdots+\\mathbf A\_p\\mathbf
y\_{t-p}+\\boldsymbol\\varepsilon\_t,\\qquad
\\boldsymbol\\varepsilon\_t\\sim WN(\\mathbf 0,\\boldsymbol\\Sigma) $$

其中：

  - $\\mathbf y\_t\\in\\mathbb R^{K}$：$t$ 时刻的 $K$ 个变量；$\\mathbf c$：常数向量；
  - $\\mathbf A\_i\\in\\mathbb R^{K\\times K}$：第 $i$ 阶系数矩阵，其元素
    $(A\_i)\_{jk}$ 表示"变量 $k$ 的第 $i$ 期滞后对变量 $j$ 的影响"；
  - $p$：滞后阶数；$\\boldsymbol\\varepsilon\_t$：白噪声向量，协方差
    $\\boldsymbol\\Sigma$（允许变量同期相关）。

以二元 VAR(1) 为例（变量 $x,y$）：

$$
\\begin{pmatrix}x\_t\\y\_t\\end{pmatrix}=\\begin{pmatrix}c\_1\\c\_2\\end{pmatrix}+\\begin{pmatrix}a\_{11}\&a\_{12}\\a\_{21}\&a\_{22}\\end{pmatrix}\\begin{pmatrix}x\_{t-1}\\y\_{t-1}\\end{pmatrix}+\\begin{pmatrix}\\varepsilon\_{1t}\\\\varepsilon\_{2t}\\end{pmatrix}
$$

其中 $a\_{12}$ 表示 $y$ 的滞后对 $x$ 的影响，$a\_{21}$ 表示 $x$ 的滞后对 $y$ 的影响；若
$a\_{12}=0$，则 $y$ 不"领先"$x$。

**估计**：由于每个方程右边**相同**，VAR 可以\*\*逐个方程用最小二乘（OLS）\*\*估计，简单高效。参数个数
$K^2p+K$，**随变量数二次增长**——高维时易过拟合。

## 建模流程

``` mermaid
flowchart TD
    A["多个序列"] --> B["平稳性 逐个检验 ADF KPSS"]
    B --> C{"都平稳?"}
    C -->|"是"| D["VAR 在水平上"]
    C -->|"都有单位根"| E{"存在协整?"}
    E -->|"是"| F["VECM 见 协整"]
    E -->|"否"| G["差分后做 VAR"]
    D --> H["选阶 p AIC BIC"]
    G --> H
    H --> I["估计 诊断 残差 白噪声 稳定性"]
    I --> J["预测 格兰杰因果 脉冲响应 方差分解"]
```

图中：先检验各序列平稳性——都平稳可直接建 VAR；有单位根则检验协整，有协整用 VECM，没有就差分后建
VAR；选阶、估计、诊断后用于预测与结构分析。结论：**VAR
的"平稳性"和"协整"是第一道关**，见 [单位根检验 ADF 与
KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)、[协整与
VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)。

## 选阶与诊断

| 步骤      | 说明                                                                                                                                 |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 选阶 $p$  | 用 AIC、BIC、HQIC 比较 $p=1,\\dots,p\_{\\max}$；BIC 倾向更小的阶，见 [模型定阶 ACF PACF 与信息准则](1237_ML_Tasks_TimeSeries_Classical_OrderSelection.md) |
| 稳定性     | 伴随矩阵所有特征值的模 $\<1$（根在单位圆外）                                                                                                          |
| 残差检验    | 多变量 Ljung-Box / Portmanteau、残差 ACF；检验无自相关，见 [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)                              |
| 正态性、异方差 | 视目的检验                                                                                                                              |

``` python
from statsmodels.tsa.api import VAR

data = df[["sales", "price", "temp"]].diff().dropna()      # 对非平稳序列先差分
model = VAR(data)
print(model.select_order(maxlags=12).summary())            # AIC / BIC / HQIC / FPE
res = model.fit(maxlags=12, ic="aic")
print(res.summary())
print(res.is_stable())                                      # 稳定性
fc = res.forecast(data.values[-res.k_ar:], steps=14)        # 预测（差分尺度，需还原）
res.plot_forecast(14)
```

## 结构分析

VAR 的价值不止预测：

### 格兰杰因果

检验"变量 $x$ 的过去值是否对预测 $y$ 有**额外**帮助"（给定 $y$ 自己的过去）：

``` python
res.test_causality("sales", ["price"], kind="f").summary()   # 价格 是否 Granger 引起 销量
```

注意：**格兰杰因果是"预测因果"，不等同于真正的因果关系**——遗漏变量、共同驱动都会产生虚假的格兰杰因果。

### 脉冲响应函数（IRF）

给某个变量一个单位冲击，观察所有变量**随时间**的响应：

``` python
irf = res.irf(periods=20)
irf.plot(orth=True)                                         # 正交化脉冲响应
```

由于变量同期相关，需要对冲击**正交化**（Cholesky 分解等），**变量排序会影响结果**——这是结构
VAR（SVAR）要用经济理论识别约束的原因。

### 预测误差方差分解（FEVD）

显示每个变量的预测误差方差有多少来自各自及其他变量的冲击。

## 优势与局限

| 优势                 | 局限                          |
| ------------------ | --------------------------- |
| 简单：OLS 逐方程估计       | **维数灾难**：参数 $K^2p$ 随变量数二次增长 |
| 捕捉变量间动态与滞后影响       | 要求平稳（或先差分/协整）               |
| 可做因果、脉冲、方差分解       | 线性；对非线性、结构突变不适应             |
| 对内生变量对称处理          | 所有变量内生，缺少外生控制（可用 VARX）      |
| 可扩展：VARX、BVAR、SVAR | 解释受变量选取、排序影响                |

**高维 VAR 的出路**：

  - **贝叶斯 VAR（BVAR）**：用 Minnesota 先验把系数向 0（或随机游走）收缩，Litterman 1980s
    起广泛用于宏观预测；
  - **LASSO/稀疏 VAR**：对系数 L1 正则；
  - **因子增广 VAR（FAVAR）/ 动态因子**：先降维，见
    [动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md)；
  - 深度/全局模型：变量很多时转向，见
    [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)。

## 实用建议

1.  变量数少（\< 10）、有明确经济关系时用 VAR；变量多时用收缩或因子方法；
2.  **所有变量要用相同的变换**（差分、对数），见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)；
3.  VAR 预测常与**单变量基线**对比，多变量未必更好，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
4.  有未来已知协变量时用 VARX/SARIMAX 的多变量形式；
5.  脉冲响应与因果分析要结合领域知识解释，不要机械解读；
6.  回测要滚动起点，见 [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

  - [Sims, Macroeconomics and Reality
    (Econometrica, 1980)](https://doi.org/10.2307/1912017)
  - [Lütkepohl, New Introduction to Multiple Time Series Analysis
    (Springer, 2005)](https://link.springer.com/book/10.1007/978-3-540-27752-1)
  - [Forecasting: Principles and Practice - Vector
    autoregressions](https://otexts.com/fpp3/VAR.html)
  - [statsmodels -
    VAR](https://www.statsmodels.org/stable/vector_ar.html)
