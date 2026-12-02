---
Title | LM Agent Memory
-- | --
Created @ | `2026-12-02T11:56:27Z`
Updated @| `2026-12-02T11:56:27Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1088)

---
# Agent 记忆

LLM 本身**无状态**：每次调用只"看到"当前上下文。Agent 要完成长任务、跨会话保持连贯，就需要**记忆系统**。属于 [LM RoadMap](0858_LM_RoadMap.md)，跨会话 / 个性化见 [长期记忆与个性化](1096_LM_Agent_LongTermMemory.md)。

## 记忆的分类

类比认知科学：

类型 | 载体 | 内容 | 例子
-- | -- | -- | --
**感觉 / 工作记忆（短期）** | **上下文窗口** | 当前对话、正在执行的任务状态、近期工具结果 | 本轮对话历史、思维链
**情景记忆（Episodic）** | 外部存储（日志 / 向量库） | 过往发生的**具体事件 / 交互轨迹** | "上周用户让我订了 A 酒店，结果失败了"
**语义记忆（Semantic）** | 知识库 / 知识图谱 / 用户档案 | **事实与概念**（与时间无关） | "用户是素食者""公司报销上限 500 元"
**程序性记忆（Procedural）** | 提示 / 代码 / 技能库 / 微调权重 | **如何做事**的规则与技能 | 系统提示中的工作流、可复用的脚本（Voyager 技能库）
**参数记忆** | 模型权重 | 预训练 / 微调获得的知识 | 常识、语言能力

表中四列：类型、载体、内容、例子。

```mermaid
flowchart LR
    I["输入"] --> W["工作记忆：上下文窗口"]
    W --> L["LLM 推理"] --> O["输出 / 行动"]
    L -- "写入" --> LT[("长期记忆：向量库 / 图 / KV / 文件")]
    LT -- "检索" --> W
