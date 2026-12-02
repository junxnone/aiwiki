-----

| Title     | LM App ContinuousEval                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:06:05Z`                                 |
| Updated @ | `2026-12-02T12:06:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1113) |

-----

# 测试与持续评估

传统软件有单元测试与 CI；LLM 应用同样需要，但**输出非确定、对错难判**。\*\*持续评估（Continuous
Evaluation）\*\*把评测嵌进开发、发布与线上运营，让质量可度量、可回归、可预警。属于 [LM
RoadMap](0858_LM_RoadMap.md)，方法细节见
[提示词评测与回归](1072_LM_Prompt_Evaluation.md)。

## 测试金字塔（LLM 版）

``` mermaid
flowchart TD
    A["线上监控与在线评估：真实流量、用户反馈（最贴近真实，最慢）"] --> B["端到端评测：完整链路 + 评测集（分钟 – 小时）"]
    B --> C["组件 / 步骤评测：检索、抽取、分类、工具调用（秒 – 分钟）"]
    C --> D["确定性单元测试：解析、校验、格式、路由规则（毫秒）"]
```

图中：底层确定性测试快且便宜，应覆盖大量逻辑；越往上越贴近真实但越慢越贵，数量递减。

| 层         | 测什么                                      | 例子                                  |
| --------- | ---------------------------------------- | ----------------------------------- |
| **确定性单测** | 不依赖 LLM 的代码：解析器、schema 校验、模板渲染、路由规则、工具封装 | 正则、`json_schema` 校验、Mock LLM 返回     |
| **组件评测**  | 单个 LLM 步骤的输入输出                           | 意图分类准确率、抽取字段 F1、检索 Recall@k、工具参数正确率 |
| **端到端评测** | 整个链路在评测集上的表现                             | RAG 回答正确率 / 忠实度、Agent 任务成功率         |
| **在线评估**  | 线上抽样打分、用户反馈、A/B                          | 点踩率、转人工率、Judge 评分趋势                 |

表中三列：层、测什么、例子。

## CI/CD 集成

``` mermaid
flowchart LR
    P["PR：改提示 / 模型 / 检索 / 代码"] --> U["单元测试（快速）"] --> E["评测流水线：回归集 + 安全集"] --> G{"门禁：指标 ≥ 基线？"}
    G -- "通过" --> M["合并 → staging 评测 → 灰度发布"]
    G -- "未通过" --> X["阻断 + 差异报告（哪些用例退化）"]
    M --> O["线上监控 → 失败样本入回归集"]
```

图中：每次变更触发评测，未达门禁则阻断；线上失败样本回流为新测试用例，形成闭环。

关键实践：

1.  **PR 触发**：改动提示 / 配置 / 模型引用 / 检索参数 / 代码都跑评测；
2.  **分层运行**：PR 上跑小而快的**冒烟集**（几十条，几分钟）；合并 /
    夜间跑**完整集**（数百到数千条）；发布前跑**安全集**；
3.  **门禁规则**：关键指标不低于基线（带容差）、格式合规 ≥ 99%、安全集零新增违规、成本 / 延迟不超预算；
4.  **差异报告**：新旧版本逐用例对比，标出退化与改善，便于评审；
5.  **缓存与成本控制**：对未变化的步骤复用结果；用小模型做 Judge 的初筛；
6.  **固定变量**：模型快照、温度、种子、依赖版本，保证可比；
7.  **统计显著性**：小样本差异需置信区间 / 配对检验，避免被噪声误导（见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md)）；
8.  **基线管理**：当前生产版本的指标作为基线，随上线更新。

<!-- end list -->

``` yaml
# GitHub Actions 示例（promptfoo）
name: llm-eval
on: [pull_request]
jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npx promptfoo@latest eval -c promptfooconfig.yaml -o results.json --fail-on-error
      - run: python scripts/check_gate.py results.json --min-pass-rate 0.92 --max-regress 0.02   # 自定义门禁
      - uses: actions/upload-artifact@v4
        with: { name: eval-report, path: results.json }
```

