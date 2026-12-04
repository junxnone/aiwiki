---
Title | ML Tasks TimeSeries ML TargetEncoding
-- | --
Created @ | `2026-12-04T10:14:56Z`
Updated @| `2026-12-04T10:14:56Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1425)

---
# 目标编码与类别特征

时序预测里有大量**类别特征**：商品 ID、门店、品类、地区、设备型号、星期几、节假日类型。GBDT 与神经网络需要数值输入。**独热编码**对高基数（数万 SKU）不可行；**标签编码**引入虚假顺序；**目标编码（target encoding）**用该类别下目标的统计量（如平均销量）作为数值特征，能压缩高基数并携带信息，但**极易泄漏**——因为编码用到了目标本身。时序场景还多一层：**时间顺序**必须尊重。本文介绍常用类别编码、目标编码的泄漏机制与防护（平滑、折内计算、扩展均值）、以及时序专用的做法。嵌入式替代见 [实体嵌入与序列 ID 嵌入](1426_ML_Tasks_TimeSeries_ML_EntityEmbedding.md)。

## 类别编码方式

| 方法 | 做法 | 适用 | 问题 |
| -- | -- | -- | -- |
| **独热（One-hot）** | 每个类别一列 | 低基数（<20） | 高基数维度爆炸；树模型效率低 |
| 标签编码 | 类别→整数 | 有序类别；树模型可用 | 无序类别引入虚假顺序（对线性/神经网络有害） |
| **原生类别支持** | LightGBM/CatBoost 直接处理类别列 | GBDT 首选 | 基数极高时可能过拟合 |
| 频数/计数编码 | 类别出现次数 | 简单 | 与目标关系间接 |
| **目标编码** | 类别→目标的统计量 | 高基数 | **泄漏/过拟合风险** |
| **嵌入（embedding）** | 学习的低维向量 | 神经网络 | 需要训练，见 [实体嵌入与序列 ID 嵌入](1426_ML_Tasks_TimeSeries_ML_EntityEmbedding.md) |
| 哈希编码 | 哈希到固定桶 | 超高基数 | 冲突 |
| 分层/层次编码 | 用上层类别（品类）辅助编码 | 稀疏类别 | |

## 目标编码

对类别 $c$，朴素的目标编码是该类别下目标均值：

$$
\text{TE}(c)=\frac{1}{n_c}\sum_{i:\,c_i=c}y_i
$$

其中 $n_c$ 为类别 $c$ 的样本数。**问题 1：泄漏**——训练样本 $i$ 的编码包含了它自己的 $y_i$，模型会"看到答案"；类别样本少时尤其严重（$n_c=1$ 时编码就是目标）。**问题 2：小样本噪声**。

**平滑（收缩）**：向全局均值收缩：

$$
\text{TE}_\lambda(c)=\frac{n_c}{n_c+m}\,\bar y_c+\frac{m}{n_c+m}\,\bar y,\qquad m>0
$$

其中 $\bar y_c$ 为类别均值，$\bar y$ 为全局均值，$m$ 为平滑强度（先验"伪样本数"）。$n_c$ 大时信类别自身，$n_c$ 小时回到全局均值，等价于层次先验下的后验均值，见 [贝叶斯层次模型](1363_ML_Tasks_TimeSeries_Math_BayesHierarchical.md)。

## 防止泄漏的做法

```mermaid
flowchart TD
    A["目标编码"] --> B["K 折 折外编码 用其他折估计"]
    A --> C["留一 加 噪声"]
    A --> D["有序目标统计 CatBoost 只用此前样本"]
    A --> E["时序 扩展均值 滞后统计 只含过去"]
    B --> F["训练 与 验证 一致 防泄漏"]
    C --> F
    D --> F
    E --> F
```

图中：四类防泄漏策略。结论：**时序场景必须选用"只含过去"的编码**，随机 K 折会引入未来信息。

| 策略 | 说明 | 时序适用性 |
| -- | -- | -- |
| **K 折折外编码** | 每个样本的编码由**其他折**的数据估计 | **不适用**（用到了未来） |
| 留一 + 噪声 | 去掉自身，加噪声 | 仍用到未来 |
| **有序目标统计（CatBoost ordered TS）** | 按随机排列，每个样本只用**排在前面**的样本计算 | 近似时序，但排列不是时间 |
| **扩展/滚动均值（时序）** | 对每个样本，只用**时间上早于它**的同类样本：$\text{TE}_t(c)=\frac{\sum_{s<t,c_s=c}y_s}{n_{<t}(c)}$ | **正确做法** |
| 滞后窗口统计 | 类别最近 $w$ 期均值/中位数（先 shift） | 适用，且适应漂移 |
| 训练期固定映射 | 只用训练集估计的映射应用到验证/测试 | 适用，但对漂移不敏感 |

时序目标编码（扩展均值）：

$$
\text{TE}_t(c)=\frac{\sum_{s<t}y_s\,\mathbb 1[c_s=c]+m\,\bar y_{<t}}{\sum_{s<t}\mathbb 1[c_s=c]+m}
$$

其中 $\bar y_{<t}$ 为截至 $t$ 之前的全局均值，$m$ 为平滑；整个计算**只依赖严格早于 $t$ 的数据**。冷启动（新类别，$n_c=0$）自然回退到全局均值。**线上线下一致性**：线上用同样的"截至当前"的累计量，见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)。

## 时序里的类别特征要点

| 项 | 建议 |
| -- | -- |
| **序列 ID** | 全局模型里，ID 作为类别特征使模型学习个体效应；高基数时用 CatBoost 原生支持或嵌入，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md) |
| **静态属性**（品类、区域） | 用原生类别或低维嵌入；高基数分层编码 |
| **日历类别**（星期、月） | 循环特征可用正弦余弦，也可作为类别，见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md) |
| **节假日类型** | 类别 + 距离特征 |
| **新类别** | 回退到上层类别/全局均值；评估时包含"未见类别" |
| **类别漂移**（商品换代） | 滚动统计比全局统计更稳 |
| **目标编码的目标** | 常用对数/比例目标；对计数用均值 |

## 检查与诊断

1. **验证集上单一特征 AUC/重要性异常高**：怀疑泄漏；
2. 训练/验证编码分布不一致；
3. 对"未见类别"样本的性能；
4. 按严格时间切分评估，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
5. 与"原生类别"、"嵌入"对比，目标编码未必更好。

## 实务建议

1. GBDT 先试**原生类别**（LightGBM `categorical_feature`、CatBoost）；
2. 必须用目标编码时，用**扩展均值 + 平滑**，并在回测中**逐折按时间**计算；
3. 对极高基数用**分层**或嵌入；
4. 把类别编码步骤做成管道的一部分，避免线上线下不一致，见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## Reference

- [Micci-Barreca, A Preprocessing Scheme for High-Cardinality Categorical Attributes in Classification and Prediction Problems (SIGKDD Explorations, 2001)](https://doi.org/10.1145/507533.507538)
- [Prokhorenkova et al., CatBoost: unbiased boosting with categorical features (NeurIPS 2018, arXiv 1706.09516)](https://arxiv.org/abs/1706.09516)
- [Pargent et al., Regularized target encoding outperforms traditional methods in supervised machine learning with high cardinality features (Computational Statistics, 2022)](https://doi.org/10.1007/s00180-022-01207-6)
- [Guo & Berkhahn, Entity Embeddings of Categorical Variables (2016, arXiv 1604.06737)](https://arxiv.org/abs/1604.06737)

