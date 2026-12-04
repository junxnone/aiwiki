-----

| Title     | ML Tasks TimeSeries ML MiniRocket                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:38Z`                                 |
| Updated @ | `2026-12-04T03:51:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1261) |

-----

# MiniRocket 与 MultiRocket

**ROCKET**（Dempster et al.,
2020）用大量**随机卷积核**提取序列特征，再接线性分类器，以接近线性的复杂度达到了与
HIVE-COTE 相当的精度。其后继者 **MiniRocket** 与 **MultiRocket**
通过**确定性**核与更多特征，把速度再提升
**数十倍至百倍**，同时精度不降反升，成为时间序列分类的"默认首选"。ROCKET
原理见 [ROCKET](0627_ML_Tasks_TimeSeries_ML_ROCKET.md)。

> **延伸阅读**：MultiRocket 的四种池化算子与差分表示，见 [MultiRocket
> 多池化算子](1346_ML_Tasks_TimeSeries_ML_MultiRocket.md)。

## 回顾：ROCKET

  - 随机生成约 1 万个卷积核（长度 7/9/11，随机权重、偏置、膨胀、填充）；
  - 每个核对序列做卷积，得到特征图，再提取两个池化特征：**最大值**与 **PPV**（正值比例，proportion of
    positive values）；
  - 得到约 2 万维特征，送入**岭回归分类器**（RidgeClassifierCV）。

PPV 的定义：

$$ \\text{PPV}(\\mathbf z)=\\frac1n\\sum\_{i=1}^{n}\\mathbb 1\[z\_i\>0\]
$$

其中 $\\mathbf z$ 是（已减偏置的）卷积输出，$n$ 为其长度；PPV
表示卷积响应为正的位置所占比例，对"某个模式出现的**多少**"敏感。

## MiniRocket

MiniRocket（Dempster et al., KDD 2021）做出了几个**简化与确定化**：

| 改动           | 说明                                                              |
| ------------ | --------------------------------------------------------------- |
| **只用 PPV**   | 去掉最大值特征，只保留 PPV                                                 |
| **固定核长度 9**  | 权重只取两个值（$-1$ 与 $2$），共 $\\binom{9}{3}=84$ 个固定核（3 个位置取 2，其余 $-1$） |
| 膨胀值固定集合      | 按指数序列选取膨胀，覆盖多尺度                                                 |
| **偏置取自训练数据** | 偏置由训练样本卷积输出的**分位数**确定，而非随机                                      |
| 特征数          | 默认约 1 万                                                         |
| 速度           | 比 ROCKET 快约 **75 倍**（几乎完全确定性，可高度向量化）                            |

``` mermaid
flowchart LR
    X["输入序列"] --> K["84 个固定核 乘 多个膨胀 乘 偏置分位数"]
    K --> C["卷积后求 PPV"]
    C --> F["约 1 万维特征"]
    F --> R["岭回归 或 逻辑回归"]
    R --> Y["类别 或 回归值"]
```

图中：序列经确定性核卷积，只保留 PPV，再送线性分类器。结论：把"随机"换成"确定+数据驱动偏置"，既**快**又**稳**（几乎无随机性）。

## MultiRocket

MultiRocket（Tan et al., 2022）在 MiniRocket 基础上**扩充特征**，提高精度：

| 改动         | 说明                                                          |
| ---------- | ----------------------------------------------------------- |
| **多种池化特征** | 除 PPV 外，增加 **MPV**（正值均值）、**MIPV**（正值平均索引）、**LSPV**（最长连续正值段） |
| **一阶差分表示** | 同时对序列及其一阶差分做卷积，捕捉变化                                         |
| 特征数        | 约 5 万（更多特征，更高精度）                                            |
| 速度         | 比 ROCKET 略慢于 MiniRocket，但**仍快**，精度更高                        |

