---
Title | ML Tasks TimeSeries Classical HiddenSemiMarkov
-- | --
Created @ | `2026-12-04T10:01:34Z`
Updated @| `2026-12-04T10:01:34Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1409)

---
# 隐半马尔可夫模型

[隐马尔可夫模型（HMM）](https://junxnone.github.io/math/#/0142_概率论_随机过程初步_隐马尔可夫模型) 的状态**停留时间**服从**几何分布**——"无记忆"：在状态中已待多久，对何时离开没有影响。许多真实过程并非如此：设备工况持续时间有典型长度、睡眠阶段有近似固定时长、用户会话有特征长度。**隐半马尔可夫模型（HSMM）**显式建模**状态持续时间分布**，可以是任意分布（泊松、负二项、Gamma 等），从而更贴近现实，也能给出更合理的**持续期预测**。本文说明与 HMM 的区别、模型结构、推断算法、持续期分布选择与应用。基础见 [马尔可夫链与平稳分布](1357_ML_Tasks_TimeSeries_Math_MarkovChain.md)。

## HMM 的几何持续期问题

HMM 的状态 $i$ 的自转移概率 $p_{ii}$ 使停留时间为：

$$
P(D=d)=p_{ii}^{\,d-1}(1-p_{ii}),\qquad d=1,2,\dots
$$

其中 $D$ 为停留步数。几何分布的**众数总是 1**，概率随 $d$ 单调递减——**与现实中常见的"典型持续期"不符**（如停留时间集中在 20±5 步）。HSMM 修复这一点。

## HSMM 的结构

HSMM 把"状态序列"拆成**状态 + 持续期**：

1. 用**状态转移矩阵** $A=(a_{ij})$，**不含自转移**（$a_{ii}=0$）选择下一个状态；
2. 为每个状态 $i$ 指定**持续期分布** $p_i(d)$（$d=1,\dots,D_{\max}$ 或参数化分布）；
3. 在状态 $i$ 停留 $d$ 步，每步按**发射分布** $b_i(y)$ 生成观测。

生成过程：

$$
S_1\sim\pi,\quad d_1\sim p_{S_1}(\cdot),\quad y_{1:d_1}\sim b_{S_1};\quad S_2\sim A(S_1,\cdot),\ d_2\sim p_{S_2}(\cdot),\ \dots
$$

其中每个"段"由（状态、持续期、该段观测）构成。当 $p_i(d)$ 取几何分布且 $a_{ii}$ 重新定义时，HSMM 退化为 HMM。

```mermaid
flowchart LR
    S1["状态 i 持续期 d 由 p_i 决定"] --> Y1["该段 d 个观测 由 b_i 生成"]
    Y1 --> T["转移到 状态 j 不能是 i"]
    T --> S2["状态 j 持续期 d 由 p_j 决定"]
    S2 --> Y2["该段 观测"]
```

图中：HSMM 以"段"为单位生成：状态 → 持续期 → 多个观测 → 转移。结论：持续期成为**一等公民**的参数，而不是转移概率的副产品。

## 常用持续期分布

| 分布 | 形状 | 适用 |
| -- | -- | -- |
| 几何 | 单调递减 | 退化为 HMM |
| **泊松（平移）** | 单峰，众数 $\approx\lambda$ | 持续期有典型长度 |
| **负二项** | 单峰、可过度离散 | 持续期变化较大 |
| **Gamma / 对数正态 / Weibull** | 连续型（离散化） | 设备寿命、停留时间 |
| 非参数（直方图） | 任意 | 数据充足 |
| 高斯（截断） | 对称单峰 | 近似固定时长（睡眠周期） |

## 推断

| 任务 | 算法 | 复杂度 |
| -- | -- | -- |
| 似然/滤波 | 扩展的**前向-后向**算法，对所有可能的持续期求和 | $O(TKD^{2}\!\!\,)$ 量级（$D$ 为最大持续期），朴素 $O(TK^2D)$ 起 |
| 参数估计 | **EM（Baum-Welch 扩展）** | 迭代 |
| 解码（最可能的状态序列） | **Viterbi 扩展** | 同上 |
| 在线推断 | 近似/截断持续期 | |
| **近似**：HMM 的"状态扩展" | 用**多个子状态**串联（Coxian/相型分布）近似任意持续期 | 把 HSMM 变成大 HMM |
| 贝叶斯 | Gibbs/HDP-HSMM，推断状态数 | |

复杂度因持续期而增加，所以通常**限定 $D_{\max}$**，或用相型分布近似以复用 HMM 工具。

## 与其他模型的比较

| 模型 | 持续期 | 区制数 | 解释 | 复杂度 |
| -- | -- | -- | -- | -- |
| HMM | 几何 | 预设 | 高 | 低 |
| **HSMM** | **任意** | 预设 | 高 | 中~高 |
| Markov switching 回归 | 几何 | 预设 | 高，见 [Markov switching 区制转换](1407_ML_Tasks_TimeSeries_Classical_MarkovSwitching.md) | 低 |
| 变点模型 | 段长隐含 | 自动 | 中，见 [变点检测 PELT 与 BOCPD](1405_ML_Tasks_TimeSeries_Classical_ChangePoint.md) | 低 |
| 状态扩展 HMM | 相型近似 | 预设 | 中 | 中 |
| 神经序列模型 | 隐含 | — | 低 | — |

## 应用

| 应用 | 说明 |
| -- | -- |
| **设备工况/退化阶段** | 阶段持续期有分布，可预测剩余持续期，见 [退化轨迹与 Wiener 过程](1587_ML_Tasks_TimeSeries_Maintenance_WienerDegradation.md)、[RUL 经典模型](1591_ML_Tasks_TimeSeries_Maintenance_ClassicalRUL.md) |
| **睡眠分期、活动识别** | 阶段有典型时长 |
| **用户行为/会话** | 页面停留时间 |
| **语音/基因序列分割** | 音素/外显子长度分布 |
| **金融波动区制** | 区制持续期更合理 |
| **故障前兆** | 异常阶段持续期 |

**预测价值**：HSMM 可预测"**当前状态还会持续多久**"——给定已停留时间 $u$，剩余持续期的条件分布：

$$
P\bigl(D=u+r\mid D>u\bigr)=\frac{p_i(u+r)}{\sum_{d>u}p_i(d)}
$$

其中 $r\ge1$ 为剩余步数；这是 HMM 做不到的（其剩余分布与 $u$ 无关）。

## 局限

- 计算更重，状态数与最大持续期大时昂贵；
- 持续期分布的选择需要数据支持；
- 一般仍是一阶状态转移；
- 状态数需预设；
- 数据短时参数不稳。

## 实务建议

1. 先拟合 HMM，**检查状态持续期的经验分布**，若明显非几何且有峰，再升级为 HSMM；
2. 用泊松/负二项等参数化分布，限制 $D_{\max}$；
3. 用交叉验证/信息准则选状态数与持续期族；
4. 推断出的状态用于**特征**或**可解释分段**，预测收益需样本外验证，见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

- [Yu, Hidden semi-Markov models (Artificial Intelligence, 2010)](https://doi.org/10.1016/j.artint.2009.11.011)
- [Murphy, Hidden semi-Markov models (HSMMs) (technical note, 2002)](https://www.cs.ubc.ca/~murphyk/Papers/segment.pdf)
- [Johnson & Willsky, Bayesian Nonparametric Hidden Semi-Markov Models (JMLR, 2013, arXiv 1203.1365)](https://arxiv.org/abs/1203.1365)

