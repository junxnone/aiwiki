-----

| Title     | ML Tasks TimeSeries Classical VARImpulseResponse       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:44:43Z`                                 |
| Updated @ | `2026-12-04T03:44:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1340) |

-----

# VAR 脉冲响应与方差分解

[向量自回归 VAR](1244_ML_Tasks_TimeSeries_Classical_VAR.md)
的价值不只是预测：它还能回答**结构性问题**——"某个变量受到一次冲击，其他变量会怎样反应、反应多久？""各变量的预测误差有多少来自哪个冲击？"这正是**脉冲响应函数（IRF）**与**预测误差方差分解（FEVD）**。它们是宏观、金融计量里
VAR 分析的核心输出，也是理解变量间动态关系的工具。

## 从 VAR 到 MA 表示

$k$ 维平稳 VAR($p$)：$\\mathbf y\_t=\\mathbf c+A\_1\\mathbf
y\_{t-1}+\\dots+A\_p\\mathbf y\_{t-p}+\\mathbf u\_t$，$\\mathbf
u\_t\\sim(\\mathbf 0,\\Sigma\_u)$。平稳时可写成**无穷阶移动平均（Wold）表示**：

$$ \\mathbf
y\_t=\\boldsymbol\\mu+\\sum\_{i=0}^{\\infty}\\Phi\_i,\\mathbf
u\_{t-i},\\qquad \\Phi\_0=I\_k,\\quad
\\Phi\_i=\\sum\_{j=1}^{\\min(i,p)}A\_j,\\Phi\_{i-j} $$

其中：

  - $\\Phi\_i$：第 $i$ 期的**脉冲响应系数矩阵**，元素 $(\\Phi\_i)\_{mn}$ 表示变量 $n$
    的一单位新息，在 $i$ 期之后对变量 $m$ 的影响；
  - 递推式由 VAR 系数 $A\_j$ 得到；
  - 脉冲响应随 $i$ 的变化曲线即 IRF，平稳系统中趋于 0。

## 识别问题：新息不是"结构冲击"

直接用上式有一个问题：$\\mathbf u\_t$ 的分量**通常相关**（$\\Sigma\_u$ 非对角），所以"只让变量 1 的新息变化
1 单位、其他不动"在统计上不成立。要得到有经济含义的**结构冲击** $\\boldsymbol\\varepsilon\_t$，需要识别：

$$ \\mathbf u\_t=B,\\boldsymbol\\varepsilon\_t,\\qquad
\\Sigma\_u=BB^{\\top},\\qquad \\boldsymbol\\varepsilon\_t\\sim(\\mathbf
0,I\_k) $$

其中 $B$ 为冲击加载矩阵，结构冲击 $\\boldsymbol\\varepsilon\_t$ 相互正交、单位方差。**$B$
不是唯一的**——任何 $B,Q$（$Q$ 为正交矩阵）都满足
$\\Sigma\_u=BB^{\\top}$，需要额外约束才能选定。

| 识别方式                     | 约束                        | 说明                                        |
| ------------------------ | ------------------------- | ----------------------------------------- |
| **Cholesky 分解**          | $B$ 为下三角                  | **变量顺序即因果顺序**：排在前面的变量对后面的当期有影响，反之无；结果依赖排序 |
| **短期约束**                 | 直接设定某些元素为 0               | 有理论依据时使用                                  |
| **长期约束（Blanchard-Quah）** | 某冲击对某变量的长期累计效应为 0         | 区分需求/供给冲击                                 |
| **符号约束**                 | 只要求响应的符号（如利率上升使价格下降）      | 给出一个集合，用贝叶斯方法取分布                          |
| **外部工具变量（Proxy-SVAR）**   | 用与目标冲击相关而与其他冲击无关的外部序列     | 数据驱动识别                                    |
| **广义 IRF（GIRF）**         | 不要求正交，对冲击做边际扰动并对其他冲击取条件期望 | **不依赖变量顺序**，但冲击不正交，不可累加                   |

表后说明：Cholesky 最常用但**顺序敏感**，应该检验不同排序下结论是否稳健；有理论支持时优先结构约束。

## 脉冲响应的解读

``` mermaid
flowchart LR
    S["结构冲击 变量 n 一单位"] --> I["IRF 变量 m 的响应曲线 随期数"]
    I --> D["峰值 方向 持续期 是否回到 0"]
    I --> C["累计响应 长期效应"]
    I --> B["置信带 不确定性"]
```

图中：IRF 给出响应曲线，可读取峰值、方向、持续期与长期累计效应，置信带表示不确定性。结论：**IRF 的置信区间**与点估计同样重要。

