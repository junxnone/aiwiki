-----

| Title     | LM RAG EmbeddingModels                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:48:36Z`                                 |
| Updated @ | `2026-12-02T11:48:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1078) |

-----

# Embedding 模型选型

嵌入模型决定"相似"的定义，直接影响 RAG 检索质量、语义缓存与聚类效果。选型要同时考虑**效果、语言、长度、维度、速度、成本、许可**。属于
[LM RoadMap](0858_LM_RoadMap.md)，使用见 [文档切分与
Embedding](1073_LM_RAG_Chunking.md)。

## 主流模型（量级参考）

| 类别                    | 模型                                                                                                                              | 特点                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **开源多语言（中英）**         | **BGE-M3**、**Qwen3-Embedding（0.6B/4B/8B）**、multilingual-e5-large/instruct、gte-multilingual、jina-embeddings-v3/v4、Nomic Embed v2 | 效果好、可自托管；BGE-M3 同时支持稠密 / 稀疏 / 多向量、8K 上下文                                     |
| **开源英文**              | bge-large-en-v1.5、e5-large-v2、all-MiniLM-L6-v2（小而快）、gte-large                                                                   | 轻量快速                                                                         |
| **中文**                | bge-large-zh-v1.5、m3e、text2vec、Conan-embedding、xiaobu                                                                           | C-MTEB 上表现好                                                                  |
| **商业 API**            | OpenAI text-embedding-3-small/large、Cohere embed-v4、Voyage-3 系列、Google gemini-embedding / text-embedding-005、阿里云通义、百度、智谱        | 免运维；数据外送，按量计费                                                                |
| **LLM 嵌入（decoder 型）** | NV-Embed-v2、gte-Qwen2-7B-instruct、e5-mistral、Qwen3-Embedding、Linq-Embed                                                         | 精度最高，推理成本高                                                                   |
| **多模态**               | CLIP / SigLIP、jina-clip、ColPali、Cohere embed-v4（图文）、Voyage-multimodal                                                           | 图文互检，见 [CLIP 对比学习](1115_LM_VLM_CLIP.md)、[多模态 RAG](1081_LM_RAG_Multimodal.md) |
| **代码**                | CodeSage、voyage-code-3、jina-code                                                                                                | 代码检索                                                                         |

表中三列：类别、模型、特点。

## 选型维度

| 维度             | 关注点                                                            |
| -------------- | -------------------------------------------------------------- |
| **检索效果**       | **在你自己的数据上测**；公开榜参考 MTEB / C-MTEB / MIRACL（榜单易被针对性训练，存在过拟合）    |
| **语言**         | 中文 / 多语言覆盖；跨语言检索（中文查询搜英文文档）                                    |
| **最大输入长度**     | 512 / 8192 / 32K；决定块大小上限                                       |
| **向量维度**       | 384–4096；维度越高存储与检索越贵；\*\*Matryoshka（MRL）\*\*支持截断（如 1024 → 256） |
| **推理速度与成本**    | 小模型（\~100M）CPU 可跑；7B 嵌入需要 GPU；API 按 token 计费                   |
| **对称 / 非对称**   | 是否区分"查询—文档"（需加前缀 / 指令）                                         |
| **指令感知**       | 带指令的嵌入（instruct）可按任务调整行为                                       |
| **稀疏 / 多向量能力** | 混合检索需求，见 [混合检索 BM25 加向量](1079_LM_RAG_HybridSearch.md)          |
| **许可证**        | 商用许可（Apache-2.0 / MIT / CC-BY-NC 限制）                           |
| **可微调性**       | 领域适配                                                           |
| **数据合规**       | 能否出域，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md)                  |

表中两列：维度、关注点。

## 评估方法（必做）

1.  **建立领域检索评测集**：100–500 个真实查询 + 相关片段标注，见 [RAG
    评估](1076_LM_RAG_Evaluation.md)；
