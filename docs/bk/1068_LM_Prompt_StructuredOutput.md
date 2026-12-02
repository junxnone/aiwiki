-----

| Title     | LM Prompt StructuredOutput                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:42:11Z`                                 |
| Updated @ | `2026-12-02T11:42:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1068) |

-----

# 输出格式 JSON 与结构化

程序要消费模型输出，就需要**机器可解析的结构化格式**（JSON、XML、CSV、SQL、函数调用参数）。实现方式从"提示里要求"到"解码层强制"有多个可靠度层级。属于
[LM RoadMap](0858_LM_RoadMap.md)，解码层原理见 [约束解码
Grammar](1010_LM_Infer_GrammarDecoding.md)。

## 可靠度阶梯

``` mermaid
flowchart LR
    A["1 提示里写格式要求"] --> B["2 + 示例 + 前缀预填"] --> C["3 JSON mode：保证是合法 JSON"] --> D["4 Structured Outputs：保证符合 JSON Schema"] --> E["5 约束解码 / 文法：从机制上保证"]
```

图中：越往右越可靠、对模型依赖越小；同时灵活性与可移植性有所取舍。

| 层级 | 方法                                                       | 保证        | 说明                                      |
| -- | -------------------------------------------------------- | --------- | --------------------------------------- |
| 1  | 提示要求 "只输出 JSON"                                          | 无         | 强模型 95%+ 合格，仍会偶发多余文字 / 格式错              |
| 2  | 加示例、**预填 assistant 开头**（`{`）                             | 弱         | 预填强制模型从 `{` 开始，减少前言                     |
| 3  | **JSON mode**（`response_format: {"type":"json_object"}`） | 合法 JSON   | 不保证字段正确                                 |
| 4  | **Structured Outputs / `json_schema`（strict）**           | 符合 schema | OpenAI、Gemini、Anthropic 等提供             |
| 5  | **约束解码（Outlines / XGrammar / llguidance / GBNF）**        | 语法层 100%  | 自托管引擎首选，见 [vLLM](1015_LM_Infer_vLLM.md) |

表中四列：层级、方法、保证、说明。

## 提示层的写法

``` text
从下面的简历文本中抽取信息，**只输出一个 JSON 对象**，不要任何解释或 Markdown 代码围栏。
字段：
- name: string
- years_of_experience: number | null   （未提及填 null，不要猜）
- skills: string[]                     （最多 8 项）
- education: {"school": string, "degree": "本科"|"硕士"|"博士"|null}
示例输出：{"name":"张三","years_of_experience":5,"skills":["Python","SQL"],"education":{"school":"清华大学","degree":"硕士"}}
<resume>{简历文本}</resume>
```

技巧：

1.  **给 schema + 一个完整示例**；
2.  明确**可空字段**的处理（`null` 而非编造）；
3.  枚举值用**固定字符串**列出；
4.  **字段顺序**：把需要推理的字段（如 `reasoning`）放在**答案字段之前**，让模型先思考再给结论（JSON 里也可以有
    CoT）；
5.  禁止围栏与前后缀文字；或接受后用正则 / 解析器**提取**第一个 JSON；
6.  复杂结构分步生成（先抽实体，再抽关系），降低一次性出错概率；
7.  文本字段限制长度与字符集。

## 原生 Structured Outputs 示例

``` python
from pydantic import BaseModel
from openai import OpenAI
class Resume(BaseModel):
    name: str
    years_of_experience: float | None
    skills: list[str]
client = OpenAI()
r = client.beta.chat.completions.parse(model="gpt-4o-mini", messages=[...], response_format=Resume)
resume: Resume = r.choices[0].message.parsed                  # 已校验的对象
```

自托管（vLLM）：`extra_body={"guided_json": Resume.model_json_schema()}` 或
`response_format={"type":"json_schema",...}`，见 [API 兼容 OpenAI
接口](1060_LM_Deploy_OpenAIAPI.md)。

## 工具调用也是结构化输出

Function Calling 本质是让模型输出符合工具参数 schema 的 JSON，见 [Function
Calling](1085_LM_Agent_FunctionCalling.md)。

## 校验、修复与重试

即使有强保证，也要做**应用层校验**（语法合法 ≠ 语义正确）：

1.  **解析 + schema 校验**（Pydantic / Zod / jsonschema）；
2.  **业务校验**：数值范围、日期合法、外键存在、枚举匹配；
3.  **修复**：宽松解析器（`json_repair`、`partial-json`）修复少量格式错误；
4.  **带错误信息的重试**：把校验错误反馈给模型"请修正以下错误：…"，通常重试 1–2 次即可；
5.  **降级路径**：多次失败转人工 / 默认值；
6.  **监控**：记录解析失败率、字段缺失率、重试率，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

## 其他格式的选择

| 格式                        | 优点                           | 缺点                                                         | 适用         |
| ------------------------- | ---------------------------- | ---------------------------------------------------------- | ---------- |
| **JSON**                  | 通用、工具链成熟                     | 转义负担（引号、换行、长文本）、token 较多                                   | 默认选择       |
| **XML / 标签**              | 易包裹长文本、无需转义、对 Claude 友好；容错解析 | 较啰嗦                                                        | 长文本字段、多段输出 |
| **YAML**                  | 可读、少引号                       | 缩进敏感、易出错                                                   | 配置类        |
| **CSV / TSV**             | 极省 token                     | 无嵌套、转义问题                                                   | 扁平表格       |
| **Markdown 表格 / 列表**      | 人类可读                         | 机器解析不稳                                                     | 展示用        |
| **自定义分隔格式（`key: value`）** | 简单健壮                         | 需自写解析                                                      | 小结构        |
| **代码 / SQL**              | 直接执行                         | 安全风险，必须沙箱 / 只读，见 [数据分析与 Text2SQL](1106_LM_App_Text2SQL.md) | 数据分析       |

表中四列：格式、优点、缺点、适用。**长文本字段用 XML 标签包裹**往往比塞进 JSON 字符串更稳。

## 常见问题

1.  **被截断**：`finish_reason=length` 时 JSON 不完整 → 增大
    `max_tokens`、缩短字段、检查截断；
2.  **多余围栏 / 前言**：用预填、`json_object` 模式或提取器；
3.  **字段幻觉**：不存在就编造 → 允许 `null` / "未知"，并在 schema 中用 `enum`；
4.  **长字符串转义出错**：改用 XML 标签或 Base64 / 引用 ID；
5.  **嵌套过深 / schema 过大**：简化结构，拆分调用；
6.  **严格 schema 的限制**：部分特性（`oneOf`、递归、可选字段）支持有限，按平台文档调整；
7.  **约束解码下质量下降**：强行合法可能压迫模型输出低质量内容 → 允许 `reasoning` 字段先思考；
8.  **流式 JSON**：用增量解析，见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)。

## Reference

  - [OpenAI Structured
    Outputs](https://platform.openai.com/docs/guides/structured-outputs)
  - [Anthropic: Increase output
    consistency](https://docs.anthropic.com/en/docs/test-and-evaluate/strengthen-guardrails/increase-consistency)
  - [Outlines](https://github.com/dottxt-ai/outlines) /
    [XGrammar](https://arxiv.org/abs/2411.15100)
  - [Let Me Speak Freely? Impact of Format Restrictions on LLM
    Performance](https://arxiv.org/abs/2408.02442)
  - [Instructor](https://python.useinstructor.com/)
