-----

| Title     | ML Tasks TimeSeries Classical MultivariateGARCH        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:44:33Z`                                 |
| Updated @ | `2026-12-04T03:44:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1338) |

-----

# DCC 与 BEKK 多元 GARCH

单变量 [GARCH](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)
描述一个资产的波动聚集。投资组合管理、风险价值（VaR）、对冲比率需要的是**多个资产的条件协方差矩阵**
$H\_t$——不仅要知道每个资产的波动，还要知道它们的**相关性如何随时间变化**（危机时相关性往往升高）。\*\*多元
GARCH（MGARCH）\*\*直接对 $H\_t$ 建模，难点是：①参数个数随资产数 $N$ 爆炸；②必须保证 $H\_t$
**正定**。**BEKK** 与 **DCC** 是两条主流路线。

## 问题设定

资产收益向量 $\\mathbf r\_t\\in\\mathbb R^{N}$，条件均值已去除，残差
$\\boldsymbol\\varepsilon\_t$：

$$ \\boldsymbol\\varepsilon\_t=H\_t^{1/2}\\mathbf z\_t,\\qquad \\mathbf
z\_t\\sim\\text{i.i.d.}(\\mathbf 0,I\_N),\\qquad
H\_t=\\text{Cov}\\bigl(\\boldsymbol\\varepsilon\_t\\mid\\mathcal
F\_{t-1}\\bigr) $$

其中：

  - $H\_t\\in\\mathbb R^{N\\times N}$：条件协方差矩阵，必须对称正定；
  - $\\mathbf z\_t$：标准化新息；$H\_t^{1/2}$：矩阵平方根；
  - 目标：给出 $H\_{t+1}$ 的预测，用于组合风险与权重。

## 三类思路

``` mermaid
flowchart TD
    A["多元 GARCH"] --> B["直接建模 H_t 的演化 VEC BEKK"]
    A --> C["分解为 波动 与 相关 CCC DCC"]
    A --> D["因子化 降维 Orthogonal GARCH 因子 GARCH"]
    B --> B1["参数多 保证正定难"]
    C --> C1["分步估计 可用于 大量资产"]
    D --> D1["适合 资产很多"]
```

图中：三条路线分别是直接建模协方差、分解为标准差与相关、用因子降维。结论：**资产数少（≤5）可用 BEKK；资产数中等到较多时 DCC
是实用首选；非常多时用因子方法**。

## VEC 与 BEKK

**VEC-GARCH** 把 $H\_t$ 向量化后做线性递推，参数数量约 $O(N^4)$，不可用。**BEKK**（Engle &
Kroner, 1995）通过二次型保证正定：

$$
H\_t=C^{\\top}C+A^{\\top}\\boldsymbol\\varepsilon\_{t-1}\\boldsymbol\\varepsilon\_{t-1}^{\\top}A+B^{\\top}H\_{t-1}B
$$

其中：

  - $C$：上三角矩阵（保证常数项正半定）；$A$：冲击系数矩阵；$B$：持续系数矩阵；
  - 二次型 $A^{\\top}(\\cdot)A$ 与 $B^{\\top}(\\cdot)B$ 保证 $H\_t$ 在
    $H\_{t-1}$ 正定且 $C$ 满秩时**自动正定**；
  - 参数个数 $O(N^2)$（完整 BEKK），**对角 BEKK**（$A,B$ 对角）降到 $O(N)$ 但丢掉波动溢出；
  - 平稳性条件：$A\\otimes A+B\\otimes B$ 的特征值模小于 1。

| 版本      | 参数量     | 能刻画             | 局限           |
| ------- | ------- | --------------- | ------------ |
| 完整 BEKK | $N^2$ 级 | 波动溢出（某资产冲击影响他者） | $N\>5$ 时估计困难 |
| 对角 BEKK | $N$ 级   | 各资产自有动态         | 无溢出          |
| 标量 BEKK | 3 个     | 所有元素同一衰减        | 过于简化         |

表后说明：BEKK 的优点是正定性自动成立，缺点是参数的**可解释性差**（系数矩阵元素不直接对应相关性），大 $N$ 时估计与收敛都成问题。

## CCC 与 DCC

**常条件相关（CCC，Bollerslev 1990）**：把协方差分解为各资产标准差与一个**常数**相关矩阵：

$$ H\_t=D\_tRD\_t,\\qquad
D\_t=\\text{diag}\\bigl(\\sqrt{h\_{1,t}},\\dots,\\sqrt{h\_{N,t}}\\bigr)
$$

其中 $h\_{i,t}$ 为第 $i$ 个资产的单变量 GARCH 条件方差，$R$ 为常数相关矩阵。优点是估计简单（逐资产 GARCH +
一个相关矩阵）；缺点是相关性不随时间变，与危机期相关升高的事实不符。

\*\*动态条件相关（DCC，Engle 2002）\*\*让相关随时间演化。令 $\\mathbf
u\_t=D\_t^{-1}\\boldsymbol\\varepsilon\_t$ 为标准化残差：

