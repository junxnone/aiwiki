-----

| Title     | Tools OV LlamaIndex                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:04Z`                                 |
| Updated @ | `2026-12-09T11:02:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1987) |

-----

# LlamaIndex 集成

LlamaIndex 专注数据索引与检索，也能以 OpenVINO 作为 LLM 与嵌入后端。

## 用法

``` python
from llama_index.llms.openvino import OpenVINOLLM
from llama_index.embeddings.huggingface_openvino import OpenVINOEmbedding
from llama_index.core import Settings, VectorStoreIndex, SimpleDirectoryReader

Settings.llm = OpenVINOLLM(model_name="qwen_ov", tokenizer_name="qwen_ov",
                           device_map="GPU", max_new_tokens=200)
Settings.embed_model = OpenVINOEmbedding(model_id_or_path="bge_ov", device="CPU")

docs = SimpleDirectoryReader("docs_dir").load_data()
index = VectorStoreIndex.from_documents(docs)
print(index.as_query_engine().query("这些文档讲了什么？"))
```

其中：

  - `Settings` 设置全局的 LLM 与嵌入模型。
  - `VectorStoreIndex` 完成切块、嵌入、索引，`as_query_engine` 提供问答。
  - 类名与导入路径随 LlamaIndex 版本变化，请对照其官方集成文档。

## 流程

``` mermaid
flowchart LR
    A[文档目录] --> B[切块 + OpenVINO 嵌入]
    B --> C[向量索引]
    D[问题] --> C
    C --> E[OpenVINO LLM 生成]
```

图说明：嵌入与生成两步都由 OpenVINO 加速。

## 选择

| 需求        | 建议                                         |
| --------- | ------------------------------------------ |
| 重在数据连接与索引 | LlamaIndex                                 |
| 重在链条与代理编排 | [LangChain 集成](1986_Tools_OV_LangChain.md) |
| 追求最小依赖    | 直接用 GenAI，见 [RAG 应用](1982_Tools_OV_RAG.md) |

## Reference

  - [LlamaIndex
    OpenVINO](https://docs.llamaindex.ai/en/stable/examples/llm/openvino/)
