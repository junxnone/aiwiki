-----

| Title     | LM RAG Evaluation                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:48:29Z`                                 |
| Updated @ | `2026-12-02T11:48:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1076) |

-----

# RAG 评估

RAG 是**检索 +
生成**的流水线，出错可能来自任一环节。评估必须**分层**：先看检索对不对，再看生成是否忠于资料，最后看端到端效果。属于
[LM RoadMap](0858_LM_RoadMap.md)，通用方法见
[提示词评测与回归](1072_LM_Prompt_Evaluation.md)。

## 评估框架

``` mermaid
flowchart LR
    Q["问题"] --> R["检索组件"] --> C["上下文"] --> G["生成组件"] --> A["答案"]
    R -. "检索指标：命中、排序、相关性" .-> E1["评估 1"]
    C -. "上下文质量：精确率、召回率、冗余" .-> E2["评估 2"]
    G -. "生成指标：忠实度、答案相关性、正确性" .-> E3["评估 3"]
    A -. "端到端：正确率、用户满意度" .-> E4["评估 4"]
```

图中：分别评估检索、上下文、生成与端到端，才能定位问题来自哪一环。

## 1\. 检索指标

需要标注"问题 → 相关文档 / 片段"：

| 指标                      | 含义                        |
| ----------------------- | ------------------------- |
| **Hit Rate / Recall@k** | Top-$k$ 是否包含至少一个 / 全部相关片段 |
| **MRR**                 | 首个相关结果排名的倒数均值             |
| **nDCG@k**              | 考虑排序位置与分级相关               |
| **Precision@k**         | Top-$k$ 中相关片段占比           |

表中两列：指标、含义。

$$ \\text{MRR}=\\frac1{|Q|}\\sum\_{i=1}^{|Q|}\\frac1{\\text{rank}\_i} $$

其中：$|Q|$ 是查询数；$\\text{rank}\_i$ 是第 $i$ 个查询第一个相关结果的名次。

标注成本高 → 用 LLM 辅助判断"片段是否包含回答所需信息"，并人工抽检。

## 2\. 生成指标（RAGAS 等"三元组"）

无需标准答案即可用 LLM 评估三个关系（Query、Context、Answer）：

| 指标                                   | 问的问题                 | 低分意味着            |
| ------------------------------------ | -------------------- | ---------------- |
| **Faithfulness / Groundedness（忠实度）** | 答案中的陈述是否都能由上下文支持？    | **幻觉**：生成了资料外的内容 |
| **Answer Relevancy（答案相关性）**          | 答案是否切题回应了问题？         | 答非所问、冗余          |
| **Context Precision（上下文精确率）**        | 检索到的上下文里相关内容的排序 / 占比 | 噪声多、相关内容排得靠后     |
| **Context Recall（上下文召回率）**           | 回答所需信息是否被检索覆盖（需参考答案） | 检索漏了关键内容         |
| **Answer Correctness（答案正确性）**        | 与参考答案的一致性（语义 + 事实）   | 最终错误             |

表中三列：指标、问的问题、低分意味着。

**忠实度**的典型计算：把答案拆成原子陈述，逐条用 LLM 判断是否被上下文蕴含：

$$
\\text{Faithfulness}=\\frac{|{\\text{被上下文支持的陈述}}|}{|{\\text{答案中的全部陈述}}|}
$$

其中：分子分母均为答案拆分出的原子陈述计数。

## 3\. 诊断矩阵

| 检索    | 生成         | 现象                   | 对策                                                            |
| ----- | ---------- | -------------------- | ------------------------------------------------------------- |
| 好     | 好          | 正确                   | —                                                             |
| **差** | —（被带偏）     | 资料没找到，答错或拒答          | 改切分 / 嵌入 / 混合检索 / 重排 / 查询改写，见 [检索与重排序](1075_LM_RAG_Rerank.md) |
| 好     | **差**      | 资料有但没用对：忽略、曲解、混入外部知识 | 改提示（强调"仅依据资料"）、减少噪声、换更强模型、引用约束                                |
| 好     | 好但**拒答过度** | 有答案却说不知道             | 调低阈值 / 提示放宽                                                   |
| 差     | 好（编造）      | 无资料却自信回答             | 增加"无依据则拒答"，忠实度检测                                              |

表中四列：检索、生成、现象、对策。详见 [RAG 常见问题排查](1083_LM_RAG_Troubleshooting.md)。

## 4\. 评测集构建

  - **来源**：真实用户问题（日志）+ 专家编写 + 从文档**合成问答对**（LLM 读文档片段生成问题与答案，RAGAS
    TestsetGenerator、LlamaIndex DatasetGenerator）；
  - **类型多样性**：事实查询、多跳推理、对比、汇总、数值计算、**无答案**（应拒答）、多轮 / 指代；
  - **标注**：问题、参考答案、**相关片段 ID**、答案所需文档；
  - **合成数据的偏差**：问题往往过于贴近片段原文（词汇重叠高），**偏容易**；混入真实问题与人工难例；
  - 规模：几十到数百条起步，保持更新，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
  - 隔离调参与最终评测，避免过拟合。

## 5\. LLM-as-Judge 的使用与校准

  - 用于忠实度 / 相关性 / 正确性打分，**需要 rubric 与结构化输出**，见
    [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)；
  - 用**人工标注子集校准**，计算与人类的一致率；
  - 裁判模型应强于被评系统；固定温度；
  - 小心位置 / 长度 / 自我偏好偏置。

## 6\. 端到端与线上指标

  - **端到端正确率**（人工 / Judge / 规则）；
  - **引用准确性**：引用的片段是否真的支持该句（Citation precision / recall）；
  - **拒答质量**：该拒答时拒答、不该拒答时回答；
  - **用户反馈**：点赞 / 点踩、追问率、转人工率；
  - **延迟与成本**：检索 + 重排 + 生成的时延与 token；
  - 线上抽样持续评估，监控漂移，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## 工具

  - **RAGAS**、**DeepEval**、**TruLens**（RAG Triad）、**ARES**、**LlamaIndex
    Evaluation**、**LangSmith / Langfuse / Phoenix**（数据集 + 追踪 + 评分）；
  - 基准：**BEIR / MTEB**（检索）、**RGB、CRAG、MultiHop-RAG、FRAMES、HotpotQA /
    Natural Questions**（端到端）。

<!-- end list -->

``` python
# RAGAS 示例
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy, context_precision, context_recall
result = evaluate(dataset,           # 含 question / answer / contexts / ground_truth
                  metrics=[faithfulness, answer_relevancy, context_precision, context_recall])
print(result.to_pandas().describe())
```

## 实践建议

1.  **先评检索**：多数 RAG 问题出在检索，优先把 Hit Rate / Recall@k 提上去；
2.  一次只改一个变量（块大小、嵌入、$k$、重排、提示），对比指标；
3.  同时看**平均与切片**（按问题类型、文档来源）；
4.  把线上失败案例加入评测集；
5.  报告含置信区间，小样本不要过度解读；
6.  评估也要覆盖**安全**：越权检索、间接注入，见 [提示注入与防护](1066_LM_Prompt_Injection.md)。

## Reference

  - [RAGAS](https://arxiv.org/abs/2309.15217)
  - [Evaluation of Retrieval-Augmented Generation: A
    Survey](https://arxiv.org/abs/2405.07437)
  - [ARES](https://arxiv.org/abs/2311.09476)
  - [CRAG benchmark](https://arxiv.org/abs/2406.04744)
  - [TruLens RAG
    Triad](https://www.trulens.org/getting_started/core_concepts/rag_triad/)
