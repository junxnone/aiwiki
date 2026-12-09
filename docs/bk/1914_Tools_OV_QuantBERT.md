-----

| Title     | Tools OV QuantBERT                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:19Z`                                 |
| Updated @ | `2026-12-09T10:49:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1914) |

-----

# BERT 量化

Transformer 的量化要特别处理 LayerNorm、Softmax、GELU 等对精度敏感的算子。NNCF 针对
Transformer 提供 `model_type` 选项。

## 用法

``` python
import nncf, openvino as ov

def transform(batch):
    return {k: v.numpy() for k, v in batch.items()}   # input_ids, attention_mask, ...

q = nncf.quantize(
    ov.Core().read_model("bert.xml"),
    nncf.Dataset(calib_loader, transform),
    model_type=nncf.ModelType.TRANSFORMER,
    subset_size=300,
)
```

其中：

  - `model_type=TRANSFORMER`：启用 Transformer 专用的忽略规则，保留部分注意力相关算子的高精度。
  - 输入是字典，键必须与 IR 的输入名对应。

## 要点

| 问题     | 建议                                                                        |
| ------ | ------------------------------------------------------------------------- |
| 序列长度不一 | 校准数据用真实长度分布，必要时统一 padding                                                 |
| 动态形状   | 量化时用具体形状的数据，运行时保持动态，见 [静态 Shape vs 动态 Shape](0581_Tools_OV_InputShape.md) |
| 掉点明显   | 用 [带精度控制的量化](1902_Tools_OV_AccuracyAware.md)                              |

表说明：文本任务对序列长度分布敏感，校准数据分布要接近线上。

## 评估

在对应任务（分类、问答）的验证集上比较 FP32 与 INT8 的指标，方法见
[量化精度评估](1901_Tools_OV_QuantEval.md)。

## Reference

  - [NNCF Quantization of
    Transformers](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/quantizing-models-post-training/basic-quantization-flow.html)
