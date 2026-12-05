-----

| Title     | ML Tasks TimeSeries Causal PCMCI                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:14:59Z`                                 |
| Updated @ | `2026-12-05T05:14:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1562) |

-----

# PCMCI 与 tigramite

**PCMCI** 是针对**高维、自相关强**的时序设计的**因果发现**方法，由 Runge 等人提出，实现于 Python 包
**tigramite**。它分两步：**PC 步**（用条件独立性检验为每个变量筛出少量候选父节点，大幅降维）和 **MCI
步**（对每个候选链接做**同时条件于双方父节点**的检验，**控制自相关造成的虚假相关**并提高检测力）。它输出带**时滞**的**有向因果图**。

## 两步法

``` mermaid
flowchart LR
    D["多变量时序 + 最大滞后 tau_max"] --> PC["PC 步 条件独立检验 筛候选父节点"]
    PC --> P["每个变量的候选父集合"]
    P --> MCI["MCI 步 条件于双方父节点 检验每条链接"]
    MCI --> G["带时滞的因果图 + 链接强度 + p 值"]
```

图中：先用 PC
算法的迭代条件独立性检验，把每个变量可能的父节点缩小到一个小集合；然后对每个候选链接再做一次检验，同时条件化于**两端各自的父节点**。结论：第一步降维、第二步降假阳性。

## MCI 检验

对链接 $X\_{t-\\tau}\\to Y\_t$，在 $Y\_t$ 与 $X\_{t-\\tau}$ 各自父节点条件下检验条件独立：

$$ X\_{t-\\tau}\\ \\perp\!\!\!\\perp\\ Y\_t\\ \\Big|\\
\\hat{\\mathcal{P}}(Y\_t)\\setminus{X\_{t-\\tau}},\\ \\
\\hat{\\mathcal{P}}(X\_{t-\\tau}) $$

其中：

  - $\\hat{\\mathcal{P}}(Y\_t)$：PC 步得到的 $Y\_t$
    的估计父集合；$\\hat{\\mathcal{P}}(X\_{t-\\tau})$：$X\_{t-\\tau}$（即
    $X$ 在更早时刻）的父集合
  - 条件于 $X\_{t-\\tau}$ 自己的父节点，用来**吸收其自相关**，避免把"同一过程的惯性"误认为因果
  - 检验统计量可用偏相关（线性）、条件互信息（非线性）等；输出每条链接的强度与 $p$ 值（需多重检验校正）

## 假设与适用

| 假设           | 说明                              |
| ------------ | ------------------------------- |
| 因果充分性        | 没有未观测的共同原因（PCMCI+ 与 LPCMCI 可放宽） |
| 因果马尔可夫 + 忠实性 | 图结构与条件独立性一一对应                   |
| 平稳性          | 因果结构不随时间变化                      |
| 时滞上限         | 需要设定 $\\tau\_{\\max}$           |

## 变体与使用

| 变体     | 特点                                    |
| ------ | ------------------------------------- |
| PCMCI  | 仅滞后因果                                 |
| PCMCI+ | 同时识别**同期**（瞬时）链接                      |
| LPCMCI | 允许**潜在混淆**                            |
| 检验选择   | `ParCorr`（线性）、`GPDC`、`CMIknn`（非线性，较慢） |

1.  先画时序与自相关，必要时**去趋势、去季节**，见 [STL
    分解](1230_ML_Tasks_TimeSeries_Data_STL.md)。
2.  $\\tau\_{\\max}$ 与显著性水平通过敏感性分析确定；结果应视为**假设**，用领域知识核对。
3.  与
    [格兰杰因果进阶](1561_ML_Tasks_TimeSeries_Causal_GrangerAdvanced.md)、[传递熵](1563_ML_Tasks_TimeSeries_Causal_TransferEntropy.md)
    对比；用于根因分析见
    [因果异常传播](1515_ML_Tasks_TimeSeries_Anomaly_CausalPropagation.md)。

## Reference

  - Runge et al., *Detecting and quantifying causal associations in
    large nonlinear time series datasets*, Science Advances, 2019
  - Runge, *Discovering contemporaneous and lagged causal relations in
    autocorrelated nonlinear time series datasets (PCMCI+)*, UAI 2020
  - tigramite 官方文档：<https://jakobrunge.github.io/tigramite/>
