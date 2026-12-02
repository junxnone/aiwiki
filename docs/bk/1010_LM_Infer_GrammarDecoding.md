-----

| Title     | LM Infer GrammarDecoding                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:09:19Z`                                 |
| Updated @ | `2026-12-02T11:09:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1010) |

-----

# 约束解码 Grammar

要让大模型输出**严格符合格式**（合法 JSON、符合 schema
的函数调用、正则、SQL、特定语法），仅靠提示词不可靠。**约束解码（Constrained
/ Grammar-guided Decoding）**在**每一步采样前屏蔽不合法 token**，从机制上保证输出合规。属于 [LM
RoadMap](0858_LM_RoadMap.md)，提示层面做法见 [输出格式 JSON
与结构化](1068_LM_Prompt_StructuredOutput.md)。

## 原理：logits 掩码

每步解码，用一个**有限状态机 / 下推自动机**跟踪已生成前缀所处的语法状态，计算当前合法的 token 集合
$\\mathcal{V}\_t$，并对不合法 token 的 logits 置为 $-\\infty$：

$$ p'(x\_t\\mid
x\_{\<t})=\\frac{\\mathbb{1}\[x\_t\\in\\mathcal{V}*t\],p(x\_t\\mid
x*{\<t})}{\\sum\_{v\\in\\mathcal{V}*t}p(v\\mid x*{\<t})} $$

其中：$\\mathcal{V}\_t$ 是在语法当前状态下允许的 token 集合；$p$ 是模型原分布；$p'$
是重新归一化后的分布。采样只发生在合法 token 之间，所以结果一定符合语法。

``` mermaid
flowchart LR
    S["语法 / schema / 正则"] --> C["编译为自动机"] --> M["每步按当前状态计算合法 token 掩码"]
    L["模型 logits"] --> A["应用掩码"] --> P["采样 token"] --> U["更新自动机状态"] --> M
    M --> A
```

图中：语法被编译成自动机；每个解码步用掩码限制候选，并随生成更新状态。

## 约束的表达方式

| 方式                             | 示例                                                      | 适用              |
| ------------------------------ | ------------------------------------------------------- | --------------- |
| **JSON Schema**                | `{"type":"object","properties":{...},"required":[...]}` | 结构化抽取、函数调用参数    |
| **正则表达式**                      | `\d{3}-\d{4}`、`(yes\|no)`                               | 简单格式、分类标签       |
| **上下文无关文法（CFG / EBNF / GBNF）** | llama.cpp 的 GBNF、Lark                                   | SQL、代码、DSL、嵌套结构 |
| **选择（choice）**                 | 只允许从列表中选一个                                              | 分类、路由           |
| **类型 / Pydantic 模型**           | 由库转为 schema                                             | Python 开发便利     |

表中三列：方式、示例、适用。

## 实现与库

  - **Outlines**：把正则 / schema 编译为 FSM，预计算索引；
  - **XGrammar**（MLC / vLLM / SGLang 的默认后端之一）：针对 CFG 的高效实现，把 token
    掩码拆为"上下文无关可预计算"与"依赖栈的少量运行时检查"，开销很小；
  - **llguidance / Guidance**：Earley 解析器，低延迟；
  - **llama.cpp GBNF**：本地推理的文法约束；
  - **推理服务 API**：vLLM
    `guided_decoding`/`structured_outputs`（`guided_json`、`guided_regex`、`guided_grammar`、`guided_choice`）、SGLang
    `json_schema` / `regex`、TensorRT-LLM、OpenAI `response_format:
    json_schema` / Structured Outputs、Anthropic 工具调用；
  - **Hugging Face**：`transformers` 的 `prefix_allowed_tokens_fn`，以及
    Outlines / lm-format-enforcer 集成。

<!-- end list -->

``` python
# vLLM 示例：保证输出符合 schema
from vllm import LLM, SamplingParams
from vllm.sampling_params import GuidedDecodingParams
schema = {"type":"object","properties":{"name":{"type":"string"},"age":{"type":"integer"}},"required":["name","age"]}
llm = LLM("Qwen/Qwen2.5-7B-Instruct")
sp = SamplingParams(max_tokens=100, guided_decoding=GuidedDecodingParams(json=schema))
print(llm.generate("从文本中抽取人物信息：张三今年28岁。", sp)[0].outputs[0].text)
```

## 效果与代价

  - **100% 语法合法**（含 JSON 括号、引号、必填字段）；
  - 语法层合法 ≠ **语义**正确：字段值仍可能错误或幻觉；
  - 开销：掩码计算（现代实现占 TPOT 的 1–5%）；首次编译语法有延迟，可缓存；
  - 对**自由文本字段**用 `maxLength` / 正则限制，避免无限生成；
  - 过强的约束可能让模型在"不得不合法"时输出低质量内容（在分布外被强行扭曲）→ 在 schema 里给 `reasoning`
    字段或先自由思考再输出结构化结果；
  - token 边界问题：约束以字符 / 语法为单位，需要处理 BPE token 跨语法符号的情况（成熟库已处理）。

## 与其他技术的协同

  - **Function Calling / 工具调用**：参数 JSON 用约束解码保证合法，见 [Function
    Calling](1085_LM_Agent_FunctionCalling.md)；
  - **RadixAttention / Prefix Cache**：结构化模板的公共前缀可复用，见
    [RadixAttention](1005_LM_Infer_RadixAttention.md)；
  - **投机解码**：可用语法确定的 token（如固定的 JSON key）作为"免费草稿"（Jump-forward
    decoding），一次性推进多个确定 token；
  - **提示注入防护**：限制输出格式降低被劫持风险，但不能替代安全措施，见
    [提示注入与防护](1066_LM_Prompt_Injection.md)。

## 最佳实践

1.  优先用服务端原生的结构化输出能力；
2.  schema 保持**简单、扁平、字段名有语义**；
3.  在提示里也描述格式与字段含义（约束只保证形式，内容由提示驱动）；
4.  对枚举 / 分类任务使用 `choice`；
5.  解析后仍做业务校验与重试；
6.  评测抽取任务的字段级准确率，而不仅仅是 JSON 有效率，见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md)。

## Reference

  - [Efficient Guided Generation for LLMs
    (Outlines)](https://arxiv.org/abs/2307.09702)
  - [XGrammar](https://arxiv.org/abs/2411.15100)
  - [llguidance](https://github.com/guidance-ai/llguidance)
  - [llama.cpp GBNF
    Guide](https://github.com/ggerganov/llama.cpp/blob/master/grammars/README.md)
  - [vLLM Structured
    Outputs](https://docs.vllm.ai/en/latest/features/structured_outputs.html)
