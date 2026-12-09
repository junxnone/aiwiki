-----

| Title     | Tools OV EmbedSearch                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:39Z`                                 |
| Updated @ | `2026-12-09T11:06:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2023) |

-----

# 嵌入检索

用嵌入模型把文本变成向量，再用相似度查找最相近的内容，是语义搜索与 RAG 的基础。

## 流程

``` mermaid
flowchart LR
    A[文档集合] --> B[嵌入模型]
    B --> C[向量矩阵]
    Q[查询] --> D[嵌入模型]
    D --> E[相似度排序]
    C --> E
    E --> F[top-k 结果]
```

图说明：文档向量可离线预计算，在线只需嵌入查询并比较。

## 实现

``` python
import numpy as np
import openvino_genai as ov_genai

emb = ov_genai.TextEmbeddingPipeline("bge_ov", "CPU")
docs = ["OpenVINO 加速推理", "NNCF 做模型压缩", "今天适合爬山", "Model Server 部署服务"]

D = np.array(emb.embed_documents(docs), dtype=np.float32)
D /= np.linalg.norm(D, axis=1, keepdims=True)

q = np.array(emb.embed_query("怎么压缩模型"), dtype=np.float32)
q /= np.linalg.norm(q)

scores = D @ q
for i in scores.argsort()[::-1][:3]:
    print(f"{scores[i]:.3f}  {docs[i]}")
```

其中：向量归一化后，内积等于余弦相似度；`argsort` 取得分最高的 k 个。类名与方法随 GenAI 版本有差异，也可用 Optimum
Intel 的特征提取模型，见 [嵌入与重排](1967_Tools_OV_EmbedRerank.md)。

## 规模

| 文档量   | 方案                             |
| ----- | ------------------------------ |
| 数千以内  | 内存矩阵乘即可                        |
| 数十万到亿 | 向量库（FAISS、Milvus、Qdrant）与近似最近邻 |

表说明：规模变大时需要索引结构，而不是暴力比较。

## 要点

  - 查询与文档使用同一模型。
  - 部分模型要求查询加指令前缀，按模型卡配置。
  - 召回后可再重排提高精度，完整流程见 [RAG 应用](1982_Tools_OV_RAG.md)。

## Reference

  - [BGE Embedding Models](https://github.com/FlagOpen/FlagEmbedding)
