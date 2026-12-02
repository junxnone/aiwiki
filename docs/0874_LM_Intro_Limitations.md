---
Title | LM Intro Limitations
-- | --
Created @ | `2026-12-02T10:11:53Z`
Updated @| `2026-12-02T13:19:47Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/874)

---
# 大模型的局限与幻觉

大模型很强，但并不可靠：它们会**自信地编造**（幻觉）、受上下文长度限制、对提示敏感、知识有截止日期、推理会出错。理解这些局限，才能设计出可靠的系统。属于 [LM RoadMap](0858_LM_RoadMap.md)；幻觉检测与缓解见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)。

## 幻觉（Hallucination）

**幻觉**：生成内容看似流畅合理，却与事实或输入不符。类型：

类型 | 说明 | 例子
-- | -- | --
**事实性幻觉** | 与真实世界不符 | 编造不存在的论文、法条、API
**忠实性幻觉** | 与给定上下文 / 指令不一致 | 摘要里加入原文没有的内容
**逻辑幻觉** | 推理步骤错误但语气笃定 | 算术、多步推理出错
**引用幻觉** | 伪造出处、链接、数据 | 虚构参考文献

表中三列：类型、说明、例子。

### 成因

- 训练目标是**预测下一个 token 的概率**，而不是"说真话"，模型倾向给出**最像训练数据的流畅文本**；
- 训练数据中有错误、过时、冲突信息；
- 长尾知识记忆不足：越冷门越容易编；
- 对齐阶段奖励"有帮助"，可能鼓励**不愿说"不知道"**；
- 解码采样的随机性与长文本中误差累积（exposure bias）；
- 上下文太长时遗漏或混淆（"中间丢失"现象）。

### 缓解

1. **接入可靠知识**：RAG，让回答基于检索到的证据，并要求引用，见 [RAG](0461_LM_RAG.md)；
2. **工具验证**：计算用代码、事实用搜索；
3. **约束输出**：结构化输出、枚举、让模型允许"不确定 / 无法回答"，见 [输出格式 JSON 与结构化](1068_LM_Prompt_StructuredOutput.md)；
4. **降低随机性**：降低 temperature，见 [Softmax 与温度](0904_LM_Basics_SoftmaxTemperature.md)；
5. **自我检查**：多次采样一致性、反思、验证器，见 [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md)；
6. **训练侧**：对齐时奖励诚实与校准，微调加入"拒答"样本；
7. **人工复核**高风险输出。

## 其他典型局限

局限 | 表现 | 对策
-- | -- | --
**知识截止** | 不知道训练后发生的事 | RAG / 联网搜索
**上下文长度** | 超出窗口丢信息；长上下文中间部分利用差 | 切分、检索、上下文压缩，见 [上下文窗口与记忆](0875_LM_Intro_ContextWindow.md)
**提示敏感** | 措辞稍变结果不同 | 提示模板与回归评测，见 [提示词评测与回归](1072_LM_Prompt_Evaluation.md)
**推理不稳定** | 多步推理、数学、规划易错 | 思维链、推理模型、工具
**计数 / 字符级任务差** | 数字母、反转字符串出错（Token 化所致） | 用代码处理，见 [词表与 Token 化概览](0909_LM_Basics_Tokenization.md)
**不会"真正学习"** | 对话内不更新权重 | 记忆系统、微调
**偏见与有害内容** | 继承训练数据偏见 | 对齐与护栏，见 [偏见与公平性](1166_LM_Safety_Bias.md)
**提示注入** | 外部内容劫持指令 | 隔离与过滤，见 [提示注入与防护](1066_LM_Prompt_Injection.md)
**成本与延迟** | 大模型贵且慢 | 路由、缓存、量化

表中三列：局限、表现、对策。

## 设计原则

- **不要把模型当数据库或计算器**；
- **提供证据，要求引用**，并核对；
- **关键环节人在回路**；
- 为失败设计**降级与兜底**；
- 持续评估与监控，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## Reference

- [A Survey on Hallucination in Large Language Models](https://arxiv.org/abs/2311.05232)
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- [Survey of Hallucination in Natural Language Generation](https://arxiv.org/abs/2202.03629)


