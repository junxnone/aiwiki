-----

| Title     | Tools OV AWQ                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:06Z`                                 |
| Updated @ | `2026-12-09T10:49:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1908) |

-----

# 缩放估计与 AWQ

这两种方法通过调整缩放因子或权重，降低低比特量化对输出的影响。

## AWQ

AWQ（Activation-aware Weight
Quantization）观察到：少数“显著”权重通道对输出影响大。它在量化前对这些通道按激活大小放大权重，同时把激活缩小，保持乘积不变：

$$y = (W,\\mathrm{diag}(s)),(\\mathrm{diag}(s)^{-1},x)$$

其中 $W$ 是权重，$x$ 是激活，$s$ 是逐输入通道的缩放向量。放大显著通道使其量化相对误差变小，激活端的缩放可以并入前一层。

## 缩放估计

量化的缩放因子通常取最大绝对值。缩放估计（Scale Estimation）在小范围内搜索使输出误差最小的缩放因子：

$$s^\* = \\arg\\min\_{s}\\ \\lVert W x - Q(W; s),x \\rVert\_2^2$$

其中 $Q(W; s)$ 是用缩放 $s$ 量化后的权重，$x$ 来自校准数据。

## NNCF 用法

``` python
compressed = nncf.compress_weights(
    model,
    mode=nncf.CompressWeightsMode.INT4_ASYM,
    group_size=64,
    dataset=dataset,
    awq=True,
    scale_estimation=True,
)
```

其中 `awq` 与 `scale_estimation` 为开关，都需要提供数据集；可与混合精度、LoRA 修正组合，见 [LoRA
修正](1909_Tools_OV_LoraCorrection.md)。

## 注意

  - 开启后压缩耗时增加，换取更好的 4 比特精度。
  - 参数在不同 NNCF 版本中可能有调整，见 [数据感知压缩](1907_Tools_OV_DataAwareWC.md)。

## Reference

  - [Lin et al., AWQ: Activation-aware Weight
    Quantization](https://arxiv.org/abs/2306.00978)
