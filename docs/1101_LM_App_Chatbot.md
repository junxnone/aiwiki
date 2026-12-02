---
Title | LM App Chatbot
-- | --
Created @ | `2026-12-02T12:05:21Z`
Updated @| `2026-12-02T12:05:21Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1101)

---
# 对话系统设计

聊天机器人看似简单——"把对话历史发给模型"——但要做出**可靠、安全、体验好**的对话产品，需要系统化设计：状态、上下文、人设、控制、兜底。属于 [LM RoadMap](0858_LM_RoadMap.md)，具体场景见 [聊天机器人与客服](1103_LM_App_CustomerService.md)。

## 系统分层

```mermaid
flowchart TD
    U["用户"] --> F["前端：流式展示、停止 / 重试 / 反馈"]
    F --> G["网关：鉴权、限流、审计"]
    G --> D["对话管理：会话状态、上下文构建、路由"]
    D --> P["提示组装：系统提示 + 记忆 + 检索 + 历史 + 用户输入"]
    P --> M["模型层：LLM（可多模型）+ 工具"]
    M --> S["后处理：安全审核、格式化、引用"]
    S --> F
    D --> K[("存储：会话、记忆、反馈、日志")]
```

图中：对话管理层负责状态与上下文构建，是产品体验的核心；其余是通用基础设施。

## 对话管理的关键问题

### 1. 会话状态与上下文窗口

- **会话存储**：`session_id` + 消息列表（角色、内容、时间、工具调用、元数据）；
- **历史截断 / 摘要**：超出窗口时的策略（滑动窗口 + 摘要 + 关键事实），见 [Agent 记忆](1088_LM_Agent_Memory.md)、[上下文压缩](1013_LM_Infer_ContextCompression.md)；
- **保持前缀稳定**以利用缓存，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)；
- 多轮**指代消解**（检索型机器人需先把追问独立化，见 [查询改写与扩展](1080_LM_RAG_QueryRewrite.md)）。

### 2. 人设与行为规范

系统提示定义身份、语气、能力边界、拒答与升级规则，见 [系统提示与角色设定](1067_LM_Prompt_SystemPrompt.md)。要点：简洁一致、可测试、与业务规则一致。

### 3. 意图识别与路由

- **意图分类**（FAQ / 查询订单 / 投诉 / 闲聊 / 超范围）→ 不同处理链路：RAG、工具调用、规则流程、转人工，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)、[工作流编排](1090_LM_Agent_Workflow.md)；
- 对关键业务（退款、转账）使用**确定性流程**，LLM 只负责理解与措辞；
- 混合：**任务型对话**（槽位填充、流程）+ **开放域对话**（闲聊、问答）。

### 4. 槽位填充与澄清

任务型场景需要收集必要信息（日期、城市、订单号）：

- 定义 schema（必填 / 可选槽位）；LLM 抽取已知槽位，**缺失则追问**（一次问一个或合并问）；
- 校验与规范化（日期格式、枚举）；
- 允许用户**随时修改 / 取消**；
- 用结构化状态机保证流程可控，见 [输出格式 JSON 与结构化](1068_LM_Prompt_StructuredOutput.md)。

### 5. 知识与工具

- **RAG** 提供事实，**工具**执行动作（查订单、下单），见 [LM RAG](0461_LM_RAG.md)、[Function Calling](1085_LM_Agent_FunctionCalling.md)；
- 对有副作用的动作**二次确认**。

### 6. 兜底与升级

- **拒答策略**：超范围 / 无依据 / 低置信度时礼貌拒答并给出替代路径；
- **转人工**：触发条件（用户要求、情绪激烈、多次失败、高风险问题）；转接时**带上下文摘要**；
- **降级**：模型 / 检索故障时返回静态兜底话术、FAQ 链接。

### 7. 安全与合规

- 输入输出审核、敏感词、PII 脱敏，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)、[隐私与数据泄露](1165_LM_Safety_Privacy.md)；
- 防提示注入与越狱，见 [提示注入与防护](1066_LM_Prompt_Injection.md)；
- **披露 AI 身份**、免责声明，见 [合规与监管概览](1160_LM_Safety_Regulation.md)；
- 未成年人 / 心理健康等敏感场景有专门策略。

## 体验设计

维度 | 要点
-- | --
**响应速度** | 流式输出、骨架屏、"正在思考"提示，见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)
**可控性** | 停止生成、重新生成、编辑上一条、清空上下文
**透明度** | 标注"AI 生成"、显示引用来源、说明能力边界
**多模态** | 图片 / 文件 / 语音输入，见 [LM VLM](0506_LM_VLM.md)
**格式** | Markdown、表格、代码块、公式渲染；移动端适配
**反馈** | 👍 / 👎 + 原因，作为迭代数据，见 [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)
**引导** | 欢迎语、示例问题、追问建议（Follow-up suggestions）
**情感与语气** | 一致、得体；避免过度拟人与操纵性
**无障碍与多语言** | 自动识别语言、同语言回复

表中两列：维度、要点。

## 评估指标

指标 | 含义
-- | --
**任务成功率 / 解决率** | 用户问题是否被解决（无需转人工）
**首次接触解决率（FCR）、转人工率** | 客服场景核心
**回答质量**（准确、相关、有据） | LLM-Judge + 人工抽检，见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)
**用户满意度（CSAT / NPS）、👍 率** | 体验
**平均对话轮数 / 会话时长** | 效率（越少越好，视场景）
**拒答 / 幻觉 / 安全事件率** | 风险
**延迟（TTFT / 完成时间）与成本** | 运营，见 [应用评测与观测](1102_LM_App_Observability.md)

表中两列：指标、含义。上线前用**多轮对话评测集 + 模拟用户**，上线后用 A/B 与线上监控，见 [A/B 测试](1056_LM_Deploy_ABTest.md)、[测试与持续评估](1113_LM_App_ContinuousEval.md)。

## 常见问题

1. **长对话遗忘 / 偏离设定**：定期重申系统提示、摘要关键状态；
2. **过度迎合（Sycophancy）**：提示中要求客观、允许反驳；
3. **重复 / 啰嗦**：长度与风格约束、重复惩罚；
4. **被用户引导越狱**：护栏 + 系统层强制规则；
5. **多轮中矛盾**：关键事实存状态而非靠历史；
6. **并发会话资源竞争**：限流与排队，见 [弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)；
7. **上下文成本线性增长**：摘要、缓存、小模型处理简单轮。

## Reference

- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [A Survey on Dialogue Systems](https://arxiv.org/abs/2011.00372)
- [Rasa: Conversation design](https://rasa.com/docs/rasa/)
- [Google Conversation Design guidelines](https://developers.google.com/assistant/conversation-design/welcome)

