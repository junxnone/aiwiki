-----

| Title     | LM RAG VectorDB                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:48:22Z`                                 |
| Updated @ | `2026-12-02T11:48:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1074) |

-----

# 向量数据库

**向量数据库**存储嵌入向量并支持\*\*近似最近邻（ANN）\*\*检索，是 RAG、语义缓存、推荐的核心基础设施。属于 [LM
RoadMap](0858_LM_RoadMap.md)，向量生成见 [文档切分与
Embedding](1073_LM_RAG_Chunking.md)。

## 要解决的问题

在 $N$ 个 $d$ 维向量中找与查询最近的 Top-$k$。暴力扫描（Flat）每次 $O(Nd)$：$N=10^7$、$d=1024$
时每次查询要读约 40 GB 数据，无法实时。ANN 以少量精度换取数量级的加速。

## ANN 索引

| 索引                   | 原理                             | 特点                           |
| -------------------- | ------------------------------ | ---------------------------- |
| **Flat（暴力）**         | 逐一比较                           | 100% 召回，适合 $\\le10^5$ 或做基线   |
| **IVF（倒排文件）**        | k-means 聚类，查询只搜最近的 `nprobe` 个簇 | 内存省、可结合量化；召回依赖 `nprobe`      |
| **HNSW**             | 多层近邻图，贪心逐层下降                   | **召回高、延迟低**，最常用；内存大、构建慢      |
| **PQ / 乘积量化**        | 向量切段并分别量化，压缩 8–64×             | 大幅省内存，精度略降；常与 IVF 组合（IVF-PQ） |
| **DiskANN / Vamana** | 磁盘驻留的图索引                       | 十亿级、低内存                      |
| **ScaNN / SPANN**    | 各向异性量化 / 磁盘分层                  | 大规模高吞吐                       |
| **LSH**              | 局部敏感哈希                         | 理论简单，现在较少用                   |

表中三列：索引、原理、特点。

### HNSW 关键参数

  - `M`：每个节点的连接数（16–64），越大召回越高、内存越大；
  - `efConstruction`：构建时候选集大小（100–400），影响索引质量与构建时间；
  - `efSearch`（`ef`）：查询时候选集大小，**召回—延迟的主要调节旋钮**。

召回率（Recall@k）：

$$ \\text{Recall@}k=\\frac{|\\text{ANN 返回的 Top-}k\\ \\cap\\ \\text{真实
Top-}k|}{k} $$

其中：真实 Top-$k$ 由暴力扫描得到。调参目标：在满足延迟的前提下召回 ≥ 95%（RAG 中因后续还有重排，常取 90%–98%）。

## 距离度量

  - **余弦 / 内积**（文本嵌入主流；向量归一化后等价）；
  - **L2**（欧氏距离）；
  - 汉明距离（二值向量）。必须与嵌入模型训练时的度量一致。

## 产品选型

| 类型          | 代表                                                                                     | 特点                      | 适用          |
| ----------- | -------------------------------------------------------------------------------------- | ----------------------- | ----------- |
| **专用向量库**   | **Milvus / Zilliz**、**Qdrant**、**Weaviate**、**Pinecone**（托管）、Vespa                     | 功能全（过滤、混合检索、分片、多租户），性能好 | 规模较大、生产环境   |
| **通用库扩展**   | **pgvector（PostgreSQL）**、Elasticsearch / OpenSearch、Redis（向量）、MongoDB Atlas、SQLite-vec | 与现有数据同库，运维简单            | 中小规模、已有这些系统 |
| **嵌入式 / 库** | **FAISS**、hnswlib、Annoy、ScaNN、Chroma、LanceDB                                           | 轻量、进程内、原型快              | 原型、单机、离线分析  |
| **云厂商**     | 阿里云 / 腾讯云 / AWS OpenSearch Serverless / Azure AI Search                                | 托管，集成云生态                | 云上部署        |

表中四列：类型、代表、特点、适用。

**选型参考**：

1.  数据量 $\\le$ 百万、已有 PostgreSQL → **pgvector**（够用且事务 / 关系 / 向量同库）；
2.  千万到亿级、需要过滤 / 混合检索 / 高 QPS → **Milvus / Qdrant / Weaviate**；
3.  不想运维 → Pinecone / 云托管；
4.  原型 / 本地 → Chroma / FAISS / LanceDB。

