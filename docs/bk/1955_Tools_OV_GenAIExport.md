-----

| Title     | Tools OV GenAIExport                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:37Z`                                 |
| Updated @ | `2026-12-09T10:57:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1955) |

-----

# 模型准备与导出

用 [GenAI](0946_Tools_OV_GenAI.md) 运行生成式模型前，需要先把 Hugging Face 模型导出为
OpenVINO IR，并（通常）压缩权重。

## 一条命令导出

``` bash
pip install optimum[openvino]
optimum-cli export openvino --model Qwen/Qwen2.5-1.5B-Instruct \
  --weight-format int4 --trust-remote-code qwen_ov
```

其中：

  - `--weight-format`：`fp16`、`int8`、`int4`，压缩方法见 [4
    比特权重压缩](1905_Tools_OV_Int4.md)。
  - 输出目录里除 IR 外，还有分词器的 OpenVINO
    版本（`openvino_tokenizer.xml`、`openvino_detokenizer.xml`）与配置，GenAI
    靠它们完成分词。
  - 下载已转换好的模型也可以，见 [HuggingFace 上的 OpenVINO
    模型库](1852_Tools_OV_HFModels.md)。

## 导出的内容

| 文件                                     | 作用                                                  |
| -------------------------------------- | --------------------------------------------------- |
| `openvino_model.xml/.bin`              | 语言模型（通常为有状态版本，见 [有状态模型](1876_Tools_OV_Stateful.md)） |
| `openvino_tokenizer.*`                 | 分词                                                  |
| `openvino_detokenizer.*`               | 反分词                                                 |
| `config.json`、`generation_config.json` | 模型与默认生成参数                                           |

表说明：整个目录就是 GenAI 的输入，不要只拷贝 IR。

## 检查

``` python
import openvino_genai as ov_genai
pipe = ov_genai.LLMPipeline("qwen_ov", "CPU")
print(pipe.generate("你好", max_new_tokens=30))
```

能输出通顺文本即导出成功。内存不足时见 [大模型转换的内存问题](1855_Tools_OV_ConvertMemory.md)。

## Reference

  - [OpenVINO
    GenAI](https://docs.openvino.ai/2025/openvino-workflow-generative/inference-with-genai.html)
