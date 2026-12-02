-----

| Title     | LM Prompt Templates                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:42:01Z`                                 |
| Updated @ | `2026-12-02T11:42:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1065) |

-----

# 提示词模板与版本管理

提示词是应用的核心逻辑，**应当像代码一样被模板化、版本化、测试与审计**。把提示硬编码在业务代码里，会让迭代、回滚与协作都变得困难。属于
[LM RoadMap](0858_LM_RoadMap.md)，上层管理见
[提示词与模型管理](1111_LM_App_PromptModelManagement.md)。

## 为什么需要模板

  - **参数化**：同一提示结构，替换变量（用户输入、检索片段、语言、角色）；
  - **复用**：多个功能共享系统提示片段；
  - **可测试**：用固定输入验证输出；
  - **可审计**：知道线上用的是哪一版；
  - **安全**：把**数据**与**指令**分离，减少注入面，见
    [提示注入与防护](1066_LM_Prompt_Injection.md)。

## 模板的结构

``` text
# system（版本 v3.2）
你是 {{company}} 的客服助手。语言：{{language}}。
## 规则
- 只使用 <kb> 中的信息回答；没有依据请回答"暂无相关信息"。
- 回复不超过 {{max_words}} 字。
## 输出格式
{{output_schema}}

# user
<kb>
{{retrieved_chunks}}
</kb>
用户问题：{{question}}
```

要点：

1.  **变量显式、有类型、有默认值**，缺失变量应报错而不是留空；
2.  用**分隔符 / XML 标签**包裹不可信输入（用户输入、检索内容）；
3.  **静态内容在前，动态内容在后**，利于前缀缓存，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
4.  把**输出 schema** 抽成独立模块，与解析代码共享单一来源；
5.  模板渲染时对变量做**转义 / 长度截断**，避免注入分隔符或撑爆上下文；
6.  多语言 / 多模型用**条件块或变体**，不要复制整份提示。

## 模板引擎与框架

  - **Jinja2** / Mustache / f-string（需警惕任意代码与格式字符串风险，用沙箱 Jinja）；
  - **LangChain `ChatPromptTemplate`、LlamaIndex `PromptTemplate`**，见
    [LangChain 与 LlamaIndex](1099_LM_App_LangChain.md)；
  - **DSPy**：用"签名 + 优化器"自动生成与优化提示，把提示当作可编译程序；
  - **Prompt
    管理平台**：Langfuse、LangSmith、PromptLayer、Humanloop、Braintrust、Pezzo（版本、回放、协作）；
  - **模型对话模板**：Hugging Face `chat_template`（Jinja）与应用层提示模板是**两层**，不要混淆，见
    [指令微调 SFT 实践](0962_LM_FT_SFT.md)。

<!-- end list -->

``` python
from jinja2.sandbox import SandboxedEnvironment
env = SandboxedEnvironment(autoescape=False)
tpl = env.from_string(open("prompts/support_v3.2.j2").read())
prompt = tpl.render(company="ACME", language="中文", max_words=150, retrieved_chunks=chunks, question=q)
```

## 版本管理

``` mermaid
flowchart LR
    A["编辑提示（分支）"] --> B["离线评测：回归集 + 对比上一版"] --> C["评审合并（Code Review）"] --> D["打标签 v3.3，发布到提示仓库"] --> E["灰度 / A-B"] --> F["全量；保留回滚版本"]
```

图中：提示变更走与代码相同的流程——评测、评审、版本、灰度、回滚。

| 做法             | 说明                                                                               |
| -------------- | -------------------------------------------------------------------------------- |
| **放进 Git**     | 提示以文件（`.j2` / `.md` / `.yaml`）存仓库，PR 评审，历史可追溯                                    |
| **语义化版本**      | 破坏输出格式 → 主版本；改行为 → 次版本；措辞微调 → 补丁                                                 |
| **与模型版本绑定**    | 记录"提示 v3.2 + 模型 X + 采样参数"组合，换模型要重测                                               |
| **运行时拉取 + 缓存** | 配置中心 / 提示平台发布，不发版即可更新（也要灰度与回滚）                                                   |
| **每次调用记录版本**   | 日志与追踪带 `prompt_id/version`，问题可定位，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md) |
| **环境分级**       | dev / staging / prod 不同版本                                                        |
| **变更说明与审批**    | 谁改的、为什么、评测结果                                                                     |

表中两列：做法、说明。

## 测试

1.  **单元测试**：模板渲染是否包含必需片段、变量缺失是否报错；
2.  **行为回归**：固定输入集（含难例、对抗输入）跑新旧版本，比较输出（规则断言 + LLM-as-Judge + 人工抽检），见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md)；
3.  **格式测试**：JSON 有效率、字段完整性；
4.  **安全测试**：注入、越狱样例，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)；
5.  **成本 / 延迟**：提示 token 数变化；
6.  **CI**：提示变更触发评测流水线，指标不达标阻断合并。

## 自动化优化

  - **DSPy、TextGrad、OPRO、APE、PromptWizard**：用评测指标做搜索，自动改写提示或选择示例；
  - 好处：系统化、可复现；风险：过拟合评测集，需留出验证集；
  - 人工 + 自动结合：人定义任务与指标，机器搜索措辞。

## 组织与协作

  - **提示库**：沉淀常用片段（角色、安全声明、输出格式）；
  - **所有者与文档**：每个提示有负责人、目的、已知限制；
  - 产品 / 领域专家参与提示修改（提示平台提供可视化编辑与评测）；
  - **权限**：生产提示修改需审批；
  - **敏感信息**：提示中不要硬编码密钥 / 内部数据；提示本身可能被"提取"，不要把它当成机密保护，见
    [提示注入与防护](1066_LM_Prompt_Injection.md)。

## 常见陷阱

1.  提示散落各处、无版本，线上问题无法复现；
2.  改提示不评测，"凭感觉变好"；
3.  模型升级后沿用旧提示不重测；
4.  变量拼接导致注入或格式错乱；
5.  模板过长且无复用，维护困难；
6.  只记录最终响应，不记录用的提示版本与渲染后的完整输入。

## Reference

  - [DSPy](https://dspy.ai/)
  - [Langfuse Prompt
    Management](https://langfuse.com/docs/prompts/get-started)
  - [LangSmith Prompt
    Hub](https://docs.smith.langchain.com/prompt_engineering/how_to_guides)
  - [Jinja2
    Sandbox](https://jinja.palletsprojects.com/en/stable/sandbox/)
  - [Large Language Models as Optimizers
    (OPRO)](https://arxiv.org/abs/2309.03409)
