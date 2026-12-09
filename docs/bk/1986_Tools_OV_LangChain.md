-----

| Title     | Tools OV LangChain                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:02Z`                                 |
| Updated @ | `2026-12-09T11:02:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1986) |

-----

# LangChain 集成

LangChain 是常用的 LLM 应用框架，可以通过 Hugging Face 集成或 Optimum Intel 把 OpenVINO
作为后端。

## 用法

``` python
from langchain_huggingface import HuggingFacePipeline

llm = HuggingFacePipeline.from_model_id(
    model_id="qwen_ov",
    task="text-generation",
    backend="openvino",
    model_kwargs={"device": "GPU", "ov_config": {"PERFORMANCE_HINT": "LATENCY"}},
    pipeline_kwargs={"max_new_tokens": 100},
)
print(llm.invoke("介绍 OpenVINO"))
```

其中：

  - `backend="openvino"` 让底层使用 Optimum Intel 的 OpenVINO 模型。
  - `model_kwargs` 传设备与 OpenVINO 配置。
  - 包名与参数随 LangChain 版本变化，以官方文档为准。

## 嵌入

``` python
from langchain_community.embeddings import OpenVINOEmbeddings
emb = OpenVINOEmbeddings(model_name_or_path="bge_ov", model_kwargs={"device": "CPU"})
```

其中：用于 RAG 的向量化步骤，见 [嵌入与重排](1967_Tools_OV_EmbedRerank.md)。

## 链条示意

``` mermaid
flowchart LR
    A[问题] --> B[检索器 向量库]
    B --> C[提示模板]
    C --> D[OpenVINO LLM]
    D --> E[答案]
```

图说明：LangChain 把检索、提示、模型串成链。

## 注意

  - 需要最高性能与最小依赖时直接用 GenAI，见 [LLMPipeline
    详解](1956_Tools_OV_LLMPipeline.md)。
  - 完整 RAG 流程见 [RAG 应用](1982_Tools_OV_RAG.md)。

## Reference

  - [LangChain OpenVINO
    集成](https://python.langchain.com/docs/integrations/llms/openvino/)
