-----

| Title     | ML Tasks TimeSeries Deep DeepGPKernel                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:17Z`                                 |
| Updated @ | `2026-12-05T04:42:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1439) |

-----

# 深度高斯过程与深度核

高斯过程的表达力受核函数限制。**深度核学习（Deep Kernel
Learning，DKL）**先用神经网络把输入映射到特征空间，再在其上套用
GP 核，把**网络的表示能力**与 **GP 的不确定性**结合；\*\*深度高斯过程（Deep GP）\*\*则把多层 GP
堆叠，实现分层的非平稳建模。两者都是
[GPR](1430_ML_Tasks_TimeSeries_ML_GPR.md) 的深度扩展。

## 深度核学习

$$ k\_{\\text{deep}}(x,x')=k\\bigl(g\_w(x),,g\_w(x')\\bigr) $$

其中：

  - $g\_w$：神经网络（可以是 CNN、LSTM、Transformer 编码器），参数 $w$
  - $k$：基础核（RBF、Matérn 等）
  - 网络参数与核超参数**联合最大化边际似然**训练；用结构化插值（KISS-GP）与诱导点把训练规模扩到大数据集

## 深度 GP

$$ f(x)=f\_L\\bigl(f\_{L-1}(\\cdots f\_1(x)\\cdots)\\bigr),\\qquad
f\_\\ell\\sim\\mathcal{GP} $$

其中：

  - 每一层 $f\_\\ell$ 是一个 GP，复合后不再是高斯过程，可表示**非平稳、非高斯**函数
  - 推断用变分诱导点（Doubly Stochastic VI）完成

## 对比

| 方法      | 表达力     | 不确定性              | 缺点                                                      |
| ------- | ------- | ----------------- | ------------------------------------------------------- |
| 标准 GP   | 受核限制    | 校准好               | $O(n^3)$                                                |
| DKL     | 强（网络特征） | 较好，但可能**过拟合边际似然** | 容易过度自信，需正则化                                             |
| Deep GP | 强，可分层   | 好                 | 训练复杂，调参难                                                |
| 深度集成    | 强       | 靠多模型方差            | 见 [深度集成](1441_ML_Tasks_TimeSeries_Deep_DeepEnsemble.md) |

## 使用建议

先尝试"神经网络 + 概率头"与深度集成；仅当**小样本且需要严格不确定性**时再考虑 DKL；并按 [PIT
与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)
检查校准。

## Reference

  - Wilson et al., *Deep Kernel Learning*, AISTATS 2016
  - Damianou & Lawrence, *Deep Gaussian Processes*, AISTATS 2013
  - Salimbeni & Deisenroth, *Doubly Stochastic Variational Inference for
    Deep Gaussian Processes*, NeurIPS 2017
  - Ober et al., *The promises and pitfalls of deep kernel learning*,
    UAI 2021
