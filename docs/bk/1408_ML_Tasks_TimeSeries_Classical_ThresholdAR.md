-----

| Title     | ML Tasks TimeSeries Classical ThresholdAR              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:01:28Z`                                 |
| Updated @ | `2026-12-04T10:01:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1408) |

-----

# 阈值自回归 TAR 与 STAR

线性 ARMA
假设序列的动态**处处相同**。现实中常见**非线性**：价格上涨与下跌时的动态不对称、利润空间低于某水平才进行套利、产量超过产能后增长放缓。**阈值自回归（TAR）**用一个**可观测的阈值变量**把状态空间切成几个**区间（区制）**，每个区间内用不同的线性自回归；**平滑转换自回归（STAR）**把硬切换换成**平滑过渡**。它们是**可解释的非线性时序模型**，与不可观测切换的
[Markov switching
区制转换](1407_ML_Tasks_TimeSeries_Classical_MarkovSwitching.md)
形成对照。

## TAR（自激励阈值自回归 SETAR）

两区制 SETAR($p$)：

$$
y\_t=\\begin{cases}\\phi\_{0}^{(1)}+\\sum\_{i=1}^{p}\\phi\_{i}^{(1)}y\_{t-i}+\\sigma\_1\\varepsilon\_t,\&y\_{t-d}\\le
r\\\[4pt\]\\phi\_{0}^{(2)}+\\sum\_{i=1}^{p}\\phi\_{i}^{(2)}y\_{t-i}+\\sigma\_2\\varepsilon\_t,\&y\_{t-d}\>r\\end{cases}
$$

其中：

  - $r$：**阈值**；$d\\ge1$：**延迟参数**（用 $y\_{t-d}$ 决定区制，"自激励"指阈值变量就是序列自己的滞后）；
  - 两区制各有自己的系数 $\\phi^{(j)}$ 与噪声标准差 $\\sigma\_j$；
  - 阈值变量也可以是**外生变量**（如温度、利差）：TAR 的一般形式。

直觉：当过去值低于 $r$ 时采用一种动态，高于 $r$
时采用另一种。典型现象：**非对称性**（上行/下行速度不同）、**极限环**、**条件异方差式的**区制性方差。

``` mermaid
flowchart TD
    A["计算 阈值变量 y_t 减 d"] --> B{"小于等于 阈值 r"}
    B -- "是" --> C["区制 1 自回归系数 phi 1"]
    B -- "否" --> D["区制 2 自回归系数 phi 2"]
    C --> E["预测 y_t"]
    D --> E
```

图中：根据阈值变量选择区制。结论：与 Markov switching 不同，**区制由可观测量确定**，因此在预测时区制已知（对
$h=1$）。

## STAR：平滑转换

硬阈值在边界处突变不太现实。**STAR** 用**转换函数** $G(s\_t;\\gamma,c)\\in\[0,1\]$
让两个区制**平滑混合**：

$$ y\_t=\\bigl(\\boldsymbol\\phi^{(1)}\\bigr)^{\\top}\\mathbf
x\_t,\\bigl\[1-G(s\_t;\\gamma,c)\\bigr\]+\\bigl(\\boldsymbol\\phi^{(2)}\\bigr)^{\\top}\\mathbf
x\_t,G(s\_t;\\gamma,c)+\\varepsilon\_t $$

其中 $\\mathbf x\_t=(1,y\_{t-1},\\dots,y\_{t-p})^{\\top}$，$s\_t$ 为转换变量（常为
$y\_{t-d}$）。常用转换函数：

| 模型            | $G(s;\\gamma,c)$                           | 特点                             |
| ------------- | ------------------------------------------ | ------------------------------ |
| **LSTAR**（逻辑） | $\\bigl\[1+e^{-\\gamma(s-c)}\\bigr\]^{-1}$ | 单调，区制间**不对称**转换（如扩张/衰退）        |
| **ESTAR**（指数） | $1-\\exp\\bigl\[-\\gamma(s-c)^{2}\\bigr\]$ | **对称**于 $c$，中间区制与两端不同（如汇率偏离均衡） |

其中 $\\gamma\>0$ 为**平滑参数**（越大过渡越陡，$\\gamma\\to\\infty$ 趋于 TAR），$c$ 为位置参数。

## 估计、检验与诊断

