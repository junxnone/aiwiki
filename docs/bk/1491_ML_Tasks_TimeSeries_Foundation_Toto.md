-----

| Title     | ML Tasks TimeSeries Foundation Toto                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:54:37Z`                                 |
| Updated @ | `2026-12-05T04:54:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1491) |

-----

# Toto

**Toto（Time Series Optimized Transformer for Observability）**是 Datadog
发布的时序基础模型，专为**可观测性（observability）指标**设计：云基础设施的
CPU、内存、延迟、请求量等。这类数据与学术基准有明显差异——**高频、稀疏、尖峰多、重尾、非负、变量数很多**。Toto
针对这些特征做了结构调整，并配套发布了面向可观测性的评测基准 BOOM。

## 针对可观测性数据的设计

| 设计                 | 说明                                      |
| ------------------ | --------------------------------------- |
| 因果的 patch 级实例归一化   | 归一化只用**当前及之前**的 patch 统计，避免泄漏未来，适配流式场景  |
| 比例化的时空注意力          | 分别在**时间**和**变量**维度做注意力，并按比例混合两种层        |
| Student-T 混合输出头    | 用多个 Student-T 分布的混合建模**重尾与尖峰**，输出概率预测   |
| 解码器式（decoder-only） | 自回归地生成未来 patch                          |
| 预训练数据              | 大量真实可观测性指标 + 公开数据 + 合成数据（具体规模以官方技术报告为准） |

## 输出头

混合 Student-T 分布：

$$ p(y\_t\\mid h\_t)=\\sum\_{k=1}^{K}\\pi\_k(h\_t)\\
\\mathrm{StudentT}\\bigl(y\_t;\\ \\mu\_k(h\_t),\\ \\sigma\_k(h\_t),\\
\\nu\_k(h\_t)\\bigr) $$

其中：

  - $h\_t$：模型在位置 $t$ 的隐藏状态；$K$：混合成分个数
  - $\\pi\_k$：混合权重（和为 1）；$\\mu\_k,\\sigma\_k$：位置与尺度；$\\nu\_k$：自由度，越小尾部越重
  - 相比高斯输出，对尖峰和异常点更稳健，更符合运维指标的分布，见
    [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)

## 应用与评估

  - 容量规划、告警阈值、异常检测前的预测，见
    [云运维与容量规划](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md)、[云运维基础模型](1506_ML_Tasks_TimeSeries_Foundation_AIOpsFM.md)。
  - 评估要遵循领域基准：BOOM 由 Datadog 的真实指标构成；同样需要检查
    [评估污染](1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination.md)。
  - 部署上，流式的因果归一化便于逐步推理，见
    [边缘与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)。

## Reference

  - Cohen et al., *This Time is Different: An Observability Perspective
    on Time Series Foundation Models (Toto)*, Datadog, 2025
  - Datadog Toto 官方仓库与模型卡（Hugging Face：Datadog/Toto-Open-Base-1.0）
