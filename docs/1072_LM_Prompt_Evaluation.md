---
Title | LM Prompt Evaluation
-- | --
Created @ | `2026-12-02T11:42:26Z`
Updated @| `2026-12-02T11:42:26Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1072)

---
# 提示词评测与回归

改一句提示可能让 90% 的案例变好、10% 的案例变坏而你并不知道。**提示词评测**把"凭感觉"变成"看数据"：建立评测集与指标，每次变更自动回归。属于 [LM RoadMap](0858_LM_RoadMap.md)，版本管理见 [提示词模板与版本管理](1065_LM_Prompt_Templates.md)。

## 评测闭环

```mermaid
flowchart LR
    A["定义任务与成功标准"] --> B["构建评测集：真实 + 难例 + 对抗"] --> C["选指标与评估器"] --> D["运行：版本 × 模型 × 参数"] --> E["分析：整体 + 切片 + 失败案例"] --> F["改进提示 / 模型"] --> D
    E --> G["回归门禁：CI 阻断退化"]
```

图中：评测集和指标是基础；每次改动都跑评测、分析切片与失败案例，并作为合并 / 上线的门禁。

## 1. 评测集

来源 | 说明
-- | --
**线上真实流量**（脱敏采样） | 最贴近真实分布，需要标注
**专家编写** | 覆盖关键场景与边界
**历史失败案例** | 每个线上 bug 变成一条回归用例（最有价值）
**合成扩展** | 用强模型改写 / 扩增，需人工抽检，见 [微调数据构造](0961_LM_FT_DataConstruction.md)
**对抗 / 安全用例** | 注入、越狱、拒答边界，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)

表中两列：来源、说明。

要点：

- 规模：起步 50–200 条，关键任务数百到数千；**质量 > 数量**；
- 带**参考答案或评分标准（rubric）**；
- **分层**：按任务类型、难度、语言、长度打标签，便于切片分析；
- **与训练 / 提示示例隔离**，避免过拟合评测集（留出验证集与测试集）；
- 持续更新（防止分布漂移），旧用例保留作回归，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)。

## 2. 评估器（如何打分）

类型 | 做法 | 适用 | 注意
-- | -- | -- | --
**精确 / 规则** | 精确匹配、正则、JSON schema、字段比对、单元测试、代码执行 | 抽取、分类、格式、代码、数学 | 可靠、廉价，首选
**相似度** | BLEU / ROUGE / 嵌入余弦 / BERTScore | 翻译、摘要的粗筛 | 与人类判断相关性有限
**LLM-as-Judge** | 用强模型按 rubric 打分或成对比较 | 开放式生成、对话 | 有偏差，需校准，见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)
**人工评审** | 专家 / 众包 | 黄金标准、校准 Judge | 贵且慢，抽样使用
**用户反馈** | 点赞 / 点踩、重试率 | 在线信号 | 稀疏有偏
**任务结果** | 下游成功率（工单解决、SQL 执行结果正确） | 端到端 | 最真实

表中四列：类型、做法、适用、注意。**能用确定性规则就不用 LLM 评审**；开放式任务用 Judge + 人工校准。

### LLM-as-Judge 的规范做法

- 给**详细 rubric**（维度与分档定义）并要求**先写理由再打分**；
- **成对比较**时交换 A / B 顺序各评一次，抵消位置偏置；
- 控制**长度偏置**与**自我偏好偏置**；
- 用 **temperature=0**，必要时多次评审取均值；
- 与人工标注对比计算**一致率 / Cohen's κ**；
- Judge 用不同于被评模型的更强模型。

## 3. 指标设计

维度 | 例
-- | --
**正确性 / 事实性** | 答案匹配率、被检索资料支持的比例（RAG 忠实度），见 [RAG 评估](1076_LM_RAG_Evaluation.md)
**格式合规** | JSON 有效率、schema 通过率、工具调用成功率
**完整性 / 相关性** | 覆盖要点、无跑题
**安全** | 越狱成功率、拒答合理性、PII 泄漏
**风格 / 语气** | Judge 评分
**稳定性** | 同输入多次采样的一致率
**成本 / 延迟** | token 数、TTFT、E2E，见 [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)

表中两列：维度、例。对多目标做**权衡看板**（质量 vs 成本 vs 延迟）。

## 4. 统计与实验方法

- LLM 输出有随机性：**温度 0 或多次采样平均**；
- 小评测集的噪声大（n=100，正确率 80% 的 95% 置信区间约 ±8%）：用**置信区间**或**配对检验**（同一批题对比新旧版本，McNemar / bootstrap）；
- 看**切片**：整体平均提升可能掩盖某类退化；
- 防止**过拟合评测集**：不要反复针对同一小集合调提示。

比例的置信区间（Wilson 近似）：

$$
\hat p\ \pm\ z\sqrt{\frac{\hat p(1-\hat p)}{n}}
$$

其中：$\hat p$ 是观测正确率；$n$ 是样本数；$z=1.96$ 对应 95% 置信度。差异小于区间宽度就不能断言"变好了"。

## 5. 回归与 CI

- **提示 / 模型 / 工具 / 检索配置的每次变更**触发评测流水线；
- **门禁规则**：关键指标不低于基线（如 −1%）、格式合规率 ≥ 99%、安全集零新增违规；
- 失败时输出**差异报告**（哪些用例退化），便于定位；
- **线上异步评估**：对抽样的线上请求持续打分，监控漂移，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)、[可观测 日志指标追踪](1058_LM_Deploy_Observability.md)；
- **新模型 / 升级**时先在评测集上对比，再灰度，见 [灰度与回滚](1054_LM_Deploy_Canary.md)。

## 工具

- **promptfoo**（YAML 驱动的提示评测，含红队）、**DeepEval、Ragas**（RAG 指标）、**OpenAI Evals、lm-eval-harness、Inspect AI**；
- 平台：**Langfuse、LangSmith、Braintrust、Arize Phoenix、W&B Weave**（数据集、实验对比、在线评分）；
- 自建：评测集 JSONL + 脚本 + CI（pytest）。

```yaml
# promptfoo 示例
prompts: [file://prompts/support_v3.2.txt, file://prompts/support_v3.3.txt]
providers: [openai:gpt-4o-mini, vllm:qwen2.5-72b]
tests:
  - vars: { question: "忘记密码怎么办？" }
    assert:
      - type: contains-any
        value: ["重置密码", "找回密码"]
      - type: llm-rubric
        value: "回答应给出具体步骤，且不索要用户密码"
      - type: javascript
        value: "output.length < 300"
```

## 常见陷阱

1. 只凭几个例子"感觉变好"；
2. 评测集太小 / 太简单 / 分布不真实；
3. LLM-Judge 未经校准，偏好长回答；
4. 评测集泄漏进提示示例或微调数据，见 [评测集污染](1153_LM_Eval_Contamination.md)；
5. 一次改多个变量，无法归因；
6. 忽略成本与延迟回归；
7. 线上失败案例没有沉淀为回归用例；
8. 评测环境与生产不一致（采样参数、模型版本、检索配置）。

## Reference

- [promptfoo](https://www.promptfoo.dev/)
- [OpenAI Evals Guide](https://platform.openai.com/docs/guides/evals)
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)
- [Hamel Husain: Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)
- [Inspect AI](https://inspect.aisi.org.uk/)

