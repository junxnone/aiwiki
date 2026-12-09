-----

| Title     | Tools OV RAG                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:01:55Z`                                 |
| Updated @ | `2026-12-09T11:01:55Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1982) |

-----

# RAG 应用

检索增强生成（RAG）先从知识库检索相关片段，再让 LLM 基于这些片段回答，减少幻觉并让模型使用私有数据。

## 架构

``` mermaid
flowchart LR
    D[文档] --> C[切块]
    C --> E[嵌入模型]
    E --> V[(向量库)]
    Q[问题] --> E2[嵌入模型]
    E2 --> V
    V --> R[重排]
    R --> L[LLM 生成答案]
```

图说明：离线阶段把文档切块、嵌入、入库；在线阶段把问题嵌入，召回、重排，再交给 LLM。

## 用 OpenVINO 的部分

| 环节 | 模型                | 参考                                             |
| -- | ----------------- | ---------------------------------------------- |
| 嵌入 | BGE 等             | [嵌入与重排](1967_Tools_OV_EmbedRerank.md)          |
| 重排 | bge-reranker      | 同上                                             |
| 生成 | Qwen、Llama 等 INT4 | [LLMPipeline 详解](1956_Tools_OV_LLMPipeline.md) |

表说明：三类模型都能在 OpenVINO 上运行，可以放在不同设备。

## 最小示例

``` python
import numpy as np
import openvino_genai as ov_genai

emb = ov_genai.TextEmbeddingPipeline("bge_ov", "CPU")
llm = ov_genai.LLMPipeline("qwen_int4", "GPU")

docs = ["OpenVINO 是 Intel 的推理工具。", "NNCF 用于模型压缩。"]
doc_vecs = np.array(emb.embed_documents(docs))

q = "什么工具用来压缩模型？"
qv = np.array(emb.embed_query(q))
best = docs[int(np.argmax(doc_vecs @ qv))]

prompt = f"根据资料回答问题。\n资料：{best}\n问题：{q}"
print(llm.generate(prompt, max_new_tokens=100))
```

其中：向量已归一化时，内积等价于余弦相似度；实际应使用向量库而非全量比较。类名随 GenAI 版本略有变化。

## 工程要点

  - 切块大小与重叠对效果影响大；中文按语义段落切。
  - 提示中要求“资料中没有就说不知道”，减少编造。
  - 使用框架集成更快，见 [LangChain 集成](1986_Tools_OV_LangChain.md)、[LlamaIndex
    集成](1987_Tools_OV_LlamaIndex.md)。

## Reference

  - [Lewis et al., Retrieval-Augmented
    Generation](https://arxiv.org/abs/2005.11401)
