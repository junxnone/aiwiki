-----

| Title     | ML Tasks TimeSeries Spatiotemporal Hawkes              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:19:31Z`                                 |
| Updated @ | `2026-12-05T05:19:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1580) |

-----

# Hawkes 过程

**Hawkes
过程**是一类**自激励点过程**：每个事件会**暂时提高未来事件发生的强度**。它适合描述**事件成簇**的现象——地震与余震、社交媒体转发、金融交易、故障告警风暴、犯罪热点。与**固定间隔采样**的时间序列不同，这里的数据是**不规则的事件时间戳**（有时带标记，如位置、类型）。点过程基础见
[泊松过程](1358_ML_Tasks_TimeSeries_Math_PoissonProcess.md)。

## 条件强度

点过程用**条件强度函数** $\\lambda(t\\mid\\mathcal{H}\_t)$
描述：给定历史，下一瞬间有事件的瞬时速率。Hawkes
过程为：

$$ \\lambda(t)=\\mu+\\sum\_{t\_i\<t}\\phi\\bigl(t-t\_i\\bigr),\\qquad
\\phi(s)=\\alpha,e^{-\\beta s}\\quad(\\text{指数核}) $$

其中：

  - $\\mu\>0$：**背景强度**（外生、自发事件的速率）；$t\_i$：历史事件时刻
  - $\\phi(\\cdot)$：**激励核**，描述一个事件对未来强度的影响如何随时间衰减；指数核中 $\\alpha$
    为跳跃幅度，$\\beta$ 为衰减速率
  - **平稳性条件**：分支比
    $n=\\int\_0^\\infty\\phi(s),ds=\\alpha/\\beta\<1$——平均每个事件引发的"子代"少于
    1 个，否则过程会爆炸

## 多变量与参数估计

**多变量 Hawkes** 用于 $D$ 种事件类型的相互激励：

$$
\\lambda\_d(t)=\\mu\_d+\\sum\_{d'=1}^{D}\\sum\_{t\_i^{d'}\<t}\\alpha\_{dd'},\\beta,e^{-\\beta(t-t\_i^{d'})}
$$

其中：

  - $\\lambda\_d(t)$：类型 $d$ 的强度；$\\alpha\_{dd'}$：类型 $d'$ 事件对类型 $d$
    的激励强度，矩阵 $\[\\alpha\_{dd'}\]$ 可解释为**事件类型间的格兰杰因果图**（见
    [格兰杰因果进阶](1561_ML_Tasks_TimeSeries_Causal_GrangerAdvanced.md)）
  - 对数似然（观测窗口
    $\[0,T\]$）：$\\ell=\\sum\_{i}\\log\\lambda(t\_i)-\\int\_0^T\\lambda(t),dt$；指数核下可
    $O(N)$ 递推计算
  - 估计方法：极大似然、EM（基于分支结构的"父子"隐变量）、非参数核估计

## 应用与诊断

| 场景          | 解读                                                                                |
| ----------- | --------------------------------------------------------------------------------- |
| 地震（ETAS 模型） | 余震由主震激发，分支比反映地震活动的触发程度                                                            |
| 告警风暴        | 一个故障触发一连串告警，见 [云运维基础模型](1506_ML_Tasks_TimeSeries_Foundation_AIOpsFM.md)           |
| 金融微观结构      | 订单到达的聚集与高频交易相互激励，见 [高频数据与微观结构](1599_ML_Tasks_TimeSeries_Finance_HighFrequency.md) |
| 社交传播        | 转发级联、影响力                                                                          |

**拟合优度诊断**：时间重标定定理——若模型正确，变换后的间隔服从单位指数分布：

$$ \\tau\_i=\\int\_{t\_{i-1}}^{t\_i}\\lambda(s),ds\\ \\sim\\
\\mathrm{Exp}(1)\\ \\ \\text{i.i.d.} $$

其中：

  - $\\tau\_i$：第 $i$ 个事件间隔在累积强度下的"重标定时间"；用 QQ 图或 KS 检验比较与
    $\\mathrm{Exp}(1)$ 的吻合程度

## 局限与扩展

1.  经典核是**非负的、指数衰减**的，只能表示激励，不能表示**抑制**；神经方法见
    [神经点过程](1581_ML_Tasks_TimeSeries_Spatiotemporal_NeuralPointProcess.md)。
2.  **外生协变量**与非平稳背景强度需要扩展；忽略它们会把外部驱动误当成自激励。
3.  事件序列预测任务见
    [事件序列预测](1582_ML_Tasks_TimeSeries_Spatiotemporal_EventSequence.md)。

## Reference

  - Hawkes, *Spectra of some self-exciting and mutually exciting point
    processes*, Biometrika, 1971
  - Ogata, *Statistical models for earthquake occurrences and residual
    analysis for point processes*, JASA, 1988
  - Bacry, Mastromatteo & Muzy, *Hawkes processes in finance*, Market
    Microstructure and Liquidity, 2015
  - Laub, Taimre & Pollett, *Hawkes Processes*, arXiv:1507.02822, 2015
