-----

| Title     | Tools OV BERTClassify                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:38Z`                                 |
| Updated @ | `2026-12-09T11:06:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2022) |

-----

# BERT 文本分类

用 BERT 做文本分类（情感、意图、主题）是 NLP 里最典型的部署场景。

## 导出

``` bash
optimum-cli export openvino --model bert-base-uncased-finetuned-sst2 bert_cls_ov --task text-classification
```

其中：导出目录包含 IR 与分词器配置。也可以使用 `ov.convert_model` 手动转换，见 [PyTorch
转换详解](1856_Tools_OV_ConvertPyTorch.md)。

## 推理

``` python
import numpy as np
from transformers import AutoTokenizer
import openvino as ov

tok = AutoTokenizer.from_pretrained("bert_cls_ov")
compiled = ov.Core().compile_model("bert_cls_ov/openvino_model.xml", "CPU")

enc = tok(["这部电影太棒了", "服务很差"], padding=True, truncation=True,
          max_length=128, return_tensors="np")
logits = compiled({k: enc[k] for k in ("input_ids", "attention_mask")})[0]
probs = np.exp(logits) / np.exp(logits).sum(-1, keepdims=True)
print(probs.argmax(-1))
```

其中：

  - 分词在 Python 里完成，得到 `input_ids` 与 `attention_mask`。
  - `padding=True` 让批内等长，掩码标出有效位置。
  - 输入名需与 IR 一致（有的模型还需要 `token_type_ids`）。

## 性能与精度

| 手段   | 说明                                                                          |
| ---- | --------------------------------------------------------------------------- |
| 量化   | INT8，见 [BERT 量化](1914_Tools_OV_QuantBERT.md)                                |
| 批处理  | 相近长度合批减少填充浪费                                                                |
| 动态形状 | 序列长度可变，见 [静态 Shape vs 动态 Shape](0581_Tools_OV_InputShape.md)                |
| 分词   | 可用 OpenVINO Tokenizers 放入模型，见 [分词器 tokenizers](1959_Tools_OV_Tokenizers.md) |

表说明：文本任务的瓶颈常在填充与分词，而不是模型本身。

## Reference

  - [Optimum Intel Text
    Classification](https://huggingface.co/docs/optimum/intel/openvino/inference)
