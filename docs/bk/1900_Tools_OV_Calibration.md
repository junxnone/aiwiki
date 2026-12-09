-----

| Title     | Tools OV Calibration                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:48:50Z`                                 |
| Updated @ | `2026-12-09T10:48:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1900) |

-----

# 校准数据集选择

训练后量化需要一小批校准数据，用来统计各层激活的数值范围，决定缩放因子。校准集质量直接影响量化后精度。

## 原则

  - 代表性：来自真实部署分布，覆盖各类别、光照、长度等变化。
  - 数量适中：通常几十到几百个样本足够，更多收益递减。
  - 预处理一致：必须经过与推理完全相同的预处理。
  - 不用训练全集，也不要用测试集做校准与评估，避免评估偏乐观。

## 示例

``` python
import nncf

def transform_fn(item):
    image, _ = item
    return image.numpy()

calib = nncf.Dataset(calibration_loader, transform_fn)
quantized = nncf.quantize(ov_model, calib, subset_size=300)
```

其中：

  - `nncf.Dataset` 包装数据加载器与变换函数，变换函数返回模型的输入。
  - `subset_size` 控制实际用于统计的样本数，默认值与选择见 NNCF 文档。

## 常见问题

| 现象         | 可能原因              |
| ---------- | ----------------- |
| 量化后精度大幅下降  | 校准集不代表真实分布；预处理不一致 |
| 不同校准集结果波动大 | 样本太少或含异常值         |
| 文本模型掉点     | 序列长度分布与线上不一致      |

表中是常见原因，评估方法见 [量化精度评估](1901_Tools_OV_QuantEval.md)。流程见
[训练后量化](0561_Tools_OV_NNCF_PTQ.md)。

## Reference

  - [NNCF Post-training
    Quantization](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/quantizing-models-post-training/basic-quantization-flow.html)
