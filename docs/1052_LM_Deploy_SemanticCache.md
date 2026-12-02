---
Title | LM Deploy SemanticCache
-- | --
Created @ | `2026-12-02T11:30:50Z`
Updated @| `2026-12-02T11:30:50Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1052)

---
# 语义缓存

**语义缓存（Semantic Cache）**对"意思相同但文字不同"的请求复用此前的回答，**绕过模型推理**，把成本与延迟降到接近零。与引擎内部的 KV 前缀缓存不同，它缓存的是**最终回答**。属于 [LM RoadMap](0858_LM_RoadMap.md)，引擎层缓存见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)。

## 缓存层次

层 | 缓存什么 | 命中条件 | 节省
-- | -- | -- | --
**精确缓存** | 请求（含参数）→ 回答 | 完全相同（哈希） | 全部推理成本
**语义缓存** | 请求 → 回答 | 嵌入相似度 ≥ 阈值 | 全部推理成本，命中率更高
**前缀 / KV 缓存** | 提示前缀的 KV | 前缀相同 | 仅 Prefill，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)
**云 API 提示缓存** | 同上（厂商侧） | 前缀相同 | 输入 token 折扣
**检索 / 工具结果缓存** | RAG 检索结果、工具调用结果 | 查询相同 | 外部调用成本

表中四列：层、缓存什么、命中条件、节省。语义缓存与其他层**互补**。

## 工作流程

```mermaid
flowchart LR
    Q["用户请求"] --> N["预处理：规范化、提取关键字段"] --> E["计算嵌入向量"] --> S["向量库近邻检索（Top-1）"]
    S --> T{"相似度 ≥ 阈值 且 上下文一致？"}
    T -- "命中" --> H["直接返回缓存回答（毫秒级）"]
    T -- "未命中" --> M["调用 LLM → 返回回答 → 写入缓存（带 TTL / 元数据）"]
