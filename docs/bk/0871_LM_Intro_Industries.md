-----

| Title     | LM Intro Industries                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:06:21Z`                                |
| Updated @ | `2026-12-02T13:19:40Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/871) |

-----

# 大模型行业应用概览

大模型已进入几乎所有行业。本文按行业梳理**典型场景、落地方式与关键难点**，属于 [LM
RoadMap](0858_LM_RoadMap.md)，应用开发的技术细节见 [LM App
系列](1099_LM_App_LangChain.md)。

## 通用场景

| 场景          | 典型能力            | 常用技术                                                    |
| ----------- | --------------- | ------------------------------------------------------- |
| 智能客服        | 多轮对话、知识问答、工单摘要  | RAG + 工具调用，见 [聊天机器人与客服](1103_LM_App_CustomerService.md) |
| 知识管理 / 企业搜索 | 文档问答、语义检索       | RAG、重排序，见 [智能搜索与问答](1104_LM_App_SmartSearch.md)         |
| 内容创作        | 写作、翻译、营销文案、PPT  | 提示工程，见 [写作与翻译](1107_LM_App_WritingTranslation.md)       |
| 办公助手        | 邮件、会议纪要、表格      | Copilot 形态，见 [办公助手](1108_LM_App_Copilot.md)             |
| 软件开发        | 代码补全、评审、测试生成、运维 | 代码模型 + Agent，见 [代码助手](1100_LM_App_CodeAssistant.md)     |
| 数据分析        | 自然语言查询数据库 / BI  | Text2SQL，见 [数据分析与 Text2SQL](1106_LM_App_Text2SQL.md)    |

表中三列：场景、典型能力、常用技术。

## 行业场景

  - **金融**：智能投顾问答、研报摘要、合规审查、反欺诈、客服；难点：准确性、可审计、数据合规；
  - **医疗**：病历结构化、辅助问诊、医学文献检索、影像报告生成；难点：幻觉风险与责任界定、隐私，需人工复核；
  - **法律**：合同审查、案例检索、文书生成；难点：引用准确、可追溯，见
    [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)；
  - **教育**：个性化辅导、批改、题目生成；难点：事实正确与学习效果评估；
  - **制造 / 工业**：设备手册问答、故障诊断、质检报告、工艺知识库；难点：专业术语与多模态（图纸、图像）；
  - **电商 / 零售**：商品描述生成、导购对话、评论分析；
  - **运营商 / 政务**：智能热线、公文写作、政策问答；难点：安全合规与私有化；
  - **科研**：文献综述、实验设计、代码生成，见 [AI for
    Science](1181_LM_Frontier_AIForScience.md)；
  - **游戏 / 娱乐**：NPC 对话、剧情生成、数字人，见
    [数字人与虚拟角色](1186_LM_Frontier_DigitalHuman.md)。

## 落地路径

``` mermaid
flowchart LR
    A[场景筛选：高频 高价值 容错高] --> B[原型验证：提示词 + 小评测集]
    B --> C[增强：RAG / 工具调用 / 微调]
    C --> D[安全与合规评估]
    D --> E[小范围试点 + 人在回路]
    E --> F[规模化与 LLMOps]
```

图中：先选容错高、价值明确的场景做原型，再用 RAG、工具、微调增强，评估安全合规后试点，最后规模化并建立运维体系，见 [LLMOps
概览](1110_LM_App_LLMOps.md)。

## 成功要素与常见失败原因

**成功要素**：明确的业务指标；高质量的领域数据与知识库；人在回路与反馈闭环；渐进式推进；评测体系，见
[测试与持续评估](1113_LM_App_ContinuousEval.md)。

**常见失败原因**：

1.  期望过高，把大模型当万能；
2.  缺少评测，靠"感觉好用"；
3.  数据质量差（文档脏乱、权限混乱）；
4.  忽视成本和延迟，见 [成本与延迟优化](1112_LM_App_CostLatency.md)；
5.  安全与合规准备不足，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)；
6.  没有用户反馈闭环，见 [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)。

## Reference

  - [McKinsey - The economic potential of generative
    AI](https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/the-economic-potential-of-generative-ai-the-next-productivity-frontier)
  - [a16z - Emerging Architectures for LLM
    Applications](https://a16z.com/emerging-architectures-for-llm-applications/)
