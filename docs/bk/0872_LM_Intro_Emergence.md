-----

| Title     | LM Intro Emergence                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:11:45Z`                                |
| Updated @ | `2026-12-02T13:19:43Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/872) |

-----

# 涌现能力与 Scaling Law

大模型最令人惊讶的现象是：**模型规模跨过某个阈值后，会突然出现小模型没有的能力**（涌现）；而总体损失随规模平滑下降，遵循可预测的
**Scaling Law**。两者共同解释了"为什么越做越大"。属于 [LM
RoadMap](0858_LM_RoadMap.md)，训练侧的算力预算见 [Scaling Law
与算力预算](0931_LM_Train_ScalingLaw.md)。

## Scaling Law：损失的幂律

Kaplan 等（2020）发现，交叉熵损失 $L$ 随参数量 $N$、数据量 $D$、算力 $C$ 呈**幂律**下降：

$$ L(N) \\approx \\left(\\frac{N\_c}{N}\\right)^{\\alpha\_N},\\qquad
L(D) \\approx \\left(\\frac{D\_c}{D}\\right)^{\\alpha\_D},\\qquad L(C)
\\approx \\left(\\frac{C\_c}{C}\\right)^{\\alpha\_C} $$

其中：$L$ 是测试集交叉熵损失；$N$ 是非嵌入参数量；$D$ 是训练 token 数；$C$ 是训练算力（FLOPs）；$N\_c,
D\_c, C\_c$ 是拟合常数；$\\alpha\_N,\\alpha\_D,\\alpha\_C$ 是幂律指数（约 0.05–0.1
量级）。含义：**在对数坐标下损失与规模近似呈直线**，所以可以用小模型的曲线外推大模型的表现，用于规划训练预算。

Chinchilla（2022）进一步指出，在固定算力下，参数与数据应**同比例增长**，每个参数约配 20 个训练 token，见
[Chinchilla 最优配比](0932_LM_Train_Chinchilla.md)。

## 涌现能力

**涌现**（Emergent Abilities，Wei 等
2022）：某些任务的表现在小模型上接近随机，**规模超过阈值后突然跃升**，例如：

  - 多位数算术、多步推理；
  - 思维链（Chain-of-Thought）提示带来的增益；
  - 遵循指令、上下文学习（少样本）；
  - 代码生成、跨语言迁移。

<!-- end list -->

``` mermaid
flowchart LR
    A["小模型<br/>任务准确率≈随机"] --> B["规模增大<br/>损失平滑下降"]
    B --> C["超过某个规模阈值"]
    C --> D["任务准确率<br/>急剧上升（涌现）"]
```

图中：连续下降的损失在某些任务指标上呈现出"相变"式的跃迁，这是观察到涌现的典型形态。

## 争议：涌现是真实的还是度量的假象？

Schaeffer 等（2023）指出：许多"涌现"曲线来自**不连续的评测指标**（如精确匹配）——若换成连续指标（如 token
级对数概率），提升就变得平滑。启示：

  - 评测指标的选择会改变我们对"突变"的判断，见 [评测指标选取](1150_LM_Eval_MetricSelection.md)；
  - 但对**用户来说，任务能否完成**确实在某个规模后才变得可用，因此工程上仍需关注阈值；
  - 数据质量、训练配方（如更长训练）也能让小模型获得过去需要大模型的能力。

## 对实践的指导

1.  用**小规模消融实验**拟合曲线再外推，见 [小模型消融实验](0939_LM_Train_Ablation.md)；
2.  预算有限时，优先**更多高质量数据 + 适度规模**，而非盲目增大参数，见 [Epoch
    与过训练](0934_LM_Train_Overtraining.md)；
3.  推理成本也进入 Scaling：**测试时计算**（长思维链、多次采样）是新的规模维度，见
    [长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)；
4.  Scaling Law 有边界：数据耗尽、质量瓶颈、能力并非都随规模提升（如事实性、对齐）。

## Reference

  - [Scaling Laws for Neural Language
    Models](https://arxiv.org/abs/2001.08361)
  - [Training Compute-Optimal Large Language Models
    (Chinchilla)](https://arxiv.org/abs/2203.15556)
  - [Emergent Abilities of Large Language
    Models](https://arxiv.org/abs/2206.07682)
  - [Are Emergent Abilities of LLMs a
    Mirage?](https://arxiv.org/abs/2304.15004)
