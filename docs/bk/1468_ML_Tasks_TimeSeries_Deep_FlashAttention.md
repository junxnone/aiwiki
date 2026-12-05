-----

| Title     | ML Tasks TimeSeries Deep FlashAttention                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:48:50Z`                                 |
| Updated @ | `2026-12-05T04:48:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1468) |

-----

# FlashAttention 与长序列训练

**FlashAttention** 不改变注意力的数学结果，而是通过**分块计算与 IO 感知**避免把 $N\\times N$
注意力矩阵写入显存，使注意力**精确**且更快、显存线性增长。它让原本需要稀疏或近似的长序列场景（高频传感器、长回看窗口）可以直接用标准注意力，是长序列训练的基础设施，与
[稀疏与线性注意力](1467_ML_Tasks_TimeSeries_Deep_SparseLinearAttention.md) 互补。

## 核心思想

GPU 的瓶颈常在**显存读写**而非算力。标准实现要把 $S=QK^{\\top}$ 与 $P=\\mathrm{softmax}(S)$
写回 HBM。FlashAttention 把 $Q,K,V$ 分块载入片上 SRAM，用**在线 softmax**逐块累积：

$$ m^{\\text{new}}=\\max(m,\\tilde m),\\quad
\\ell^{\\text{new}}=e^{m-m^{\\text{new}}}\\ell+e^{\\tilde
m-m^{\\text{new}}}\\tilde\\ell,\\quad
O^{\\text{new}}=\\frac{e^{m-m^{\\text{new}}}\\ell,O+e^{\\tilde
m-m^{\\text{new}}}\\tilde P V}{\\ell^{\\text{new}}} $$

其中：

  - $m,\\ell,O$：已处理的块累积得到的行最大值、softmax 分母与输出；$\\tilde
    m,\\tilde\\ell,\\tilde PV$：当前块的对应量
  - 通过重新缩放，保证最终结果等于完整 softmax 注意力的**精确**结果
  - 显存占用与序列长度 $N$ 成**线性**关系，计算仍为 $O(N^2)$

## 在时序里的使用

| 场景                        | 说明                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------ |
| 长回看窗口                     | 回看 $L=2048$ 以上、patch 数多时，显存下降明显                                                            |
| 多变量 token（iTransformer 式） | 变量数多时注意力矩阵变大                                                                               |
| 基础模型预训练                   | 上下文长度达到数千，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)         |
| 训练配套                      | 配合 [PyTorch AMP](0596_Tools_Pytorch_Speed_AMP.md) 与 [DDP](0597_Tools_Pytorch_mGPUs_DDP.md) |

在 PyTorch 中可直接使用
`torch.nn.functional.scaled_dot_product_attention`，它会在条件满足时调用
FlashAttention 内核。

## 注意

  - 对短序列（几十个 token）收益有限；先看真实瓶颈，再优化。
  - 带自定义偏置（如相对位置偏置、因果+填充掩码）时需要确认内核支持；见 [RoPE
    与相对位置编码](1469_ML_Tasks_TimeSeries_Deep_RoPE.md)。
  - 复杂度仍是平方，**真正的线性**需靠线性注意力或 SSM，见
    [Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)。

## Reference

  - Dao et al., *FlashAttention: Fast and Memory-Efficient Exact
    Attention with IO-Awareness*, NeurIPS 2022
  - Dao, *FlashAttention-2: Faster Attention with Better Parallelism and
    Work Partitioning*, ICLR 2024
  - Milakov & Gimelshein, *Online normalizer calculation for softmax*,
    2018
