-----

| Title     | LM App LangChain                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:05:14Z`                                 |
| Updated @ | `2026-12-02T12:05:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1099) |

-----

# LangChain 与 LlamaIndex

**LangChain** 与 **LlamaIndex** 是最流行的 LLM
应用开发框架。前者偏**通用编排**（链、Agent、工具、模型抽象），后者偏**数据与检索**（索引、RAG、数据连接器）。属于
[LM RoadMap](0858_LM_RoadMap.md)，Agent 框架见 [Multi-Agent 框架 AutoGen
CrewAI](1097_LM_Agent_Frameworks.md)。

## 定位对比

| 维度       | LangChain 生态                                   | LlamaIndex                                    |
| -------- | ---------------------------------------------- | --------------------------------------------- |
| **核心**   | 组件抽象 + LCEL 链 + **LangGraph** 状态图编排            | 数据框架：加载 → 解析 → 索引 → 检索 → 查询 / Agent           |
| **强项**   | 多模型 / 工具集成、Agent / 工作流、观测（LangSmith）           | **RAG**：文档解析（LlamaParse）、多种索引与检索策略、数据连接器（数百个） |
| **抽象层次** | 低层组件 + 高层预制                                    | 面向"数据 → 答案"的高层 API                            |
| **典型用途** | 聊天机器人、Agent、工具链、复杂流程                           | 知识库问答、文档分析、企业搜索                               |
| **生态**   | LangSmith（追踪评测）、LangServe / LangGraph Platform | LlamaCloud、LlamaParse、LlamaHub                |

表中三列：维度、LangChain 生态、LlamaIndex。二者**可组合使用**。

## LangChain 要点

  - **模型抽象**：统一的 Chat Model、Embedding、Retriever、VectorStore、Tool
    接口，切换供应商只改一行；
  - **LCEL（LangChain Expression Language）**：用 `|`
    组合可运行单元，天然支持流式、并行、重试、回退：

<!-- end list -->

``` python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_openai import ChatOpenAI
prompt = ChatPromptTemplate.from_messages([("system", "你是简洁的助手。"), ("user", "{question}")])
chain = prompt | ChatOpenAI(model="gpt-4o-mini", base_url="http://localhost:8000/v1") | StrOutputParser()
for tok in chain.stream({"question": "什么是 RAG？"}): print(tok, end="")
```

  - **RAG 链**：`retriever | format_docs | prompt | llm`；
  - **Agent**：新版推荐用 **LangGraph**（`create_react_agent` 或自定义图），旧的
    `AgentExecutor` 逐步淡出，见 [工作流编排](1090_LM_Agent_Workflow.md)；
  - **LangSmith**：追踪、评测、提示版本、数据集，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
  - **集成包**：`langchain-openai`、`langchain-community` 等按供应商拆分。

## LlamaIndex 要点

``` python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, Settings
from llama_index.llms.openai_like import OpenAILike
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
Settings.llm = OpenAILike(model="qwen2.5-72b", api_base="http://localhost:8000/v1", api_key="x", is_chat_model=True)
Settings.embed_model = HuggingFaceEmbedding("BAAI/bge-m3")
index = VectorStoreIndex.from_documents(SimpleDirectoryReader("docs/").load_data())
engine = index.as_query_engine(similarity_top_k=8)          # 可叠加重排、查询改写
print(engine.query("报销流程是什么？"))
```

  - **数据层**：Reader / 连接器、`NodeParser`（切分）、`IngestionPipeline`（缓存与增量），见
    [文档切分与 Embedding](1073_LM_RAG_Chunking.md)；
  - **索引**：Vector、Summary、Tree、Keyword Table、**Property Graph**（图 RAG，见
    [GraphRAG](1077_LM_RAG_GraphRAG.md)）；
  - **检索与后处理**：混合检索、Auto-Retrieval（Self-Query）、重排、MMR，见
    [检索与重排序](1075_LM_RAG_Rerank.md)；
  - **Workflows**：事件驱动的 Agent / 流程编排（`AgentWorkflow`）；
  - **LlamaParse / LlamaCloud**：复杂 PDF 解析与托管索引；
  - **评测**：内置 Faithfulness、Relevancy 等，见 [RAG
    评估](1076_LM_RAG_Evaluation.md)。

## 选型与使用建议

| 场景                         | 建议                                  |
| -------------------------- | ----------------------------------- |
| **快速搭建知识库问答 / 文档分析**       | LlamaIndex（或直接用 Dify / RAGFlow 等平台） |
| **复杂 Agent / 多步流程 / 人在回路** | **LangGraph**                       |
| 需要统一多家模型与工具                | LangChain 组件（或 LiteLLM 做模型网关）       |
| **生产环境追求可控与最少依赖**          | 直接用原生 SDK + 少量自写封装                  |
| 团队熟悉度 / 社区资源               | 两者文档与示例都很丰富                         |

表中两列：场景、建议。

## 优缺点与常见吐槽

**优点**：开箱即用的集成与模式、社区庞大、教程多、原型快； **缺点**：

1.  **抽象过多**，难看到真实提示与请求，排错困难；
2.  **API 变动频繁**，版本升级破坏性变更多（LangChain 0.1 → 0.2 → 0.3 → 1.0，大量旧教程失效）；
3.  依赖庞大、启动慢；
4.  简单任务显得过度设计；
5.  性能开销与隐藏的额外调用。

**缓解**：

  - 固定版本并写适配层，业务逻辑与框架解耦；
  - 打开调试 / 追踪（LangSmith、Langfuse、OpenTelemetry）查看实际提示；
  - **只用你需要的部分**（如只用文档解析与切分，或只用 Retriever 接口）；
  - 关键路径**自己实现**（提示、解析、重试），框架用于边缘集成；
  - 遵循 Anthropic 的建议：先直接用 API，理解后再选择性引入框架，见 [Agent
    架构与规划](1087_LM_Agent_Architecture.md)。

## 生态周边

  - **LiteLLM**：统一 100+ 模型的 OpenAI 兼容网关，见 [API 兼容 OpenAI
    接口](1060_LM_Deploy_OpenAIAPI.md)；
  - **Haystack**（deepset）、**Semantic
    Kernel**、**DSPy**（声明式提示优化）、**Instructor /
    Pydantic AI**（结构化输出）、**Vercel AI SDK**（前端）；
  - 可视化平台：**Dify、Flowise、Langflow、RAGFlow、FastGPT**，见
    [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
  - 观测：**LangSmith、Langfuse、Arize Phoenix**，见
    [应用评测与观测](1102_LM_App_Observability.md)。

## Reference

  - [LangChain 文档](https://python.langchain.com/) /
    [LangGraph](https://langchain-ai.github.io/langgraph/)
  - [LlamaIndex 文档](https://docs.llamaindex.ai/)
  - [LlamaParse](https://docs.cloud.llamaindex.ai/llamaparse/getting_started)
  - [Anthropic: Building Effective
    Agents](https://www.anthropic.com/engineering/building-effective-agents)
  - [DSPy](https://dspy.ai/)
