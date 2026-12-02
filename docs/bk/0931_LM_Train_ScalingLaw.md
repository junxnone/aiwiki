-----

| Title     | LM Train ScalingLaw                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:03Z`                                |
| Updated @ | `2026-12-02T10:45:03Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/931) |

-----

# Scaling Law 与算力预算

给定一笔算力（GPU 小时 / 预算），**该训练多大的模型、用多少数据**？Scaling Law
把"损失如何随参数、数据、算力变化"总结成可外推的幂律，是预训练规划的核心工具。属于
[LM RoadMap](0858_LM_RoadMap.md)，背景见 [涌现能力与 Scaling
Law](0872_LM_Intro_Emergence.md)，算力估算见 [训练 FLOPs
估算](0912_LM_Basics_TrainFLOPs.md)。

## Kaplan 定律（2020）

OpenAI 发现测试损失与非嵌入参数 $N$、数据量 $D$、算力 $C$ 呈幂律：

$$ L(N)=\\Big(\\frac{N\_c}{N}\\Big)^{\\alpha\_N},\\quad
L(D)=\\Big(\\frac{D\_c}{D}\\Big)^{\\alpha\_D},\\quad
L(C\_{\\min})=\\Big(\\frac{C\_c}{C\_{\\min}}\\Big)^{\\alpha\_C} $$

其中：$L$ 是交叉熵损失；$N\_c,D\_c,C\_c$ 是拟合常数；$\\alpha\_N\\approx0.076,\\
\\alpha\_D\\approx0.095,\\
\\alpha\_C\\approx0.050$。结论：**模型越大样本效率越高**，在固定算力下应把更多预算花在**增大模型**上，并"提前停止"训练——这影响了
GPT-3 的设计（175B 参数，仅 300B token）。

## Chinchilla 定律（2022）

DeepMind 重新实验（400+ 个模型，70M–16B 参数）发现 Kaplan
低估了数据的作用。最优分配下参数与数据**等比例增长**：

$$ N\_{\\text{opt}}\\propto C^{0.5},\\qquad D\_{\\text{opt}}\\propto
C^{0.5},\\qquad D\_{\\text{opt}}\\approx 20,N\_{\\text{opt}} $$

其中：$C=6ND$ 是总算力；"每个参数约配 20 个训练 token"。Chinchilla-70B（1.4T token）用与
Gopher-280B 相同的算力，性能反而更好。参数化损失：

$$ L(N,D)=E+\\frac{A}{N^{\\alpha}}+\\frac{B}{D^{\\beta}} $$

其中：$E$ 是**不可约损失**（文本本身的熵）；$A/N^\\alpha$ 是模型容量不足带来的损失；$B/D^\\beta$
是数据不足带来的损失；拟合得 $\\alpha\\approx0.34,\\
\\beta\\approx0.28$。详见 [Chinchilla 最优配比](0932_LM_Train_Chinchilla.md)。

## 两种范式对比

| 维度       | Kaplan（2020）            | Chinchilla（2022）       |
| -------- | ----------------------- | ---------------------- |
| 最优策略     | 大模型 + 少数据               | 参数与数据等比例               |
| 比例       | $D\\propto N^{0.74}$    | $D\\approx20N$         |
| 代表       | GPT-3                   | Chinchilla、LLaMA-1（部分） |
| 被后来修正的原因 | 学习率调度、固定 token 数等实验设置偏差 | 调度对齐总步数后更准确            |

表中三列：维度、Kaplan、Chinchilla。

## 为什么现在都"过训练"

Chinchilla 最优针对**训练算力最小化**。但模型要被**推理很多次**，总成本 = 训练 + 推理：

$$ C\_{\\text{total}}=C\_{\\text{train}}+C\_{\\text{infer}}\\approx
6ND+2N\\cdot D\_{\\text{served}} $$

