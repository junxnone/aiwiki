-----

| Title     | Tools OV StringTensor                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:46Z`                                 |
| Updated @ | `2026-12-09T10:43:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1867) |

-----

# 字符串张量

NLP 与语音相关模型常把分词器（tokenizer）也放进模型里，这时输入是字符串。OpenVINO 提供字符串类型的张量，配合
OpenVINO Tokenizers 扩展使用。

## 使用

``` python
import numpy as np
import openvino as ov
import openvino_tokenizers  # 注册扩展

core = ov.Core()
compiled = core.compile_model("tokenizer.xml", "CPU")
out = compiled(np.array(["hello world"]))
```

其中：

  - `openvino_tokenizers` 提供字符串处理算子，导入后才能读取含这些算子的模型。
  - 字符串张量在 Python 里用 NumPy 字符串数组表示，在 C++ 里是 `ov::Tensor` 的 `string`
    元素类型。

## 与分词器

HuggingFace 分词器可转换成 OpenVINO 模型：

``` python
from openvino_tokenizers import convert_tokenizer
ov_tok = convert_tokenizer(hf_tokenizer)
```

转换后的分词器像普通模型一样编译到 CPU 运行；GenAI 内部也用同样机制，见
[GenAI](0946_Tools_OV_GenAI.md)。

## 注意

  - 字符串张量只能在 CPU 上处理，其余设备跑神经网络部分。
  - 分词器与语言模型的版本要配套，否则 id 对不上。

## Reference

  - [OpenVINO
    Tokenizers](https://github.com/openvinotoolkit/openvino_tokenizers)
