-----

| Title     | ML Tasks TimeSeries Eval Robustness                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:00:49Z`                                 |
| Updated @ | `2026-12-04T10:00:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1401) |

-----

# 鲁棒性评估 噪声与扰动

基准上的精度只回答"在**干净、分布一致**的测试集上表现如何"。线上的数据会有**噪声、缺失、延迟、异常值、传感器漂移、分布偏移**。一个模型在基准上领先，不代表在这些扰动下仍可靠。**鲁棒性评估**系统地对输入（或环境）施加受控扰动，测量性能**衰减程度**。本文给出扰动类型、评估协议、指标（衰减曲线、最坏情形）、与对抗攻击的区别、改进思路。相关见
[数据质量评分与监控](1388_ML_Tasks_TimeSeries_Data_QualityScore.md)、[对抗攻击与鲁棒预测](1618_ML_Tasks_TimeSeries_Engineering_AdversarialRobustness.md)。

## 为什么要评估

| 现象           | 例子                  |
| ------------ | ------------------- |
| 基准冠军线上翻车     | 模型对输入噪声极敏感，或对缺失零值不稳 |
| 小扰动、大变化      | 单个异常点使预测大幅偏移        |
| 排名反转         | 干净数据上 A\>B，噪声下 B\>A |
| 基础模型对异常上下文敏感 | 零样本模型受上下文中的尖峰影响     |
| 长期运行         | 输入质量随时间下降           |

## 扰动类型

``` mermaid
flowchart TD
    P["输入扰动 与 环境扰动"] --> N["噪声 加性 乘性"]
    P --> M["缺失 随机 连续块"]
    P --> O["异常值 尖峰 水平突变"]
    P --> T["时间问题 延迟 乱序 时钟偏差"]
    P --> S["尺度与漂移 增益 偏置 漂移"]
    P --> D["分布偏移 季节 突发事件"]
    P --> A["对抗扰动 最坏情形"]
```

图中：七类扰动。结论：**选择与业务风险匹配的扰动**，而不是盲目堆叠。

| 扰动          | 构造                                                                                                                                        | 对应现实                                                                     |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **加性高斯噪声**  | $\\tilde x\_t=x\_t+\\epsilon\_t$，$\\epsilon\_t\\sim\\mathcal N(0,(\\sigma\\hat s)^2)$，$\\hat s$ 为序列标准差，$\\sigma\\in{0.05,0.1,0.2,\\dots}$ | 传感器噪声                                                                    |
| **随机缺失**    | 以概率 $p$ 删除/置零/置 NaN                                                                                                                       | 丢包                                                                       |
| **连续缺失块**   | 随机选长度 $\\ell$ 的区间缺失                                                                                                                       | 采集中断                                                                     |
| **点异常**     | 随机位置加 $\\pm k\\hat s$ 的尖峰                                                                                                                 | 毛刺                                                                       |
| **水平漂移/偏置** | 加常数 $b$ 或缓慢趋势                                                                                                                             | 传感器漂移，见 [传感器漂移与校准](1386_ML_Tasks_TimeSeries_Data_SensorDrift.md)         |
| **缩放**      | 乘以 $a\\ne1$                                                                                                                               | 增益变化                                                                     |
| **冻结**      | 一段时间输出恒定                                                                                                                                  | 传感器卡死                                                                    |
| **延迟/错位**   | 协变量滞后 $\\delta$ 步                                                                                                                         | 数据延迟，见 [多源数据时间对齐与融合](1384_ML_Tasks_TimeSeries_Data_MultiSourceFusion.md) |
| **频率扰动**    | 重采样/抖动时间戳                                                                                                                                 | 采样不均                                                                     |
| **分布偏移**    | 评估于不同季节/不同客户群/突发事件期                                                                                                                       | 概念漂移，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)       |
| **对抗扰动**    | 在约束下最大化预测误差                                                                                                                               | 最坏情形，安全场景                                                                |

## 评估协议

1.  **基线干净性能** $E\_0$（无扰动）；
2.  **扰动强度网格**：对每类扰动取若干强度 $s\_1\<s\_2\<\\dots$；
3.  **多次随机扰动**（不同种子），取均值与置信区间；
4.  对**所有被比较模型使用相同的扰动实例**；
5.  记录性能 $E(s)$ 与相对衰减；
6.  **只扰动输入，不扰动评估目标**（目标取真实未扰动值）；
7.  扰动**只作用于测试期输入**，训练保持原样（评估鲁棒性），或训练时加入同类扰动（评估"鲁棒训练"）。

