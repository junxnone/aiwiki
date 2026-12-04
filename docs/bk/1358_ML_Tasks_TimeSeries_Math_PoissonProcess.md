-----

| Title     | ML Tasks TimeSeries Math PoissonProcess                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:28:15Z`                                 |
| Updated @ | `2026-12-04T09:28:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1358) |

-----

# 泊松过程与点过程

前面的时间序列都是**等间隔采样的数值序列**。很多数据却是**事件**：订单到达、故障发生、交易成交、告警触发、地震。事件在**连续时间**上随机出现，要建模的是**事件发生的强度**。**点过程**就是为这类数据设计的框架，**泊松过程**是最基本的一类。它是排队论、可靠性、事件序列预测与
Hawkes 过程的起点。进阶见 [Hawkes
过程](1580_ML_Tasks_TimeSeries_SpatioTemporal_Hawkes.md)、[神经点过程](1581_ML_Tasks_TimeSeries_SpatioTemporal_NeuralPointProcess.md)。

## 计数过程与强度

点过程用**计数过程** $N(t)$ 表示 $\[0,t\]$ 内事件个数。核心量是**条件强度**：

$$ \\lambda(t\\mid\\mathcal H\_t)=\\lim\_{\\Delta\\to0}\\frac{\\mathbb
E\\bigl\[N(t+\\Delta)-N(t)\\mid\\mathcal H\_t\\bigr\]}{\\Delta} $$

其中 $\\mathcal H\_t$ 为 $t$ 之前的事件历史；$\\lambda(t\\mid\\mathcal
H\_t)\\Delta$ 近似为下一个小区间 $\\Delta$ 内出现事件的概率。

## 齐次泊松过程

事件强度恒为常数 $\\lambda$，且不同区间独立：

$$ P\\bigl(N(t)=n\\bigr)=\\frac{(\\lambda t)^{n}e^{-\\lambda
t}}{n\!},\\qquad \\text{到达间隔 }\\tau\_i\\sim\\text{Exp}(\\lambda) $$

其中：

  - $N(t)$ 服从均值与方差都为 $\\lambda t$ 的**泊松分布**；
  - 相邻事件的**间隔独立同服从指数分布**，均值 $1/\\lambda$，具有无记忆性；
  - 平均事件率为 $\\lambda$。

| 性质            | 含义                                    |
| ------------- | ------------------------------------- |
| 独立增量          | 不相交时间段的事件数独立                          |
| 平稳增量          | 事件数分布只依赖区间长度                          |
| 叠加            | 独立泊松过程之和仍是泊松过程，强度相加                   |
| 稀疏化（thinning） | 以概率 $p$ 保留每个事件，得到强度 $p\\lambda$ 的泊松过程 |

## 非齐次泊松过程

强度随时间变化 $\\lambda(t)$（但与历史无关）：

$$ N(b)-N(a)\\sim\\text{Poisson}\\Bigl(\\int\_a^b\\lambda(s),\\mathrm
ds\\Bigr) $$

其中积分称为**累计强度**。适合有**日内/周内规律**的到达（如电话呼叫量在上班时间更高）。常用 $\\lambda(t)$
的参数化：分段常数、周期傅里叶展开、与协变量的对数线性关系
$\\lambda(t)=\\exp(\\boldsymbol\\beta^{\\top}\\mathbf x\_t)$。

## 似然与估计

对 $\[0,T\]$ 内观测到的事件时刻 $t\_1\<\\dots\<t\_n$，点过程的对数似然：

$$
\\ell(\\boldsymbol\\theta)=\\sum\_{i=1}^{n}\\ln\\lambda(t\_i\\mid\\mathcal
H\_{t\_i})-\\int\_0^{T}\\lambda(s\\mid\\mathcal H\_s),\\mathrm ds $$

其中第一项奖励在事件发生处强度高，第二项（补偿项）惩罚总强度过大。这是所有点过程（含 Hawkes 与神经点过程）的统一训练目标。

## 检验：时间变换定理

若模型正确，则**补偿变换**
$\\Lambda\_i=\\int\_{t\_{i-1}}^{t\_i}\\lambda(s),\\mathrm ds$
应近似独立同服从标准指数分布。因此可用 Q-Q 图、KS
检验检验强度函数是否合适，这是点过程的残差诊断工具。

## 与时间序列的联系

| 联系    | 说明                                                                   |
| ----- | -------------------------------------------------------------------- |
| 计数数据  | 对固定区间（如每小时）的事件计数，是等间隔计数序列，可用泊松/负二项回归、INAR 等模型                        |
| 到达率预测 | 强度 $\\lambda(t)$ 即"事件率"的时间序列，可用季节模型预测                                |
| 过度离散  | 实际计数方差大于均值，说明强度随机或事件聚集，需负二项或自激模型                                     |
| 事件聚集  | 余震、级联告警、订单脉冲 → Hawkes 过程                                             |
| 排队与容量 | 到达率与服务率决定延迟，见 [云运维与容量规划](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md) |

## 实务建议

1.  先看**事件间隔的分布**：近似指数则泊松合适；有记忆或聚集则用 Hawkes 等；
2.  检验方差与均值之比，判断过度离散；
3.  强度随时间变化时用非齐次模型，周期成分用傅里叶项；
4.  评估用对数似然与补偿变换诊断，而不仅是计数误差；
5.  事件序列预测与决策见
    [事件序列预测](1582_ML_Tasks_TimeSeries_SpatioTemporal_EventSequence.md)。

## Reference

  - [Daley & Vere-Jones, An Introduction to the Theory of Point
    Processes (Springer, 2003)](https://doi.org/10.1007/b97277)
  - [Cox & Isham, Point Processes (Chapman &
    Hall, 1980)](https://www.routledge.com/Point-Processes/Cox-Isham/p/book/9780412219108)
  - [Rasmussen, Temporal point processes: the conditional intensity
    function (lecture notes)](https://www.jakobgulddahl.dk/posts/)
  - [Ross, Stochastic Processes
    (Wiley, 1996)](https://www.wiley.com/en-us/Stochastic+Processes%2C+2nd+Edition-p-9780471120629)
