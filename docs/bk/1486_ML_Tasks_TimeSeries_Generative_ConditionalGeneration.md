-----

| Title     | ML Tasks TimeSeries Generative ConditionalGeneration   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:52:04Z`                                 |
| Updated @ | `2026-12-05T04:52:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1486) |

-----

# 条件生成与情景模拟

预测回答"最可能发生什么"，**情景模拟（what-if）**回答"**如果……会怎样**"：如果气温升高 3
度、如果促销力度加倍、如果某设备停机，负荷与销量会如何变化。**条件生成**用生成式模型在**给定条件**（天气情景、价格路径、事件）下**采样出多条合理的时序轨迹**，用于压力测试、规划与风险评估。

## 形式化

学习条件分布并从中采样：

$$ x\_{1:T}\\sim p\_\\theta\\bigl(x\_{1:T}\\mid c\\bigr),\\qquad
c={\\text{静态属性},\\ \\text{未来协变量},\\ \\text{事件/情景}} $$

其中：

  - $x\_{1:T}$：生成的时间序列；$c$：条件，可以是类别标签、连续协变量、文本描述或某个已知历史片段
  - $p\_\\theta$：条件生成模型（条件 VAE/GAN、条件扩散、条件流）
  - 同一条件下多次采样得到**多条路径**，用于估计分位数与极端情形

## 模型选择

| 类型         | 条件方式               | 特点                                                                                    |
| ---------- | ------------------ | ------------------------------------------------------------------------------------- |
| 条件 VAE/GAN | 条件向量拼接             | 训练快，质量一般，见 [TimeVAE 与 TimeGAN](1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN.md) |
| 条件扩散       | 条件注入去噪网络（交叉注意力/拼接） | 质量高、可控，见 [DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md)            |
| 条件流 / 流匹配  | 条件注入向量场            | 采样步数少，见 [流匹配与时间序列](1291_ML_Tasks_TimeSeries_Generative_FlowMatching.md)               |
| 自回归 + 采样   | 逐步采样               | 简单，误差累积                                                                               |

## 注意事项

1.  **相关性不等于因果**：纯数据驱动的条件生成只学到"条件与结果的相关"，用来做**干预**推断需要因果假设，见
    [干预效应与反事实预测](1566_ML_Tasks_TimeSeries_Causal_InterventionCounterfactual.md)。
2.  情景要处在**训练数据支持范围内**；外推到未见过的极端情景时，生成结果不可信。
3.  评估生成质量：判别分数、预测分数（TSTR，见 [合成数据评估
    TSTR](1488_ML_Tasks_TimeSeries_Generative_TSTR.md)）以及对统计性质（自相关、分布）的保持。
4.  与 [合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)
    相比，情景模拟更强调**可控性与业务可解释性**。

## Reference

  - Sohn, Lee & Yan, *Learning Structured Output Representation using
    Deep Conditional Generative Models*, NeurIPS 2015
  - Tashiro et al., *CSDI: Conditional Score-based Diffusion Models for
    Probabilistic Time Series Imputation*, NeurIPS 2021
  - Coletta et al., *Conditional Generators for Limit Order Book
    Environments*, 2023
