-----

| Title     | LM RAG Chunking                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:48:19Z`                                 |
| Updated @ | `2026-12-02T11:48:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1073) |

-----

# 文档切分与 Embedding

RAG 的质量上限由**索引质量**决定：文档怎么切（Chunking）、用什么向量表示（Embedding）直接影响能否检索到对的内容。属于
[LM RoadMap](0858_LM_RoadMap.md)，总览见 [LM RAG](0461_LM_RAG.md)，模型选型见
[Embedding 模型选型](1078_LM_RAG_EmbeddingModels.md)。

## 索引流程

``` mermaid
flowchart LR
    D["原始文档：PDF / Word / 网页 / 代码"] --> P["解析与清洗：版面、表格、OCR"] --> C["切分 Chunking"] --> E["Embedding 向量化"] --> V[("向量库 + 元数据")]
```

图中：解析质量 → 切分策略 → 向量化是三个依次叠加的环节，任一环节出问题都会拖低检索效果。

## 为什么要切分

  - 嵌入模型有**输入长度上限**（512 / 8192 token），且长文本的向量会**稀释**局部语义；
  - 检索的目标是找到**刚好包含答案的片段**，片段过大带来噪声与成本，过小丢失上下文；
  - 送入 LLM 的上下文有限，且要避免 "Lost in the Middle"，见
    [提示压缩与长文本](1071_LM_Prompt_Compression.md)。

## 切分策略

| 策略                              | 做法                                       | 优缺点                                                  |
| ------------------------------- | ---------------------------------------- | ---------------------------------------------------- |
| **固定长度**                        | 每 $n$ token / 字符一块，带重叠                   | 简单；会切断句子 / 表格                                        |
| **递归字符切分**                      | 按 `\n\n`、`\n`、句号、空格逐级尝试，尽量保持语义边界         | **通用默认**（LangChain `RecursiveCharacterTextSplitter`） |
| **按结构切分**                       | 依据标题 / 段落 / 章节（Markdown 标题、HTML 标签、代码函数） | 保留文档层次，需要结构化解析                                       |
| **语义切分**                        | 按相邻句子嵌入相似度的突变点切                          | 语义一致，成本高                                             |
| **句子 / 滑动窗口**                   | 以句子为检索单元，检索后扩展前后文                        | 检索精准，返回时补上下文                                         |
| **父子块（Small-to-Big）**           | 小块（句 / 段）用于检索，命中后返回其**所在大块 / 父文档**       | **精度与上下文兼得**，推荐                                      |
| **LLM / Agentic 切分**            | 让 LLM 判断主题边界、生成命题（Proposition）           | 效果好，成本高                                              |
| **上下文化块（Contextual Retrieval）** | 为每块预置 LLM 生成的"此块在全文中的位置 / 背景"摘要后再嵌入      | 显著降低检索失败率                                            |
| **表格 / 代码 / 公式专用**              | 表格整表或按行带表头；代码按函数 / 类                     | 避免结构被破坏                                              |

表中三列：策略、做法、优缺点。

### 块大小与重叠

经验：

  - 通用文本 **256–1024 token**；FAQ 200–400；技术文档 500–800；法律 / 论文可更大；
  - **重叠 10%–20%**，避免答案跨块边界被切断；
  - 问答型用较小块（精准），摘要 / 理解型用较大块；
  - **没有放之四海的最优值**，用评测集扫描（块大小 × Top-k）选择，见 [RAG
    评估](1076_LM_RAG_Evaluation.md)。

## 解析与清洗

  - **PDF**：版面分析（标题 / 段落 / 表格 / 图）、多栏、页眉页脚去除、扫描件 OCR，见 [文档与 OCR
    理解](1123_LM_VLM_DocumentOCR.md)；
  - 工具：Unstructured、Docling、MinerU、PyMuPDF、LlamaParse、marker；
  - **表格**转 Markdown / HTML，保留表头；**图片**生成描述（VLM）后入库，见 [多模态
    RAG](1081_LM_RAG_Multimodal.md)；
  - 去重、去噪、统一编码；
  - **元数据**：来源、标题层级、页码、时间、权限、文档类型——用于过滤、引用与权限控制。

