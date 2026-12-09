-----

| Title     | Tools OV EmbedRerank                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:58:01Z`                                 |
| Updated @ | `2026-12-09T10:58:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1967) |

-----

# 嵌入与重排

检索系统（RAG、搜索）依赖两类模型：嵌入模型把文本变成向量用于召回，重排模型对候选打分用于精排。

## 嵌入

相似度常用余弦：

$$\\mathrm{sim}(a, b) = \\frac{a \\cdot b}{\\lVert a \\rVert,\\lVert b
\\rVert}$$

其中 $a$、$b$ 是两段文本的向量，$a \\cdot b$ 是内积，$\\lVert \\cdot \\rVert$ 是二范数。

``` python
import openvino_genai as ov_genai

emb = ov_genai.TextEmbeddingPipeline("bge_ov", "CPU")
docs = emb.embed_documents(["OpenVINO 是什么", "今天天气不错"])
query = emb.embed_query("介绍 OpenVINO")
```

其中：文档与查询可能使用不同的指令前缀，管线按模型配置处理。

## 重排

``` python
rerank = ov_genai.TextRerankPipeline("bge_reranker_ov", "CPU")
scores = rerank.rerank("介绍 OpenVINO", ["OpenVINO 是推理工具", "天气不错"])
```

其中：重排模型同时读入查询与候选，输出相关性分数，比向量召回精确但更慢，只用于少量候选。

## 流程

``` mermaid
flowchart LR
    Q[查询] --> E[嵌入召回 top 50]
    E --> R[重排 top 5]
    R --> L[交给 LLM]
```

图说明：先快速召回，再精排，兼顾速度与精度。

## 说明

  - 导出：`optimum-cli export openvino --model BAAI/bge-small-zh-v1.5
    bge_ov --task feature-extraction`。
  - 管线类名与参数随 GenAI 版本变化，可退回 Optimum Intel 的
    `OVModelForFeatureExtraction`，见 [Optimum Intel
    推理](1960_Tools_OV_OptimumInfer.md)。
  - 应用见 [RAG 应用](1971_Tools_OV_RAG.md)；服务化见 [Model
    Server](0945_Tools_OV_OVMS.md)。

## Reference

  - [Text Embedding with
    GenAI](https://openvinotoolkit.github.io/openvino.genai/docs/use-cases/text-embedding/)
