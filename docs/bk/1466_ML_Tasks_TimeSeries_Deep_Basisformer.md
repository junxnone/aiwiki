-----

| Title     | ML Tasks TimeSeries Deep Basisformer                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:48:39Z`                                 |
| Updated @ | `2026-12-05T04:48:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1466) |

-----

# Basisformer

**Basisformer**
为预测任务引入**可学习、可解释的基底（basis）**：从历史和未来两侧用**对比学习**学出一组自适应基底，再让历史窗口与未来窗口分别与基底做注意力对齐，最后用"基底系数的映射"完成预测。直觉是：未来走势可以由一组从数据中学到的"典型形态"线性组合得到，而注意力负责选择组合系数。思路与
[N-BEATS](0628_ML_Tasks_TimeSeries_Deep_NBEATS.md)
的基扩展、[TimeBase](1460_ML_Tasks_TimeSeries_Deep_TimeBase.md)
的基底压缩相通。

## 流程

1.  **基底学习**：一组可学习向量 ${b\_k}$，通过对比学习使历史与未来在基底空间中对齐；
2.  **系数计算**：历史窗口对基底做注意力，得到系数 $a\_k$；
3.  **预测**：把历史系数映射为未来系数，再用未来侧的基底重建。

$$ \\alpha\_k^{\\text{hist}}=\\frac{\\exp\\langle
q\_{\\text{hist}},b\_k\\rangle}{\\sum\_j\\exp\\langle
q\_{\\text{hist}},b\_j\\rangle},\\qquad \\hat y=\\sum\_k
\\alpha\_k^{\\text{fut}},b\_k^{\\text{fut}},\\quad
\\alpha^{\\text{fut}}=\\phi(\\alpha^{\\text{hist}}) $$

其中：

  - $b\_k$：第 $k$ 个基底（历史侧与未来侧各有对应部分）；$\\alpha^{\\text{hist}}\_k$：历史窗口在基底
    $k$ 上的注意力系数
  - $\\phi$：把历史系数映射为未来系数的变换；$\\hat y$：未来基底的加权和
  - 以上为简化写法，具体网络结构与损失（含对比项）以论文为准

## 特点

| 方面   | 说明                             |
| ---- | ------------------------------ |
| 可解释  | 基底可以可视化为"典型波形"，系数反映当前窗口与哪种形态相近 |
| 通道共享 | 基底在序列与变量间共享，有利于迁移与小样本          |
| 局限   | 基底数量与对比学习超参数需要调节；对一次性事件建模有限    |

与 [CATS](1465_ML_Tasks_TimeSeries_Deep_CATS.md) 对比：CATS
用学习的未来查询汇聚历史信息，Basisformer
用学习的基底重建未来。二者都在尝试**简化注意力的作用**。评估时请遵循统一协议并报告
[随机种子方差](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)。

## Reference

  - Ni et al., *BasisFormer: Attention-based Time Series Forecasting
    with Learnable and Interpretable Basis*, NeurIPS 2023
  - Oreshkin et al., *N-BEATS: Neural basis expansion analysis for
    interpretable time series forecasting*, ICLR 2020
