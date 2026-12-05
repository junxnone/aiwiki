-----

| Title     | ML Tasks TimeSeries Maintenance RULClassical           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:24:15Z`                                 |
| Updated @ | `2026-12-05T05:24:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1591) |

-----

# RUL 经典模型

**剩余使用寿命（Remaining Useful
Life，RUL）**是设备从当前时刻到失效的剩余时间。经典（非深度）方法分为**基于统计/可靠性**、**基于退化过程**、**基于物理模型**、**基于相似性**等，它们**样本需求小、可解释、能给出不确定性**，在失效样本稀少的工业场景仍是重要基线。深度方法见
[深度 RUL 预测](1592_ML_Tasks_TimeSeries_Maintenance_RULDeep.md)。

## 方法分类

| 类别        | 代表                                                                                 | 数据需求      | 特点             |
| --------- | ---------------------------------------------------------------------------------- | --------- | -------------- |
| 寿命分布（可靠性） | Weibull、对数正态；生存分析 Cox                                                              | 失效时间样本    | 不用传感器，给出总体寿命分布 |
| 退化过程      | [Wiener](1587_ML_Tasks_TimeSeries_Maintenance_DegradationWiener.md)、Gamma 过程、逆高斯过程 | 退化轨迹      | 解析 RUL 分布      |
| 状态估计（滤波）  | 卡尔曼/粒子滤波对退化状态做在线估计与外推                                                              | 退化模型 + 观测 | 在线更新，适应个体      |
| 物理模型      | 裂纹扩展（Paris 定律）、磨损模型                                                                | 机理参数      | 外推能力强，需机理      |
| 相似性（实例）方法 | 把当前轨迹与历史失效轨迹**匹配**，用最相似轨迹的寿命估计                                                     | 多条完整失效轨迹  | 非参数，简单有效       |

## Weibull 寿命分布

失效时间 $T$ 的 Weibull 分布，及基于**已运行 $t$ 仍存活**的条件剩余寿命：

$$
R(t)=\\exp\\Bigl\[-\\Bigl(\\frac{t}{\\eta}\\Bigr)^{\\beta}\\Bigr\],\\qquad
\\mathbb{E}\[\\mathrm{RUL}\\mid
T\>t\]=\\frac{1}{R(t)}\\int\_t^{\\infty}R(u),du $$

其中：

  - $R(t)$：可靠度（存活函数）；$\\eta$：尺度参数（特征寿命）；$\\beta$：形状参数
  - $\\beta\<1$：故障率递减（早期失效）；$\\beta=1$：指数分布（随机失效）；$\\beta\>1$：故障率递增（磨损失效）
  - 条件期望把"已存活到 $t$"的信息纳入：磨损型（$\\beta\>1$）设备越老，剩余期望寿命越短

## Paris 定律（物理模型示例）

裂纹长度 $a$ 的扩展速率与应力强度因子幅值 $\\Delta K$ 的幂函数成正比：

$$ \\frac{da}{dN}=C,(\\Delta K)^{m},\\qquad \\Delta
K=\\Delta\\sigma,\\sqrt{\\pi a}\\cdot Y,\\qquad
N\_{\\text{RUL}}=\\int\_{a\_t}^{a\_c}\\frac{da}{C(\\Delta K)^m} $$

其中：

  - $N$：载荷循环数；$C,m$：材料常数；$\\Delta\\sigma$：应力幅；$Y$：几何修正系数
  - $a\_t$：当前裂纹长度；$a\_c$：临界裂纹长度；积分得到**剩余循环数**，即 RUL（以循环计）
  - 参数可用在线观测（裂纹长度测量）通过粒子滤波更新

## 相似性方法

对测试轨迹 $x$，在库中找与其末段最相似的 $K$ 条历史轨迹 ${x^{(k)}}$
并**对齐时间**，用它们在对应位置的剩余寿命加权平均：

$$
\\widehat{\\mathrm{RUL}}=\\frac{\\sum\_{k}w\_k,\\mathrm{RUL}\_k}{\\sum\_kw\_k},\\qquad
w\_k=\\exp\\bigl(-d(x,x^{(k)})/\\tau\\bigr) $$

其中：

  - $d(\\cdot,\\cdot)$：轨迹距离（欧氏、DTW，见 [kNN 与
    DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)）；$\\tau$：核带宽；$\\mathrm{RUL}\_k$：第
    $k$ 条相似轨迹在匹配位置之后的剩余寿命

## 评估与注意

1.  **评分函数要不对称**：**晚预测（高估 RUL）比早预测更危险**。C-MAPSS 的 NASA 评分对晚预测惩罚更重，见
    [C-MAPSS 基准复现](1594_ML_Tasks_TimeSeries_Maintenance_CMAPSSRepro.md)。
2.  **截断**：现场数据多为**未失效的右删失**样本，必须用生存分析方法处理，不能直接丢掉。
3.  输出分布而非点值，见 [RUL
    不确定性](1593_ML_Tasks_TimeSeries_Maintenance_RULUncertainty.md)；HI
    构造见
    [健康指标构造](1588_ML_Tasks_TimeSeries_Maintenance_HealthIndicator.md)。

## Reference

  - Si et al., *Remaining useful life estimation – A review on the
    statistical data driven approaches*, European Journal of Operational
    Research, 2011
  - Paris & Erdogan, *A critical analysis of crack propagation laws*,
    Journal of Basic Engineering, 1963
  - Wang et al., *A similarity-based prognostics approach for remaining
    useful life estimation of engineered systems*, PHM 2008
