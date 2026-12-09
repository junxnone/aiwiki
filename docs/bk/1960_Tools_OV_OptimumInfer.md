-----

| Title     | Tools OV OptimumInfer                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:47Z`                                 |
| Updated @ | `2026-12-09T10:57:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1960) |

-----

# Optimum Intel 推理

除了 GenAI，也可以通过 Optimum Intel 以 Transformers 风格推理，适合已有 Transformers
代码的项目。

## 用法

``` python
from optimum.intel import OVModelForCausalLM
from transformers import AutoTokenizer, pipeline

model = OVModelForCausalLM.from_pretrained("qwen_ov", device="GPU")
tok = AutoTokenizer.from_pretrained("qwen_ov")
gen = pipeline("text-generation", model=model, tokenizer=tok)
print(gen("你好", max_new_tokens=50)[0]["generated_text"])
```

其中：

  - `OVModelForCausalLM` 是与 `AutoModelForCausalLM` 同接口的类，直接用于
    `pipeline`、`generate`。
  - 也可以直接传 Hub 名并 `export=True`，由库完成导出，见 [Optimum Intel
    导出](1872_Tools_OV_OptimumExport.md)。

## 与 GenAI 对比

| 项    | Optimum Intel        | GenAI              |
| ---- | -------------------- | ------------------ |
| 接口   | Transformers 风格      | 自有的简洁 API          |
| 依赖   | transformers、torch   | 轻量，无需 torch        |
| 语言   | Python               | Python、C++、Node.js |
| 高级功能 | 与 Transformers 生态集成好 | 连续批处理、投机解码等原生支持    |

表说明：快速接入现有 Transformers 代码用前者；部署与性能优先用后者，见 [LLMPipeline
详解](1956_Tools_OV_LLMPipeline.md)。

## 其他任务

还支持文本分类、问答、嵌入、图像分类、扩散模型等对应的 `OVModelFor...` 类。

## Reference

  - [Optimum Intel
    Inference](https://huggingface.co/docs/optimum/intel/openvino/inference)
