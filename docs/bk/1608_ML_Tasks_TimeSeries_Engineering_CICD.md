-----

| Title     | ML Tasks TimeSeries Engineering CICD                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:30:17Z`                                 |
| Updated @ | `2026-12-05T05:30:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1608) |

-----

# 数据与模型 CI CD

传统软件的 CI/CD 只管**代码**；机器学习系统有**三个会变的东西：代码、数据、模型**。**ML 的
CI/CD（MLOps）**把测试与发布自动化扩展到**数据校验与模型验证**。对时序预测来说，数据每天更新、模型周期重训，缺少自动化流水线会让线上质量悄悄退化。

## 流水线的三个层次

| 层次           | 触发             | 内容                                                                              |
| ------------ | -------------- | ------------------------------------------------------------------------------- |
| **CI（持续集成）** | 代码提交           | 单元测试、静态检查、**数据/特征管道测试**、小样本训练冒烟测试                                               |
| **CT（持续训练）** | 新数据到达、定时、监测到漂移 | 数据校验 → 特征 → 训练 → 评估 → 注册                                                        |
| **CD（持续交付）** | 通过验证的模型        | 打包 → 影子/灰度 → 全量，见 [影子部署与 A/B](1609_ML_Tasks_TimeSeries_Engineering_ShadowAB.md) |

``` mermaid
flowchart LR
    D["新数据"] --> V["数据校验 模式 缺失 分布"]
    V --> F["特征管道"]
    F --> T["训练"]
    T --> E["回测评估 对比 champion"]
    E --> G{"通过门禁"}
    G -- 是 --> R["注册 + 影子 + 灰度"]
    G -- 否 --> X["告警 保留旧模型"]
```

图中：新数据先过校验，再进入特征与训练；评估阶段与现有 champion
在同一批回测窗口上比较，只有通过门禁才注册上线，否则告警并保留旧模型。结论：门禁防止"自动重训反而变差"。

## 数据校验（时序特有）

| 检查   | 示例                                                                                         |
| ---- | ------------------------------------------------------------------------------------------ |
| 模式   | 列名、类型、时间戳单调、时区、频率一致                                                                        |
| 完整性  | 缺失率、重复时间戳、**时间断档**                                                                         |
| 取值范围 | 物理上限、非负约束、突增突降                                                                             |
| 分布漂移 | 与训练期相比的统计距离（PSI、KS），见 [漂移检测 ADWIN DDM](1518_ML_Tasks_TimeSeries_Anomaly_DriftDetection.md) |
| 泄漏检查 | 特征时间戳不得晚于预测起点，见 [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)                           |

**漂移的 PSI（群体稳定性指标）**：

$$
\\mathrm{PSI}=\\sum\_{b=1}^{B}\\bigl(p\_b-q\_b\\bigr)\\ln\\frac{p\_b}{q\_b}
$$

其中：

  - $p\_b,q\_b$：当前数据与参考（训练期）数据落在第 $b$ 个分箱的比例；$B$：分箱数
  - 经验阈值：$\\mathrm{PSI}\<0.1$ 稳定，0.1 到 0.25 中度漂移，$\>0.25$
    显著漂移（仅作经验参考，应结合业务调整）

## 模型门禁

1.  **回测门禁**：在最近 $K$ 个滚动窗口上，新模型误差不得比 champion 差超过容差，并通过
    [显著性检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)；
2.  **基线门禁**：必须优于季节朴素等基线，见
    [基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
3.  **性能门禁**：推理延迟、内存、成本不超预算；
4.  **公平与稳健**：分群指标不退化，见
    [鲁棒性评估](1401_ML_Tasks_TimeSeries_Eval_Robustness.md)。

## 实践要点

  - 把**训练、评估、注册**写成可重复的流水线（Airflow、Kubeflow、GitHub Actions、Dagster），产物写入
    [模型注册表](1607_ML_Tasks_TimeSeries_Engineering_ModelRegistry.md)，参数写入
    [MLflow](1606_ML_Tasks_TimeSeries_Engineering_MLflow.md)。
  - **可重复性**：固定数据快照与种子；流水线失败要有告警并保持旧模型继续服务。
  - **重训频率**：由漂移监测与业务节奏共同决定，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## Reference

  - Sculley et al., *Hidden Technical Debt in Machine Learning Systems*,
    NeurIPS 2015
  - Breck et al., *The ML Test Score: A Rubric for ML Production
    Readiness and Technical Debt Reduction*, IEEE Big Data 2017
  - Google Cloud, *MLOps: Continuous delivery and automation pipelines
    in machine learning*（官方文档）