$$ Q\_t=(1-a-b)\\bar Q+a,\\mathbf u\_{t-1}\\mathbf
u\_{t-1}^{\\top}+b,Q\_{t-1},\\qquad
R\_t=\\text{diag}(Q\_t)^{-1/2},Q\_t,\\text{diag}(Q\_t)^{-1/2} $$

其中：

  - $\\bar Q=\\mathbb E\[\\mathbf u\_t\\mathbf
    u\_t^{\\top}\]$：标准化残差的无条件协方差（用样本估计）；
  - $a,b\\ge0$，$a+b\<1$：只有**两个标量参数**控制所有相关性的动态（$a$ 对近期冲击的反应，$b$ 的持续性）；
  - $R\_t$：把 $Q\_t$ 归一化为相关矩阵（对角线为 1）；
  - 最终 $H\_t=D\_tR\_tD\_t$；$D\_t$ 来自单变量 GARCH，$R\_t$ 来自 DCC。

**两步估计**（QMLE）：①对每个资产拟合单变量 GARCH，得到 $h\_{i,t}$ 与 $\\mathbf u\_t$；②用
$\\mathbf u\_t$ 估计 $(a,b)$。这使 DCC 能处理几十个资产。**局限**：所有资产对共用同一对
$(a,b)$（相关性动态相同）；大 $N$ 时 $\\bar Q$ 的样本估计噪声大，需要**收缩估计**（如
DCC-NL，非线性收缩）。

## 其他扩展

| 模型                              | 要点                                                                       |
| ------------------------------- | ------------------------------------------------------------------------ |
| **ADCC / GJR-DCC**              | 加入不对称项，负冲击使相关性更高                                                         |
| **Orthogonal GARCH / 因子 GARCH** | 主成分降维，对少数因子建 GARCH，适合资产很多                                                |
| **GO-GARCH**                    | 广义正交，因子线性混合                                                              |
| **Realized covariance + HAR**   | 用高频已实现协方差直接建模，见 [金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md) |
| **随机协方差（Wishart）**              | 贝叶斯随机波动型                                                                 |
| **Copula-GARCH**                | 边缘用 GARCH，依赖用 Copula（可描述尾部相依）                                            |

## 评估与使用

| 评估          | 方法                                                                                                                                            |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **拟合优度**    | 标准化残差 $H\_t^{-1/2}\\boldsymbol\\varepsilon\_t$ 应无自相关，其平方与交叉乘积无残余 ARCH，见 [序列相关与异方差检验](1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests.md) |
| **协方差预测评分** | 用适当的损失函数（QLIKE、Frobenius 范数）与已实现协方差对比，而不是只看单资产                                                                                                |
| **组合层面**    | 最小方差组合的实现波动、VaR 违例（Kupiec、Christoffersen），见 [金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md)                                          |
| **对冲有效性**   | 最小方差对冲比率 $\\beta\_t=H\_{12,t}/H\_{22,t}$ 的实现方差缩减                                                                                              |

协方差预测的 QLIKE 损失（用已实现协方差 $\\Sigma\_t$ 作代理）：

$$ \\text{QLIKE}=\\ln\\lvert
H\_t\\rvert+\\text{tr}\\bigl(H\_t^{-1}\\Sigma\_t\\bigr) $$

其中 $\\lvert H\_t\\rvert$ 为行列式，$\\text{tr}$
为迹；该损失对**波动预测的误差**与"代理噪声"都稳健，是比较协方差预测的常用标准。

## 实务建议

1.  **资产数少于 5**：BEKK 或对角 BEKK；**5\~100**：DCC（或 ADCC）；**更多**：因子化或收缩；
2.  先逐资产检查单变量 GARCH 的诊断，见 [ARCH 与 GARCH
    波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)，再叠加相关性建模；
3.  相关性模型的收益主要体现在**危机期**，评估要单独看高波动时段；
4.  样本不足时 $\\bar Q$ 估计噪声大，用收缩或更长历史；
5.  多变量序列的均值部分可用 VAR 建模，见 [向量自回归
    VAR](1244_ML_Tasks_TimeSeries_Classical_VAR.md)；
6.  回测要遵循滚动起点，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

  - [Engle & Kroner, Multivariate Simultaneous Generalized ARCH
    (Econometric
    Theory, 1995)](https://doi.org/10.1017/S0266466600009063)
  - [Engle, Dynamic Conditional Correlation (Journal of Business &
    Economic
    Statistics, 2002)](https://doi.org/10.1198/073500102288618487)
  - [Bollerslev, Modelling the Coherence in Short-run Nominal Exchange
    Rates: A Multivariate Generalized ARCH Model (Review of Economics
    and Statistics, 1990)](https://doi.org/10.2307/2109358)
  - [Bauwens, Laurent, Rombouts, Multivariate GARCH models: a survey
    (Journal of Applied
    Econometrics, 2006)](https://doi.org/10.1002/jae.842)
  - [Laurent, Rombouts, Violante, On the forecasting accuracy of
    multivariate GARCH models (Journal of Applied
    Econometrics, 2012)](https://doi.org/10.1002/jae.1248)
