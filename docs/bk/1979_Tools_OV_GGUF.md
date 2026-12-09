-----

| Title     | Tools OV GGUF                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:51Z`                                 |
| Updated @ | `2026-12-09T10:59:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1979) |

-----

# GGUF 模型支持

GGUF 是 llama.cpp 生态使用的单文件模型格式，社区发布了大量 GGUF 量化模型。OpenVINO 提供读取 GGUF
的能力，免去先转回 Hugging Face 格式的步骤。

## 用法

``` python
import openvino_genai as ov_genai

pipe = ov_genai.LLMPipeline("qwen2.5-1.5b-instruct-q4_k_m.gguf", "CPU")
print(pipe.generate("你好", max_new_tokens=50))
```

其中：直接把 `.gguf` 文件路径传给 `LLMPipeline`，GenAI 读取权重并构建 OpenVINO 模型，同时从 GGUF
元数据中恢复分词器信息。

## 支持范围

| 项    | 说明                                                     |
| ---- | ------------------------------------------------------ |
| 模型架构 | 支持常见架构（如 Llama、Qwen 系列），具体清单随版本扩展                      |
| 量化类型 | 常见的 Q4\_0、Q4\_1、Q8\_0、Q4\_K 等，部分类型可能被转为 OpenVINO 的对应格式 |
| 设备   | CPU、GPU 为主                                             |

表说明：支持范围以官方发布说明为准，不在清单内的架构仍需走 Hugging Face 导出，见
[模型准备与导出](1955_Tools_OV_GenAIExport.md)。

## 注意

  - 加载时有格式转换成本，首次可能较慢；启用缓存可缓解，见 [模型缓存](0943_Tools_OV_ModelCache.md)。
  - 精度与原 llama.cpp 结果可能有细微差异。
  - 想要更多压缩选项（AWQ、数据感知）时，从原始 Hugging Face 模型用 NNCF 压缩更灵活，见 [4
    比特权重压缩](1905_Tools_OV_Int4.md)。

## Reference

  - [GGUF Models in OpenVINO
    GenAI](https://docs.openvino.ai/2025/openvino-workflow-generative/inference-with-genai.html)
