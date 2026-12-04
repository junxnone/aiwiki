-----

| Title     | ML Tasks TimeSeries Classical ThresholdCointegration   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:07:50Z`                                 |
| Updated @ | `2026-12-04T10:07:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1417) |

-----

# 门限协整

[协整与 VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)
假设非平稳变量之间存在**线性**长期均衡关系，且偏离均衡后以**恒定速度**回归。现实中**调整常是非对称、有门槛的**：价差小于交易成本时没有套利，不会回归；超过成本才触发调整。**门限协整（Threshold
Cointegration）**与**门限误差修正模型（TVECM）**允许调整行为在**均衡偏离量**的不同区间（区制）有不同速度，从而刻画**交易成本、摩擦、政策干预、非对称价格传递**。

## 线性协整回顾

若 $y\_{1t},y\_{2t}\\sim I(1)$ 且 $z\_t=y\_{1t}-\\beta y\_{2t}$ 平稳，则存在
VECM：

$$ \\Delta\\mathbf
y\_t=\\boldsymbol\\alpha,z\_{t-1}+\\sum\_{i=1}^{p-1}\\Gamma\_i\\Delta\\mathbf
y\_{t-i}+\\mathbf u\_t $$

其中 $z\_{t-1}$ 为滞后的均衡误差，$\\boldsymbol\\alpha$ 为**调整速度**（对所有 $z$ 取值相同）。

## 门限误差修正模型（TVECM）

让调整速度依赖误差修正项 $z\_{t-1}$ 所处的区制。两区制（由阈值 $\\gamma$ 分隔）：

$$ \\Delta\\mathbf
y\_t=\\begin{cases}\\boldsymbol\\alpha^{(1)}z\_{t-1}+\\sum\\Gamma^{(1)}*i\\Delta\\mathbf
y*{t-i}+\\mathbf
u\_t,\&z\_{t-1}\\le\\gamma\\\[2pt\]\\boldsymbol\\alpha^{(2)}z\_{t-1}+\\sum\\Gamma^{(2)}*i\\Delta\\mathbf
y*{t-i}+\\mathbf u\_t,\&z\_{t-1}\>\\gamma\\end{cases} $$

其中 $\\boldsymbol\\alpha^{(j)}$ 为区制 $j$ 的调整速度。**三区制**（Balke-Fomby
1997）更贴近"交易成本带"：

$$ \\text{外部区制（} \\lvert z\\rvert\>\\gamma\\text{）：}\\
\\boldsymbol\\alpha\\ne\\mathbf 0\\ \\ (\\text{调整})\\ ;\\qquad
\\text{内部区制（} \\lvert z\\rvert\\le\\gamma\\text{）：}\\
\\boldsymbol\\alpha=\\mathbf 0\\ \\ (\\text{不调整，随机游走}) $$

其中 $\\gamma$
可理解为**交易成本阈值**：偏离不够大时无套利，两序列各自随机游走；超出才发生回归。内部区制是**非平稳**的，只有全局上仍整体协整。

``` mermaid
flowchart LR
    Z["均衡偏离 z"] --> I{"绝对值 小于 阈值 gamma"}
    I -- "是 内部区制" --> A["不调整 随机游走"]
    I -- "否 外部区制" --> B["回归均衡 调整速度 alpha"]
    A --> N["下一期"]
    B --> N
```

图中：偏离大小决定是否调整。结论：门限协整把"摩擦"写入模型，使**调整不连续**。

## 非对称调整（Momentum-TAR）

Enders-Siklos（2001）的 **TAR/M-TAR 协整检验**：对均衡残差 $\\hat z\_t$ 做

$$ \\Delta\\hat z\_t=I\_t,\\rho\_1\\hat z\_{t-1}+(1-I\_t),\\rho\_2\\hat
z\_{t-1}+\\sum\_{i}\\gamma\_i\\Delta\\hat z\_{t-i}+e\_t,\\qquad
I\_t=\\begin{cases}1,&\\hat z\_{t-1}\\ge\\tau\\0,&\\hat
z\_{t-1}\<\\tau\\end{cases} $$

其中 $I\_t$ 为区制指示（TAR 用水平 $\\hat z\_{t-1}$，**M-TAR** 用变化 $\\Delta\\hat
z\_{t-1}$ 判断动量），$\\rho\_1,\\rho\_2$ 为不同区制的调整系数。检验：