```

图中：请求先转成嵌入，在向量库里找最相似的历史请求；相似度够高且条件一致就直接返回缓存的回答，否则走模型并写入缓存。

相似度（余弦）：

$$
\text{sim}(q,q_i)=\frac{e(q)\cdot e(q_i)}{\lVert e(q)\rVert\,\lVert e(q_i)\rVert}\ \ge\ \tau
$$

其中：$e(\cdot)$ 是嵌入模型输出的向量；$q$ 是新请求；$q_i$ 是缓存中的历史请求；$\tau$ 是相似度阈值（常见 0.85–0.95，越高越保守）。

## 适用与不适用

**适用**：

- **FAQ / 客服 / 知识问答**：大量重复或近义问题；
- **高频固定任务**：翻译常见句、分类、标准化改写；
- **教育 / 演示 / 公开问答**；
- **成本敏感且回答稳定**的场景（命中率 20%–60% 常见）。

**不适用 / 需谨慎**：

- **个性化或带上下文的对话**（回答依赖用户、会话历史、时间）；
- **时效性强**（股价、新闻、"今天"）；
- **含敏感 / 私有数据**（跨用户泄漏风险）；
- **创意生成**（用户期望每次不同）；
- **安全关键**（医疗、法律）——缓存的"相似"回答可能不适用当前细节；
- **工具调用 / Agent 动作**（副作用）。

## 关键设计

### 1. 缓存键与"上下文一致性"

仅靠问题文本嵌入会**错误命中**：同一个问题在不同系统提示、不同用户、不同文档版本、不同语言、不同模型版本下答案不同。**缓存键应包含**：模型版本 + 系统提示哈希 + 采样参数（温度等）+ 租户 / 权限域 + 知识库版本；只在这些**完全一致**的子集内做语义匹配，用元数据过滤。

### 2. 阈值与误命中

- 阈值过低 → 把不同问题的回答错发给用户（"否定 / 数字 / 实体"差异最致命：如"能 / 不能"、"2024 / 2025"、"A 公司 / B 公司"）；
- 提高精度的办法：**两阶段校验**（嵌入召回 → 轻量 Cross-Encoder / 小模型判断"是否同一问题" → 才命中）、**实体 / 数字一致性检查**、对短查询用更高阈值；
- 用线上标注 / A-B 评估**误命中率**与**满意度**，调阈值；
- 指标：命中率、误命中率、节省成本、命中请求的反馈。

### 3. 过期与失效

- **TTL**（按内容类型设置：FAQ 数天，新闻数分钟）；
- **版本失效**：知识库 / 模型 / 提示更新时清空或带版本号隔离；
- **负反馈驱逐**：用户点踩 / 人工纠错后删除该条目；
- **容量与淘汰**：LRU / LFU。

### 4. 安全与隐私

- **租户隔离**：缓存按租户 / 权限分区，防止跨用户泄漏（尤其带私有数据的回答）；
- **PII 脱敏**后再写入；
- **缓存投毒**：攻击者精心构造请求写入恶意回答，后续相似请求命中——写入前过内容审核，限制写入来源，见 [输出过滤与审核](1157_LM_Safety_OutputModeration.md)、[提示注入与防护](1066_LM_Prompt_Injection.md)；
- 时间侧信道（命中更快）可被用来探测他人请求。

## 实现

组件 | 选项
-- | --
嵌入模型 | 小型多语言嵌入（bge-small / m3e / text-embedding），延迟几毫秒到几十毫秒，见 [Embedding 模型选型](1078_LM_RAG_EmbeddingModels.md)
向量库 | Redis（RediSearch / Vector）、Milvus、Qdrant、pgvector、FAISS，见 [向量数据库](1074_LM_RAG_VectorDB.md)
框架 | **GPTCache**、LangChain / LlamaIndex 缓存、LiteLLM Cache、Redis LangCache、各 API 网关的语义缓存插件
部署位置 | **API 网关层**（对所有模型通用）

```python
# 极简示意：嵌入 + 近邻 + 阈值
import numpy as np
cache = []                                                  # [(embedding, scope_key, answer, ts)]
def lookup(q, scope, tau=0.92):
    v = embed(q); best = max(((float(np.dot(v, e)), a) for e, s, a, _ in cache if s == scope), default=(0, None))
    return best[1] if best[0] >= tau else None
def answer(q, scope):
    if (hit := lookup(q, scope)): return hit               # 命中：毫秒级返回
    a = llm(q); cache.append((embed(q), scope, a, now())); return a    # 未命中：调用模型并写入
```

生产环境使用向量库的 ANN 检索与元数据过滤替代线性扫描。

## 收益估算

$$
\text{节省}=h\cdot(C_{\text{LLM}}-C_{\text{cache}})-(1-h)\,C_{\text{cache}}
$$

其中：$h$ 是命中率；$C_{\text{LLM}}$ 是一次 LLM 调用的成本；$C_{\text{cache}}$ 是一次缓存查询（嵌入 + 检索）的成本（通常 $\ll C_{\text{LLM}}$，约 1/100–1/1000）。未命中时要额外支付查询成本，所以命中率太低（< 5%）不划算；命中还可把延迟从秒级降到几十毫秒。

## 常见陷阱

1. **只用文本相似度，不看上下文**导致错答；
2. 阈值拍脑袋，无评估；
3. 缓存了**错误或低质量**回答并反复提供（需质量门槛：只缓存高置信 / 被点赞的回答）；
4. 多轮对话中缓存"最后一句"忽略历史；
5. 跨租户共享缓存；
6. 忽视缓存失效（知识更新后仍给旧答案）；
7. 采样温度非 0 时缓存会固化某一个随机结果（可接受则无妨，否则按需绕过）。

## Reference

- [GPTCache](https://github.com/zilliztech/GPTCache)
- [Redis LangCache / 语义缓存](https://redis.io/docs/latest/develop/ai/langcache/)
- [Semantic Cache for LLMs（综述博客）](https://www.helicone.ai/blog/semantic-caching)
- [LiteLLM: Caching](https://docs.litellm.ai/docs/proxy/caching)

