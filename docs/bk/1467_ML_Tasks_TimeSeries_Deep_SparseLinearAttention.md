-----

| Title     | ML Tasks TimeSeries Deep SparseLinearAttention         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:48:44Z`                                 |
| Updated @ | `2026-12-05T04:48:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1467) |

-----

# 稀疏与线性注意力 时序

标准自注意力的复杂度是
$O(N^2)$。时序（尤其是长序列、高采样率）很快就会让它不可承受，于是出现两条降复杂度的路线：**稀疏注意力**（只算部分位置对）与**线性注意力**（改写注意力使复杂度变为
$O(N)$）。长期预测早期的 Informer、Reformer、Pyraformer 等基本都在这条线上，见
[Informer](0635_ML_Tasks_TimeSeries_Deep_Informer.md)、[Reformer](0670_ML_Tasks_TimeSeries_Deep_Reformer.md)、[Pyraformer](0684_ML_Tasks_TimeSeries_Deep_Pyraformer.md)。

## 两条路线

| 路线      | 做法                       | 时序代表                                                              |
| ------- | ------------------------ | ----------------------------------------------------------------- |
| 稀疏注意力   | 局部窗口、膨胀、随机、ProbSparse 等  | LogTrans、Informer                                                 |
| 局部敏感哈希  | 把相似的 query/key 分到同一桶     | Reformer                                                          |
| 金字塔/层次  | 多分辨率连接，路径长度 $O(\\log N)$ | Pyraformer                                                        |
| 线性注意力   | 用核特征映射改变计算顺序             | Performer、Linear Transformer                                      |
| Patch 化 | 缩短 token 数，$N\\to N/P$   | PatchTST（见 [PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)） |

## 线性注意力的公式

标准注意力 $\\mathrm{softmax}(QK^{\\top})V$ 先算 $N\\times N$ 矩阵。用特征映射 $\\phi$
近似指数核后，可以改变结合顺序：

$$ \\mathrm{Attn}(Q,K,V)\_i=\\frac{\\phi(q\_i)^{\\top}\\bigl(\\sum\_j
\\phi(k\_j)v\_j^{\\top}\\bigr)}{\\phi(q\_i)^{\\top}\\sum\_j \\phi(k\_j)}
$$

其中：

  - $q\_i,k\_j,v\_j$：第 $i$ 个 query、第 $j$ 个 key 与
    value；$\\phi(\\cdot)$：正特征映射（如 $\\mathrm{elu}+1$ 或随机特征）
  - 括号里的 $\\sum\_j\\phi(k\_j)v\_j^{\\top}$ 只需算一次，所以总复杂度是 $O(N
    d^2)$，对序列长度**线性**
  - 这也正是 [线性注意力](1171_LM_Frontier_LinearAttention.md) 与
    [RWKV](1173_LM_Frontier_RWKV.md)、[Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)
    之间的联系

## 实践结论

1.  **Patch 化往往比稀疏化更有效**，因为它直接缩短序列长度并保留语义，见 [Token
    化](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md)。
2.  许多稀疏/线性注意力在长期预测上并未稳定击败线性基线，见 [Transformer
    预测的失败案例](1471_ML_Tasks_TimeSeries_Deep_TransformerFailure.md)。
3.  序列真的很长（传感器高频、日志）时，才值得用稀疏/线性或
    [FlashAttention](1468_ML_Tasks_TimeSeries_Deep_FlashAttention.md)
    这类**精确但高效**的实现。

## Reference

  - Child et al., *Generating Long Sequences with Sparse Transformers*,
    2019
  - Katharopoulos et al., *Transformers are RNNs: Fast Autoregressive
    Transformers with Linear Attention*, ICML 2020
  - Choromanski et al., *Rethinking Attention with Performers*, ICLR
    2021
  - Zhou et al., *Informer*, AAAI 2021
