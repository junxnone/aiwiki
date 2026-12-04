-----

| Title     | ML Tasks TimeSeries Classical BayesianVAR              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:07:17Z`                                 |
| Updated @ | `2026-12-04T10:07:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1411) |

-----

# 贝叶斯 VAR

[向量自回归 VAR](1244_ML_Tasks_TimeSeries_Classical_VAR.md) 对 $k$ 个变量、滞后 $p$
阶估计 $k+k^2p$ 个参数。宏观数据样本短（几十到几百点），变量稍多时参数就**远多于观测**，OLS
估计方差巨大、预测很差、脉冲响应不可靠。**贝叶斯
VAR（BVAR）**通过**先验收缩**把参数拉向合理的简单结构，是大型 VAR 预测与政策分析的标准工具。最著名的先验是
**Minnesota 先验**。本文说明其思想、先验设置、超参数选择、扩展与使用。

## 先验思想：收缩到随机游走

VAR($p$)：$\\mathbf y\_t=\\mathbf c+A\_1\\mathbf
y\_{t-1}+\\dots+A\_p\\mathbf y\_{t-p}+\\mathbf u\_t$，$\\mathbf
u\_t\\sim\\mathcal N(\\mathbf 0,\\Sigma)$。**Minnesota 先验**（Litterman
1986）的核心信念：**每个变量近似于独立的随机游走**（水平变量）。因此：

$$ \\mathbb E\\bigl\[(A\_l)\_{ij}\\bigr\]=\\begin{cases}1\\ (\\text{或
}\\delta\_i),\&l=1,\\ i=j\\0,&\\text{其他}\\end{cases} $$

即自身一阶滞后系数先验均值为 1（随机游走），其余系数均值为 0。**先验方差**体现"越远越不重要、别的变量不如自己重要"：

$$
\\text{Var}\\bigl\[(A\_l)\_{ij}\\bigr\]=\\begin{cases}\\dfrac{\\lambda^{2}}{l^{\\kappa}},\&i=j\\\[8pt\]\\dfrac{\\lambda^{2}\\vartheta^{2}}{l^{\\kappa}},\\dfrac{\\sigma\_i^{2}}{\\sigma\_j^{2}},\&i\\ne
j\\end{cases} $$

其中：

  - $l$：滞后阶，随 $l$ 增大先验方差按 $l^{-\\kappa}$ 衰减（**远期滞后收缩更强**）；
  - $\\lambda$：**整体紧致度**（越小，越贴近随机游走）；
  - $\\vartheta\\in(0,1)$：**交叉变量收缩**（其他变量的滞后比自身更强收缩）；
  - $\\sigma\_i^2/\\sigma\_j^2$：按变量尺度归一，$\\sigma\_i$ 通常由单变量 AR 的残差标准差估计；
  - $\\kappa$：衰减速率（常取 1 或 2）。

<!-- end list -->

``` mermaid
flowchart LR
    A["Minnesota 先验 随机游走 加 收缩"] --> C["后验 系数估计"]
    B["数据 似然"] --> C
    C --> D["预测 与 脉冲响应"]
    E["超参数 lambda theta 紧致度"] -. "由边际似然 或 层次先验 选择" .-> A
```

图中：先验与数据共同决定后验，超参数控制收缩强度。结论：**收缩强度**是 BVAR 的核心调参量，既不能太松（过拟合）也不能太紧（欠拟合）。

## 后验与实现

**共轭形式（Normal-Inverse-Wishart）**：先验
$\\text{vec}(A)\\mid\\Sigma\\sim\\mathcal
N(\\text{vec}(A\_0),\\Sigma\\otimes\\Omega\_0)$，$\\Sigma\\sim\\mathcal{IW}(S\_0,\\nu\_0)$
时，后验仍是 NIW，**有解析解**，不需要 MCMC，可处理几十到上百变量。实现技巧：**虚拟观测（dummy
observations）**——把先验表示为"额外的伪样本"拼到数据矩阵上，用 OLS 即得后验均值。常见虚拟观测：

