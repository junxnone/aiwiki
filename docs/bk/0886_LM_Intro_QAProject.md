-----

| Title     | LM Intro QAProject                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:35Z`                                |
| Updated @ | `2026-12-02T13:20:23Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/886) |

-----

# 入门项目 本地问答机器人

用一个小项目把前面的知识串起来：**在本机用开放权重模型 +
本地文档，做一个能回答自己文档问题的问答机器人（RAG）**。全程不出网，几十行代码即可跑通。属于
[LM RoadMap](0858_LM_RoadMap.md)，原理见 [RAG](0461_LM_RAG.md)。

## 目标与架构

``` mermaid
flowchart LR
    D[本地文档 md/txt/pdf] --> C["切分 chunk"]
    C --> E["Embedding 向量化<br/>bge-m3 / nomic-embed"]
    E --> V[(向量库<br/>Chroma / FAISS)]
    Q[用户问题] --> QE[问题向量化]
    QE --> V
    V -- Top-k 相关片段 --> P["拼提示：问题 + 片段"]
    P --> L["本地 LLM<br/>Ollama qwen2.5:7b"]
    L --> A[回答 + 引用来源]
```

图中：离线阶段把文档切分、向量化并存入向量库；在线阶段把问题向量化、检索最相关的片段，连同问题拼成提示交给本地模型生成回答，并附上引用来源。

## 环境准备

``` bash
ollama pull qwen2.5:7b                 # 对话模型，见 [本地运行大模型 Ollama]
ollama pull bge-m3                      # 多语言 Embedding 模型
pip install chromadb ollama pypdf
```

## 实现

``` python
# qa.py
import glob, ollama, chromadb
from pypdf import PdfReader

CHAT, EMB = "qwen2.5:7b", "bge-m3"
db = chromadb.PersistentClient(path="./kb").get_or_create_collection("docs", metadata={"hnsw:space": "cosine"})

def read(path):
    if path.endswith(".pdf"): return "\n".join(p.extract_text() or "" for p in PdfReader(path).pages)
    return open(path, encoding="utf-8").read()

def chunk(text, size=500, overlap=80):                                  # 简单按字符窗口切分，见 [文档切分与 Embedding]
    step = size - overlap
    return [text[i:i + size] for i in range(0, max(len(text) - overlap, 1), step)]

def embed(texts): return [ollama.embeddings(model=EMB, prompt=t)["embedding"] for t in texts]

def build(folder="docs"):
    for f in glob.glob(f"{folder}/**/*", recursive=True):
        if not f.endswith((".md", ".txt", ".pdf")): continue
        cs = chunk(read(f))
        db.upsert(ids=[f"{f}#{i}" for i in range(len(cs))], documents=cs, embeddings=embed(cs), metadatas=[{"src": f}] * len(cs))

def ask(q, k=4):
    hits = db.query(query_embeddings=embed([q]), n_results=k)
    ctx = "\n\n".join(f"[{i+1}] ({m['src']})\n{d}" for i, (d, m) in enumerate(zip(hits["documents"][0], hits["metadatas"][0])))
    prompt = f"只根据下面的资料回答问题；资料里没有答案就说\"资料中没有找到\"。回答后用 [编号] 标注引用。\n\n资料：\n{ctx}\n\n问题：{q}"
    r = ollama.chat(model=CHAT, messages=[{"role": "user", "content": prompt}], options={"temperature": 0.2})
    return r["message"]["content"]

if __name__ == "__main__":
    build()
    while True: print(ask(input("问：")), "\n")
```

运行：`python qa.py`，把 Markdown / PDF 放进 `docs/`，提问即可。

## 关键设计点

| 环节        | 说明                          | 深入                                               |
| --------- | --------------------------- | ------------------------------------------------ |
| 切分        | 片段大小与重叠影响检索质量               | [文档切分与 Embedding](1073_LM_RAG_Chunking.md)       |
| Embedding | 中文选 bge-m3 / Qwen-Embedding | [Embedding 模型选型](1078_LM_RAG_EmbeddingModels.md) |
| 检索        | 向量检索 + 关键词混合更稳              | [混合检索 BM25 加向量](1079_LM_RAG_HybridSearch.md)     |
| 重排序       | 对 Top-k 精排再取前几              | [检索与重排序](1075_LM_RAG_Rerank.md)                  |
| 提示        | 要求"仅依据资料"、可拒答、引用            | [Prompt 工程基础](1063_LM_Prompt_Basics.md)          |
| 评估        | 用问答对衡量命中与忠实度                | [RAG 评估](1076_LM_RAG_Evaluation.md)              |

表中三列：环节、说明、深入。

## 迭代改进清单

1.  **检索不准**：调切分大小、加重叠、换 Embedding 模型、加重排序、查询改写，见
    [查询改写与扩展](1080_LM_RAG_QueryRewrite.md)；
2.  **回答不忠实**：降低 temperature、强化"只依据资料"指令、要求引用；
3.  **多轮对话**：把历史问题改写成独立问题再检索；
4.  **速度慢**：缓存 Embedding、减小 k、使用更小的模型或量化，见 [Deploy
    Sizing](0844_LM_Deploy_Sizing.md)；
5.  **界面**：用 Gradio / Streamlit 做 Web 界面，或接 Open WebUI / AnythingLLM；
6.  **更新文档**：按文件哈希增量更新，见 [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
7.  **评测**：构造 20–50 个问答对，计算命中率，见
    [评测集构建](1149_LM_Eval_DatasetConstruction.md)。

## 常见问题

  - **答非所问**：片段过长 / 过短；看检索结果本身是否相关（先单独评估检索）；
  - **幻觉**：资料不足时模型仍编造——强化拒答指令，见 [RAG
    常见问题排查](1083_LM_RAG_Troubleshooting.md)；
  - **中文效果差**：Embedding 不适合中文；
  - **PDF 解析乱码 / 表格丢失**：用更好的解析器（Unstructured、MinerU 等）。

## Reference

  - [Chroma Docs](https://docs.trychroma.com/)
  - [Ollama Embeddings](https://ollama.com/blog/embedding-models)
  - [BGE-M3](https://huggingface.co/BAAI/bge-m3)
