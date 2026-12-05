-----

| Title     | ML Tasks TimeSeries Foundation LLMAgent                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:58:34Z`                                 |
| Updated @ | `2026-12-05T04:58:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1511) |

-----

# LLM Agent 预测

让 LLM 直接"读数字"做预测并不可靠（见
[时序问答与推理](1508_ML_Tasks_TimeSeries_Foundation_TimeSeriesQA.md)），更稳妥的架构是
**LLM Agent**：LLM
作为**规划与协调者**，调用**确定性的工具**（数据查询、统计分析、预测模型、可视化、回测）完成计算，再把结果整合成可解释的结论。数值计算由工具负责，LLM
负责**理解需求、选择方法、解释结果**。通用 Agent 概念见 [Agent
架构](1087_LM_Agent_Architecture.md)、[函数调用](1085_LM_Agent_FunctionCalling.md)。

## 架构

``` mermaid
flowchart LR
    U["用户问题 预测下周销量并解释"] --> A["LLM 规划器"]
    A --> T1["数据工具 SQL 查询 清洗"]
    A --> T2["分析工具 分解 检验 特征"]
    A --> T3["预测工具 统计 深度 基础模型"]
    A --> T4["评估工具 回测 指标"]
    T1 --> A
    T2 --> A
    T3 --> A
    T4 --> A
    A --> R["报告 结论 图表 不确定性"]
```

图中：LLM 根据问题规划步骤，依次调用数据、分析、预测、评估四类工具，工具返回结果后 LLM
再决定下一步，最后汇总成报告。结论：模型本身不做数值运算，保证可复现与可验证。

## 关键设计

| 设计     | 说明                                                                                                                                                                |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 工具集    | 封装 `statsforecast`、`Chronos`、回测与指标函数，见 [statsforecast](1341_ML_Tasks_TimeSeries_Tools_statsforecast.md)、[Chronos](0660_ML_Tasks_TimeSeries_Foundation_Chronos.md) |
| 模型选择   | Agent 依据序列特征与 [任务选型决策树](1205_ML_Tasks_TimeSeries_Intro_ModelSelection.md) 选择候选，并**在滚动回测上比较**                                                                      |
| 约束与护栏  | 禁止用未来数据；强制按 [滚动回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md) 评估                                                                                               |
| 沙箱执行   | 代码在隔离环境运行，见 [代码沙箱](1092_LM_Agent_CodeSandbox.md)                                                                                                                  |
| 记录与可复现 | 保存工具调用、参数与数据版本                                                                                                                                                    |

## 评估 Agent

一个 Agent 的价值应拆开衡量：

$$
\\text{总体效果}=\\underbrace{\\text{规划正确率}}*{\\text{选对方法}}\\times\\underbrace{\\text{工具正确率}}*{\\text{执行无误}}\\times\\underbrace{\\text{解释忠实度}}\_{\\text{结论与结果一致}}
$$

其中：

  - **规划正确率**：是否选择了合适的模型与评估方式；**工具正确率**：调用参数、数据对齐是否无误；**解释忠实度**：自然语言结论是否与工具输出一致（不编造数字）
  - 乘积形式表示任一环节出错都会拉低整体，因此要分别测量；见 [Agent 评估](1094_LM_Agent_Evaluation.md)

## 风险

  - **幻觉数字**：要求报告里的数值全部来自工具输出，可用程序校验。
  - **过度自信**：必须附上预测区间与回测误差，见
    [预测报告自动生成](1512_ML_Tasks_TimeSeries_Foundation_ReportGeneration.md)。
  - **提示注入与权限**：工具权限最小化，见 [Agent 安全](1095_LM_Agent_Security.md)。

## Reference

  - Yao et al., *ReAct: Synergizing Reasoning and Acting in Language
    Models*, ICLR 2023
  - Schick et al., *Toolformer: Language Models Can Teach Themselves to
    Use Tools*, NeurIPS 2023
  - Cheng et al., *TimeSeriesGym / Time series agents* 相关实现请以各项目官方文档为准
