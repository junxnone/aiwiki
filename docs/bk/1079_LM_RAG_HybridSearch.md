-----

| Title     | LM RAG HybridSearch                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:48:39Z`                                 |
| Updated @ | `2026-12-02T11:48:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1079) |

-----

# 混合检索 BM25 加向量

向量检索擅长**语义匹配**，但对**专有名词、编号、代码、罕见词、精确短语**常失效；BM25
等**词法检索**恰好相反。\*\*混合检索（Hybrid
Search）\*\*把两者融合，在多数 RAG 场景下稳定优于单一方式。属于 [LM
RoadMap](0858_LM_RoadMap.md)，重排见 [检索与重排序](1075_LM_RAG_Rerank.md)。

## 两类检索的互补

| 维度    | 稠密向量检索                | 稀疏词法检索（BM25）                           |
| ----- | --------------------- | -------------------------------------- |
| 匹配    | 语义相近（同义、改写、跨语言）       | 关键词精确匹配                                |
| 擅长    | "怎么重置密码" ↔ "找回账户口令"   | 产品型号 `X-2000`、错误码 `0x80070005`、人名、法条编号 |
| 弱点    | 稀有实体、数字、拼写；对分布外领域泛化不稳 | 同义词、语义改写                               |
| 是否需训练 | 需嵌入模型                 | 无需，基于词频统计                              |
| 可解释性  | 低                     | 高（命中哪些词）                               |
| 索引    | 向量库 ANN               | 倒排索引                                   |

表中三列：维度、稠密向量检索、稀疏词法检索。

## BM25

给定查询 $q$ 与文档 $d$：

$$ \\text{BM25}(q,d)=\\sum\_{t\\in
q}\\text{IDF}(t)\\cdot\\frac{f(t,d),(k\_1+1)}{f(t,d)+k\_1\\left(1-b+b,\\dfrac{|d|}{\\text{avgdl}}\\right)}
$$

其中：$f(t,d)$ 是词 $t$ 在文档 $d$ 中的频次；$|d|$ 是文档长度；$\\text{avgdl}$
是平均文档长度；$k\_1$（约 1.2–2.0）控制词频饱和；$b$（约
0.75）控制长度归一化；$\\text{IDF}(t)=\\ln\\frac{N-n\_t+0.5}{n\_t+0.5}+1$，$N$
为文档数，$n\_t$ 为含词 $t$ 的文档数。

**中文需要分词**（jieba、pkuseg、IK、或字 / n-gram 切分），分词质量直接影响 BM25 效果。

### 学习型稀疏

**SPLADE、BGE-M3 稀疏向量、Elastic
ELSER**：用模型学习词的权重并做词扩展（把"手机"扩展为"电话、移动设备"），兼具词法的精确与一定语义能力，仍可用倒排索引。

## 融合方式

``` mermaid
flowchart LR
    Q["查询"] --> D["稠密检索 Top-n"]
    Q --> S["BM25 / 稀疏检索 Top-n"]
    D --> F["融合：RRF 或加权分数"]
    S --> F
    F --> R["重排 Top-k"] --> L["LLM"]
```

图中：两路并行召回后融合，再交给重排器精排。

### 1\. RRF（倒数排名融合）——首选

$$ \\text{RRF}(d)=\\sum\_{r}\\frac{1}{k\_0+\\text{rank}\_r(d)} $$

其中：$\\text{rank}\_r(d)$ 是文档 $d$ 在第 $r$ 路中的名次；$k\_0$ 常取
60。**无需归一化各路分数**（不同检索器的分数尺度不可比），鲁棒、几乎免调参。

### 2\. 加权分数融合

先对各路分数做归一化（min-max / z-score），再加权：

$$ \\text{score}(d)=\\alpha,\\tilde
s\_{\\text{dense}}(d)+(1-\\alpha),\\tilde s\_{\\text{bm25}}(d) $$

其中：$\\tilde s$ 是归一化后的分数；$\\alpha\\in\[0,1\]$ 是稠密权重（0.5–0.7
常见）。需要调参，对分数分布敏感。

