-----

| Title     | ML Tasks TimeSeries Engineering ShadowAB               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:30:22Z`                                 |
| Updated @ | `2026-12-05T05:30:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1609) |

-----

# 影子部署与 A/B

新预测模型在离线回测里更好，**上线后不一定更好**：线上数据分布、延迟、缺失与反馈循环都与离线不同。**影子部署**与 **A/B
测试**是降低上线风险的两种渐进式手段：影子**不影响用户**但验证**线上行为**；A/B 则衡量**真实业务影响**。

## 渐进式发布

| 阶段             | 做法                          | 验证什么                | 风险        |
| -------------- | --------------------------- | ------------------- | --------- |
| 离线回测           | 历史数据                        | 精度                  | 与线上有差距    |
| **影子（shadow）** | 新旧模型**并行**，新模型的输出**只记录不使用** | 线上精度、延迟、稳定性、数据管道一致性 | 无业务风险     |
| 金丝雀（canary）    | 小比例流量/一部分序列使用新模型            | 实际效果与异常             | 小范围风险     |
| **A/B 测试**     | 随机分组，比较业务指标                 | 因果效应                | 需要足够样本与时间 |
| 全量             | 切换                          | —                   | 需要回滚预案    |

## 影子部署的评估

新旧模型在**相同的线上输入**上对比，真实值到达后（预测视野之后）计算误差：

$$ \\Delta\_t=\\ell\\bigl(y\_t,\\ \\hat
y^{\\text{new}}\_t\\bigr)-\\ell\\bigl(y\_t,\\ \\hat
y^{\\text{old}}*t\\bigr),\\qquad
\\bar\\Delta=\\frac1N\\sum*{t}\\Delta\_t,\\qquad \\text{新模型更优}\\iff
\\bar\\Delta\<0\\ \\text{且显著} $$

其中：

  - $\\ell$：误差函数（MAE、分位数损失等）；$\\Delta\_t$：同一时刻新旧模型的损失差（**配对**比较，降低方差）
  - 对 $\\Delta\_t$ 用配对检验或 Diebold-Mariano 检验，注意**自相关**，见
    [显著性检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)
  - **标签延迟**：预测视野 $h$ 内无法评估，影子期至少要覆盖几个 $h$ 以及完整的周期（周、月）

## 时序 A/B 的特殊困难

时序里直接随机分"时间点"会有**干扰（carryover）**，随机分"序列/单元"则要**防止单元间互相影响**：

| 问题               | 说明                         | 对策                   |
| ---------------- | -------------------------- | -------------------- |
| 时间依赖             | 同一单元前后相关，不能把点当独立样本         | 以**单元**为随机化与分析单位     |
| 溢出/干扰            | 一个单元的决策影响另一个（如库存调拨、价格）     | 按簇随机化（区域/店群）         |
| 反馈循环             | 预测影响行动，行动改变被预测对象（如补货量影响销量） | 评估业务指标，而不仅是预测误差      |
| 季节与事件            | 实验期撞上促销/节假日                | 足够长、跨周期，或做对照         |
| 切换实验（switchback） | 同一单元在不同时段轮流用 A、B           | 适用于**无法分单元**的系统，注意间隔 |

评估业务指标（缺货率、库存周转）与 uplift，见 [因果评估 A/B 与
Uplift](1403_ML_Tasks_TimeSeries_Eval_ABTestUplift.md)、[预测价值
FVA](1398_ML_Tasks_TimeSeries_Eval_ForecastValueAdded.md)。

## 回滚与监控

1.  **保留旧模型随时可切换**，别名机制见
    [模型注册与版本](1607_ML_Tasks_TimeSeries_Engineering_ModelRegistry.md)。
2.  设**熔断指标**（误差、延迟、空值率）；超限自动回退。
3.  上线后继续监控，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)；流程自动化见
    [数据与模型 CI/CD](1608_ML_Tasks_TimeSeries_Engineering_CICD.md)。

## Reference

  - Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments*,
    Cambridge University Press, 2020
  - Bojinov, Simchi-Levi & Zhao, *Design and Analysis of Switchback
    Experiments*, Management Science, 2023
  - Sculley et al., *Hidden Technical Debt in Machine Learning Systems*,
    NeurIPS 2015
