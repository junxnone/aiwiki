-----

| Title     | ML Tasks TimeSeries Math MarkovChain                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:28:09Z`                                 |
| Updated @ | `2026-12-04T09:28:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1357) |

-----

# 马尔可夫链与平稳分布

**马尔可夫链**描述"下一步只依赖当前状态"的离散状态随机过程，是隐马尔可夫模型、区制转换模型、MCMC
采样、强化学习的共同基础。时间序列里常用来刻画**状态切换**（景气/衰退、正常/故障、低/高波动）。本文讲清转移矩阵、平稳分布、遍历性与几个时序相关的应用。更一般的随机过程见
[马尔可夫过程进阶](https://junxnone.github.io/math/#/0018_概率论_随机过程初步_马尔可夫过程进阶)，隐变量版本见
[隐马尔可夫模型](https://junxnone.github.io/math/#/0142_概率论_随机过程初步_隐马尔可夫模型)。

## 定义与转移矩阵

状态空间 $\\mathcal S={1,\\dots,K}$，序列 ${S\_t}$ 满足**马尔可夫性**：

$$ P\\bigl(S\_{t+1}=j\\mid
S\_t=i,S\_{t-1},\\dots,S\_0\\bigr)=P\\bigl(S\_{t+1}=j\\mid
S\_t=i\\bigr)=p\_{ij} $$

其中 $p\_{ij}$ 为从状态 $i$ 转到状态 $j$ 的概率，构成**转移矩阵** $P=(p\_{ij})$，每行和为 1。$n$
步转移概率为 $P^{n}$ 的元素（Chapman-Kolmogorov 方程）。

| 概念      | 含义                           |
| ------- | ---------------------------- |
| 不可约     | 任意状态可经若干步到达任意其他状态            |
| 非周期     | 回到某状态的步数最大公约数为 1             |
| 常返 / 瞬态 | 以概率 1 回到 / 有正概率不再回到          |
| 吸收态     | 进入后不再离开（$p\_{ii}=1$），如"设备报废" |

## 平稳分布与极限行为

若行向量 $\\boldsymbol\\pi$ 满足：

$$ \\boldsymbol\\pi P=\\boldsymbol\\pi,\\qquad
\\sum\_{i}\\pi\_i=1,\\qquad \\pi\_i\\ge0 $$

则称为**平稳分布**。其中 $\\pi\_i$ 是长期处于状态 $i$ 的比例。**不可约且非周期的有限链**有唯一平稳分布，且对任意初始分布
$P^n\\to\\mathbf 1\\boldsymbol\\pi$（行都趋于
$\\boldsymbol\\pi$）。收敛速度由第二大特征值的模决定：

$$ \\lVert\\boldsymbol\\mu P^{n}-\\boldsymbol\\pi\\rVert\\ \\le\\
C,\\lvert\\lambda\_2\\rvert^{n} $$

其中 $\\lambda\_2$ 是 $P$ 的第二大特征值（模），$C$ 为常数；$\\lvert\\lambda\_2\\rvert$
越接近 1，状态**越"粘"**，混合越慢。

``` mermaid
flowchart LR
    A["低波动 状态"] -- "0.95" --> A
    A -- "0.05" --> B["高波动 状态"]
    B -- "0.10" --> A
    B -- "0.90" --> B
```

图中：两状态链，低波动以 0.95 概率保持，高波动以 0.90 概率保持。结论：这个例子的平稳分布满足
$\\pi\_A\\cdot0.05=\\pi\_B\\cdot0.10$，即
$\\pi\_A=2/3,\\pi\_B=1/3$；状态持续期的期望分别是 $1/(1-0.95)=20$ 与
$1/(1-0.90)=10$ 步。

## 驻留时间与几何分布

在状态 $i$ 的停留时间服从**几何分布**：

$$ P(D\_i=d)=p\_{ii}^{,d-1}(1-p\_{ii}),\\qquad \\mathbb
E\[D\_i\]=\\frac1{1-p\_{ii}} $$

其中 $D\_i$
为连续停留步数。几何分布的**无记忆性**对许多实际过程不真实（设备故障、市场景气持续期并非无记忆），这正是**隐半马尔可夫模型**（显式建模驻留时间）的动机，见
[隐半马尔可夫模型](1409_ML_Tasks_TimeSeries_Classical_HiddenSemiMarkov.md)。

## 估计

观察到状态序列时，转移概率的极大似然估计就是频率：

$$ \\hat p\_{ij}=\\frac{n\_{ij}}{\\sum\_{k}n\_{ik}} $$

其中 $n\_{ij}$ 为序列中 $i$ 后接 $j$ 的次数。状态不可观测时需用隐马尔可夫模型与 EM（Baum-Welch）估计。

## 在时间序列中的应用

| 应用          | 说明                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------ |
| **区制转换模型**  | 均值/方差由潜在马尔可夫链决定，见 [Markov switching 区制转换](1407_ML_Tasks_TimeSeries_Classical_MarkovSwitching.md) |
| **隐马尔可夫模型** | 观测由隐状态生成，用于状态识别、语音、设备工况                                                                          |
| **离散化序列建模** | 把序列离散化（如 SAX 符号）后用马尔可夫链建模，见 [符号化 SAX 与 BOSS](1265_ML_Tasks_TimeSeries_ML_SAX.md)                 |
| **MCMC 采样** | 构造以目标分布为平稳分布的链，用于贝叶斯推断，见 [MCMC 采样](https://junxnone.github.io/math/#/0145_数理统计_贝叶斯统计_MCMC采样)     |
| **可靠性与维护**  | 健康状态逐级退化的链，吸收态为失效，见 [维护策略与成本优化](1595_ML_Tasks_TimeSeries_Maintenance_MaintenancePolicy.md)       |
| **用户行为**    | 页面/状态转移，估计长期占比                                                                                   |

## 局限

  - 一阶马尔可夫性是强假设，真实序列常有更长记忆（可用高阶链或隐状态）；
  - 状态数与转移参数 $K^2$ 增长，数据少时估计不稳；
  - 连续状态需离散化，丢失信息；
  - 非平稳转移（转移概率随时间变化）需要时变转移或协变量驱动。

## 实务建议

1.  先检查序列是否确有**状态结构**（直方图多峰、变点）；
2.  用样本转移频率与平稳分布检验模型合理性；
3.  持续期不符合几何分布时改用半马尔可夫模型；
4.  小样本时对转移矩阵加平滑（如 Dirichlet 先验）。

## Reference

  - [Norris, Markov Chains (Cambridge University
    Press, 1997)](https://doi.org/10.1017/CBO9780511810633)
  - [Hamilton, A New Approach to the Economic Analysis of Nonstationary
    Time Series and the Business Cycle
    (Econometrica, 1989)](https://doi.org/10.2307/1912559)
  - [Levin, Peres, Wilmer, Markov Chains and Mixing Times
    (AMS)](https://pages.uoregon.edu/dlevin/MARKOV/)
