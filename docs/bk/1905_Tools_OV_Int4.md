-----

| Title     | Tools OV Int4                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:00Z`                                 |
| Updated @ | `2026-12-09T10:49:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1905) |

-----

# 4 比特权重压缩

大语言模型的内存与带宽主要消耗在权重上。把权重压到 4 比特，模型体积约为 FP16 的四分之一，在带宽受限的设备上推理明显加速。

## 用法

``` python
import nncf
import openvino as ov

model = ov.Core().read_model("model.xml")
compressed = nncf.compress_weights(
    model,
    mode=nncf.CompressWeightsMode.INT4_SYM,
    group_size=128,
    ratio=0.8,
)
ov.save_model(compressed, "model_int4.xml")
```

其中：

  - `mode`：`INT4_SYM` 为对称，`INT4_ASYM` 为非对称，见
    [对称与非对称量化](1898_Tools_OV_SymAsym.md)。
  - `group_size`：分组大小，常用 128 或 64，见
    [量化粒度](1899_Tools_OV_Granularity.md)。
  - `ratio`：4 比特权重所占比例，其余层保持 8 比特；敏感层如首尾层用 8 比特可保精度。

## 精度改善手段

| 方法      | 作用                                                    |
| ------- | ----------------------------------------------------- |
| 数据感知    | 用校准数据考虑激活的影响，见 [数据感知压缩](1907_Tools_OV_DataAwareWC.md) |
| AWQ     | 保护显著权重，见 [缩放估计与 AWQ](1908_Tools_OV_AWQ.md)            |
| 缩放估计    | 优化缩放因子                                                |
| LoRA 修正 | 见 [LoRA 修正](1909_Tools_OV_LoraCorrection.md)          |

表中方法可组合使用，代价是压缩时间更长。

## 注意

  - 4 比特对小模型精度影响更大，需要评估。
  - 基础介绍见 [权重压缩](0560_Tools_OV_NNCF_WC.md)，实战见 [LLM INT4
    实战](1916_Tools_OV_LLMInt4.md)。

## Reference

  - [Weight
    Compression](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/weight-compression.html)
