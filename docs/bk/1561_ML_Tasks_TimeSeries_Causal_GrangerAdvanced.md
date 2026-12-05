-----

| Title     | ML Tasks TimeSeries Causal GrangerAdvanced             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:14:54Z`                                 |
| Updated @ | `2026-12-05T05:14:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1561) |

-----

# 格兰杰因果进阶

**格兰杰因果（Granger causality）**的核心思想：若**加入 $X$ 的过去**能显著改善对 $Y$ 的预测（相对只用 $Y$
自身过去），则称 $X$ **格兰杰引起** $Y$。它是**预测意义上的因果**，而不是干预意义上的因果。基础的检验方法见
[格兰杰因果检验](1364_ML_Tasks_TimeSeries_Math_GrangerTest.md)；本文讨论其**假设、多变量扩展与常见陷阱**。

## 检验形式

比较受限模型与非受限模型：

$$ \\text{受限：}\\
y\_t=\\sum\_{i=1}^{p}a\_iy\_{t-i}+\\varepsilon\_t;\\qquad \\text{非受限：}\\
y\_t=\\sum\_{i=1}^{p}a\_iy\_{t-i}+\\sum\_{i=1}^{p}b\_ix\_{t-i}+\\varepsilon\_t';\\qquad
H\_0:\\ b\_1=\\dots=b\_p=0 $$

其中：

  - $p$：滞后阶数（用 AIC/BIC 选择）；$a\_i,b\_i$：自回归与交叉回归系数
  - 用 $F$ 检验或似然比检验比较两者的残差平方和；拒绝 $H\_0$ 即认为 $X$ 格兰杰引起 $Y$
  - 要求序列**平稳**：非平稳序列需先差分，或使用 Toda–Yamamoto 方法处理（对单位根鲁棒）

## 多变量与条件格兰杰

只用两个变量会受**混淆变量**影响：$Z$ 同时驱动 $X$ 和 $Y$ 会产生虚假的格兰杰因果。**条件格兰杰因果**把其余变量 $Z$
的历史也放入两个模型：

$$ y\_t=\\sum\_i a\_iy\_{t-i}+\\sum\_i c\_iz\_{t-i}+\\sum\_i
b\_ix\_{t-i}+\\varepsilon\_t $$

其中：

  - $z\_{t-i}$：条件变量（其余所有变量或一组相关变量）；$b\_i$ 是在控制了 $Z$ 之后 $X$ 的交叉效应
  - 变量多时参数数量随之增长，用**稀疏估计（Lasso）**或**神经网络**扩展，见
    [神经格兰杰](1565_ML_Tasks_TimeSeries_Causal_NeuralGranger.md)

## 常见陷阱

| 问题   | 说明                      | 对策                                                             |
| ---- | ----------------------- | -------------------------------------------------------------- |
| 混淆变量 | 未观测的共同原因                | 无法彻底消除；用领域知识与敏感性分析                                             |
| 采样频率 | 采样太粗会丢失真实时滞；子采样可引入虚假/漏检 | 使用足够高的采样率，或用连续时间方法                                             |
| 瞬时效应 | 同期因果无法用滞后检验识别           | 需 [VAR-LiNGAM](1564_ML_Tasks_TimeSeries_Causal_VARLiNGAM.md) 等 |
| 非线性  | 线性检验漏掉非线性关系             | 非线性/核方法/神经网络                                                   |
| 多重检验 | 变量很多时假阳性累积              | FDR 校正                                                         |

## 实践建议

1.  把格兰杰因果当作\*\*"X 对预测 Y 有用"**的证据，而非"X 导致 Y"；作为**特征筛选**与**假设生成\*\*很有价值。
2.  更严格的因果发现用 [PCMCI 与
    tigramite](1562_ML_Tasks_TimeSeries_Causal_PCMCI.md)；信息论视角见
    [传递熵](1563_ML_Tasks_TimeSeries_Causal_TransferEntropy.md)。
3.  在异常根因分析里的使用见
    [因果异常传播](1515_ML_Tasks_TimeSeries_Anomaly_CausalPropagation.md)；预测模型中的使用见
    [VAR 向量自回归](1244_ML_Tasks_TimeSeries_Classical_VAR.md)。

## Reference

  - Granger, *Investigating Causal Relations by Econometric Models and
    Cross-spectral Methods*, Econometrica, 1969
  - Toda & Yamamoto, *Statistical inference in vector autoregressions
    with possibly integrated processes*, Journal of Econometrics, 1995
  - Geweke, *Measurement of Linear Dependence and Feedback Between
    Multiple Time Series*, JASA, 1982
