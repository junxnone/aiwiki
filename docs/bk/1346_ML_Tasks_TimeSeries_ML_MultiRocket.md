-----

| Title     | ML Tasks TimeSeries ML MultiRocket                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:45:14Z`                                 |
| Updated @ | `2026-12-04T03:45:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1346) |

-----

# MultiRocket 多池化算子

**MultiRocket**（Tan, Dempster, Bergmeir, Webb, 2022）是 ROCKET
家族里精度最高的"快速方法"。它在
[MiniRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)
的基础上做了两件事：①对序列的**一阶差分**也做卷积；②除了
PPV，再增加**三种新的池化算子**，从每个卷积输出里提取更多信息。代价是特征数增加（约 5
万维）与速度略有下降，但仍然比 HIVE-COTE 之类快几个数量级，精度逼近
[HIVE-COTE 2](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md)。

## 回顾：MiniRocket 只用 PPV

对卷积输出 $\\mathbf z=\\mathbf x\*\\mathbf w-b$（$\\mathbf w$ 为核，$b$ 为偏置）：

$$ \\text{PPV}(\\mathbf z)=\\frac1n\\sum\_{i=1}^{n}\\mathbb 1\[z\_i\>0\]
$$

其中 $n$ 为输出长度；PPV 是正值占比，反映"某模式出现的**比例**"。它丢弃了"模式有多强""出现在哪里""连续出现多久"的信息。

## 新增的三个池化算子

设 $\\mathcal P={i:\\ z\_i\>0}$ 为正值位置集合，$\\lvert\\mathcal P\\rvert$ 为其大小。

| 算子                                           | 公式                                                                   | 含义                  |
| -------------------------------------------- | -------------------------------------------------------------------- | ------------------- |
| **PPV**                                      | $\\dfrac{\\lvert\\mathcal P\\rvert}{n}$                              | 模式出现的**比例**         |
| **MPV**（Mean of Positive Values）             | $\\dfrac{1}{\\lvert\\mathcal P\\rvert}\\sum\_{i\\in\\mathcal P}z\_i$ | 响应的**强度**（正部的平均幅度）  |
| **MIPV**（Mean of Indices of Positive Values） | $\\dfrac{1}{\\lvert\\mathcal P\\rvert}\\sum\_{i\\in\\mathcal P}i$    | 模式出现的**平均位置**（时间位置） |
| **LSPV**（Longest Stretch of Positive Values） | $\\max\\ \\text{连续正值段的长度}$                                           | 模式**连续持续**的最长时间     |

表后说明：四个算子分别回答"出现多少、多强、在哪里、持续多久"，互补地描述同一个卷积响应。MPV 与 PPV
区分"很多弱响应"与"少量强响应"；MIPV 带来位置信息（ROCKET 家族的
PPV/最大值是位置无关的）；LSPV 对"持续的状态"（如持续的高原段）敏感。若 $\\lvert\\mathcal
P\\rvert=0$，这些特征取默认值（如 0 或 -1）。

## 对一阶差分的卷积

MultiRocket 在**原序列**与其**一阶差分** $\\Delta x\_t=x\_t-x\_{t-1}$ 上分别做
MiniRocket 式卷积：

| 表示   | 突出的信息                      |
| ---- | -------------------------- |
| 原序列  | 水平与形状                      |
| 一阶差分 | **变化率**（斜率、转折），去除缓慢趋势与水平差异 |

两种表示的特征拼接，使模型对"形状相同但水平不同"的样本更稳，也更能捕捉快速变化的模式。

## 特征数量与分类器

``` mermaid
flowchart LR
    X["输入序列"] --> D["差分序列"]
    X --> K1["固定核 84 乘 膨胀 偏置 分位数 原序列"]
    D --> K2["固定核 同样配置 差分序列"]
    K1 --> P["4 个池化算子 PPV MPV MIPV LSPV"]
    K2 --> P2["PPV 等 部分算子"]
    P --> F["约 5 万维特征"]
    P2 --> F
    F --> R["岭回归 或 逻辑回归"]
```

图中：两种表示各自经固定核卷积与多算子池化，拼接后送线性分类器。结论：MultiRocket
的提升来自**特征多样性**，分类器仍是简单的线性模型。

| 特征  | 说明                                                     |
| --- | ------------------------------------------------------ |
| 核   | 沿用 MiniRocket 的 84 个固定核（长度 9，权重为 $-1$ 与 2）与指数膨胀        |
| 偏置  | 由训练样本卷积输出的分位数决定，保证数据驱动                                 |
| 特征数 | 约 4 个池化算子 × 核数 × 偏置数 × 2 种表示 ≈ 5 万（常设置为 $\\sim$50,000） |
| 分类器 | 岭回归分类器（`RidgeClassifierCV`）或逻辑回归                       |

## 性能与代价

| 对比               | MiniRocket | MultiRocket                  | HIVE-COTE 2 |
| ---------------- | ---------- | ---------------------------- | ----------- |
| 精度（UCR 128 个数据集） | 强          | **更高**，接近 HC2                | 最高          |
| 特征数              | 约 1 万      | 约 5 万                        | —           |
| 训练时间             | 最快         | 约为 MiniRocket 的数倍            | 很慢          |
| 内存               | 小          | 较大（特征矩阵）                     | 大           |
| 多变量              | 支持         | 支持（MultiRocket-Multivariate） | 支持          |

表后说明：数值趋势依据 MultiRocket 论文的结论整理，具体绝对数字随数据集与硬件而异。

## 适用建议

1.  **默认流程**：MiniRocket 作基线；若精度要再提高且可接受特征更大，改用 MultiRocket；
2.  序列**位置有信息**（如特定阶段才出现某模式）、或**水平差异大**（差分有帮助）时，MultiRocket 的提升更明显；
3.  特征很多、样本少时，**线性分类器的正则强度**用交叉验证选择，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
4.  想要极致精度与多样性，可与其他家族集成（Hydra + MultiRocket 即典型组合）；
5.  评估使用重复交叉验证与统计检验，见 [UCR 与 UEA
    分类档案](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)、[基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)；
6.  回归与预测任务也可使用其特征加线性模型，作为快速基线，见
    [滑窗与多步预测四种策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)。

## 局限

  - 特征不可解释（相比区间与字典方法），见 [区间方法 CIF 与
    DrCIF](1344_ML_Tasks_TimeSeries_ML_IntervalClassifiers.md)、[字典方法 TDE
    与 WEASEL](1345_ML_Tasks_TimeSeries_ML_DictionaryClassifiers.md)；
  - 特征数量大导致内存与推理开销上升，对边缘设备不友好；
  - 对不等长序列需要补齐或截断；
  - 与深度方法（InceptionTime）在大数据集上的比较结论依数据而异。

## Reference

  - [Tan, Dempster, Bergmeir, Webb, MultiRocket: Multiple pooling
    operators and transformations for fast and effective time series
    classification (DMKD, 2022,
    arXiv 2102.00457)](https://arxiv.org/abs/2102.00457)
  - [Dempster, Schmidt, Webb, MiniRocket (KDD 2021,
    arXiv 2012.08791)](https://arxiv.org/abs/2012.08791)
  - [Dempster, Petitjean, Webb, ROCKET (DMKD, 2020,
    arXiv 1910.13051)](https://arxiv.org/abs/1910.13051)
  - [Dempster, Schmidt, Webb, Hydra: Competing convolutional kernels for
    fast and accurate time series classification (DMKD, 2023,
    arXiv 2203.13652)](https://arxiv.org/abs/2203.13652)