## 测试用例来源与维护

  - **线上失败案例 → 回归用例**（最有价值）：每个 bug、每条差评、每次事故都生成用例；
  - 真实流量采样（脱敏）+ 难例挖掘（低置信 / 点踩 / 转人工）；
  - 专家补充边界、对抗、合规用例；
  - **合成扩增**：LLM 生成变体（改写、拼写错误、多语言），人工抽检，见
    [微调数据构造](0961_LM_FT_DataConstruction.md)；
  - **用例分层与标签**：任务类型、难度、语言、风险等级；
  - **版本化**评测集，避免与训练 / 提示示例泄漏，见 [评测集污染](1153_LM_Eval_Contamination.md)；
  - 定期**清理过时用例**、补充新分布（防止评测集陈旧）。

## 评分器组合

  - **规则 / 程序化**优先（精确匹配、JSON schema、单元测试、SQL 执行对比）；
  - **LLM-as-Judge**用于开放式质量，需 rubric + 人工校准，见
    [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)；
  - **参考答案 / 事实库对比**；
  - **人工抽检**（每周抽样一批评审，校准自动评分器）；
  - 指标看板：**整体 + 分层切片**。

## 线上持续评估

| 方式            | 说明                                                                              |
| ------------- | ------------------------------------------------------------------------------- |
| **抽样异步评分**    | 对 1%–10% 线上流量用 Judge / 规则打分，监控趋势与回归，见 [应用评测与观测](1102_LM_App_Observability.md)   |
| **用户反馈信号**    | 👍 / 👎、重试、编辑、复制、放弃、转人工                                                           |
| **漂移检测**      | 输入分布（主题 / 长度 / 语言）、输出分布（长度 / 拒答 / 格式失败率）变化                                      |
| **金丝雀 / A-B** | 新版本小流量对比，见 [灰度与回滚](1054_LM_Deploy_Canary.md)、[A/B 测试](1056_LM_Deploy_ABTest.md) |
| **定时合成探测**    | 固定探测集定期打线上服务，监控可用性与质量（"金丝雀查询"）                                                  |
| **告警**        | 质量分 / 失败率 / 成本越界                                                                |

表中两列：方式、说明。

## 常见陷阱

1.  **只靠人工"试几句"**，缺少系统评测；
2.  评测集太小 / 太简单 / 与线上分布脱节；
3.  评测抖动大导致 CI 不稳定：固定温度 / 种子、多次运行取均值、统计检验；
4.  Judge 未校准，门禁形同虚设或频繁误报；
5.  **过拟合评测集**：反复针对同一小集合调提示；留出独立测试集；
6.  评测成本过高被弃用：分层运行、缓存、小模型初筛；
7.  线上失败不回流，同类问题重复出现；
8.  评测与生产环境不一致（模型版本 / 检索索引 / 工具）。

## 工具

  - **promptfoo、DeepEval、Ragas、OpenAI Evals、Inspect
    AI、lm-eval-harness**（评测框架，可接入 pytest / CI）；
  - **Langfuse、LangSmith、Braintrust、Arize Phoenix、W\&B
    Weave**（数据集、实验对比、在线评分、告警）；
  - 传统：pytest、GitHub Actions / GitLab CI、Argo Workflows；
  - 安全：Garak、PyRIT，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)。

## Reference

  - [Hamel Husain: Your AI Product Needs
    Evals](https://hamel.dev/blog/posts/evals/)
  - [promptfoo
    CI/CD](https://www.promptfoo.dev/docs/integrations/ci-cd/)
  - [Anthropic: Define your success criteria / Develop test
    cases](https://docs.anthropic.com/en/docs/test-and-evaluate/develop-tests)
  - [Eugene Yan: Task-Specific LLM Evals that Do & Don't
    Work](https://eugeneyan.com/writing/evals/)
  - [DeepEval](https://github.com/confident-ai/deepeval)