其中：$D\_{\\text{served}}$ 是部署期间服务的总 token 数。服务量很大时，**更小的模型训练更多
token**（过训练）总成本更低：LLaMA-3-8B 训练 15T token（约为 Chinchilla 最优的 90
倍）。见 [Epoch 与过训练](0933_LM_Train_Overtraining.md)。

## 用 Scaling Law 做规划

流程：

``` mermaid
flowchart LR
    A["在小规模（算力 1e17–1e20）<br/>训练多个 (N, D) 组合"] --> B["拟合 L(N, D)"]
    B --> C["外推到目标算力 1e23–1e25"]
    C --> D["选定 N 与 D（考虑推理成本）"]
    D --> E["预留余量，监控实际曲线是否偏离预测"]
```

图中：用小实验拟合损失曲面，外推到大规模预算，再据推理成本调整；训练中持续对比实际损失与预测。

具体做法：

1.  **等算力曲线（IsoFLOP）**：固定若干算力水平，每个水平扫不同 $N$（相应 $D=C/6N$），找损失最低的 $N$，画出
    $N\_{\\text{opt}}(C)$；
2.  在**学习率调度完整走完**的前提下比较（否则偏差，是 Kaplan 的主要问题）；
3.  超参随规模外推：学习率、批大小（临界批大小随损失下降而增大）、$\\mu$P 参数化使最优学习率与宽度无关；
4.  用 **下游基准**而不仅是损失做外推（基准的外推更不稳定，见涌现讨论）；
5.  算力—数据—时间权衡：GPU 数量决定墙钟时间，见 [训练吞吐 MFU](0944_LM_Train_MFU.md)。

## 示例计算

预算 $C=10^{24}$ FLOPs（约 2000 张 H100 训练 30 天）：

  - Chinchilla 最优：$N\\approx\\sqrt{C/120}\\approx 9\\times10^{10}$（约
    90B），$D\\approx 1.8\\times10^{12}$（1.8T token）；
  - 若预期推理量很大，选 $N=30$B、$D=C/(6N)=5.6\\times10^{12}$（5.6T
    token）：训练损失略高于最优，但推理成本降到约 1/3。

## 数据瓶颈（数据墙）

高质量文本约数十万亿 token，计划训练规模接近上限：

  - **多 epoch 重复**：约 4 个 epoch 内收益接近新数据，之后递减，见 [Epoch
    与过训练](0933_LM_Train_Overtraining.md)；
  - **合成数据**、**多模态数据**、**代码与数学**扩充，见
    [合成数据](0923_LM_Train_SyntheticData.md)；
  - **数据质量**改变 Scaling 曲线的**常数项**（FineWeb-Edu 使同样 token 数的效果大幅提升）。

## 其他维度的 Scaling

  - **MoE**：总参数与激活参数分开，Scaling 与稠密不同，见 [Train
    MoE](0828_LM_Train_MoE.md)；
  - **测试时计算**：推理阶段的采样 / 思维链也呈现 Scaling，见
    [长思维链与测试时计算](1168_LM_Frontier_TestTimeCompute.md)；
  - **多模态 / 下游任务**的 Scaling；
  - **精度 Scaling**：低精度训练 / 量化的规律（"Scaling Laws for Precision"）；
  - **上下文长度 Scaling**。

## 局限

  - 损失下降 ≠ 下游能力线性提升；某些能力（推理、事实）呈现阶跃；
  - 外推到远超拟合范围有风险；
  - 不同数据分布 / 架构的常数不同，需要在自己的设置下重新拟合；
  - 它是**经验规律**，非定理。

## Reference

  - [Scaling Laws for Neural Language
    Models](https://arxiv.org/abs/2001.08361)
  - [Training Compute-Optimal Large Language Models
    (Chinchilla)](https://arxiv.org/abs/2203.15556)
  - [Scaling Data-Constrained Language
    Models](https://arxiv.org/abs/2305.16264)
  - [Beyond Chinchilla-Optimal: Accounting for
    Inference](https://arxiv.org/abs/2401.00448)
