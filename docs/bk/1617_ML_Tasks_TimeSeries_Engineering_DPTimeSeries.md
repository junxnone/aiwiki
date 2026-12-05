-----

| Title     | ML Tasks TimeSeries Engineering DPTimeSeries           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:32:52Z`                                 |
| Updated @ | `2026-12-05T05:32:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1617) |

-----

# 差分隐私与时序

时序数据常含**高度敏感的个体信息**：智能电表泄露**作息**，GPS
轨迹泄露**行踪**，心电泄露**健康状况**。**差分隐私（DP）**提供**可量化的数学隐私保证**。时序给
DP 带来了**独特的难点**：数据**强相关**，**一个个体贡献很多时间点**，且**持续发布**会累计隐私损失。本文聚焦"**时序数据上的
DP**"，生成合成数据的做法见
[差分隐私合成](1487_ML_Tasks_TimeSeries_Generative_DPSynthetic.md)。

## 隐私单位：事件级 vs 用户级

DP 的关键是**相邻数据集如何定义**：

| 粒度                   | 相邻数据集             | 保护的内容    | 难度               |
| -------------------- | ----------------- | -------- | ---------------- |
| **事件级（event-level）** | 相差**一个时间点**的取值    | 单个读数     | 噪声小，但**不保护整段行为** |
| **用户级（user-level）**  | 相差**一个用户的全部数据**   | 用户是否存在   | 噪声大（灵敏度 ∝ 用户贡献量） |
| $w$-事件级              | 相差任意长度 $w$ 的窗口内事件 | 一段时间内的行为 | 折中               |

对强相关序列，事件级保证**可能形同虚设**——攻击者可通过相关性从邻近点恢复被扰动点。

## 发布流式统计：基本机制

以**计数/求和**为例，**Laplace 机制**：

$$ \\tilde q=q(D)+\\mathrm{Lap}\\Bigl(\\frac{\\Delta
q}{\\varepsilon}\\Bigr),\\qquad \\Delta q=\\max\_{D\\sim
D'}\\bigl|q(D)-q(D')\\bigr| $$

其中：

  - $q(D)$：查询（如某时间窗内的总用电量）；$\\Delta q$：**全局灵敏度**——相邻数据集下查询的最大变化
  - $\\mathrm{Lap}(b)$：尺度为 $b$
    的拉普拉斯噪声；$\\varepsilon$：隐私预算，**越小越隐私**，噪声越大
  - 用户级保护时需要**裁剪**每个用户的贡献上限 $C$，使灵敏度有界，$\\Delta q\\le C$

## 持续发布与预算累计

对每个时间步都发布一次，由**组合定理**，总预算随步数累积：

$$ \\varepsilon\_{\\text{total}}\\ \\le\\ T,\\varepsilon\\ \\
\\text{(基本组合)},\\qquad \\varepsilon\_{\\text{total}}\\approx
O\\bigl(\\varepsilon\\sqrt{T\\ln(1/\\delta)}\\bigr)\\ \\ \\text{(高级组合)}
$$

其中：

  - $T$：发布次数；$\\varepsilon$：每次的预算；$\\delta$：失败概率
  - 朴素逐点发布使噪声随 $T$ 线性累积；\*\*二叉树机制（binary tree / 差分聚合）\*\*把前缀和的噪声降到
    $O(\\log^{3/2}T)$ 量级，是流式 DP 的关键技术

## 在预测建模中的使用

| 场景            | 做法                                                                                                   |
| ------------- | ---------------------------------------------------------------------------------------------------- |
| **DP 训练预测模型** | DP-SGD：逐样本梯度裁剪 + 噪声；样本应是**用户级**单位，见 [差分隐私合成](1487_ML_Tasks_TimeSeries_Generative_DPSynthetic.md) 的公式 |
| 联邦 + DP       | 本地裁剪加噪后再聚合，见 [联邦学习与时序](1616_ML_Tasks_TimeSeries_Engineering_Federated.md)                            |
| 发布汇总统计        | 对聚合负荷、计数加噪后发布（隐私友好的看板）                                                                               |
| 特征层面          | 对特征做 DP 估计后再建模                                                                                       |

**效用代价**：噪声会降低预测精度，尤其是**小群体或高分辨率**时；需用
[回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md) 评估隐私—效用曲线。

## 常见误区

1.  **只加噪声不裁剪**，灵敏度无界，保证无效。
2.  **忽略相关性**：相邻时间点强相关，事件级 DP 保护不了模式。
3.  **忽略预算累计**：多次发布/多次训练的 $\\varepsilon$ 要累加计算。
4.  **DP ≠ 合规完成**：还要考虑访问控制、审计与法律要求，见
    [数据合规与审计](1619_ML_Tasks_TimeSeries_Engineering_Compliance.md)。

## Reference

  - Dwork, McSherry, Nissim & Smith, *Calibrating Noise to Sensitivity
    in Private Data Analysis*, TCC 2006
  - Dwork, Naor, Pitassi & Rothblum, *Differential Privacy Under
    Continual Observation*, STOC 2010
  - Abadi et al., *Deep Learning with Differential Privacy*, CCS 2016
  - Rastogi & Nath, *Differentially Private Aggregation of Distributed
    Time-Series with Transformation and Encryption*, SIGMOD 2010
