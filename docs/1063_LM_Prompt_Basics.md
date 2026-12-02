---
Title | LM Prompt Basics
-- | --
Created @ | `2026-12-02T11:41:54Z`
Updated @| `2026-12-02T11:41:54Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1063)

---
# Prompt 工程基础

**提示工程（Prompt Engineering）**是通过设计输入文本来引导大模型产生期望输出的实践。它**不改变模型参数**，成本最低、迭代最快，是使用大模型的第一步。属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 一个好提示的构成

```mermaid
flowchart LR
    A["角色 / 背景"] --> B["任务指令"] --> C["上下文 / 资料"] --> D["示例（few-shot）"] --> E["输出格式与约束"] --> F["用户输入"]
```

图中：从角色到用户输入依次叠加；静态内容放前、动态内容放后，既清晰又便于缓存，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)。

要素 | 作用 | 示例
-- | -- | --
**角色** | 设定专业身份与口吻，见 [系统提示与角色设定](1067_LM_Prompt_SystemPrompt.md) | "你是资深数据库工程师"
**任务** | 明确要做什么（动词开头） | "把下面的日志归类为 5 种故障之一"
**上下文** | 提供完成任务所需信息 | 文档片段、用户画像、已有对话
**示例** | 展示期望的输入输出，见 [Few-shot 与 CoT](1064_LM_Prompt_FewShotCoT.md) | 2–5 个高质量样例
**格式** | 约束输出结构，见 [输出格式 JSON 与结构化](1068_LM_Prompt_StructuredOutput.md) | "只输出 JSON，字段 a、b、c"
**约束** | 范围、长度、语气、禁止事项 | "不超过 100 字，不要编造"

表中三列：要素、作用、示例。

## 核心原则

1. **清晰具体**：把隐含的期望写出来。"写一份总结"不如"面向非技术管理者，写 3 条要点，每条不超过 30 字"；
2. **提供充分上下文**：模型只能基于提示中的信息推理；
3. **分解复杂任务**：拆成步骤或多次调用（提示链），见 [ReAct 与思维树](1070_LM_Prompt_ReActToT.md)；
4. **给模型"思考空间"**：复杂推理让它先分析再回答（CoT），见 [Few-shot 与 CoT](1064_LM_Prompt_FewShotCoT.md)；
5. **用正向指令**：说"做什么"而不只是"不要做什么"；
6. **示例胜于描述**：格式和风格最好用示例展示；
7. **用分隔符区分内容**：`"""`、XML 标签（`<document>…</document>`）、Markdown 标题，防止指令与数据混淆，也有助于防注入，见 [提示注入与防护](1066_LM_Prompt_Injection.md)；
8. **迭代与评测**：提示是需要测试的"代码"，见 [提示词评测与回归](1072_LM_Prompt_Evaluation.md)。

## 示例：从模糊到清晰

```text
# 模糊
总结这篇文章。

# 清晰
你是一名科技编辑。请阅读 <article> 中的文章，面向忙碌的工程师写摘要：
1. 一句话核心结论（≤ 30 字）；
2. 3 条关键要点，每条 ≤ 40 字；
3. 如文章含数字结论，在要点中保留原数字；
若文章信息不足以回答，请写"信息不足"而不是猜测。
<article>
{文章正文}
</article>
```

## 常用技巧速查

技巧 | 说明
-- | --
**零样本 / 少样本** | 无示例 / 给几个示例
**思维链（CoT）** | "请一步步思考"，提升推理
**自我一致性** | 多次采样取多数，见 [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md)
**角色扮演** | 提升领域口吻与专业度
**输出前置约束** | 先说格式再给内容
**分步指令** | 编号步骤
**反向提示 / 自检** | "检查你的答案是否满足以上约束"
**留出退路** | 允许回答"不知道"，降低幻觉
**提示压缩** | 去冗余降成本，见 [提示压缩与长文本](1071_LM_Prompt_Compression.md)
**XML / JSON 结构化输入** | 对 Claude 等模型尤其有效

表中两列：技巧、说明。

## 模型与参数的影响

- **不同模型对提示敏感度不同**：同一提示在不同模型 / 版本上表现差异大，迁移后需重测；
- **推理模型**（o1 / R1 类）不需要"一步步思考"的提示，反而宜简洁明确，让模型自行推理，见 [推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md)；
- **采样参数**：事实 / 抽取 $T\approx0$，创作 $T\approx0.7$–1.0，见 [Logprobs 与采样实现](1011_LM_Infer_Logprobs.md)；
- **上下文长度与位置**：重要指令放开头或结尾，长文中间易被忽略（"Lost in the Middle"）；
- **对话模板**：使用模型规定的角色与特殊 token，见 [指令微调 SFT 实践](0962_LM_FT_SFT.md)。

## 提示工程的局限

局限 | 对策
-- | --
知识过时 / 缺失 | RAG，见 [LM RAG](0461_LM_RAG.md)
需要稳定的特定格式 / 风格 | 结构化输出（约束解码）或微调，见 [约束解码 Grammar](1010_LM_Infer_GrammarDecoding.md)、[LM FT](0410_LM_FT.md)
行为不稳定 | 评测回归 + 降温 + 校验重试
成本（提示太长） | 压缩、缓存、小模型
安全（注入） | 防护，见 [提示注入与防护](1066_LM_Prompt_Injection.md)

表中两列：局限、对策。

## 调试流程

1. 先写**最简单的提示**跑通；
2. 收集失败样例，分析是**指令不清**、**缺上下文**、**格式问题**还是**能力不足**；
3. 针对性修改一处，重新评测（一次只改一个变量）；
4. 固定一套**评测集**（含难例与边界），记录每版提示的得分；
5. 达到要求后**版本化**管理，见 [提示词模板与版本管理](1065_LM_Prompt_Templates.md)。

## Reference

- [Anthropic: Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [OpenAI: Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Google: Prompting guide](https://ai.google.dev/gemini-api/docs/prompting-intro)
- [A Systematic Survey of Prompt Engineering](https://arxiv.org/abs/2402.07927)