```

图中：长期记忆在需要时检索进工作记忆（上下文）；新信息经提炼后写入长期存储。

## 短期记忆：管理上下文窗口

上下文有限且昂贵，策略：

策略 | 做法 | 取舍
-- | -- | --
**全量保留** | 所有历史都放入 | 简单；超长后超限 / 昂贵 / Lost in the Middle
**滑动窗口** | 保留最近 $N$ 轮 | 丢失早期信息
**摘要（滚动 / 层次）** | LLM 压缩旧历史为摘要 + 保留近期原文 | 有损；需防丢关键细节
**关键信息抽取** | 把重要事实（偏好、约束、决策）提取为结构化"状态"，每轮带入 | 精确、紧凑
**工具结果裁剪** | 大输出写入文件，只在上下文留摘要 + 句柄 | Agent 常见瓶颈
**上下文编辑 / 清理** | 删除过期工具调用与无用中间结果 | 需谨慎
**外存 + 检索（"草稿本"）** | 写笔记到文件 / 备忘录，需要时读 | 长任务必备

表中三列：策略、做法、取舍。详见 [上下文压缩](1013_LM_Infer_ContextCompression.md)、[提示压缩与长文本](1071_LM_Prompt_Compression.md)。要点：**稳定的前缀有利于缓存**，把摘要追加到后部而不是改写开头，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)。

## 长期记忆：写入、存储、检索

### 写入（什么值得记）

- **显式**：用户说"请记住……"；
- **隐式抽取**：对话结束 / 每轮后让 LLM 判断并提炼"值得长期保存的事实"（偏好、身份、项目背景、决策、失败教训）；
- **去重与冲突处理**：新旧信息矛盾（"我搬到上海了"）→ **更新而非追加**，保留时间戳；
- **重要性打分**（Generative Agents）：每条记忆给重要性分，高分优先保留；
- **遗忘**：衰减、淘汰低价值 / 过期记忆，避免膨胀。

### 存储形态

形态 | 适用
-- | --
**向量库**（语义检索） | 非结构化事件 / 笔记，见 [向量数据库](1074_LM_RAG_VectorDB.md)
**键值 / 用户档案（JSON）** | 稳定属性（姓名、偏好、权限）
**关系库 / 结构化表** | 可精确查询的事实
**知识图谱** | 实体关系，时序图谱（Zep / Graphiti），见 [GraphRAG](1077_LM_RAG_GraphRAG.md)
**文件系统 / Markdown 笔记** | Agent 自己读写（CLAUDE.md、memory 文件），可读可审计
**混合** | 档案 + 向量 + 图

表中两列：形态、适用。

### 检索（何时、取什么）

综合多个信号对候选记忆打分，**Generative Agents** 的经典公式：

$$
\text{score}(m)=\alpha\,\text{recency}(m)+\beta\,\text{importance}(m)+\gamma\,\text{relevance}(m,q)
$$

其中：recency 是时间衰减（如 $e^{-\lambda\Delta t}$）；importance 是写入时的重要性评分；relevance 是与当前查询的语义相似度（嵌入余弦）；$\alpha,\beta,\gamma$ 是权重。取 Top-$k$ 注入上下文。

- **触发时机**：每轮自动检索 vs 让模型**通过工具主动读取记忆**（更省 token、更可控）；
- **MemGPT / Letta**：像操作系统管理内存——主上下文（RAM）与外部存储（磁盘），由模型通过函数调用自行分页换入换出；
- **反思（Reflection）**：定期把大量具体记忆**归纳成高层洞察**存回，减少检索噪声。

## 实现与框架

- **Mem0、Zep、Letta（MemGPT）、LangMem（LangGraph）、LlamaIndex Memory、Cognee**；
- LangGraph 的 **checkpointer（线程内状态）+ Store（跨线程长期记忆）**；
- 产品中的记忆功能（ChatGPT Memory、Claude 项目 / 记忆工具）；
- 轻量方案：一个 Markdown / JSON 文件 + 读写工具。

```python
# 极简长期记忆：抽取 → 存储 → 检索
facts = llm(f"从对话中提取值得长期记住的用户事实（偏好/身份/约束），JSON 列表：\n{dialog}")
for f in facts: store.upsert(embed(f["text"]), f | {"ts": now(), "user": uid})
relevant = store.search(embed(query), filter={"user": uid}, k=5)         # 检索时按用户隔离
prompt = f"已知用户信息：\n{fmt(relevant)}\n\n用户问题：{query}"
```

## 挑战

挑战 | 说明 / 对策
-- | --
**检索不准 / 噪声** | 多信号排序、重排、反思归纳
**记忆污染 / 错误固化** | 错误信息被存下并反复使用 → 来源与置信度、可纠正 / 删除
**矛盾与过时** | 时间戳、更新替换、时序图谱
**隐私与合规** | 记住的个人信息需**用户可见、可编辑、可删除**，按租户 / 用户隔离，加密，遵守 GDPR，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)
**记忆注入攻击** | 恶意内容被写入长期记忆后持续影响行为，见 [提示注入与防护](1066_LM_Prompt_Injection.md)
**成本与延迟** | 抽取 / 检索 / 摘要都要 LLM 或检索调用 → 异步写入、批处理
**评测困难** | LoCoMo、LongMemEval 等基准，见 [Agent 评测](1094_LM_Agent_Evaluation.md)
**过度个性化 / 回音室** | 提供关闭 / 临时模式

表中两列：挑战、说明 / 对策。

## 设计建议

1. **先把短期上下文管好**（摘要 + 工具结果外置），再引入长期记忆；
2. 记忆写入**异步**、**可审计**，并给用户可见与控制权；
3. **按类型存储**：稳定属性用结构化档案，事件用向量库；
4. 检索结果**带来源与时间**，让模型判断可信度；
5. 设置**容量与衰减**策略；
6. 在评测集上验证"记忆是否真的提升任务成功率"，避免无效复杂度。

## Reference

- [Generative Agents](https://arxiv.org/abs/2304.03442)
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)
- [A Survey on the Memory Mechanism of LLM-based Agents](https://arxiv.org/abs/2404.13501)
- [Mem0](https://arxiv.org/abs/2504.19413) / [Zep](https://arxiv.org/abs/2501.13956)
- [LongMemEval](https://arxiv.org/abs/2410.10813)