| 方法              | 核     | 池化                      | 特征数 | 速度     | 精度                                                                 |
| --------------- | ----- | ----------------------- | --- | ------ | ------------------------------------------------------------------ |
| ROCKET          | 随机    | max + PPV               | 2 万 | 快      | 强                                                                  |
| **MiniRocket**  | 固定 84 | PPV                     | 1 万 | **最快** | 与 ROCKET 相当或更好                                                     |
| **MultiRocket** | 固定    | PPV + MPV + MIPV + LSPV | 5 万 | 快      | **更高**                                                             |
| HIVE-COTE 2     | 多组件集成 | —                       | —   | 慢      | 最高，见 [HIVE-COTE 与区间 字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md) |

## 用于多变量与回归

  - **多变量**：每个核随机选若干通道（MiniRocket 多变量版选择通道子集），核在这些通道上卷积后相加；
  - **回归**：把分类器换成岭回归，直接预测数值（如剩余寿命），见
    [设备预测性维护与健康管理](1202_ML_Tasks_TimeSeries_Scenario_Maintenance.md)；
  - **预测**：把滑窗送入 ROCKET 特征 + 线性模型，作为全局预测的快速基线，见
    [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)；
  - **与深度学习**：ROCKET 家族的卷积核可视为"不训练的 CNN"，作为深度模型的强对手。

## 代码

``` python
import numpy as np
from sklearn.linear_model import RidgeClassifierCV
from sklearn.pipeline import make_pipeline
from sktime.transformations.panel.rocket import MiniRocket, MultiRocketMultivariate
from sktime.datasets import load_unit_test

Xtr, ytr = load_unit_test(split="train", return_X_y=True)
Xte, yte = load_unit_test(split="test", return_X_y=True)

clf = make_pipeline(MiniRocket(num_kernels=10_000, random_state=0),
                    RidgeClassifierCV(alphas=np.logspace(-3, 3, 10)))
clf.fit(Xtr, ytr)
print("acc:", clf.score(Xte, yte))

# 或直接用 sktime 的分类器封装
# from sktime.classification.kernel_based import RocketClassifier
# RocketClassifier(rocket_transform="multirocket", num_kernels=6250).fit(Xtr, ytr)
```

## 实务建议

1.  **时序分类先试 MiniRocket**：秒级训练，几乎无需调参；
2.  需要最高精度时用 **MultiRocket** 或集成（如 Hydra + MultiRocket）；
3.  数据**不要强行归一化到不一致的尺度**，ROCKET 对尺度不敏感，但逐序列 z-score 常有帮助；
4.  不等长序列：补齐/截断，或使用支持变长的实现；
5.  特征维度大、样本少时线性分类器的正则化（`alphas`）要用交叉验证选择；
6.  与可解释方法（Shapelet）对比，ROCKET 精度高但可解释性差，见 [Matrix Profile 与
    Shapelet](1264_ML_Tasks_TimeSeries_ML_MatrixProfile.md)；
7.  与 1NN-DTW 对比：精度更高且**推理快得多**，见 [kNN 与 动态时间规整
    DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)；
8.  基准与数据集的使用见 [UCR UEA 时序数据集](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)。

## Reference

  - [Dempster, Petitjean, Webb, ROCKET: exceptionally fast and accurate
    time series classification using random convolutional kernels
    (DMKD, 2020, arXiv 1910.13051)](https://arxiv.org/abs/1910.13051)
  - [Dempster, Schmidt, Webb, MiniRocket: A Very Fast (Almost)
    Deterministic Transform for Time Series Classification (KDD 2021,
    arXiv 2012.08791)](https://arxiv.org/abs/2012.08791)
  - [Tan, Dempster, Bergmeir, Webb, MultiRocket: Multiple pooling
    operators and transformations for fast and effective time series
    classification (DMKD, 2022,
    arXiv 2102.00457)](https://arxiv.org/abs/2102.00457)
  - [sktime Rocket 模块](https://www.sktime.net/)