## 鲁棒性指标

| 指标          | 定义                                                                | 含义                                                                           |
| ----------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **相对衰减**    | $\\Delta(s)=\\dfrac{E(s)-E\_0}{E\_0}$                             | 误差上升比例                                                                       |
| **衰减曲线下面积** | $\\text{AUC}*{\\text{rob}}=\\int\_0^{s*{\\max}}E(s),\\mathrm ds$  | 综合各强度                                                                        |
| **崩溃点**     | 使 $E(s)\>\\kappa E\_0$ 的最小强度（如 $\\kappa=1.5$）                     | 能容忍多少扰动                                                                      |
| **最坏情形**    | 对多次扰动取最大误差或分位数                                                    | 风险敏感场景                                                                       |
| **排名稳定性**   | 干净与扰动下模型排名的相关性（Spearman）                                          | 基准结论是否可靠                                                                     |
| **预测一致性**   | 扰动前后预测的差异 $\\lVert\\hat y-\\hat y\_{\\text{pert}}\\rVert/\\hat s$ | 对输入的敏感度（Lipschitz 式）                                                         |
| 概率预测        | 覆盖率与 CRPS 的变化                                                     | 区间是否仍校准，见 [PIT 直方图与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md) |

预测敏感度的经验估计：

$$ \\hat L=\\max\_{\\text{扰动}}\\frac{\\lVert f(\\tilde
x)-f(x)\\rVert}{\\lVert\\tilde x-x\\rVert} $$

其中 $f$ 为模型，$\\tilde x$ 为扰动输入；$\\hat L$ 越大，模型对微小输入变化越敏感。

## 常见发现

| 发现                    | 说明                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------ |
| 线性/简单模型往往**更稳**（衰减平缓） | 参数少，不易过拟合到噪声                                                                         |
| 归一化方式影响大              | RevIN 对水平偏置稳，但对异常点（均值/方差被污染）敏感，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) |
| **注意力/大模型对尖峰敏感**      | 个别 token 可左右输出                                                                       |
| 缺失零值填充比 NaN 掩码更糟      | 零被当成真实值                                                                              |
| 通道混合模型对**单通道故障**更脆弱   | 错误传播到其他通道，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)        |
| 基础模型零样本对上下文异常敏感       | 需要清洗，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)        |

## 提升鲁棒性

| 方法        | 说明                                                                              |
| --------- | ------------------------------------------------------------------------------- |
| 输入清洗与异常处理 | 稳健统计（中位数/MAD）、Hampel 滤波                                                         |
| **训练时增强** | 加噪、随机缺失（掩码训练），见 [增强管线设计](1393_ML_Tasks_TimeSeries_Data_AugmentationPipeline.md) |
| 鲁棒损失      | Huber、分位数损失                                                                     |
| 稳健归一化     | 中位数/IQR                                                                         |
| 模型集成      | 降低方差，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)                |
| 掩码机制      | 显式输入缺失掩码                                                                        |
| 对抗训练      | 面向最坏情形                                                                          |
| 回退策略      | 质量门禁失败回退基线，见 [数据质量评分与监控](1388_ML_Tasks_TimeSeries_Data_QualityScore.md)         |
| 概率预测 + 校准 | 让不确定性随输入质量扩大                                                                    |

## 实务建议

1.  把鲁棒性评估作为**上线前检查项**，模拟历史曾发生的质量事故；
2.  报告干净与扰动**两套**结果与排名稳定性；
3.  选择扰动强度时参考**真实数据的质量统计**（如实际缺失率）；
4.  注意评估预算：扰动网格 × 种子 × 模型可能很大，先用代表性子集；
5.  与消融结合，找出敏感的组件，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。

## Reference

  - [Hendrycks & Dietterich, Benchmarking Neural Network Robustness to
    Common Corruptions and Perturbations (ICLR 2019,
    arXiv 1903.12261)](https://arxiv.org/abs/1903.12261)
  - [Kim et al., Reversible Instance Normalization for Accurate
    Time-Series Forecasting against Distribution Shift
    (ICLR 2022)](https://openreview.net/forum?id=cGDAkQo1C0p)
  - [Fawaz et al., Adversarial Attacks on Deep Neural Networks for Time
    Series Classification (IJCNN 2019,
    arXiv 1903.07054)](https://arxiv.org/abs/1903.07054)
  - [Ismail Fawaz et al., Deep learning for time series classification:
    a review (DMKD, 2019,
    arXiv 1809.04356)](https://arxiv.org/abs/1809.04356)
