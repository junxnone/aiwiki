---
Title | ML Tasks TimeSeries Engineering Compliance
-- | --
Created @ | `2026-12-05T05:33:03Z`
Updated @| `2026-12-05T05:33:03Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1619)

---
# 数据合规与审计

时序预测系统处理的数据常**涉及个人信息或受监管行业**：电表读数、位置轨迹、医疗监护、金融交易。上线前后要满足**法律法规与行业标准**，并能**证明**自己合规——这就是**数据合规与审计**。本文按**数据生命周期**给出检查清单；具体条款应由法务与合规团队依据所在地区的法规确认，**以下仅作工程视角的提示，不构成法律意见**。

## 常见法规与框架（概览）

| 法规/标准 | 适用 | 对时序系统的相关要点 |
| -- | -- | -- |
| GDPR（欧盟） | 处理欧盟居民个人数据 | 合法基础、数据最小化、访问/删除权、**自动化决策**的解释权 |
| 中国《个人信息保护法》《数据安全法》 | 在中国境内处理个人信息/重要数据 | 告知同意、最小必要、跨境传输限制、分类分级 |
| HIPAA（美国医疗） | 受保护健康信息 | 去标识、访问控制、审计日志 |
| 金融监管（如模型风险管理 SR 11-7） | 银行等 | 模型验证、文档、持续监控 |
| EU AI Act | 高风险 AI 系统 | 风险管理、数据治理、透明度与人工监督 |

## 数据生命周期检查清单

| 阶段 | 要做的事 |
| -- | -- |
| 采集 | 明确**目的**与**合法基础**；最小必要；告知与同意；记录数据来源 |
| 存储 | **加密**（静态/传输）、访问控制、数据分级；保留期限与删除策略 |
| 处理 | **去标识/假名化**；对高维时序注意**再识别风险**（见下） |
| 建模 | 训练数据可追溯；避免使用**受保护属性**造成歧视；考虑 [差分隐私](1617_ML_Tasks_TimeSeries_Engineering_DPTimeSeries.md)、[联邦学习](1616_ML_Tasks_TimeSeries_Engineering_Federated.md) |
| 部署 | 访问鉴权、限流、日志；模型输出的使用范围受限 |
| 退役 | 按期删除数据与模型副本；响应删除请求（**机器遗忘**问题） |

## 时序数据的特殊风险：再识别

**去掉姓名不等于匿名**：时序本身就是"指纹"——用电曲线、步态、GPS 轨迹、心电都可能**唯一识别个体**。**k-匿名**要求每条记录与至少 $k-1$ 条其他记录在准标识符上不可区分，但对高维时序**很难满足**：

$$
\text{再识别风险}\approx\frac{1}{|\{r\in D:\ \text{匹配攻击者已知信息}\}|}
$$

其中：

- $D$：发布的数据集；攻击者已知的**辅助信息**（几个时间点的位置、几天的用电峰值）用来在 $D$ 中检索匹配记录
- 匹配集合越小风险越高，匹配唯一时风险为 1；时序的**高维与连续性**使匹配集合往往很小，故需**聚合、加噪或差分隐私**而非仅去标识

## 审计与可追溯

| 内容 | 实践 |
| -- | -- |
| 数据血缘 | 记录每个模型使用的数据版本与时间范围，见 [MLflow 实验追踪](1606_ML_Tasks_TimeSeries_Engineering_MLflow.md) |
| 模型文档 | 模型卡：用途、训练数据、评估、局限、公平性，见 [模型注册与版本](1607_ML_Tasks_TimeSeries_Engineering_ModelRegistry.md) |
| 访问与操作日志 | 谁在何时访问了哪些数据/模型，**不可篡改** |
| 决策可解释 | 能向监管/用户解释预测依据，见 [特征归因](1570_ML_Tasks_TimeSeries_Causal_FeatureAttribution.md)、[异常解释](1526_ML_Tasks_TimeSeries_Anomaly_Explanation.md) |
| 持续监控 | 漂移、偏差、性能退化，见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md) |
| 变更管理 | 重训、阈值调整需审批与留痕，见 [数据与模型 CI/CD](1608_ML_Tasks_TimeSeries_Engineering_CICD.md) |

## 公平性与偏差

按受保护群体（性别、年龄、地区）**分组评估误差**，避免系统性地对某群体更差：

$$
\Delta_{\text{fair}}=\max_{g}\ \mathrm{Err}_g-\min_{g}\ \mathrm{Err}_g
$$

其中：

- $\mathrm{Err}_g$：群体 $g$ 的预测误差（或误报/漏报率）；$\Delta_{\text{fair}}$：群体间最大差距
- 阈值应结合业务与法规设定；注意**样本量小的群体**指标方差大，需附置信区间

## 实践建议

1. 合规要**前置到设计阶段**（隐私设计），而不是上线后补救。
2. 与法务共同做**数据保护影响评估（DPIA）**；跨境数据传输单独评估。
3. 使用第三方基础模型/API 时，确认**数据是否外传**与协议条款，见 [Agent 安全](1095_LM_Agent_Security.md)、[隐私](1165_LM_Safety_Privacy.md)。

## Reference

- European Union, *Regulation (EU) 2016/679 (GDPR)*; *Regulation (EU) 2024/1689 (AI Act)*
- 《中华人民共和国个人信息保护法》（2021）；《中华人民共和国数据安全法》（2021）
- Mitchell et al., *Model Cards for Model Reporting*, FAT* 2019
- de Montjoye et al., *Unique in the Crowd: The privacy bounds of human mobility*, Scientific Reports, 2013

