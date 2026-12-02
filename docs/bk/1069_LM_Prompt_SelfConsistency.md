-----

| Title     | LM Prompt SelfConsistency                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:42:15Z`                                 |
| Updated @ | `2026-12-02T11:42:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1069) |

-----

# 自我一致性与反思

单次采样的推理可能出错。**自我一致性（Self-Consistency）**通过**多次独立采样 +
投票**提升可靠性；**反思（Reflection /
Self-Refine）**让模型**检查并修正自己的输出**。二者都是用更多推理计算换更高准确率。属于 [LM
RoadMap](0858_LM_RoadMap.md)，基础见 [Few-shot 与
CoT](1064_LM_Prompt_FewShotCoT.md)。

## 自我一致性（Self-Consistency）

核心：同一问题采样 $k$ 条不同的推理链，**答案出现最多的获胜**。

``` mermaid
flowchart LR
    Q["问题"] --> S1["推理链1 → 答案 A"]
    Q --> S2["推理链2 → 答案 B"]
    Q --> S3["推理链3 → 答案 A"]
    Q --> S4["推理链4 → 答案 A"]
    S1 --> V["多数投票 → A"]
    S2 --> V
    S3 --> V
    S4 --> V
```

图中：多样化的推理路径可能各有错误，但**正确答案往往是最一致的**，投票可抵消随机错误。

$$ \\hat
a=\\arg\\max\_{a}\\sum\_{i=1}^{k}\\mathbb{1}\\big\[a\_i=a\\big\] $$

其中：$a\_i$ 是第 $i$ 条推理链得到的最终答案；$k$ 是采样数（常用 5–40）；$\\hat a$ 是投票结果。

要点：

  - 需要**温度 \> 0** 的采样（如 $T=0.7$–1.0）以获得多样性；
  - 答案须能**规范化后比较**（数字、选项、归一化字符串），开放式文本需先做抽取或聚类；
  - 收益在数学 / 常识推理上显著（GSM8K 提升十余个百分点），随 $k$ 增大边际递减；
  - 成本 = $k$ 倍 token，可并行；用 **早停**（前几次已高度一致则停止）与 **自适应采样**降低成本；
  - **加权投票**：用 logprob / 验证器分数 / 奖励模型加权（Best-of-N + RM），见 [过程奖励
    PRM](0984_LM_FT_PRM.md)；
  - **一致率本身是置信度信号**：多数票占比低说明模型不确定，可转人工 / 升级大模型，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)；
  - 变体：**Universal
    Self-Consistency**（让模型从多个自由文本答案中选最一致的）、**Mixture-of-Agents**、**多数一致
    + 辩论**。

## 反思与自我修正

### Self-Refine

``` mermaid
flowchart LR
    A["生成初稿"] --> B["自我批评：指出问题"] --> C["根据批评修订"] --> D{"满意？"}
    D -- "否" --> B
    D -- "是" --> E["输出"]
```

图中：同一个模型依次扮演"作者—评审—修订者"，迭代改进。

  - 适合：写作润色、代码风格、约束满足（"是否满足所有要求？"）；
  - 关键提示：批评要**具体、可操作**（"第 3 句缺少数据支持"），而非泛泛"可以更好"。

### Reflexion

Agent 在失败后写下**语言化的反思**并存入记忆，下次尝试时参考（"上次因为没检查边界条件导致失败"），用于多轮试错任务（编码、决策），见
[计划与反思](1091_LM_Agent_PlanReflect.md)、[Agent
记忆](1088_LM_Agent_Memory.md)。

### Chain-of-Verification（CoVe）

起草回答 → **提出验证问题** → **独立回答验证问题**（不看草稿以免被带偏）→ 修订最终答案。可降低事实性幻觉，见
[幻觉检测与缓解](1162_LM_Safety_Hallucination.md)。

### 外部反馈的自我修正

  - **代码**：运行测试 / 编译器，把报错回传让模型修复（效果可靠，来自**真实反馈**）；
  - **检索 / 引用校验**：检查回答是否被资料支持；
  - **规则 / 格式校验**：JSON schema 校验失败时回传错误，见 [输出格式 JSON
    与结构化](1068_LM_Prompt_StructuredOutput.md)；
  - **工具验证**：计算器 / 搜索核对事实。

## 重要的局限

> **没有外部反馈的纯"自我纠错"并不可靠。**（Huang et al., "LLMs Cannot Self-Correct
> Reasoning Yet"）

  - 模型**难以发现自己的推理错误**，且常把正确答案改错（"越改越错"）；
  - 自评偏向**自我肯定**（self-preference）；
  - 提升多来自：(a) 任务本身有可验证标准；(b) 反馈来自外部工具 / 更强模型 / 人类；(c) 提示里隐含了答案线索（oracle
    泄漏）；
  - 因此应优先使用**外部可验证信号**（测试、检索、规则）；纯语言反思用于风格、格式、完整性等"主观检查点"更有效。

## 与测试时计算扩展的关系

自我一致性、Best-of-N、反思、树搜索都属于**测试时计算（Test-time Compute）扩展**：用更多推理 token
换准确率，见
[长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)。推理模型（R1、o1）把"反思、回溯、验证"内化为长思维链，不再依赖外部提示技巧，见
[推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md)。

| 方法                   | 额外成本       | 提升来源     | 适用           |
| -------------------- | ---------- | -------- | ------------ |
| 自我一致性                | $k$ 倍并行采样  | 投票去噪     | 答案可比较的推理     |
| Best-of-N + 验证器 / RM | $N$ 倍 + 验证 | 选择最优     | 有可靠验证器       |
| Self-Refine          | 2–4 轮      | 迭代改进     | 写作 / 风格 / 约束 |
| Reflexion            | 多次尝试       | 经验积累     | Agent 试错     |
| 长思维链（推理模型）           | 单次但很长      | 内化的搜索与自检 | 难题           |

表中四列：方法、额外成本、提升来源、适用。

## 实践建议

1.  推理 / 选择题先上**自我一致性（5–10 次）**，看提升是否值得成本；
2.  有可执行 / 可检验反馈的任务，用**外部反馈循环**；
3.  设置**迭代上限**与**停止条件**，避免无限反思；
4.  记录一致率作置信度，低置信度走升级路径；
5.  对比成本 / 延迟 / 精度，评测见 [提示词评测与回归](1072_LM_Prompt_Evaluation.md)；
6.  并行采样用批处理与 Prefix Cache（共享提示），摊薄成本，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)。

## Reference

  - [Self-Consistency Improves Chain of Thought
    Reasoning](https://arxiv.org/abs/2203.11171)
  - [Self-Refine](https://arxiv.org/abs/2303.17651)
  - [Reflexion](https://arxiv.org/abs/2303.11366)
  - [Chain-of-Verification](https://arxiv.org/abs/2309.11495)
  - [Large Language Models Cannot Self-Correct Reasoning
    Yet](https://arxiv.org/abs/2310.01798)
  - [Universal Self-Consistency](https://arxiv.org/abs/2311.17311)
