-----

| Title     | ML Tasks TimeSeries Generative SSSD                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:51:58Z`                                 |
| Updated @ | `2026-12-05T04:51:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1485) |

-----

# SSSD 结构化状态空间扩散

**SSSD（Structured State Space Diffusion）**把扩散模型的去噪网络换成
**S4（结构化状态空间）**层：S4 对长序列有**线性复杂度与长程依赖**能力，因此 SSSD
在**长序列的插补与预测**上比以 Transformer 或卷积为骨干的 CSDI、DiffWave
式模型更有效。它同时支持**随机缺失、区块缺失、预测**三种场景，只是条件掩码不同。

## 结构

SSSD 沿用 DiffWave 的残差块，但把膨胀卷积替换为 S4：

``` mermaid
flowchart LR
    XT["加噪序列 x_k"] --> IN["输入投影"]
    K["扩散步 k 嵌入"] --> RB
    COND["条件 观测值 + 掩码"] --> RB
    IN --> RB["残差块 x N : S4 层 + 条件注入"]
    RB --> OUT["输出投影 预测噪声"]
```

图中：加噪序列、扩散步嵌入以及条件（已观测值与掩码）一起进入若干残差块，块内用 S4 层建模时间依赖；输出对噪声的估计。结论：S4
让每个块覆盖很长的时间范围，不必堆叠很深的卷积。

## S4 层的作用

S4 把序列映射写成连续系统离散化后的卷积：

$$ y=\\bar K \* x,\\qquad \\bar K=\\bigl(C\\bar B,\\ C\\bar A\\bar B,\\
\\dots,\\ C\\bar A^{L-1}\\bar B\\bigr) $$

其中：

  - $\\bar A,\\bar B,C$：离散化后的状态矩阵（$A$ 取 HiPPO 结构以保长记忆）；$\\bar K$：长度为 $L$
    的卷积核，可用 FFT 高效计算
  - 因此训练为 $O(L\\log L)$，推理可切换为循环形式，见
    [S4](0642_ML_Tasks_TimeSeries_Deep_S4.md)

## 任务设置

| 场景     | 条件掩码    | 说明                                                                    |
| ------ | ------- | --------------------------------------------------------------------- |
| 随机缺失插补 | 随机点掩码   | 与 [CSDI](0647_ML_Tasks_TimeSeries_Generative_CSDI.md) 对应              |
| 区块缺失   | 连续片段缺失  | 更难，需要长程依赖，S4 优势明显                                                     |
| 预测     | 未来窗口全掩码 | 等价于条件生成，见 [TimeDiff](1484_ML_Tasks_TimeSeries_Generative_TimeDiff.md) |

评估要在 [掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md) 下比较
MAE/RMSE 与概率指标；也要注意扩散采样的耗时问题（需多步去噪）。

## Reference

  - Alcaraz & Strodthoff, *Diffusion-based Time Series Imputation and
    Forecasting with Structured State Space Models*, TMLR 2023
  - Kong et al., *DiffWave: A Versatile Diffusion Model for Audio
    Synthesis*, ICLR 2021
  - Gu, Goel & Ré, *Efficiently Modeling Long Sequences with Structured
    State Spaces*, ICLR 2022
