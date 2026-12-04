---
Title | ML Tasks TimeSeries Eval ABTestUplift
-- | --
Created @ | `2026-12-04T10:01:00Z`
Updated @| `2026-12-04T10:01:00Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1403)

---
# 因果评估 A/B 与 Uplift

离线回测回答"模型在历史上误差有多大"，但**不回答**它在业务中是否"带来更好的结果"：补货预测更准了，缺货率真的下降了吗？新的异常检测让运维响应更快了吗？这需要**因果评估**：在线上做**对照实验（A/B 测试）**，或用 **Uplift 建模**估计"对谁有效"。时序场景有其特殊难点：**相关性与时间效应、网络干扰、季节、滞后效应**。本文介绍时序场景下的 A/B 设计、时间切换实验、Uplift 概念与评估指标。因果基础见 [因果推断基础 潜在结果](1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes.md)，影子部署见 [影子部署与 A/B](1609_ML_Tasks_TimeSeries_Engineering_ShadowABDeploy.md)。

## 为什么离线精度不够

| 差异 | 说明 |
| -- | -- |
| 指标错位 | 精度（MASE）≠ 业务指标（缺货率、利润、响应时间） |
| 反馈环 | 预测影响决策，决策又改变未来数据（自我实现/自我否定） |
| 分布变化 | 上线后数据分布不同于历史 |
| 决策规则 | 精度提升在决策阈值附近未必有价值 |
| 非对称成本 | 误差的不同方向代价不同 |

结论：**预测系统要用业务指标做线上因果评估**。

## 时序/运营场景的 A/B 设计

经典 A/B 随机分配"用户"到两组。时序与运营场景常常**无法按个体随机**，原因：

1. **单元是门店/区域/设备/时间段**，数量少；
2. 存在**干扰**（溢出）：一个门店的补货影响邻店库存；
3. 有强**季节与趋势**，处理组与对照组需可比；
4. 处理与结果有**时滞**（补货提前期）。

| 设计 | 做法 | 适用 | 注意 |
| -- | -- | -- | -- |
| **单元随机化（门店/设备）** | 随机把门店分入新旧预测系统 | 单元多，干扰小 | 可用**分层/配对随机化**平衡规模 |
| **整群随机（cluster）** | 以地区为单位 | 有溢出 | 单元少、功效低 |
| **时间切换（switchback）** | 同一单元按时间块交替使用新旧系统（如日/周随机） | 单元少、有网络效应（如共享库存、市场） | 需要足够短的**载留效应**与时间块随机，避免周期混淆 |
| **交叉设计（crossover）** | 每个单元先后接受两种处理 | 受试单元少 | 洗脱期，顺序随机 |
| **准实验：DiD / 合成控制** | 无法随机时用对照单元 | 全量发布 | 平行趋势假设，见 [双重差分 DiD 与事件研究](1414_ML_Tasks_TimeSeries_Classical_DiffInDiff.md)、[CausalImpact 与合成控制](1413_ML_Tasks_TimeSeries_Classical_CausalImpact.md) |
| **阶梯式推广（stepped-wedge）** | 分批逐步上线 | 必须全量上线时 | 时间与处理混杂，用模型调整 |
| 影子模式 | 新系统只算不执行 | 离线对账 | 无因果效应，只验证精度与稳定性 |

## 样本量与功效

比较两组均值差，所需每组样本量（双侧检验）：

$$
n\approx\frac{2\,(z_{1-\alpha/2}+z_{1-\beta})^{2}\,\sigma^{2}}{\delta^{2}}
$$

其中 $\sigma^2$ 为指标方差，$\delta$ 为想检出的最小效应，$z$ 为正态分位数（$\alpha$ 显著水平，$1-\beta$ 为功效）。**时序数据自相关**使有效样本量小于名义值：用**长期方差/有效样本量**修正，见 [遍历性与单条序列估计](1332_ML_Tasks_TimeSeries_Math_Ergodicity.md)。降低方差的方法：**CUPED**（用实验前的协变量回归调整）：

$$
\tilde Y=Y-\theta\,(X-\bar X),\qquad \theta=\frac{\text{Cov}(X,Y)}{\text{Var}(X)}
$$

其中 $X$ 为实验前同一单元的同一指标（如实验前 4 周均值），$Y$ 为实验期结果；调整后方差降为 $(1-\rho^2)\text{Var}(Y)$，$\rho$ 为 $X$ 与 $Y$ 的相关系数，对强季节与稳定的单元特别有效。

## 估计与检验

| 项 | 说明 |
| -- | -- |
| 估计量 | 处理组与对照组指标均值差（ATE） |
| 标准误 | **聚类稳健**（按单元）、考虑时间自相关（HAC） |
| 检验 | t 检验/置换检验；对少单元用**随机化推断**（重排处理标签） |
| 多重比较 | 多个指标/多个子群需校正 |
| 提前窥视 | 序贯检验需要校正（alpha-spending、mSPRT） |
| 安慰剂检验 | 在无处理的时段上重复，应得不到"效应" |

## Uplift 建模：对谁有效

**Uplift（异质性处理效应，CATE）**估计处理对**每个个体/单元**的增量效应：

$$
\tau(x)=\mathbb E\bigl[Y(1)-Y(0)\mid X=x\bigr]
$$

其中 $Y(1),Y(0)$ 为处理/不处理的潜在结果，$x$ 为协变量。用途：决定**给谁用新策略**（如对哪些门店启用动态补货、对哪些服务启用自动扩缩容）。方法：

| 方法 | 思路 |
| -- | -- |
| S-learner | 一个模型含处理指示变量 |
| T-learner | 分别对处理/对照组建模，做差 |
| X-learner / R-learner | 利用倾向得分与残差，提高效率 |
| 因果森林（Causal Forest） | 树集成估计 CATE |
| Uplift 树 | 直接以 uplift 为分裂准则 |

**评估 Uplift**（真值不可观测，需要实验数据）：

| 指标 | 说明 |
| -- | -- |
| **Uplift 曲线 / Qini 曲线** | 按预测 uplift 排序，累积处理增量 vs 覆盖比例；曲线下面积 AUUC/Qini 系数 |
| 校准图 | 按预测 uplift 分箱，比较**实验估计**的真实 uplift |
| 策略价值 | 按模型选择处理对象的总收益 vs 随机/全处理 |

## 与预测任务的结合

| 业务问题 | 因果实验 |
| -- | -- |
| 新补货预测系统是否降低缺货与库存成本 | 门店级随机或时间切换 A/B，指标为缺货率/库存周转 |
| 容量预测是否降低 SLO 违约与成本 | 集群随机，指标为违约率与成本 |
| 新异常检测是否缩短故障响应 | 值班轮次随机，指标为 MTTR、误报量，见 [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md) |
| 促销预测+定价策略 | 价格实验与弹性估计 |

## 常见错误

1. 只看预测精度，不看业务指标；
2. 处理组与对照组**不可比**（非随机、规模不均）；
3. 忽略**溢出**与**时间混杂**；
4. 实验周期短于**提前期/季节周期**；
5. 反复查看结果提前停止；
6. 用线上数据训练的新模型在同一数据上评估（泄漏）；
7. 把 Uplift 用于无随机数据而不做识别假设检查。

## 实务建议

1. 先写**实验方案**：指标、分配、样本量、周期、停止规则；
2. 单元少用**时间切换或配对随机化**；
3. 用 CUPED 降方差；
4. 报告**置信区间**与业务意义，而不只是 p 值；
5. 预测上线遵循 [影子部署与 A/B](1609_ML_Tasks_TimeSeries_Engineering_ShadowABDeploy.md) 的流程，并衔接 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## Reference

- [Kohavi, Tang, Xu, Trustworthy Online Controlled Experiments (Cambridge, 2020)](https://doi.org/10.1017/9781108653985)
- [Deng et al., Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre-Experiment Data (WSDM 2013)](https://doi.org/10.1145/2433396.2433413)
- [Bojinov, Simchi-Levi, Zhao, Design and Analysis of Switchback Experiments (Management Science, 2023, arXiv 2009.00148)](https://arxiv.org/abs/2009.00148)
- [Athey & Imbens, Recursive partitioning for heterogeneous causal effects (PNAS, 2016, arXiv 1504.01132)](https://arxiv.org/abs/1504.01132)
- [Künzel et al., Metalearners for estimating heterogeneous treatment effects using machine learning (PNAS, 2019, arXiv 1706.03461)](https://arxiv.org/abs/1706.03461)

