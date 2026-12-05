-----

| Title     | ML Tasks TimeSeries Deep CATS                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:48:34Z`                                 |
| Updated @ | `2026-12-05T04:48:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1465) |

-----

# CATS 与交叉注意力

**CATS（Cross-Attention-only Time Series
transformer）**提出一个反直觉的观点：在时序预测里，**自注意力可能并不必要**。它去掉自注意力，只保留**交叉注意力**，并把\*\*未来时间的可学习"预测查询（horizon
queries）"\*\*作为 Query，让它们去查询历史
patch（Key/Value）。结果是参数更少、计算更省，但在标准基准上仍有竞争力。这与
[MLP 与 Transformer
之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md) 的争论是一致的。

## 结构

$$ \\hat
Y=\\mathrm{softmax}\!\\Bigl(\\frac{Q\_{\\text{future}}K\_{\\text{past}}^{\\top}}{\\sqrt
d}\\Bigr)V\_{\\text{past}} $$

其中：

  - $Q\_{\\text{future}}\\in\\mathbb{R}^{H\\times
    d}$：**可学习**的未来位置查询，每个预测步一个，不依赖输入
  - $K\_{\\text{past}},V\_{\\text{past}}$：由历史 patch 嵌入得到的键与值
  - $d$：特征维度；$\\hat Y$：每个未来步从历史中"汇聚"得到的表示，再经线性头输出数值
  - 没有历史 token 之间的自注意力，复杂度由 $O(N^2)$ 变为 $O(HN)$

## 设计要点

| 设计       | 说明                         |
| -------- | -------------------------- |
| 只用交叉注意力  | 去掉编码器自注意力，大幅减少参数与计算        |
| 未来查询共享   | 所有变量共享同一组查询（通道独立），参数与变量数无关 |
| Patch 输入 | 与 PatchTST 一致，对序列做 patch 化 |

## 意义

  - 支持"注意力的主要价值来自**时间步之间的对齐**，而非 token 间的自交互"这一假设，也是对 [Transformer
    预测的失败案例](1471_ML_Tasks_TimeSeries_Deep_TransformerFailure.md)
    的补充。
  - 局限：未来查询是静态的，对依赖输入的复杂动态建模有限；需要在统一协议下对比，见
    [长期预测基准协议](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。
  - 相关：[Basisformer](1466_ML_Tasks_TimeSeries_Deep_Basisformer.md)
    使用学习到的基底与历史/未来对齐。

## Reference

  - Lu et al., *CATS: Are Self-Attentions Effective for Time Series
    Forecasting?*, NeurIPS 2024
  - Vaswani et al., *Attention Is All You Need*, NeurIPS 2017
