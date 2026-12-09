-----

| Title     | Tools OV Tokenizers                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:44Z`                                 |
| Updated @ | `2026-12-09T10:57:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1959) |

-----

# 分词器 tokenizers

语言模型的输入是 token id 序列，不是文本。分词器负责文本与 id 的互相转换。OpenVINO 提供
`openvino_tokenizers`，把分词器本身也变成 OpenVINO 模型。

## 转换

``` bash
pip install openvino-tokenizers
convert_tokenizer Qwen/Qwen2.5-1.5B-Instruct --with-detokenizer -o tok_out
```

或用 Python：

``` python
from openvino_tokenizers import convert_tokenizer
ov_tokenizer, ov_detokenizer = convert_tokenizer(hf_tokenizer, with_detokenizer=True)
```

其中：`ov_tokenizer` 输入字符串，输出 `input_ids` 与
`attention_mask`；`ov_detokenizer` 做反向转换。字符串张量的处理见
[字符串张量](1867_Tools_OV_StringTensor.md)。

## 在 GenAI 里

``` python
tok = ov_genai.Tokenizer("model_dir")
ids = tok.encode("你好，世界")
print(tok.decode(ids.input_ids))
```

其中：GenAI 的 `Tokenizer` 读取导出目录里的分词模型，提供 `encode` 与 `decode`。聊天模板也由它应用。

## 注意

  - 分词器与模型必须配套；换模型要同步换分词器。
  - 分词器在 CPU 上运行，一般不是瓶颈，但超长文本时可测一下。
  - 导出时已自动转换，见 [模型准备与导出](1955_Tools_OV_GenAIExport.md)。

## Reference

  - [OpenVINO
    Tokenizers](https://github.com/openvinotoolkit/openvino_tokenizers)
