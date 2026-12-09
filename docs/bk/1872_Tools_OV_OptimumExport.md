-----

| Title     | Tools OV OptimumExport                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:56Z`                                 |
| Updated @ | `2026-12-09T10:43:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1872) |

-----

# Optimum Intel 导出

Optimum Intel 是 Hugging Face 与 Intel 合作的库，用 Transformers 风格的接口导出、压缩并运行
OpenVINO 模型。

## 命令行导出

``` bash
pip install optimum[openvino]
optimum-cli export openvino --model meta-llama/Llama-3.2-1B --weight-format int4 ov_llama
```

其中：

  - `--model`：Hub 上的模型名或本地路径。
  - `--weight-format`：`fp16`、`int8`、`int4` 等，导出时直接压缩权重，见 [NNCF
    权重压缩](0560_Tools_OV_NNCF_WC.md)。
  - 输出目录里有 IR、分词器和配置，可直接用 GenAI 加载，见 [GenAI](0946_Tools_OV_GenAI.md)。

## Python 用法

``` python
from optimum.intel import OVModelForCausalLM
from transformers import AutoTokenizer

model = OVModelForCausalLM.from_pretrained("ov_llama", device="CPU")
tok = AutoTokenizer.from_pretrained("ov_llama")
out = model.generate(**tok("Hello", return_tensors="pt"), max_new_tokens=30)
print(tok.decode(out[0]))
```

这与 Transformers 的 `generate` 接口一致，迁移现有代码成本低。

## 适用

  - 需要 Transformers 生态（Pipeline、Trainer 风格）时选 Optimum Intel。
  - 追求最小依赖、C++ 部署时选 GenAI 加自行导出的 IR。
  - 内存紧张时见 [大模型转换的内存问题](1855_Tools_OV_ConvertMemory.md)。

## Reference

  - [Optimum Intel](https://huggingface.co/docs/optimum/intel/index)
