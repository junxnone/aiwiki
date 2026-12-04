---
Title | ML Tasks TimeSeries ML EntityEmbedding
-- | --
Created @ | `2026-12-04T10:15:01Z`
Updated @| `2026-12-04T10:15:01Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1426)

---
# 实体嵌入与序列 ID 嵌入

全局模型要同时服务成千上万条序列，必须让模型知道"**这是哪条序列**"。把序列 ID、门店、商品、品类等**类别型实体**用**嵌入（embedding）**——可学习的低维稠密向量——表示，是神经网络预测（DeepAR、TFT、N-HiTS、TiDE 等）的标准做法。嵌入把"相似实体"放近，使**稀疏数据的序列借用相似序列的信息**，也能处理高基数类别。本文说明实体嵌入的原理、维度选择、在时序模型中的位置（静态协变量编码）、**冷启动**与正则化、解释与迁移。目标编码的对照见 [目标编码与类别特征](1425_ML_Tasks_TimeSeries_ML_TargetEncoding.md)。

## 原理

对类别特征（如商品 ID，$V$ 个取值），学习嵌入矩阵 $E\in\mathbb R^{V\times d}$。类别 $c$ 的嵌入是 $E$ 的第 $c$ 行 $\mathbf e_c$：

$$
\mathbf e_c=E^{\top}\mathbf 1_c,\qquad d\ll V
$$

其中 $\mathbf 1_c$ 为类别 $c$ 的独热向量，$d$ 为嵌入维度。嵌入向量与其他输入（滞后值、协变量）拼接后进入网络，通过**反向传播**与预测任务一起学习。**直觉**：销量模式相近的商品，其嵌入相近；因此网络对每个商品的预测，部分来自它与相似商品共享的模式。Guo & Berkhahn（2016）在 Kaggle Rossmann 比赛中展示了实体嵌入对表格数据的价值（见 [Rossmann 与 Favorita 零售](1622_ML_Tasks_TimeSeries_Competition_RossmannFavorita.md)）。

```mermaid
flowchart LR
    I["序列 ID 门店 品类"] --> E["嵌入查表 e 向量"]
    L["滞后值 滚动统计"] --> C["拼接"]
    X["日历 价格 促销"] --> C
    E --> C
    C --> N["神经网络 DeepAR TFT N-HiTS"]
    N --> Y["预测"]
```

图中：实体嵌入与动态输入拼接后送入网络。结论：嵌入是**静态协变量**进入模型的标准通道（见 [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)、[DeepAR](0625_ML_Tasks_TimeSeries_Deep_DeepAR.md)）。

## 维度选择

| 经验规则 | 公式/建议 |
| -- | -- |
| fast.ai 规则 | $d=\min\bigl(50,\ \lceil(V+1)/2\rceil\bigr)$ |
| 平方根/四次方根规则 | $d\approx V^{1/4}\sim\sqrt V$ |
| 实用范围 | 低基数（<10）：1~3；中（几百）：8~32；高（万级）：16~64 |
| 调参 | 作为超参数，用验证集选，见 [超参数搜索与 Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md) |

过大易过拟合（尤其出现次数少的实体），过小表达不足。

## 在时序模型中的使用

| 位置 | 说明 |
| -- | -- |
| **序列 ID 嵌入** | 每条序列一个向量，学习个体效应（水平、季节形状偏好） |
| **层级嵌入** | 商品 + 品类 + 部门多个嵌入相加/拼接，形成层次结构 |
| **日历嵌入** | 星期、月、小时、节假日类型，见 [时间嵌入与日历嵌入](1445_ML_Tasks_TimeSeries_Deep_TimeEmbedding.md) |
| **静态特征编码器** | TFT 的静态协变量编码器、变量选择网络 |
| **条件化** | 嵌入作为条件（如 FiLM/拼接）调制时序编码 |
| **输出缩放** | 用嵌入预测序列的**尺度**，再还原 |

## 冷启动与未见实体

| 问题 | 做法 |
| -- | -- |
| **新实体没有嵌入** | 用**类别/属性**（品类、品牌、价格带）的嵌入平均，或学习一个"未知"嵌入（训练时随机丢弃实体 ID：**实体 dropout**） |
| **归纳式嵌入** | 嵌入由**属性特征**的网络生成而非查表（$\mathbf e=g(\text{attrs})$），能处理新实体 |
| 少量历史的实体 | 嵌入向总体收缩（正则化、层次先验） |
| **零样本** | 基础模型无需 ID，直接用上下文，见 [零样本评估与基准 GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md) |

## 正则化与训练

1. **L2 正则/权重衰减**作用于嵌入；
2. **dropout** 在嵌入输出上；
3. **实体 dropout**（随机把 ID 替换为未知）提高冷启动鲁棒；
4. 稀有实体**共享/分桶**（低频合并为"其他"）；
5. **学习率**：嵌入更新稀疏，常用较大学习率或稀疏优化器；
6. 初始化：小的正态；
7. 嵌入共享：相近语义的类别共享矩阵。

## 解释与再利用

| 用途 | 做法 |
| -- | -- |
| **可视化** | 对嵌入做 PCA/t-SNE/UMAP，看实体聚类（如周末型门店 vs 工作日型） |
| **聚类/分组建模** | 在嵌入空间聚类，每类训练局部模型，见 [聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md) |
| **相似实体检索** | 最近邻找"相似商品"，用于冷启动借用 |
| **迁移** | 把训练好的嵌入作为**特征**喂给 GBDT |
| 诊断 | 嵌入范数小/异常的实体可能数据稀疏 |

把嵌入给 GBDT：训练神经网络得到实体嵌入，再作为连续特征输入 LightGBM，常能提升（Rossmann 等案例）。

## 与目标编码、GBDT 原生类别的比较

| 方法 | 泄漏风险 | 冷启动 | 表达力 | 依赖 |
| -- | -- | -- | -- | -- |
| **嵌入** | 低（随网络训练，用验证集早停） | 需设计 | 高，可学相似性 | 神经网络 |
| 目标编码 | **高**，需时序处理，见 [目标编码与类别特征](1425_ML_Tasks_TimeSeries_ML_TargetEncoding.md) | 回退全局均值 | 单一统计量 | 任意模型 |
| GBDT 原生类别 | 低 | 未见类别按默认处理 | 中 | LightGBM/CatBoost |
| 独热 | 无 | 全 0 | 低（高基数不可用） | 任意 |

## 注意事项

1. 嵌入在**训练集有出现**的实体上才学得好；
2. 评估时要单列**新实体**的性能；
3. 对非平稳实体，嵌入是**静态**的，不能表达随时间的变化；需要时变信息（滚动统计）；
4. 嵌入维度、实体 dropout 都应通过时序验证选择，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
5. 全局模型里的 ID 嵌入可能让模型"记住"个体而弱化泛化，监控**新序列**的泛化。

## Reference

- [Guo & Berkhahn, Entity Embeddings of Categorical Variables (2016, arXiv 1604.06737)](https://arxiv.org/abs/1604.06737)
- [Salinas et al., DeepAR (IJF, 2020, arXiv 1704.04110)](https://arxiv.org/abs/1704.04110)
- [Lim et al., Temporal Fusion Transformers (IJF, 2021, arXiv 1912.09363)](https://arxiv.org/abs/1912.09363)
- [Howard & Gugger, Deep Learning for Coders with fastai and PyTorch (O'Reilly, 2020)](https://www.oreilly.com/library/view/deep-learning-for/9781492045519/)

