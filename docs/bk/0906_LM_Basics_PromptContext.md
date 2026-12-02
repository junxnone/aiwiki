-----

| Title     | LM Basics PromptContext                               |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:27Z`                                |
| Updated @ | `2026-12-02T10:26:27Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/906) |

-----

# Prompt 与上下文

在大模型里，**提示（Prompt）就是输入给模型的全部上下文**：模型除了权重之外，唯一能"看到"的信息就是它。理解提示由哪些部分构成、如何被拼接成
token 序列，是做好提示工程与调试的基础。属于 [LM RoadMap](0858_LM_RoadMap.md)，写作技巧见 [Prompt
工程基础](1052_LM_Prompt_Basics.md)。

## 提示的组成

一次请求最终送入模型的序列通常由多段拼接而成：

``` mermaid
flowchart LR
    A["特殊 token<br/>bos"] --> B["系统提示<br/>角色 规则 格式"] --> C["少样本示例<br/>few-shot"] --> D["检索文档 / 工具结果<br/>RAG 与 Agent"] --> E["历史对话"] --> F["当前用户输入"] --> G["生成起始标记<br/>assistant"]
```

图中：系统提示、示例、检索内容、历史与用户输入按顺序排成**一个序列**，模型把它当成一段文本做自回归预测——**没有"系统通道""用户通道"之分，只是对话模板用特殊
token 标出角色**。

## 对话模板

聊天模型通过**对话模板**把多轮消息格式化为带角色标记的文本，例如（ChatML 风格）：

``` text
<|im_start|>system
你是一个简洁的助手。<|im_end|>
<|im_start|>user
介绍一下 RAG<|im_end|>
<|im_start|>assistant
```

  - 不同模型模板不同（ChatML、LLaMA-3 的 `<|start_header_id|>`、Gemma 的
    `<start_of_turn>`）；
  - **用错模板会严重降低质量**（用 Base 模型的纯文本方式喂 Instruct 模型，或反之）；
  - 使用 `tokenizer.apply_chat_template` 自动处理，见 [Transformers
    推理入门](0884_LM_Intro_TransformersInfer.md)；
  - 推理服务（vLLM / TGI）的 `/v1/chat/completions` 会自动套用模板。

## 角色与优先级

| 角色                  | 作用                       |
| ------------------- | ------------------------ |
| `system`            | 开发者设定：身份、规则、风格、输出格式、安全约束 |
| `user`              | 用户请求                     |
| `assistant`         | 模型之前的回答（多轮历史、也可预填开头引导格式） |
| `tool` / `function` | 工具调用结果                   |

**模型被训练为"系统提示优先于用户提示"**，但这是**统计倾向而非强制保证**：用户输入、检索文档里的恶意指令仍可能覆盖系统规则，见
[提示注入与防护](1055_LM_Prompt_Injection.md)。

## 上下文即"工作内存"

  - 模型**无状态**：每次请求都要把需要的信息放进上下文；
  - 容量由窗口限制，见 [上下文窗口与记忆](0875_LM_Intro_ContextWindow.md)；
  - 位置效应：开头与结尾的信息影响更大，中间容易被忽略；
  - **提示中的示例**可以教模型新任务（In-context Learning），见 [Few-shot 与
    CoT](1053_LM_Prompt_FewShotCoT.md)；
  - 提示也影响**成本与延迟**：输入 token 计费、Prefill 时间，见 [商业模式与 API
    计费](0870_LM_Intro_APIPricing.md)。

## 提示在推理中的处理

1.  文本经模板拼接 → **Tokenize** 为 id 序列，见 [词表与 Token
    化概览](0909_LM_Basics_Tokenization.md)；
2.  **Prefill**：并行处理整个提示，生成并缓存 KV，见 [Prefill 与
    Decode](0982_LM_Infer_PrefillDecode.md)；
3.  **Decode**：逐 token 生成回答；
4.  **前缀缓存**：相同的提示前缀（系统提示、固定文档）的 KV 可以复用，见 [Prefix
    Cache](0991_LM_Infer_PrefixCache.md)——所以把**稳定内容放前面、变化内容放后面**。

## 设计提示的原则

1.  **清晰**：任务、约束、输出格式明确；
2.  **结构化**：用分隔符 / XML 标签 / Markdown 标题区分指令、材料、示例；
3.  **提供材料**：把需要的事实放进上下文，而不是指望模型记忆；
4.  **给示例**：难格式用 1–3 个高质量示例；
5.  **留思考空间**：复杂任务让模型先推理再回答；
6.  **控制长度**：只放必要信息，见 [提示压缩与长文本](1060_LM_Prompt_Compression.md)；
7.  **版本管理与回归测试**：见
    [提示词模板与版本管理](1054_LM_Prompt_Templates.md)、[提示词评测与回归](1061_LM_Prompt_Evaluation.md)。

## 调试方法

  - **打印最终送入模型的完整文本**（模板渲染后），检查拼接是否正确；
  - 查看 **token 数量**，判断是否被截断；
  - 对比 **Base / Instruct** 行为差异，见 [语言模型 vs
    基础模型](0876_LM_Intro_FoundationModel.md)；
  - 对关键提示做**多次采样**，观察稳定性；
  - 用 `logprobs` 看模型对关键 token 的置信度。

## Reference

  - [Chat Templates - Hugging
    Face](https://huggingface.co/docs/transformers/chat_templating)
  - [Prompt engineering overview -
    Anthropic](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
  - [Prompt Engineering Guide](https://www.promptingguide.ai/)
