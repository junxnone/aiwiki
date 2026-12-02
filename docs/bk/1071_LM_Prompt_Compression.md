-----

| Title     | LM Prompt Compression                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:42:22Z`                                 |
| Updated @ | `2026-12-02T11:42:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1071) |

-----

# 提示压缩与长文本

长提示意味着**更高的成本、更长的 TTFT**，并可能触发 "Lost in the Middle"
使质量下降。本文汇总缩短提示与处理超长文本的**应用层方法**。属于
[LM RoadMap](0858_LM_RoadMap.md)，模型 / 引擎层见
[上下文压缩](1013_LM_Infer_ContextCompression.md)、[长上下文推理](1012_LM_Infer_LongContext.md)。

## 成本直觉

Prefill 成本近似线性于提示长度；API 按输入 token 计费；每个请求重复发送的系统提示、示例、文档乘上请求量后极为可观。例如 5K
token 的固定提示、日 100 万次请求，每天 50 亿输入 token。

$$ \\text{输入成本}=n\_{\\text{in}}\\times p\_{\\text{in}}\\times
N\_{\\text{req}} $$

其中：$n\_{\\text{in}}$ 是每请求输入 token；$p\_{\\text{in}}$
是输入单价；$N\_{\\text{req}}$ 是请求量。\*\*压缩
$n\_{\\text{in}}$、缓存重复部分（降低有效
$p\_{\\text{in}}$）\*\*都直接降本，见
[成本优化与削峰](1059_LM_Deploy_CostOptimization.md)。

## 方法分层

``` mermaid
flowchart TD
    A["提示 / 长文本"] --> B["1 精简：删冗余、结构化、去重"]
    A --> C["2 选择：只送相关内容（RAG / 重排 / 过滤）"]
    A --> D["3 压缩：摘要、token 剪枝（LLMLingua）"]
    A --> E["4 缓存：前缀缓存 / 提示缓存"]
    A --> F["5 分治：分块 → Map-Reduce / 递归摘要"]
```

图中：按"能无损先无损"的顺序——先精简与选择，再有损压缩，辅以缓存与分治。

### 1\. 精简（几乎无损）

  - 删除重复指令、礼貌套话、无用示例；一条规则只说一次；
  - 用**简洁结构**替代冗长描述（列表 / 表格 / 紧凑 JSON）；
  - 清洗输入：去掉 HTML 标签、导航栏、页眉页脚、重复空白、无意义字段；
  - 文档转 **Markdown** 比原始 HTML / PDF 文本省 token；
  - 数值 / 表格用紧凑格式（CSV 比 JSON 省 30%–50% token）；
  - 注意 **tokenizer 差异**：中文、代码、数字 token 效率不同，用目标模型 tokenizer 度量。

### 2\. 选择（相关性过滤）

  - **RAG**：检索 Top-k 相关片段而非塞整篇，见 [LM
    RAG](0461_LM_RAG.md)、[检索与重排序](1075_LM_RAG_Rerank.md)；
  - **重排 + 截断**：多取后重排，保留最相关的 $k'$ 个；
  - **句子级选择**（提取式压缩）：对检索片段进一步抽取与问题最相关的句子；
  - **示例动态选择**（kNN few-shot）代替固定大量示例，见 [Few-shot 与
    CoT](1064_LM_Prompt_FewShotCoT.md)；
  - **对话历史裁剪**：保留最近 $N$ 轮 + 关键事实摘要，见 [Agent
    记忆](1088_LM_Agent_Memory.md)。

### 3\. 压缩（有损）

  - **摘要 / 滚动摘要**：LLM 总结旧内容；精确细节（数字、ID、代码）逐字保留；
  - **LLMLingua 系列**：用小模型按 token 信息量剪枝，2–20× 压缩，见
    [上下文压缩](1013_LM_Infer_ContextCompression.md)；
  - **软提示压缩（Gist / ICAE）**：需要训练，端到端压缩为少量向量；
  - **关键信息抽取**：把长文档转为结构化要点（实体、事实、表格）。

### 4\. 缓存

  - **提示缓存 / 前缀缓存**：固定的系统提示、示例、文档放在前面，命中后输入 token **折扣 50%–90%** 且 TTFT
    更低，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)；
  - 写法：**静态在前、动态在后**；
  - 与压缩权衡：压缩会改变前缀可能破坏缓存，优先"压缩动态部分、保持静态前缀稳定"。

### 5\. 超长文本的分治

文档超过上下文窗口，或虽能放入但质量下降时：

| 方案               | 做法                  | 适用           |
| ---------------- | ------------------- | ------------ |
| **Map-Reduce**   | 分块各自处理（摘要 / 抽取）→ 汇总 | 摘要、抽取、统计，可并行 |
| **Refine（迭代细化）** | 依次读块，不断更新答案         | 需保持顺序依赖，串行慢  |
| **层次摘要**         | 块 → 章 → 全文          | 超长书籍 / 会议记录  |
| **检索式（RAG）**     | 先索引后按问题检索           | 问答           |
| **滑动窗口 + 重叠**    | 块间保留重叠避免边界丢信息       | 流式 / 日志      |
| **长上下文模型一次读入**   | 直接 100K–1M          | 小规模全局推理，成本高  |

表中三列：方案、做法、适用。**块大小**常取 500–2000 token，重叠 10%–20%，见 [文档切分与
Embedding](1073_LM_RAG_Chunking.md)。

## 位置效应：Lost in the Middle

模型对**开头与结尾**的信息更敏感，中间信息召回率下降。对策：

1.  **关键指令放开头或结尾**（甚至首尾各一次）；
2.  检索结果按**相关度重排**，把最相关的放在两端，次相关放中间；
3.  缩短上下文，减少"中间"区域；
4.  对关键事实在问题之后**再次引用**。

## 评估压缩的效果

1.  **任务指标**：压缩前后在评测集上的准确率 / 胜率（最重要）；
2.  **压缩率**与成本 / 延迟收益；
3.  **信息保真**：关键事实（数字、实体、否定词）是否保留，尤其摘要；
4.  **鲁棒性**：不同类型文档、长度的表现；
5.  见 [提示词评测与回归](1072_LM_Prompt_Evaluation.md)；
6.  **压缩本身的成本**：LLM 摘要要花钱，需摊销（压缩一次、复用多次时划算）。

## 常见陷阱

1.  摘要丢掉后来才重要的细节；
2.  过度压缩让指令含糊，模型行为变差；
3.  改写前缀使缓存失效，成本反升；
4.  分块切断了语义单元（表格 / 代码块）；
5.  只看 token 数，不看模型实际质量；
6.  压缩后的提示更易被注入或产生歧义，见 [提示注入与防护](1066_LM_Prompt_Injection.md)。

## Reference

  - [LLMLingua](https://arxiv.org/abs/2310.05736)
  - [Lost in the Middle](https://arxiv.org/abs/2307.03172)
  - [Anthropic Prompt
    Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
  - [Learning to Compress Prompts with Gist
    Tokens](https://arxiv.org/abs/2304.08467)
  - [LangChain: Summarization strategies (Map-Reduce /
    Refine)](https://python.langchain.com/docs/tutorials/summarization/)
