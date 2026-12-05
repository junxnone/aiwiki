-----

| Title     | ML Tasks TimeSeries Deep Evidential                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:34Z`                                 |
| Updated @ | `2026-12-05T04:42:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1442) |

-----

# 证据学习 Evidential

**证据学习（Evidential Deep
Learning）**让网络直接输出**分布参数的分布**，只做一次前向就同时得到预测、偶然与认知不确定性，避免集成或
MC 采样的多次推理。回归版本（Deep Evidential
Regression）输出正态—逆伽马（Normal-Inverse-Gamma，NIG）的四个参数，适合对延迟敏感的在线时序预测。

## 模型

网络输出 $(\\gamma,\\nu,\\alpha,\\beta)$，假设
$y\\sim\\mathcal{N}(\\mu,\\sigma^2)$，且
$(\\mu,\\sigma^2)\\sim\\mathrm{NIG}(\\gamma,\\nu,\\alpha,\\beta)$：

$$ \\mathbb{E}\[\\mu\]=\\gamma,\\qquad
\\underbrace{\\mathbb{E}\[\\sigma^2\]=\\frac{\\beta}{\\alpha-1}}*{\\text{aleatoric}},\\qquad
\\underbrace{\\mathrm{Var}\[\\mu\]=\\frac{\\beta}{\\nu(\\alpha-1)}}*{\\text{epistemic}}
$$

其中：

  - $\\gamma$：预测值；$\\nu$：均值的"证据"（虚拟样本数），越大认知不确定性越小
  - $\\alpha,\\beta$：逆伽马参数，决定噪声方差；约束 $\\nu\>0,\\alpha\>1,\\beta\>0$（用
    softplus 保证）
  - 训练损失 = NIG 负对数似然 + **证据正则项**（对错误预测惩罚大证据）

## 优缺点

| 方面 | 说明                                                                                                                                |
| -- | --------------------------------------------------------------------------------------------------------------------------------- |
| 优点 | 单次前向、参数少、能同时区分两类不确定性                                                                                                              |
| 缺点 | 后续研究指出其认知不确定性**未必可靠**，对正则系数敏感                                                                                                     |
| 建议 | 与 [深度集成](1441_ML_Tasks_TimeSeries_Deep_DeepEnsemble.md) 对照；用 [PIT 与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md) 检验校准 |

## 适用场景

边缘设备、流式预测、需要"我不确定就拒绝预测/告警降级"的场景。若精度与校准是第一目标，优先考虑集成或分位数方法，参见 [MC Dropout
与贝叶斯神经网络](1440_ML_Tasks_TimeSeries_Deep_MCDropoutBNN.md)。

## Reference

  - Amini, Schwarting, Soleimany & Rus, *Deep Evidential Regression*,
    NeurIPS 2020
  - Sensoy, Kaplan & Kandemir, *Evidential Deep Learning to Quantify
    Classification Uncertainty*, NeurIPS 2018
  - Meinert, Gawlikowski & Lavin, *The Unreasonable Effectiveness of
    Deep Evidential Regression*, AAAI 2023
