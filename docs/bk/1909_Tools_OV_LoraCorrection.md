-----

| Title     | Tools OV LoraCorrection                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:09Z`                                 |
| Updated @ | `2026-12-09T10:49:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1909) |

-----

# LoRA 修正

LoRA 修正（LoRA Correction）用低秩矩阵补偿权重压缩带来的误差：压缩后的权重加上一个小的低秩项，使输出更接近原模型。

## 思路

设原权重为 $W$，量化后为 $\\hat{W}$，误差为 $E = W - \\hat{W}$。对 $E$ 做低秩近似：

$$E \\approx A B,\\quad A \\in \\mathbb{R}^{m \\times r},\\ B \\in
\\mathbb{R}^{r \\times n},\\ r \\ll \\min(m, n)$$

其中 $m, n$ 是权重的形状，$r$ 是秩。推理时输出为：

$$y = \\hat{W}x + A,(B,x)$$

其中 $A, B$ 以较高精度存储，参数量很小，额外计算也很小。

## NNCF 用法

``` python
compressed = nncf.compress_weights(
    model,
    mode=nncf.CompressWeightsMode.INT4_SYM,
    group_size=128,
    dataset=dataset,
    lora_correction=True,
)
```

其中：

  - 需要数据集，用校准数据确定低秩项。
  - 这是后训练方法，不需要反向传播训练；其与微调式的 QLoRA 不同。

## 取舍

  - 优点：改善 4 比特精度。
  - 代价：压缩耗时、少量额外存储与计算。
  - 可与 [缩放估计与 AWQ](1908_Tools_OV_AWQ.md) 组合，基础见 [4
    比特权重压缩](1905_Tools_OV_Int4.md)。

## Reference

  - [Weight
    Compression](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/weight-compression.html)
