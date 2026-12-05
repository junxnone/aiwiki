-----

| Title     | ML Tasks TimeSeries Foundation ForecastPFN             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:54:55Z`                                 |
| Updated @ | `2026-12-05T04:54:55Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1494) |

-----

# ForecastPFN 与先验预训练

**ForecastPFN** 沿用 PFN（Prior-data Fitted Network）思路：**只用合成数据**训练一个
Transformer，使其在**未见过的真实数据上零样本**预测。关键不在模型本身，而在**合成数据的先验**——如果先验覆盖了真实数据的结构（趋势、季节、噪声、乘法/加法组合），模型就能学到近似贝叶斯推断。这与
[KernelSynth](1497_ML_Tasks_TimeSeries_Foundation_KernelSynth.md) 及
[TabPFN-TS](1493_ML_Tasks_TimeSeries_Foundation_TabPFNTS.md)
共享"先验预训练"的思想。

## PFN 的原理

PFN 训练时从先验采样"数据集 + 查询点"，让网络近似后验预测分布：

$$ \\min\_\\theta\\ \\mathbb{E}*{\\mathcal{D}\\sim
p(\\mathcal{D})}\\Bigl\[-\\log q*\\theta\\bigl(y\_{*}\\mid x\_{*},\\
\\mathcal{D}\_{\\text{ctx}}\\bigr)\\Bigr\] $$

其中：

  - $p(\\mathcal{D})$：**先验**——对合成数据集的采样过程（决定模型学到什么）
  - $\\mathcal{D}*{\\text{ctx}}$：上下文（历史观测）；$(x**,y\_*)$：要预测的点
  - 最小化期望负对数似然，等价于让 $q\_\\theta$ 逼近真实后验预测分布 $p(y\_*\\mid
    x\_*,\\mathcal{D}\_{\\text{ctx}})$

## ForecastPFN 的合成先验

| 成分  | 生成方式                    |
| --- | ----------------------- |
| 趋势  | 线性、指数等增长                |
| 季节性 | 多个周期（周、月、年）的正弦组合，周期幅度随机 |
| 噪声  | 乘性噪声（Weibull 型分布，论文实现）  |
| 组合  | 趋势与季节项按**乘法或加法**混合      |

推理时只需前向传播，没有训练与超参数调优，适合**样本很少**的冷启动序列。

## 评价

| 方面 | 说明                                                                                                          |
| -- | ----------------------------------------------------------------------------------------------------------- |
| 优点 | 无需真实数据预训练；推理极快；小样本友好                                                                                        |
| 局限 | 先验有限 → 对复杂行为（强尖峰、多变量相关）表现一般；后来的大规模预训练模型在榜单上通常更强                                                             |
| 价值 | 说明**数据先验设计**本身即可带来可迁移能力；合成预训练可作为真实数据预训练的补充，见 [时序基础模型扩展律](1498_ML_Tasks_TimeSeries_Foundation_ScalingLaw.md) |

评估零样本能力时要注意
[评估数据污染](1402_ML_Tasks_TimeSeries_Eval_Contamination.md)；合成数据的评价思路与
[合成数据评估 TSTR](1488_ML_Tasks_TimeSeries_Generative_TSTR.md) 相通。

## Reference

  - Dooley et al., *ForecastPFN: Synthetically-Trained Zero-Shot
    Forecasting*, NeurIPS 2023
  - Müller et al., *Transformers Can Do Bayesian Inference*, ICLR 2022
