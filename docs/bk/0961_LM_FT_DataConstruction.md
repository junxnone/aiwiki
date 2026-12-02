-----

| Title     | LM FT DataConstruction                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:52:12Z`                                |
| Updated @ | `2026-12-02T10:52:12Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/961) |

-----

# 微调数据构造

微调效果的 80% 取决于数据。**少而精**的高质量数据（如 LIMA 的 1000
条）往往胜过大量噪声数据。本文介绍指令数据的格式、来源、构造与质量控制。属于
[LM RoadMap](0858_LM_RoadMap.md)，训练实践见 [指令微调 SFT
实践](0962_LM_FT_SFT.md)，预训练数据见
[数据清洗与去重](0921_LM_Train_DataCleaning.md)。

## 常见数据格式

| 格式                  | 结构                                                                          | 用途                                          |
| ------------------- | --------------------------------------------------------------------------- | ------------------------------------------- |
| **Alpaca**          | `{"instruction", "input", "output"}`                                        | 单轮指令                                        |
| **ShareGPT / 对话**   | `{"conversations":[{"from":"human","value":..},{"from":"gpt","value":..}]}` | 多轮对话                                        |
| **OpenAI messages** | \`{"messages":\[{"role":"system                                             | user                                        |
| **偏好对**             | `{"prompt","chosen","rejected"}`                                            | DPO / 奖励模型，见 [DPO 与偏好优化](0976_LM_FT_DPO.md) |
| **带工具调用**           | assistant 消息含 `tool_calls`，另有 `tool` 角色                                     | Agent / Function Calling                    |

表中三列：格式、结构、用途。无论哪种格式，训练前都要套上目标模型的**对话模板**（chat template），特殊 token
必须与推理时一致。

## 数据来源

1.  **人工编写**：质量最高、成本最高，用于种子数据与评测；
2.  **开源数据集**：Alpaca、Dolly、OpenHermes、Tulu
    3、UltraChat、Infinity-Instruct、Magpie 等；注意许可证；
3.  **业务日志 / 工单 / 文档**：最贴近真实场景，需脱敏；
4.  **强模型合成**：Self-Instruct、Evol-Instruct、Magpie（让对齐模型自己续写用户提问）、**拒绝采样**（多采样、用奖励模型或规则挑最优），见
    [合成数据](0923_LM_Train_SyntheticData.md)；
5.  **改写已有资料**：文档 → 问答对，网页 → 摘要，代码 → 解释。

## 构造流程

``` mermaid
flowchart LR
    A["明确任务与能力清单"] --> B["收集种子与来源"] --> C["合成 / 扩增"] --> D["清洗：去重、过滤、脱敏"] --> E["质量打分与筛选"] --> F["配比与格式化"] --> G["小规模试训 + 评测"] --> H["迭代"]
```

图中：数据构造是**迭代闭环**——试训评测暴露的短板反过来指导补数据。

## 质量控制

  - **去重**：精确（哈希）+ 近似（MinHash / 嵌入相似度）；训练集与评测集之间必须去重，防止泄漏，见
    [基准污染](1153_LM_Eval_Contamination.md)；
  - **规则过滤**：长度、语言、乱码、拒答模板、"作为一个 AI 语言模型"之类的套话；
  - **打分**：用强模型 / 奖励模型给回答打分（准确、有用、无害），保留高分；IFD（指令跟随难度）、困惑度可挑"难而有价值"的样本；
  - **多样性**：用聚类或标签覆盖不同任务、领域、难度、长度；
  - **答案正确性**：数学 / 代码用可执行验证；
  - **脱敏与合规**：个人信息、版权、许可证。

## 配比与数量

  - 几百到几千条高质量数据即可让模型学会格式与风格；能力迁移通常需要几万到几十万条；
  - **混合通用数据**可缓解遗忘，见 [数据混合与领域适配](0965_LM_FT_DomainAdaptation.md)；
  - 按任务分层采样，避免单一类型主导；
  - 对话数据**只对 assistant 回复计算 loss**（mask 掉 prompt），见 [指令微调 SFT
    实践](0962_LM_FT_SFT.md)；
  - 回答长度分布要合理，避免模型总是长篇大论或过短。

## 常见坑

1.  模板不一致（训练用 A 模板、推理用 B 模板）；
2.  数据泄漏评测集；
3.  合成数据**错误被放大**（强模型的幻觉进入训练集）；
4.  风格单一，导致模型"一个口吻到底"；
5.  过多拒答样本导致过度拒绝，见 [安全对齐](0568_LM_FT_Alignment.md)。

## Reference

  - [LIMA: Less Is More for Alignment](https://arxiv.org/abs/2305.11206)
  - [Self-Instruct](https://arxiv.org/abs/2212.10560)
  - [Magpie](https://arxiv.org/abs/2406.08464)
  - [Tulu 3](https://arxiv.org/abs/2411.15124)
