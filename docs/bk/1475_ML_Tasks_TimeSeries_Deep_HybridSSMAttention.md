-----

| Title     | ML Tasks TimeSeries Deep HybridSSMAttention            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:49:28Z`                                 |
| Updated @ | `2026-12-05T04:49:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1475) |

-----

# 混合 SSM 与注意力

**SSM**（Mamba
等）对序列长度线性、推理常数显存，但对**精确回忆**（在上下文里按内容检索）较弱；**注意力**擅长内容检索，但是平方复杂度、KV
缓存大。**混合架构**把二者交替堆叠：大部分层用 SSM 承担长程压缩，少数层用注意力做精确检索，在效率与能力之间取得折中。大模型中的
Jamba、Zamba 等都采用这一思路，见 [LM 前沿
混合架构](1177_LM_Frontier_HybridArchitecture.md)。

## 常见混合方式

| 方式          | 结构                      | 代表           |
| ----------- | ----------------------- | ------------ |
| 层间交替        | 每 $k$ 个 SSM 层插入 1 个注意力层 | Jamba（约 1:7） |
| 层内并行        | 同一层里 SSM 头与注意力头并行，再拼接   | Hymba 类      |
| 共享注意力       | 多个 SSM 层共享一个注意力块        | Zamba        |
| 局部注意力 + SSM | SSM 做全局，滑窗注意力做局部        | 多种长上下文模型     |

## 复杂度对比

$$ \\text{Transformer: }O(N^2d),\\qquad \\text{SSM: }O(Nd,n),\\qquad
\\text{混合: }O\\bigl(\\tfrac{1}{k}N^2d+Nd,n\\bigr) $$

其中：

  - $N$：序列长度；$d$：隐藏维度；$n$：SSM 状态维度；$k$：每多少层中有 1 层注意力
  - 混合模型的平方项被稀释为 $1/k$；KV 缓存也只需为注意力层保存，显存大幅下降

## 在时序上的意义

1.  **基础模型**需要长上下文与上下文内学习，混合结构是自然选择，参考
    [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)。
2.  标准预测基准的序列并不长，混合带来的收益**主要体现在效率**而非精度，需用
    [统一协议](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) 验证。
3.  决策参考：[SSM 与 Transformer
    的取舍](1285_ML_Tasks_TimeSeries_Deep_SSMvsTransformer.md)，以及
    [Mamba-2 与 SSD](1472_ML_Tasks_TimeSeries_Deep_Mamba2SSD.md) 提供的统一视角。

## Reference

  - Lieber et al., *Jamba: A Hybrid Transformer-Mamba Language Model*,
    2024
  - Glorioso et al., *Zamba: A Compact 7B SSM Hybrid Model*, 2024
  - Waleffe et al., *An Empirical Study of Mamba-based Language Models*,
    2024
