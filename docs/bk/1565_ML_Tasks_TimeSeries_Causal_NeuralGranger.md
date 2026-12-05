-----

| Title     | ML Tasks TimeSeries Causal NeuralGranger               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:15:16Z`                                 |
| Updated @ | `2026-12-05T05:15:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1565) |

-----

# 神经格兰杰

线性格兰杰因果无法捕捉**非线性**依赖。**神经格兰杰因果**用神经网络建模每个目标变量对所有变量历史的依赖，并用**稀疏正则**让"无关变量的输入权重变为零"，从**权重结构**读出格兰杰因果图。代表方法有
**cMLP / cLSTM（Tank 等）**、**eSRU**、基于 Transformer 的变体。

## 核心思想

对目标序列 $i$，用神经网络 $g\_i$ 由所有变量的历史预测其下一时刻：

$$
x\_{t,i}=g\_i\\bigl(x\_{\<t,1},\\dots,x\_{\<t,d}\\bigr)+e\_{t,i},\\qquad
\\min\_{\\theta}\\
\\sum\_{t}\\bigl(x\_{t,i}-g\_i(\\cdot)\\bigr)^2+\\lambda\\sum\_{j=1}^{d}\\bigl|W^{(1)}\_{:,j}\\bigr|\_2
$$

其中：

  - $g\_i$：针对目标 $i$ 的网络（MLP 或 LSTM）；$x\_{\<t,j}$：变量 $j$ 的历史窗口
  - $W^{(1)}\_{:,j}$：第一层中**与输入变量 $j$ 相连的所有权重**构成的组；**组 Lasso**（对每组取
    $\\ell\_2$ 范数再求和）能整体把某变量的输入权重压为 0
  - 若组 $j$ 范数为 0，则变量 $j$ **不格兰杰引起** $i$；否则范数大小反映影响强度

## 实现细节

| 设计    | 说明                                                  |
| ----- | --------------------------------------------------- |
| cMLP  | 输入为各变量滞后值，组稀疏作用在第一层；可再对**滞后**做层级稀疏，同时估计滞后阶数         |
| cLSTM | LSTM 处理历史，组稀疏作用在输入到隐层的权重                            |
| 优化    | 近端梯度（proximal gradient）才能得到**精确的零**；普通 SGD 只会得到很小的数 |
| 阈值化   | 对组范数设阈值得到二值图；用 ROC/AUROC 评估（有真图时）                   |

## 局限与实践

1.  **需要较多数据**：每个目标一个网络，参数多、易过拟合；变量数很多时计算昂贵。
2.  **混淆与因果充分性**问题与线性格兰杰相同，见
    [格兰杰因果进阶](1561_ML_Tasks_TimeSeries_Causal_GrangerAdvanced.md)。
3.  **瞬时效应**不可识别；不平稳数据需预处理。
4.  **评估**：Lorenz-96、VAR 合成数据与 DREAM3 等基准有真值图；真实数据只能做**假设生成**，用领域知识核实。
5.  对比 [PCMCI](1562_ML_Tasks_TimeSeries_Causal_PCMCI.md)（半参数、有 $p$ 值）与
    [传递熵](1563_ML_Tasks_TimeSeries_Causal_TransferEntropy.md)（非参数）；Transformer
    的注意力图**不能直接当因果图**，见
    [注意力解释的局限](1571_ML_Tasks_TimeSeries_Causal_AttentionExplanation.md)。

## Reference

  - Tank, Covert, Foti, Shojaie & Fox, *Neural Granger Causality*, IEEE
    TPAMI, 2021
  - Khanna & Tan, *Economy Statistical Recurrent Units For Inferring
    Nonlinear Granger Causality*, ICLR 2020
  - Yuan & Lin, *Model selection and estimation in regression with
    grouped variables*, JRSS B, 2006