2.  候选模型各自编码语料与查询，在**相同切分与索引设置**下比较 **Recall@k / MRR / nDCG**；
3.  同时评估**延迟 / 吞吐 / 成本 / 显存**；
4.  对比有 / 无重排的情况（强重排可削弱嵌入差异），见 [检索与重排序](1075_LM_RAG_Rerank.md)；
5.  检查**长度敏感性**、**否定与数字**等边界；
6.  公开榜单作初筛，MTEB 的检索子集比总分更相关。

## 使用细节

### 前缀与指令

``` python
# E5：必须加前缀
q_emb = model.encode("query: 如何重置密码")
d_emb = model.encode("passage: 在登录页点击'忘记密码'...")
# BGE（英文 v1.5）：查询侧加检索指令（中文 v1.5 / M3 可不加）
q_emb = model.encode("Represent this sentence for searching relevant passages: " + query)
# Qwen3-Embedding / instruct 型：任务指令
q = f"Instruct: 给定用户问题，检索相关的文档\nQuery: {query}"
```

忘记前缀 / 指令会显著降低效果。

### 归一化与度量

多数模型需 **L2 归一化后用余弦 / 内积**；确认向量库度量与模型一致，见
[向量数据库](1074_LM_RAG_VectorDB.md)。

### 维度截断（Matryoshka）

``` python
emb = model.encode(texts, normalize_embeddings=False)[:, :256]
emb = emb / np.linalg.norm(emb, axis=1, keepdims=True)       # 截断后重新归一化
```

截断到 1/4 维度常损失 1–3% 召回，存储与检索成本大幅下降；可"低维召回 + 全维重排"。

### 批处理与服务化

  - 批量编码：GPU + batch；长度排序减少 padding；
  - 在线服务：**Text Embeddings Inference（TEI）**、vLLM（`--task
    embed`）、Infinity、Ollama；
  - 缓存：相同文本不重复编码；
  - 版本固定：**换模型必须重建全部索引**（向量空间不兼容）。

## 微调嵌入模型

当通用模型在领域上不足（专业术语、独特"相关"定义）：

1.  数据：(查询, 正例文档, 难负例)——可用 LLM 合成查询（对文档生成问题）；
2.  损失：对比学习（InfoNCE）+ in-batch negatives + 难负例挖掘；
3.  工具：sentence-transformers、FlagEmbedding、Unsloth 微调嵌入；
4.  评估：与基线对比，避免灾难性遗忘（保留通用评测）；
5.  常见收益：领域检索 Recall@10 提升 5–20 个点。

InfoNCE 损失：

$$
\\mathcal{L}=-\\log\\frac{\\exp(\\text{sim}(q,d^{+})/\\tau)}{\\exp(\\text{sim}(q,d^{+})/\\tau)+\\sum\_{j}\\exp(\\text{sim}(q,d^{-}\_j)/\\tau)}
$$

其中：$d^{+}$ 是正例；$d^{-}\_j$ 是负例；$\\tau$ 是温度（约 0.02–0.05）。

## 推荐起点

| 场景             | 推荐                                             |
| -------------- | ---------------------------------------------- |
| 中英混合，自托管，通用    | **BGE-M3** 或 **Qwen3-Embedding-0.6B/4B**       |
| 追求最高精度，GPU 充足  | Qwen3-Embedding-8B / NV-Embed-v2               |
| 资源极少（CPU / 边缘） | all-MiniLM-L6-v2 / bge-small / gte-small       |
| 免运维、英文为主       | OpenAI text-embedding-3、Cohere embed-v4、Voyage |
| 多模态图文检索        | SigLIP / ColPali / Cohere embed-v4             |
| 代码检索           | voyage-code-3 / CodeSage                       |

表中两列：场景、推荐。**无论选谁，都用自己的数据验证。**

## Reference

  - [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard)
  - [BGE-M3](https://arxiv.org/abs/2402.03216)
  - [Qwen3 Embedding](https://arxiv.org/abs/2506.05176)
  - [NV-Embed](https://arxiv.org/abs/2405.17428)
  - [Text Embeddings
    Inference](https://github.com/huggingface/text-embeddings-inference)
  - [Matryoshka Representation
    Learning](https://arxiv.org/abs/2205.13147)