## Embedding

把文本映射为稠密向量，使语义相近的文本在向量空间中距离近。检索用余弦相似度：

$$ \\text{sim}(q,d)=\\frac{e(q)\\cdot e(d)}{\\lVert e(q)\\rVert,\\lVert
e(d)\\rVert} $$

其中：$e(\\cdot)$ 是嵌入模型输出的向量；$q$ 是查询；$d$ 是文档块。若向量已 L2 归一化，余弦相似度等于点积。

实践要点：

1.  **查询与文档用相同模型**；部分模型要求加**前缀 / 指令**（E5：` query:  ` / ` passage:  `；BGE
    查询侧加检索指令）；
2.  **维度与成本**：高维（1024–3072）更准但存储与检索更贵；\*\*Matryoshka（MRL）\*\*嵌入可截断到更低维度（如
    256）而损失很小；
3.  **量化向量**（int8 / 二值）降低存储，召回略降，可配合重排恢复；
4.  **多语言**：选多语言模型（BGE-M3、multilingual-e5、Qwen3-Embedding）；
5.  **稠密 + 稀疏**：BGE-M3 同时输出稠密 / 稀疏 / 多向量，见 [混合检索 BM25
    加向量](1079_LM_RAG_HybridSearch.md)；
6.  **长文本嵌入**：支持 8K+ 的模型可用较大块；
7.  **批量编码**用 GPU + 批处理，缓存已处理文档，增量更新；
8.  **领域适配**：专业领域可用领域数据**微调嵌入模型**（对比学习，难负例挖掘）。

## 常见问题与对策

| 问题               | 对策                                                       |
| ---------------- | -------------------------------------------------------- |
| 答案被切成两半          | 增大重叠、按结构切、父子块                                            |
| 命中的块缺上下文，LLM 答不准 | 返回父块 / 扩展相邻块、上下文化块                                       |
| 检索到相似但无关的内容      | 加元数据过滤、混合检索 + 重排，见 [检索与重排序](1075_LM_RAG_Rerank.md)       |
| 表格 / 代码检索差       | 专用解析与切分                                                  |
| 新文档更新后索引过期       | 增量索引、文档版本、定时刷新，见 [知识库构建流程](1082_LM_RAG_KnowledgeBase.md) |
| 短查询与长文档语义不对称     | 查询改写 / HyDE，见 [查询改写与扩展](1080_LM_RAG_QueryRewrite.md)     |
| 中文效果差            | 中文友好的分词与嵌入模型                                             |

表中两列：问题、对策。

## 示例

``` python
from langchain_text_splitters import RecursiveCharacterTextSplitter
splitter = RecursiveCharacterTextSplitter(chunk_size=600, chunk_overlap=80,
                                          separators=["\n\n", "\n", "。", "！", "？", "；", " ", ""])
chunks = splitter.create_documents([text], metadatas=[{"source": "manual.pdf", "version": "2025-06"}])

from sentence_transformers import SentenceTransformer
model = SentenceTransformer("BAAI/bge-m3")
vecs = model.encode([c.page_content for c in chunks], normalize_embeddings=True, batch_size=64)
```

## Reference

  - [Anthropic: Contextual
    Retrieval](https://www.anthropic.com/news/contextual-retrieval)
  - [LlamaIndex: Node Parsers /
    Chunking](https://docs.llamaindex.ai/en/stable/module_guides/loading/node_parsers/)
  - [Evaluating the Ideal Chunk Size for RAG
    (LlamaIndex)](https://www.llamaindex.ai/blog/evaluating-the-ideal-chunk-size-for-a-rag-system-using-llamaindex-6207e5d3fec5)
  - [BGE-M3](https://arxiv.org/abs/2402.03216)
  - [Matryoshka Representation
    Learning](https://arxiv.org/abs/2205.13147)