**置信带的获得**：

| 方法                  | 说明                                                                                                    |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| 渐近（Delta 方法）        | 快，但小样本不准                                                                                              |
| **Bootstrap**（残差自助） | 重抽样 VAR 残差，重新估计并计算 IRF，取分位数；小样本更可靠，见 [遍历性与单条序列估计](1332_ML_Tasks_TimeSeries_Math_Ergodicity.md) 中的自助思想 |
| 贝叶斯                 | 对系数与 $\\Sigma\_u$ 取后验抽样，给出后验可信带                                                                       |

**累计 IRF**：对水平序列的累计响应 $\\sum\_{i=0}^{h}\\Phi\_i$，对差分变量解读"水平的最终变化"。

## 预测误差方差分解

$h$ 步预测误差的方差，可按各结构冲击分解。设 $\\Theta\_i=\\Phi\_iB$ 为结构脉冲响应，则变量 $m$ 的 $h$
步预测误差方差中，来自冲击 $n$ 的比例为：

$$
\\omega\_{mn}(h)=\\frac{\\sum\_{i=0}^{h-1}\\bigl\[(\\Theta\_i)*{mn}\\bigr\]^{2}}{\\sum*{i=0}^{h-1}\\sum\_{j=1}^{k}\\bigl\[(\\Theta\_i)\_{mj}\\bigr\]^{2}}
$$

其中分子是冲击 $n$ 对变量 $m$ 在前 $h$ 期的累计平方响应，分母是所有冲击的累计平方响应；对任意
$m,h$，$\\sum\_n\\omega\_{mn}(h)=1$。

**解读**：$h$ 很小时，变量主要由**自己的冲击**解释；随 $h$
增大，其他变量的冲击贡献上升——反映变量间的**领先-滞后**与**溢出**。例：产出的预测误差方差在
12 期后有 30% 来自货币政策冲击，说明政策对产出有显著中期影响。

## 与格兰杰因果的关系

| 工具       | 回答的问题                        | 局限                        |
| -------- | ---------------------------- | ------------------------- |
| 格兰杰因果检验  | 变量 $x$ 的**过去**对预测 $y$ 有无增量信息 | 只给"是/否"，不给大小与动态；是预测意义上的因果 |
| **IRF**  | 冲击传导的**大小、方向、时间路径**          | 依赖识别假设                    |
| **FEVD** | 各冲击对变量**波动的相对贡献**            | 依赖识别假设                    |

三者互补：先用格兰杰检验筛选相关变量，再用 IRF/FEVD 描述动态。更一般的因果发现与干预效应见路线图的因果章节。

## 使用中的要点

1.  **先保证 VAR 本身合格**：平稳性（或用差分/VECM），滞后阶数用信息准则选择，残差无自相关，见
    [序列相关与异方差检验](1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests.md)、[模型定阶
    ACF PACF
    与信息准则](1237_ML_Tasks_TimeSeries_Classical_OrderSelection.md)；
2.  **变量不宜过多**：参数随 $k^2p$ 增长，样本短时用收缩/贝叶斯 VAR（Minnesota 先验）或因子增广 VAR，见
    [动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md)；
3.  含**协整**的非平稳变量用 VECM，再从 VECM 导出 IRF，见 [协整与
    VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)；
4.  **对排序做稳健性检验**：Cholesky 识别要交换顺序比较；
5.  IRF 不是预测：它描述的是"假想的单次冲击"的平均反应，不包含政策反馈的变化（Lucas 批判）；
6.  报告**置信带**，不要只给点估计线。

## 实务建议

  - 预测任务：VAR 当作多变量基线，评估用滚动回测，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
  - 解释任务：以 IRF + FEVD 汇报，附识别假设与稳健性检验；
  - 数据偏短时先降维或贝叶斯 VAR，再做脉冲分析。

## Reference

  - [Lütkepohl, New Introduction to Multiple Time Series Analysis
    (Springer, 2005)](https://doi.org/10.1007/978-3-540-27752-1)
  - [Sims, Macroeconomics and Reality
    (Econometrica, 1980)](https://doi.org/10.2307/1912017)
  - [Pesaran & Shin, Generalized impulse response analysis in linear
    multivariate models (Economics
    Letters, 1998)](https://doi.org/10.1016/S0165-1765\(97\)00214-0)
  - [Blanchard & Quah, The Dynamic Effects of Aggregate Demand and
    Supply Disturbances (American Economic
    Review, 1989)](https://www.jstor.org/stable/1827924)
  - [Stock & Watson, Vector Autoregressions (Journal of Economic
    Perspectives, 2001)](https://doi.org/10.1257/jep.15.4.101)
