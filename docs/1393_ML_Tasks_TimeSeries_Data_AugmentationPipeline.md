---
Title | ML Tasks TimeSeries Data AugmentationPipeline
-- | --
Created @ | `2026-12-04T09:53:35Z`
Updated @| `2026-12-04T09:53:35Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1393)

---
# 增强管线设计

[合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md) 介绍了各种增强方法。本文讨论**怎么把它们组织成一条可用的增强管线**：哪些增强适合哪类任务、**增强强度与顺序**、如何与**标签/协变量一致**、如何**验证增强有效**、以及时序特有的陷阱（破坏周期、因果、泄漏）。核心观点：**增强是一种归纳偏置的注入**，设计的出发点是"哪些变换应保持任务标签不变"，而不是"把所有增强都试一遍"。

## 设计原则

| 原则 | 说明 |
| -- | -- |
| **保持标签/语义** | 变换后目标仍然成立。例：分类任务的缩放增强通常成立；预测任务里对输入缩放却不缩放目标就破坏了关系 |
| **输入与目标同步** | 预测任务中若对窗口加噪/缩放，目标段要**一致处理**（同一变换作用于输入+目标），见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) |
| **保持时间结构** | 不破坏任务所依赖的周期、顺序、因果；不要对周期强的序列做随机时间扭曲 |
| **只增强训练集** | 验证与测试集保持原始，且增强不能跨越划分边界，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md) |
| **有物理/业务合理性** | 生成的样本应是"可能出现的"，如传感器噪声水平 |
| **强度可控、渐进** | 增强强度是超参数，随验证集调整 |
| **与模型容量匹配** | 小模型不需要强增强；大模型小数据才需要 |

## 按任务选增强

| 任务 | 推荐增强 | 谨慎/避免 |
| -- | -- | -- |
| **分类** | 抖动、缩放、窗口裁剪、时间扭曲（周期不强时）、mixup、旋转（多通道）、幅度扭曲 | 排列（若顺序重要）、过强时间扭曲 |
| **预测** | 加噪、窗口采样（随机起点）、STL+残差 bootstrap、多序列混合（mixup 需小心）、**多粒度/子采样** | 对输入单独缩放、改变季节相位 |
| **异常检测（半监督）** | 对正常样本做轻度抖动/缩放；**合成异常注入**用于验证与对比学习，见 [合成异常注入方法](1522_ML_Tasks_TimeSeries_Anomaly_SyntheticInjection.md) | 增强把异常"洗成正常" |
| **表示学习/对比学习** | 强增强对（裁剪、掩码、频域扰动），见 [TF-C 时频一致性对比](1287_ML_Tasks_TimeSeries_Generative_TFC.md) | 破坏语义的增强 |
| **插补** | 随机遮蔽（训练时人工制造缺失） | |
| **极度稀缺的类别** | 过采样 + 增强、生成模型，见 [类别不平衡与代价敏感](1534_ML_Tasks_TimeSeries_Classification_Imbalance.md) | 重复样本过拟合 |

## 管线结构

```mermaid
flowchart LR
    A["原始训练样本"] --> B["几何类 裁剪 采样窗口"]
    B --> C["幅度类 缩放 抖动 幅度扭曲"]
    C --> D["时间类 扭曲 平移 小幅"]
    D --> E["混合类 mixup 分解重组"]
    E --> F["同步目标与标签"]
    F --> G["训练 mini batch"]
```

图中：按"几何 → 幅度 → 时间 → 混合"的顺序组合，最后保证标签同步。结论：**不同类增强顺序影响分布**，建议先做结构性变换（裁剪），再做幅度/时间扰动，最后做样本间混合。

### 在线 vs 离线增强

| 方式 | 说明 | 适合 |
| -- | -- | -- |
| **在线（逐 batch 随机）** | 每个 epoch 看到不同变体，不占存储 | 默认首选 |
| 离线（预生成数据集） | 固定增强集 | 昂贵增强（生成模型）、需要复现 |
| 自适应/学习式增强（AutoAugment 类） | 搜索增强策略 | 数据量大且预算足 |

## 强度、概率与组合

为每个增强设置**应用概率** $p$ 与**强度** $\sigma$，如抖动噪声 $\epsilon\sim\mathcal N(0,(\sigma\hat s)^2)$，其中 $\hat s$ 为序列自身尺度（标准差），使强度**相对尺度**：

$$
\tilde x_t=x_t+\epsilon_t,\qquad \epsilon_t\sim\mathcal N\bigl(0,\ (\sigma\,\hat s)^{2}\bigr)
$$

其中 $\hat s$ 可取训练窗口标准差，$\sigma$ 取 0.01~0.1 量级的超参数。**多种增强组合**时，随机选 $k$ 个（RandAugment 思想），而不是全部叠加。

## 验证增强是否有效

| 检查 | 做法 |
| -- | -- |
| **消融** | 与"无增强"对照，用时序划分验证，见 [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md) |
| **逐类增强的贡献** | 一次加一种 |
| **增强强度曲线** | 验证指标 vs 强度，找拐点 |
| **分布检查** | 增强样本与真实样本的统计量（自相关、谱、边际分布）是否接近，见 [合成数据评估 TSTR](1488_ML_Tasks_TimeSeries_Generative_SyntheticEval.md) |
| **标签一致性** | 抽样人工检查，或让基线模型预测增强样本的标签看是否保持 |
| **多种子** | 增强带来的小提升容易被种子方差淹没 |
| **过拟合监控** | 训练-验证差距是否缩小 |

## 常见陷阱

1. **增强泄漏**：在划分前对全数据增强，增强样本分到了训练与验证两边；
2. **预测任务只增强输入**；
3. **时间扭曲破坏周期相位**，使季节模型失效；
4. **异常检测里把异常增强成正常**；
5. **对稀有类过度复制**，验证虚高；
6. **增强强度过大**，模型学到的不再是真实分布；
7. **评估时仍开启随机增强**。

## 实务建议

1. 从**轻量、物理合理**的增强起步（窗口随机采样 + 轻度噪声）；
2. 小数据先考虑更简单的模型、预训练或零样本，再考虑复杂增强，见 [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)；
3. 把增强配置写进实验配置并版本化；
4. 每个增强都要有"**对任务的假设**"，写明为何不改变标签。

## Reference

- [Wen et al., Time Series Data Augmentation for Deep Learning: A Survey (IJCAI 2021, arXiv 2002.12478)](https://arxiv.org/abs/2002.12478)
- [Iwana & Uchida, An empirical survey of data augmentation for time series classification with neural networks (PLOS ONE, 2021)](https://doi.org/10.1371/journal.pone.0254841)
- [Cubuk et al., RandAugment: Practical automated data augmentation with a reduced search space (CVPRW 2020, arXiv 1909.13719)](https://arxiv.org/abs/1909.13719)
- [Zhang et al., mixup: Beyond Empirical Risk Minimization (ICLR 2018, arXiv 1710.09412)](https://arxiv.org/abs/1710.09412)