| 项               | 方法                                                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------------ |
| **估计**          | 给定 $(r,d)$，各区制用最小二乘（条件 OLS）；对 $(r,d)$ 做**网格搜索**，选使总 RSS（或 AIC）最小者；STAR 用非线性最小二乘（NLS），对 $\\gamma$ 与 $c$ 的初值敏感 |
| **线性 vs 非线性检验** | **Tsay 检验**、**Hansen 检验**（sup-LM，阈值参数在原假设下不可识别，需自助法求 p 值）；STAR 用 Teräsvirta 的 LM 型检验                         |
| **阈值与延迟的选择**    | 网格搜索，阈值取样本分位数的 15%\~85% 范围（保证每区制有足够样本）                                                                       |
| **最小区制样本**      | 每区制至少 10\~15% 的数据                                                                                            |
| **残差诊断**        | 无自相关、无残余非线性，见 [序列相关与异方差检验](1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests.md)                          |
| **区制数**         | 多区制 TAR 逐步检验（Gonzalo-Pitarakis）                                                                              |

## 预测

**一步预测**简单（区制已知）。**多步预测**因非线性不能递推期望：$\\mathbb
E\[y\_{t+2}\\mid\\cdot\]\\ne f(\\mathbb E\[y\_{t+1}\\mid\\cdot\])$。需要：

| 方法       | 说明                                                                                         |
| -------- | ------------------------------------------------------------------------------------------ |
| **蒙特卡洛** | 模拟未来噪声路径，取均值/分位数                                                                           |
| **自助法**  | 残差 bootstrap，见 [预测区间的 bootstrap](1421_ML_Tasks_TimeSeries_Classical_BootstrapIntervals.md) |
| 近似（直接代入） | 忽略误差，偏差随步长增大                                                                               |
| 数值积分     | 低维                                                                                         |

TAR
的预测增益往往**有限**，但对**非对称性/区制性明显**且样本足够的序列（利率、价格差、汇率、流量）有效；优势更多在**解释与诊断**。

## 与其他非线性模型的比较

| 模型                   | 区制确定       | 切换 | 可解释 | 备注                                                                                    |
| -------------------- | ---------- | -- | --- | ------------------------------------------------------------------------------------- |
| **TAR/SETAR**        | 可观测阈值变量    | 硬  | 高   | 少参数，易估计                                                                               |
| **STAR**             | 可观测转换变量    | 平滑 | 高   | 参数更多，NLS 难                                                                            |
| **Markov switching** | **隐**马尔可夫链 | 随机 | 中   | 区制概率，见 [Markov switching 区制转换](1407_ML_Tasks_TimeSeries_Classical_MarkovSwitching.md) |
| 门限协整                 | 误差修正项阈值    | 硬  | 中   | 见 [门限协整](1417_ML_Tasks_TimeSeries_Classical_ThresholdCointegration.md)                |
| 神经网络/GBDT            | 学习         | 平滑 | 低   | 灵活，数据需求大                                                                              |
| 非线性自回归（核回归）          | 核平滑        | 平滑 | 中   | 见 [非参数预测 核回归与 LOESS](1422_ML_Tasks_TimeSeries_Classical_NonparametricForecast.md)     |

## 应用

| 领域   | 例                          |
| ---- | -------------------------- |
| 宏观金融 | 利差、汇率的非对称调整；购买力平价偏离的 ESTAR |
| 能源   | 电价在不同负荷水平下动态不同             |
| 生态学  | 种群动态（加拿大猞猁数据是 TAR 经典例）     |
| 水文   | 降雨-径流（阈值产流）                |
| 运维   | 利用率超过阈值后延迟非线性上升            |

## 局限

  - 阈值与延迟需要搜索，过拟合风险；
  - 小样本下区制参数不稳；
  - 多步预测复杂；
  - 一般只适用于低维；
  - 阈值参数的推断非标准（需要自助法）。

## 实务建议

1.  先检验**线性是否被拒绝**，再建 TAR/STAR；
2.  阈值搜索要避免极端分位数，并**样本外验证**；
3.  绘制区制拟合与残差，检查解释是否有业务含义；
4.  与线性 AR 基线、ETS 在滚动回测中比较，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
5.  作为**解释性工具**，把区制信息给下游模型。

## Reference

  - [Tong & Lim, Threshold Autoregression, Limit Cycles and Cyclical
    Data (JRSS
    B, 1980)](https://doi.org/10.1111/j.2517-6161.1980.tb01109.x)
  - [Tong, Non-linear Time Series: A Dynamical System Approach
    (Oxford, 1990)](https://global.oup.com/academic/product/non-linear-time-series-9780198523000)
  - [Teräsvirta, Specification, Estimation, and Evaluation of Smooth
    Transition Autoregressive Models
    (JASA, 1994)](https://doi.org/10.1080/01621459.1994.10476462)
  - [Hansen, Inference in TAR Models (Studies in Nonlinear Dynamics &
    Econometrics, 1997)](https://doi.org/10.2202/1558-3708.1024)
  - [Tsay, Testing and Modeling Threshold Autoregressive Processes
    (JASA, 1989)](https://doi.org/10.1080/01621459.1989.10478760)