## 关键能力

### 1\. 元数据过滤（Filtering）

RAG 中常需要"只在某部门的、2024 年后的文档中检索"。**预过滤**（先过滤再 ANN，需索引支持）比**后过滤**（先 ANN
再过滤，可能取不到 $k$ 个）准确。权限控制（文档级 ACL）依赖此能力，见
[私有化部署方案](1050_LM_Deploy_OnPremise.md)。

### 2\. 混合检索

稠密向量 + 稀疏（BM25 / SPLADE）融合，见 [混合检索 BM25
加向量](1079_LM_RAG_HybridSearch.md)。Qdrant / Milvus / Weaviate /
Elasticsearch 原生支持。

### 3\. 多向量与多模态

一个文档多个向量（ColBERT 式 late interaction、多模态图文），见 [多模态
RAG](1081_LM_RAG_Multimodal.md)。

### 4\. 数据管理

  - 增删改与**软删除**、TTL；
  - 实时 / 近实时写入（可见性延迟）；
  - 分片与副本、扩缩容；
  - 多租户（Collection / Partition / Namespace）；
  - 备份与恢复、版本与快照。

### 5\. 内存与成本

向量存储量：

$$ S\\approx N\\times d\\times b\\times(1+\\alpha) $$

其中：$N$ 向量数；$d$ 维度；$b$ 每元素字节（float32=4）；$\\alpha$ 是索引开销（HNSW 约 0.3–0.5；PQ
压缩后大幅降低）。例：$10^8$ 条 768 维 float32 ≈ 307 GB（不含索引）；用 int8 标量量化 ≈ 77 GB，PQ
可降到 10 GB 级，另用 Matryoshka 降维进一步压缩。

降本：降维、量化、磁盘索引（DiskANN）、冷热分层。

## 评估与基准

  - **ANN-Benchmarks**、**VectorDBBench**：召回—QPS 曲线、构建时间、内存；
  - 评估要用**自己的数据与过滤条件**（过滤会显著改变性能）；
  - 关注：P99 延迟、并发 QPS、写入吞吐、召回率、资源占用；
  - 端到端用 RAG 指标验证，见 [RAG 评估](1076_LM_RAG_Evaluation.md)。

## 示例

``` python
# Qdrant 示例
from qdrant_client import QdrantClient, models
client = QdrantClient(":memory:")
client.create_collection("docs", vectors_config=models.VectorParams(size=1024, distance=models.Distance.COSINE),
                         hnsw_config=models.HnswConfigDiff(m=16, ef_construct=200))
client.upsert("docs", points=[models.PointStruct(id=i, vector=v.tolist(), payload={"dept": "hr", "year": 2025, "text": t})
                              for i, (v, t) in enumerate(zip(vecs, texts))])
hits = client.query_points("docs", query=qvec.tolist(), limit=20,
                           query_filter=models.Filter(must=[models.FieldCondition(key="dept", match=models.MatchValue(value="hr"))]),
                           search_params=models.SearchParams(hnsw_ef=128)).points
```

## 常见问题

1.  召回低：提高 `efSearch` / `nprobe`、检查度量与归一化、嵌入模型是否匹配；
2.  过滤后结果少或慢：使用支持预过滤的索引、为过滤字段建索引；
3.  数据更新后检索不到：写入可见性延迟 / 索引未刷新；
4.  内存爆：量化 / 降维 / 磁盘索引；
5.  多租户互相干扰：分区隔离。

## Reference

  - [HNSW 论文](https://arxiv.org/abs/1603.09320)
  - [FAISS](https://github.com/facebookresearch/faiss)
  - [ANN-Benchmarks](https://ann-benchmarks.com/) /
    [VectorDBBench](https://github.com/zilliztech/VectorDBBench)
  - [Milvus](https://milvus.io/) / [Qdrant](https://qdrant.tech/) /
    [pgvector](https://github.com/pgvector/pgvector)
  - [DiskANN](https://proceedings.neurips.cc/paper/2019/hash/09853c7fb1d3f8ee67a61b6bf4a7f8e6-Abstract.html)