| 虚拟观测                                  | 作用                  |
| ------------------------------------- | ------------------- |
| Minnesota 先验                          | 收缩到随机游走             |
| **sum-of-coefficients**               | 对各变量滞后系数之和收缩（强化单位根） |
| **single-unit-root / co-persistence** | 允许共同的永久成分（协整）收缩     |

## 超参数选择

| 方法      | 说明                                                                                                      |
| ------- | ------------------------------------------------------------------------------------------------------- |
| 边际似然最大化 | Giannone-Lenza-Primiceri（2015）：把 $\\lambda,\\vartheta$ 等当作随机变量，对其设**超先验**，用 MCMC/最大化边际似然选择，**数据驱动**收缩强度 |
| 样本外预测评分 | 用滚动预测的对数得分/CRPS 选择，见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)           |
| 经验设定    | $\\lambda=0.2,\\vartheta=0.5,\\kappa=1$ 等经典值                                                            |

## 扩展

| 扩展                       | 说明                                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------------ |
| **随机波动 BVAR**            | 误差方差随时间变化（金融危机、疫情期必需），见 [随机波动率模型 SV](1415_ML_Tasks_TimeSeries_Classical_StochasticVolatility.md) |
| **时变参数 VAR（TVP-VAR）**    | 系数缓慢漂移                                                                                           |
| **大型 BVAR**              | 数百变量（Bańbura 等 2010）                                                                             |
| **因子增广 / 动态因子**          | 降维，见 [动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md)                               |
| **稀疏先验（Horseshoe、SSVS）** | 选择性收缩，不同于 Minnesota 的"整体收缩"                                                                      |
| **混合频率 BVAR**            | 月度与季度变量混合（nowcasting）                                                                            |
| **BVAR 含外生变量（BVARX）**    |                                                                                                  |
| **非高斯/厚尾误差**             | Student-t                                                                                        |

## 输出与解释

后验给出：预测分布（含参数不确定性）、**脉冲响应**的可信带、**方差分解**，见 [VAR
脉冲响应与方差分解](1340_ML_Tasks_TimeSeries_Classical_VARImpulseResponse.md)；脉冲响应的识别问题同样存在。

## 与频率派方法比较

| 维度       | OLS VAR | **BVAR**          | 因子模型 |
| -------- | ------- | ----------------- | ---- |
| 变量多时     | 过参数化，不稳 | **收缩，稳**          | 降维   |
| 不确定性     | 渐近近似    | **完整后验**          |      |
| 先验知识     | 无       | **可纳入**（随机游走、协整等） |      |
| 预测精度（宏观） | 差       | **常优**            | 竞争力强 |
| 计算       | 极快      | 共轭解析快；复杂版本 MCMC   |      |

## 实务建议

1.  默认用 **Minnesota 先验 + sum-of-coefficients**，超参数用数据驱动方法；
2.  对**水平变量**用随机游走先验，对**平稳/增长率变量**把自身一阶先验均值设为 0（或较小值）；
3.  疫情等**异常期**用随机波动或异常处理，否则参数被拉歪；
4.  预测评估看**对数得分与 CRPS**，不只看点误差，见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；
5.  变量选择先用经济/业务理由，再让先验处理冗余。

## Reference

  - [Litterman, Forecasting with Bayesian Vector Autoregressions—Five
    Years of Experience (Journal of Business & Economic
    Statistics, 1986)](https://doi.org/10.1080/07350015.1986.10509491)
  - [Bańbura, Giannone, Reichlin, Large Bayesian vector auto regressions
    (Journal of Applied
    Econometrics, 2010)](https://doi.org/10.1002/jae.1137)
  - [Giannone, Lenza, Primiceri, Prior Selection for Vector
    Autoregressions (Review of Economics and
    Statistics, 2015)](https://doi.org/10.1162/REST_a_00483)
  - [Karlsson, Forecasting with Bayesian Vector Autoregression (Handbook
    of Economic
    Forecasting, 2013)](https://doi.org/10.1016/B978-0-444-62731-5.00015-4)
