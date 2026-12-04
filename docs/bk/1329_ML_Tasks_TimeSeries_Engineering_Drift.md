-----

| Title     | ML Tasks TimeSeries Engineering Drift                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:26:13Z`                                 |
| Updated @ | `2026-12-04T03:50:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1329) |

-----

# 概念漂移与再训练策略

> **生产运行系列**：[批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)（管线与更新）→
> [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)（特征一致性）→
> [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)（漂移与重训）→
> [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)（线上监控）→
> [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)（决策）。

预测模型上线后**精度会随时间下降**：消费者行为变了、设备老化、政策调整、疫情冲击、传感器更换。这叫**概念漂移（concept
drift）**——输入与目标之间的关系，或输入分布本身，随时间改变。时序数据**天然非平稳**，漂移是常态，因此必须有**检测机制**与**再训练策略**。回测里验证过的精度，不等于下个月的精度。监控见
[预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)，更新方式见
[批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)。

## 漂移的类型

设联合分布 $P\_t(X,Y)=P\_t(X),P\_t(Y\\mid X)$：

| 类型                         | 变化的部分                     | 含义                  | 例子                      |
| -------------------------- | ------------------------- | ------------------- | ----------------------- |
| **协变量漂移（covariate shift）** | $P(X)$ 变，$P(Y\\mid X)$ 不变 | 输入分布变化，规律不变         | 用户群结构变化，但同样的促销力度带来同样的响应 |
| **先验/标签漂移**                | $P(Y)$ 变                  | 目标整体水平变化            | 销量整体抬高                  |
| **真实概念漂移（real drift）**     | $P(Y\\mid X)$ 变           | **输入到输出的关系改变**，影响最大 | 价格弹性变化、设备退化改变振动与故障的关系   |
| **虚拟漂移**                   | $P(X)$ 变但不影响决策边界          |                     |                         |
| 时间模式                       |                           |                     |                         |

按**速度/形态**：

``` mermaid
flowchart LR
    A["突变 sudden 一次性变化"] --> E["例 政策 疫情 发布"]
    B["渐变 gradual 新旧共存后切换"] --> F["例 产品换代"]
    C["增量 incremental 缓慢连续漂移"] --> G["例 传感器老化"]
    D["周期 recurring 旧模式回归"] --> H["例 季节 复现"]
```

图中：四种漂移形态。结论：**不同形态适用不同检测与适应策略**——突变需快速检测与重置，增量漂移适合在线学习，周期复现可保留旧模型/状态库。

## 检测方法

| 方法                     | 对象        | 原理                                                                                              |
| ---------------------- | --------- | ----------------------------------------------------------------------------------------------- |
| **性能监控**               | 误差        | 实际值到达后计算误差/覆盖率，趋势上升则报警（最直接，但**有滞后**）                                                            |
| **分布检验**               | 输入特征/预测分布 | KS 检验、PSI、JS/KL 散度、MMD，比较参考窗口与当前窗口                                                              |
| **误差序列的变点/控制图**        | 预测残差      | CUSUM、EWMA、Page-Hinkley，见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) |
| **DDM / EDDM / ADWIN** | 误差率流      | 误差率显著上升则报警；ADWIN 自适应窗口，见下                                                                       |
| **变点检测**               | 序列本身      | PELT、BOCPD，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)                             |
| **模型不确定性**             | 预测区间      | 覆盖率下降，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)                          |
| **领域事件**               | 业务日历      | 已知的发布、政策、促销日                                                                                    |

**PSI（Population Stability Index）**——常用的输入/分数分布稳定性指标：

$$
\\text{PSI}=\\sum\_{i=1}^{B}\\bigl(p\_i-q\_i\\bigr)\\ln\\frac{p\_i}{q\_i}
$$

其中：

  - 把特征取值分成 $B$ 个分箱（按参考期分位数）；$p\_i$：当前窗口落入第 $i$ 箱的比例；$q\_i$：参考期的比例；
  - 经验阈值：$\\text{PSI}\<0.1$ 稳定，$0.1\\sim0.25$ 轻度漂移，$\>0.25$ 显著漂移；
  - 只检测**输入分布**变化，不能直接说明精度下降。

**Page-Hinkley** 检验误差均值上升：

$$ m\_t=\\sum\_{i=1}^{t}\\bigl(x\_i-\\bar x\_t-\\delta\\bigr),\\qquad
M\_t=\\min\_{s\\le t}m\_s,\\qquad \\text{报警：}\\ m\_t-M\_t\>\\lambda $$

其中 $x\_i$ 为误差流，$\\bar x\_t$ 为到 $t$ 的均值，$\\delta$ 为容许幅度，$\\lambda$
为阈值；累计偏离相对其历史最小值超过 $\\lambda$ 即报警。