### 3\. 其他

  - **多向量 / Late Interaction**（ColBERT、BGE-M3 multi-vector）：更细粒度，存储大；
  - **级联**：BM25 先召回再用稠密 / 重排精排；
  - **查询类型路由**：含型号 / 编号 → 偏 BM25；自然语言问句 → 偏稠密。

## 实现方案

| 系统                                                                | 混合检索支持                                                 |
| ----------------------------------------------------------------- | ------------------------------------------------------ |
| **Elasticsearch / OpenSearch**                                    | BM25 + kNN 向量，`rrf` retriever / hybrid query，成熟的倒排与分析器 |
| **Qdrant**                                                        | 稠密 + 稀疏向量，原生 RRF / 融合查询                                |
| **Milvus**                                                        | 稠密 + 稀疏（BM25 函数），`hybrid_search` + RRF / 加权            |
| **Weaviate**                                                      | `hybrid` 查询，`alpha` 参数                                 |
| **pgvector + PostgreSQL FTS / ParadeDB / pg\_search**             | SQL 中融合 `ts_rank` / BM25 与向量距离                         |
| **Vespa**                                                         | 原生混合排序表达式                                              |
| **LangChain EnsembleRetriever / LlamaIndex QueryFusionRetriever** | 应用层融合多个检索器                                             |
| **BM25 库**：rank-bm25、bm25s、Pyserini、tantivy                       | 本地原型                                                   |

表中两列：系统、混合检索支持。向量库基础见 [向量数据库](1074_LM_RAG_VectorDB.md)。

``` python
# 应用层 RRF 融合
def rrf(rank_lists, k0=60, top=100):
    score = {}
    for ranks in rank_lists:                                  # 每个 ranks 是按相关度排序的 doc_id 列表
        for i, doc in enumerate(ranks, 1):
            score[doc] = score.get(doc, 0) + 1.0 / (k0 + i)
    return [d for d, _ in sorted(score.items(), key=lambda x: -x[1])][:top]
fused = rrf([dense_search(q, 100), bm25_search(q, 100)])
```

## 参数与调优

  - 每路召回数 $n$：50–200，融合后取 Top-$m$ 进入重排；
  - BM25：`k1`、`b`；分词与停用词、同义词词典、字段加权（标题 \> 正文）；
  - 稠密：嵌入模型与块大小，见 [文档切分与 Embedding](1073_LM_RAG_Chunking.md)；
  - 融合：RRF 的 $k\_0$、加权的 $\\alpha$；
  - 用 **Recall@k / nDCG** 在自有评测集上网格搜索，见 [RAG
    评估](1076_LM_RAG_Evaluation.md)；
  - 查询侧：**查询改写 / 多查询**可分别对两路使用，见 [查询改写与扩展](1080_LM_RAG_QueryRewrite.md)；
  - 元数据过滤在两路都要应用。

## 经验结论

  - 混合检索相对纯向量检索，常在 Recall@10 上提升 **3–15 个百分点**，尤其在**专业术语 / 代码 / 编号 /
    多语言混合**的企业知识库里；
  - 对纯自然语言闲聊式问答，增益较小；
  - 与**重排**结合收益叠加，是当前 RAG 的标准配置；
  - 增加一路检索会增加索引与运维复杂度，权衡收益。

## 常见问题

1.  **中文 BM25 效果差**：分词不当 → 换分词器、加自定义词典、字级 n-gram；
2.  **两路结果冲突**：用 RRF 避免尺度问题；
3.  **分数不可比**：不要直接相加原始分数；
4.  **索引不同步**：文档更新要同时更新倒排与向量索引，见
    [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
5.  **延迟**：并行查询两路；
6.  **过度召回噪声**：重排 + 阈值过滤。

## Reference

  - [BM25 / Okapi（Robertson &
    Zaragoza）](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf)
  - [Reciprocal Rank
    Fusion](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
  - [SPLADE](https://arxiv.org/abs/2107.05720)
  - [BGE-M3](https://arxiv.org/abs/2402.03216)
  - [Elasticsearch Hybrid
    Search](https://www.elastic.co/guide/en/elasticsearch/reference/current/rrf.html)
  - [Weaviate Hybrid
    Search](https://weaviate.io/developers/weaviate/search/hybrid)
