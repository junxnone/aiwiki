-----

| Title     | LM RAG Rerank                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:48:26Z`                                 |
| Updated @ | `2026-12-02T11:48:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1075) |

-----

# 检索与重排序

RAG
的检索通常是**两阶段**：先用高召回的\*\*粗排（召回）**取回候选（几十到上百条），再用更精确但更慢的**重排序（Rerank）\*\*模型重新排序，取
Top-$k$ 给 LLM。属于 [LM RoadMap](0858_LM_RoadMap.md)，召回见
[向量数据库](1074_LM_RAG_VectorDB.md)、[混合检索 BM25
加向量](1079_LM_RAG_HybridSearch.md)。

## 两阶段架构

``` mermaid
flowchart LR
    Q["查询"] --> R["召回：向量 / BM25 / 混合，Top-100"] --> RR["重排序：Cross-Encoder，Top-5~10"] --> L["LLM 生成"]
```

图中：召回追求"不漏"，重排序追求"排准"；两阶段兼顾效率与精度。

## 为什么需要重排

| 模型类型                          | 编码方式                      | 精度             | 速度           |
| ----------------------------- | ------------------------- | -------------- | ------------ |
| **Bi-Encoder（双塔，嵌入检索）**       | 查询与文档**分别**编码为向量，用余弦比较    | 中              | 极快（文档向量可预计算） |
| **Cross-Encoder（交叉编码器，重排）**   | 查询与文档**拼接**输入同一模型，输出相关性分数 | **高**（可建模词级交互） | 慢（每对都要前向）    |
| **Late Interaction（ColBERT）** | 每个 token 一个向量，MaxSim 交互   | 高              | 中，存储大        |

表中四列：模型类型、编码方式、精度、速度。Cross-Encoder 无法预计算，只能用于对**少量候选**重排：

$$ \\text{score}(q,d)=f\_\\theta\\big(\[\\text{CLS}\]\\ q\\
\[\\text{SEP}\]\\ d\\big) $$

其中：$f\_\\theta$ 是交叉编码器；输入是查询与文档拼接序列；输出为标量相关性。

典型收益：在召回 Top-50 上重排，Top-5 的命中率（Recall@5 / nDCG@5）常提升 **10–30 个百分点**，是
RAG 里**性价比最高的优化之一**。

## 重排模型

| 类别               | 代表                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------- |
| 开源 Cross-Encoder | **BGE-Reranker（v2-m3、large）**、jina-reranker、mxbai-rerank、Qwen3-Reranker、ms-marco-MiniLM |
| 商业 API           | Cohere Rerank、Voyage Rerank、Jina Reranker API、阿里云 / 腾讯云重排                               |
| **LLM 作重排器**     | RankGPT / RankZephyr（列表式）、Pointwise / Pairwise 提示                                       |
| ColBERT / 多向量    | ColBERTv2、BGE-M3（多向量模式）、RAGatouille                                                     |

表中两列：类别、代表。

### LLM 重排的三种提示方式

1.  **Pointwise**：对每个候选单独打分（"与问题的相关性 0–10"）；
2.  **Pairwise**：两两比较；
3.  **Listwise**：一次给出候选列表，让模型输出排序（RankGPT，受上下文长度限制，滑动窗口）。

LLM 重排效果强但**更慢更贵**，可用蒸馏得到小型重排器。

## 候选规模与参数

  - **召回数 $n$**：50–200；**重排后保留 $k$**：3–10；
  - 重排延迟 ≈ $n\\times$ 单对推理时间（可批处理 + GPU，BGE-reranker-large 约每对几毫秒到几十毫秒）；
  - 权衡：$n$ 增大提高上限但增加延迟；用评测集扫描 $(n,k)$，见 [RAG
    评估](1076_LM_RAG_Evaluation.md)；
  - **最大长度**：重排模型的输入上限（512 / 8192），长块需截断或分段取最大分；
  - **阈值过滤**：低于相关性阈值的候选丢弃，避免无关内容干扰（允许"无相关资料"→ 拒答）。

## 检索质量的其他杠杆

| 方法                    | 作用                                                          |
| --------------------- | ----------------------------------------------------------- |
| **混合检索**（BM25 + 向量）   | 关键词精确匹配 + 语义，见 [混合检索 BM25 加向量](1079_LM_RAG_HybridSearch.md) |
| **RRF 融合**            | 融合多路排序结果                                                    |
| **查询改写 / 扩展 / HyDE**  | 改善查询表达，见 [查询改写与扩展](1080_LM_RAG_QueryRewrite.md)             |
| **元数据过滤**             | 缩小范围、权限控制                                                   |
| **MMR（最大边际相关）**       | 降低结果冗余，提高多样性                                                |
| **父子块 / 上下文扩展**       | 命中后补上下文，见 [文档切分与 Embedding](1073_LM_RAG_Chunking.md)        |
| **多查询 + 融合**          | 一个问题生成多个子查询并行检索                                             |
| **迭代检索（Agentic RAG）** | 根据中间结果再检索，见 [Agent 架构与规划](1087_LM_Agent_Architecture.md)    |

表中两列：方法、作用。

### RRF（Reciprocal Rank Fusion）

融合多个检索器的排序结果，无需分数归一化：

$$ \\text{RRF}(d)=\\sum\_{r\\in R}\\frac{1}{k\_0+\\text{rank}\_r(d)} $$

其中：$R$ 是各路检索器；$\\text{rank}\_r(d)$ 是文档 $d$ 在检索器 $r$ 中的名次；$k\_0$ 是平滑常数（常取
60）。多路都靠前的文档得分最高。

## 评估指标

  - **Recall@k / Hit Rate**：Top-$k$ 是否包含相关文档；
  - **MRR**（Mean Reciprocal Rank）：第一个相关文档的排名倒数均值；
  - **nDCG@k**：考虑排序位置与分级相关性；
  - 端到端：回答正确率 / 忠实度，见 [RAG 评估](1076_LM_RAG_Evaluation.md)；
  - 基准：BEIR、MTEB（Retrieval）、C-MTEB、MIRACL；**用自己的数据构建评测集**。

## 示例

``` python
from sentence_transformers import CrossEncoder
reranker = CrossEncoder("BAAI/bge-reranker-v2-m3", max_length=1024)
cands = hybrid_search(query, top_k=100)                            # 阶段一：召回
scores = reranker.predict([(query, c.text) for c in cands], batch_size=32)
top = [c for _, c in sorted(zip(scores, cands), key=lambda x: -x[0])][:6]      # 阶段二：重排，取 Top-6
context = "\n\n".join(c.text for c in top if score_ok)
```

## 常见问题

1.  **重排后更差**：模型与领域不匹配、语言不支持、文档被截断；换模型或微调；
2.  **延迟过高**：减少候选、用小模型、GPU 批处理、缓存热门查询；
3.  **重复片段**：去重或 MMR；
4.  **长文档**：分段重排取最高分段，保留来源；
5.  **无关内容仍被送入**：阈值过滤 + 允许拒答；
6.  **领域适配**：用领域对（查询—相关文档）微调重排器，难负例挖掘。

## Reference

  - [BGE Reranker](https://huggingface.co/BAAI/bge-reranker-v2-m3)
  - [Cohere Rerank](https://docs.cohere.com/docs/rerank-overview)
  - [RankGPT: Is ChatGPT Good at
    Search?](https://arxiv.org/abs/2304.09542)
  - [ColBERTv2](https://arxiv.org/abs/2112.01488)
  - [Reciprocal Rank
    Fusion](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
  - [BEIR](https://arxiv.org/abs/2104.08663)