| 假设                         | 含义             | 检验                                    |
| -------------------------- | -------------- | ------------------------------------- |
| $H\_0:\\rho\_1=\\rho\_2=0$ | **无协整**        | 非标准分布 $\\Phi$ 统计量（Enders-Siklos 临界值表） |
| $H\_0:\\rho\_1=\\rho\_2$   | **对称调整**（线性协整） | 标准 F 检验（在协整成立时）                       |

结果解读：若 $\\rho\_1\\ne\\rho\_2$，说明正偏离与负偏离的回归速度不同（如"价格涨得快、跌得慢"的非对称价格传递）。

## 估计与检验

| 步骤             | 说明                                                                             |
| -------------- | ------------------------------------------------------------------------------ |
| 1\. 单位根/协整预检   | 各序列 $I(1)$，Engle-Granger 或 Johansen（线性）估计长期关系                                  |
| 2\. 阈值搜索       | 对 $\\gamma$ 做**网格搜索**（取 $\\hat z$ 样本分位数的 10%\~90%），最小化残差平方和或最大化似然              |
| 3\. 条件 OLS/MLE | 给定 $\\gamma$ 估计各区制参数                                                           |
| 4\. **阈值效应检验** | 原假设"线性协整"：$\\gamma$ 在原假设下不可识别，Hansen-Seo（2002）用 **sup-LM** 与自助法求 p 值           |
| 5\. 区制样本量      | 每区制至少 10%\~15% 观测                                                              |
| 6\. 诊断         | 残差无自相关，见 [序列相关与异方差检验](1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests.md) |

## 与其他模型

| 模型                    | 非线性来源       | 特点                                                                                      |
| --------------------- | ----------- | --------------------------------------------------------------------------------------- |
| 线性 VECM               | 无           | 基线，见 [协整与 VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)                    |
| **TVECM**             | 门限（可观测 $z$） | 可解释，对应交易成本                                                                              |
| ESTAR 协整              | 平滑转换        | 过渡平滑，见 [阈值自回归 TAR 与 STAR](1408_ML_Tasks_TimeSeries_Classical_ThresholdAR.md)            |
| Markov-switching VECM | 隐区制         | 区制随机切换，见 [Markov switching 区制转换](1407_ML_Tasks_TimeSeries_Classical_MarkovSwitching.md) |
| 机器学习（带误差修正特征）         | 数据驱动        | 灵活，样本需求大                                                                                |

## 应用

| 应用                    | 解释                                                                      |
| --------------------- | ----------------------------------------------------------------------- |
| **价格传导**（原油-汽油、上游-下游） | 涨价传导快、降价传导慢（"火箭与羽毛"）                                                    |
| **套利与价差交易**           | 价差超过成本才回归，见 [配对交易与协整](1603_ML_Tasks_TimeSeries_Finance_PairsTrading.md) |
| **现货-期货基差**           | 持有成本带内无套利                                                               |
| **汇率/购买力平价**          | 偏离大才回归                                                                  |
| **利率期限结构**            | 央行干预区间                                                                  |
| **区域电价**              | 输电阻塞下的价差                                                                |

## 局限

  - 参数多，需要**较长样本**；
  - 阈值与区制数的选择、推断较复杂；
  - 多变量（\>2）扩展困难；
  - 对结构突变敏感；
  - 预测增益常**依赖**区制识别质量，实际中需样本外验证，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 实务建议

1.  先做线性协整，再检验**阈值非线性**；
2.  阈值要求**经济意义**（如与交易成本量级吻合）；
3.  报告各区制的**调整速度与半衰期**：$\\text{半衰期}=\\ln(0.5)/\\ln(1+\\alpha)$；
4.  交易应用要加入**真实成本**重新评估收益。

## Reference

  - [Balke & Fomby, Threshold Cointegration (International Economic
    Review, 1997)](https://doi.org/10.2307/2527355)
  - [Enders & Siklos, Cointegration and Threshold Adjustment (Journal of
    Business & Economic
    Statistics, 2001)](https://doi.org/10.1198/073500101316970395)
  - [Hansen & Seo, Testing for two-regime threshold cointegration in
    vector error-correction models (Journal of
    Econometrics, 2002)](https://doi.org/10.1016/S0304-4076%2801%2900150-4)
  - [Lo & Zivot, Threshold Cointegration and Nonlinear Adjustment to the
    Law of One Price (Macroeconomic
    Dynamics, 2001)](https://doi.org/10.1017/S1365100501023057)