## 再训练策略

| 策略            | 触发           | 优点                                                                           | 缺点            |
| ------------- | ------------ | ---------------------------------------------------------------------------- | ------------- |
| **不再训练**      | —            | 简单                                                                           | 精度衰减          |
| **定期重训（调度）**  | 固定周期（周/月）    | 简单可靠，易运维                                                                     | 周期选择；漂移突发时仍滞后 |
| **性能触发**      | 监控到误差超阈      | 按需，省算力                                                                       | 依赖标签延迟；滞后     |
| **漂移触发**      | 输入分布检验报警     | 可提前（不需标签）                                                                    | 误报，可能漂移不影响性能  |
| **增量/在线学习**   | 持续           | 适应快                                                                          | 稳定性与遗忘问题      |
| **滑动窗口训练**    | 每次重训只用最近 $W$ | 忘记旧规律，适应漂移                                                                   | 数据量少，方差大      |
| **加权/衰减样本**   | 近期样本权重大      | 平衡新旧                                                                         | 需调衰减率         |
| **集成（多时期模型）** | 新旧模型加权       | 兼顾周期复现                                                                       | 复杂度           |
| **基础模型 + 微调** | 少量近期数据微调     | 快速适应，见 [微调 全参数 LoRA 线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md) | 成本            |

样本衰减权重（指数）：

$$ w\_i=\\lambda^{,T-i},\\qquad 0\<\\lambda\\le1 $$

其中 $T$ 为当前时刻，$i$ 为样本时刻，$\\lambda$ 为衰减因子（越小遗忘越快）；等价于"有效窗口"约
$1/(1-\\lambda)$ 步，可在训练损失中作样本权重。

**选择训练窗口与频率**要用回测验证：比较"从不重训 / 每月 / 每周 / 滑动窗口"，见 [滚动起点回测 expanding
rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；重训后应在**留出期**验证优于当前线上模型才发布（**模型门禁**）。

## 代码

``` python
import numpy as np
from scipy import stats

def psi(ref, cur, bins=10):
    qs = np.quantile(ref, np.linspace(0, 1, bins + 1)); qs[0], qs[-1] = -np.inf, np.inf
    p = np.histogram(cur, qs)[0] / len(cur) + 1e-6
    q = np.histogram(ref, qs)[0] / len(ref) + 1e-6
    return float(np.sum((p - q) * np.log(p / q)))

def ks_drift(ref, cur, alpha=0.01):
    return stats.ks_2samp(ref, cur).pvalue < alpha

class PageHinkley:
    def __init__(self, delta=0.005, lam=50.0):
        self.d, self.l, self.n, self.mean, self.m, self.M = delta, lam, 0, 0.0, 0.0, 0.0
    def update(self, x):
        self.n += 1; self.mean += (x - self.mean) / self.n
        self.m += x - self.mean - self.d; self.M = min(self.M, self.m)
        return (self.m - self.M) > self.l                    # True 表示检测到误差上升

# 重训门禁
def should_deploy(new_err, old_err, margin=0.02):
    return new_err < old_err * (1 - margin)                  # 新模型至少提升 2% 才发布
```

## 实务建议

1.  **默认定期重训 + 误差监控**，再叠加漂移告警；
2.  区分**输入漂移**与**精度下降**：前者是预警，后者才是影响；
3.  标签有延迟时（如要等 28 天才能验证），用**输入漂移与近期短步长误差**作早期信号；
4.  突变事件（疫情、政策）后，**截断旧数据**或降低其权重，必要时用基础模型/简单模型兜底；
5.  重训要保留**回滚**与灰度；记录每次重训的数据范围与指标；
6.  概率预测的**覆盖率漂移**同样要监控并校准，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
7.  对重要业务，保留**多个互补模型**的组合以提高鲁棒性，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## Reference

  - [Gama et al., A survey on concept drift adaptation (ACM
    CSUR, 2014)](https://doi.org/10.1145/2523813)
  - [Lu et al., Learning under Concept Drift: A Review (IEEE TKDE, 2019,
    arXiv 2004.05785)](https://arxiv.org/abs/2004.05785)
  - [Bifet & Gavaldà, Learning from Time-Changing Data with Adaptive
    Windowing (ADWIN,
    SDM 2007)](https://doi.org/10.1137/1.9781611972771.42)
  - [Page, Continuous Inspection Schemes
    (Biometrika, 1954)](https://doi.org/10.1093/biomet/41.1-2.100)
  - [Kim et al., Reversible Instance Normalization for Accurate
    Time-Series Forecasting against Distribution Shift
    (ICLR 2022)](https://openreview.net/forum?id=cGDAkQo1C0p)
