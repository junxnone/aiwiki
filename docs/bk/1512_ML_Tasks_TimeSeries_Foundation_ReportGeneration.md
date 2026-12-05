-----

| Title     | ML Tasks TimeSeries Foundation ReportGeneration        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:58:40Z`                                 |
| Updated @ | `2026-12-05T04:58:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1512) |

-----

# 预测报告自动生成

预测的最终用户通常是**业务人员**，需要的不是一个数字表，而是**能读懂、能决策的报告**：预测了什么、依据是什么、有多大把握、与上期相比有何变化、需要采取什么行动。**自动报告生成**把预测结果、不确定性与回测证据，借助
LLM 组织成结构化的自然语言说明，并附图表。关键原则是：**数字由程序产生，LLM 只负责叙述**。与
[预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)
配套。

## 报告结构

| 章节    | 内容                  | 来源                                                                                                              |
| ----- | ------------------- | --------------------------------------------------------------------------------------------------------------- |
| 摘要    | 一句话结论与关键数字          | 预测均值、变化百分比                                                                                                      |
| 预测与区间 | 点预测 + 80%/95% 区间，图表 | 模型输出                                                                                                            |
| 驱动因素  | 趋势、季节、节假日、协变量贡献     | 分解/特征归因，见 [可解释预测](1570_ML_Tasks_TimeSeries_Causal_FeatureAttribution.md)                                        |
| 可靠性   | 近期回测误差、与基线对比        | [滚动回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)、[FVA](1398_ML_Tasks_TimeSeries_Eval_ForecastValueAdded.md) |
| 风险与情景 | 乐观/悲观情景，敏感性         | [条件生成与情景模拟](1486_ML_Tasks_TimeSeries_Generative_ConditionalGeneration.md)                                       |
| 建议    | 需要采取的行动             | 业务规则 + 阈值                                                                                                       |

## 防止"编造数字"

让 LLM 只做文字，数字用占位符由程序填充：

$$ \\text{报告}=\\mathrm{Render}\\bigl(\\text{模板},\\
\\mathbf{F}\\bigr),\\qquad \\mathbf{F}={\\text{预测值},\\ \\text{区间},\\
\\text{变化率},\\ \\text{误差}}\\ \\ \\text{由工具计算} $$

其中：

  - $\\mathbf{F}$：事实表（facts），所有数值由预测与评估代码生成并保存
  - $\\mathrm{Render}$：LLM 依据模板与事实表生成叙述；生成后用**校验器**核对文中出现的数字是否都存在于
    $\\mathbf{F}$ 中
  - 校验失败则重试或回退为模板化文本

## 质量检查清单

1.  **数字一致**：文本中的数字与事实表完全一致；
2.  **不确定性表达**：给出区间与置信度，避免"必然"之类措辞；
3.  **时间口径**：明确预测起止、频率、时区与单位；
4.  **对基线的比较**：说明相对朴素基线的改善，见
    [基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
5.  **可追溯**：附模型版本、数据截止时间，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## 与 Agent 的关系

报告生成常作为 [LLM Agent 预测](1511_ML_Tasks_TimeSeries_Foundation_LLMAgent.md)
的最后一步；通用的摘要技术见 [摘要生成](1105_LM_App_Summarization.md)。

## Reference

  - Gatt & Krahmer, *Survey of the State of the Art in Natural Language
    Generation*, JAIR, 2018
  - Hyndman & Athanasopoulos, *Forecasting: Principles and
    Practice*（预测报告与沟通的章节）
  - Ji et al., *Survey of Hallucination in Natural Language Generation*,
    ACM Computing Surveys, 2023
