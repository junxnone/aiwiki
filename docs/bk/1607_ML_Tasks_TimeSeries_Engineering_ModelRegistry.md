-----

| Title     | ML Tasks TimeSeries Engineering ModelRegistry          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:30:11Z`                                 |
| Updated @ | `2026-12-05T05:30:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1607) |

-----

# 模型注册与版本

训练出好模型只是开始：**哪个版本在线上跑？它由哪次实验、哪份数据训练？出问题怎么回滚？**这就是**模型注册表（Model
Registry）**要解决的问题——它是模型的**版本化、可追溯、有生命周期**的仓库。对预测系统尤其重要，因为模型会**周期性重训**，版本数量增长很快。

## 注册表的功能

| 功能          | 说明                                                                                      |
| ----------- | --------------------------------------------------------------------------------------- |
| 版本化         | 每次注册生成新版本号（v1、v2…），不可变                                                                  |
| 血缘（lineage） | 记录该版本来自哪个实验运行、数据版本、代码提交，见 [MLflow 实验追踪](1606_ML_Tasks_TimeSeries_Engineering_MLflow.md) |
| 阶段/别名       | `Staging`、`Production`、`Archived`，或用别名（如 `champion`、`challenger`）                       |
| 元数据与文档      | 适用范围、已知限制、评估结果、负责人                                                                      |
| 访问与审批       | 谁能把模型推进到生产，需要审批                                                                         |
| 回滚          | 一键把别名指回旧版本                                                                              |

## 版本之间的晋升

``` mermaid
flowchart LR
    T["训练运行"] --> R["注册新版本 v_n"]
    R --> S["Staging 验证 回测 影子"]
    S --> C{"优于 champion"}
    C -- 是 --> P["晋升 Production"]
    C -- 否 --> A["归档"]
    P --> M["线上监控"]
    M -- 退化 --> RB["回滚到上一版本"]
```

图中：训练后注册新版本，先在 Staging 做回测与影子验证；若显著优于现有 champion 才晋升为
Production，否则归档；上线后持续监控，退化时回滚。结论：晋升基于**证据**而不是"最新"。

## 晋升准则

为避免因随机波动误换模型，可要求**统计显著且业务指标不退化**：

$$ \\text{晋升}\\iff
\\underbrace{\\Delta\\mathrm{MASE}=\\mathrm{MASE}*{\\text{challenger}}-\\mathrm{MASE}*{\\text{champion}}\<-\\delta}*{\\text{精度显著更好}}\\
\\ \\wedge\\ \\ \\underbrace{p\<\\alpha}*{\\text{显著性检验通过}}\\ \\
\\wedge\\ \\ \\text{延迟/成本}\\le\\text{预算} $$

其中：

  - $\\delta$：最小可接受改进幅度（避免为微小差异更换）；MASE 可替换为业务关心的指标，见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)
  - $p\<\\alpha$：在**同一批滚动回测窗口**上的配对检验（如 Diebold-Mariano），见
    [显著性检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)
  - 同时满足推理延迟与成本约束，见
    [成本与能耗核算](1615_ML_Tasks_TimeSeries_Engineering_CostEnergy.md)

## 时序模型的特殊点

1.  **一个"模型"可能是成千上万个**：每条序列一个本地模型（统计）时，注册的是**模型集合**与**元数据（覆盖的序列）**，需要约定粒度。
2.  **预处理与后处理要随模型一起版本化**（归一化参数、特征管道），否则线上线下不一致，见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)。
3.  **数据时间**：记录训练数据**截止时间**，便于判断何时需要重训，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。
4.  上线策略见 [影子部署与
    A/B](1609_ML_Tasks_TimeSeries_Engineering_ShadowAB.md)，自动化见
    [数据与模型 CI/CD](1608_ML_Tasks_TimeSeries_Engineering_CICD.md)。

## 工具

MLflow Model Registry、SageMaker Model Registry、Vertex AI Model
Registry、Weights & Biases Registry 等。

## Reference

  - MLflow Model Registry
    官方文档：<https://mlflow.org/docs/latest/model-registry.html>
  - Sculley et al., *Hidden Technical Debt in Machine Learning Systems*,
    NeurIPS 2015
