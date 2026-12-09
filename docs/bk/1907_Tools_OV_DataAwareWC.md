-----

| Title     | Tools OV DataAwareWC                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:04Z`                                 |
| Updated @ | `2026-12-09T10:49:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1907) |

-----

# 数据感知压缩

数据无关的权重压缩只看权重本身；数据感知压缩（data-aware）再用一批校准数据，观察激活，判断哪些权重对输出影响大，压缩时更细致地保护它们。

## 思路

压缩误差对输出的影响与激活有关：

$$\\Delta y = \\Delta W,x$$

其中 $W$ 是权重，$\\Delta W$ 是量化误差，$x$ 是输入激活，$\\Delta y$
是输出误差。激活大的输入通道对应的权重误差被放大，所以更值得保护。

## 用法

``` python
import nncf

dataset = nncf.Dataset(samples, transform_fn)   # 校准样本，如文本的 token 输入
compressed = nncf.compress_weights(
    model,
    mode=nncf.CompressWeightsMode.INT4_SYM,
    group_size=128,
    dataset=dataset,
)
```

其中：

  - 提供 `dataset` 后，NNCF 可启用依赖数据的算法，如混合精度分配、缩放估计、AWQ 等，见 [缩放估计与
    AWQ](1908_Tools_OV_AWQ.md)。
  - 校准数据要与目标任务分布一致，选择见 [校准数据集选择](1900_Tools_OV_Calibration.md)。

## 取舍

| 项    | 数据无关 | 数据感知 |
| ---- | ---- | ---- |
| 压缩时间 | 短    | 长    |
| 精度   | 一般   | 通常更高 |
| 需要数据 | 否    | 是    |

表说明：对 4 比特等激进压缩，数据感知通常值得。基础见 [权重压缩](0560_Tools_OV_NNCF_WC.md)。

## Reference

  - [Weight
    Compression](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/weight-compression.html)
