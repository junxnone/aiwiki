-----

| Title     | ML Tasks TimeSeries Anomaly DiffusionFlowAnomaly       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:04:25Z`                                 |
| Updated @ | `2026-12-05T05:04:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1529) |

-----

# 扩散与流模型异常检测

**生成式模型**学习"正常数据的分布"，因此可直接用于异常检测：**似然低**或**难以被重构/去噪**的样本是异常。**归一化流**能给出精确似然；**扩散模型**通过**去噪误差**或**条件重构**衡量样本与正常分布的偏离，在一些基准上表现突出，但**推理成本高**。生成模型的基础见
[归一化流](1483_ML_Tasks_TimeSeries_Generative_NormalizingFlow.md)、[DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md)。

## 基于流的检测

用流模型估计 $\\log p(x)$，低似然即异常：

$$ s(x)=-\\log p\_\\theta(x)=-\\log
p\_Z\\bigl(f\_\\theta^{-1}(x)\\bigr)-\\log\\Bigl|\\det\\frac{\\partial
f\_\\theta^{-1}(x)}{\\partial x}\\Bigr| $$

其中：

  - $f\_\\theta$：可逆变换；$p\_Z$：基础分布；$s(x)$：负对数似然，越大越异常
  - 已知问题：高维数据上似然有时会**给分布外样本更高的值**，因此常配合重构、窗口化或使用**似然比**

## 基于扩散的检测

| 方式          | 做法                                                                         |
| ----------- | -------------------------------------------------------------------------- |
| 去噪/重构误差     | 对输入加噪到某一步 $k$，再去噪还原，误差作为得分                                                 |
| 条件扩散        | 以局部上下文为条件重构被掩部分，如 [CSDI](0647_ML_Tasks_TimeSeries_Generative_CSDI.md) 式的插补 |
| 得分函数（score） | 用 $|\\nabla\_x\\log p(x)|$ 或噪声预测误差衡量偏离                                     |

单步加噪—去噪的重构得分：

$$ s(x)=\\mathbb{E}*{\\epsilon}\\Bigl\[\\bigl|x-\\hat
x*\\theta\\bigl(\\sqrt{\\bar\\alpha\_k},x+\\sqrt{1-\\bar\\alpha\_k},\\epsilon,\\
k\\bigr)\\bigr|^2\\Bigr\] $$

其中：

  - $k$：加噪步数（取中等值：太小则恒等映射，太大则丢失信息）；$\\bar\\alpha\_k$：累计噪声调度
  - $\\hat x\_\\theta$：由去噪网络恢复出的 $x$ 估计；期望对噪声 $\\epsilon$ 取平均（实际用少量采样近似）

## 对比与建议

| 方法       | 优点                                                               | 缺点                |
| -------- | ---------------------------------------------------------------- | ----------------- |
| 流        | 精确似然、推理快                                                         | 可逆结构限制，似然悖论       |
| 扩散       | 表达强，对复杂分布好                                                       | **推理慢**（多步去噪），调参多 |
| VAE/自编码器 | 简单快速，见 [重构类](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md) | 对异常泛化强            |

1.  **成本**：扩散检测在线部署代价高，通常用于离线分析或低频场景，见
    [边缘与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)。
2.  必须与强基线（[Isolation Forest](0733_ML_OML_IsolationForest.md)、简单预测残差）在
    [TSB-AD](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md) 上比较，防止"复杂但并不更好"。
3.  评估避免 PA 虚高，见 [点调整的陷阱与
    VUS](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## Reference

  - Xiao et al., *ImDiffusion: Imputed Diffusion Models for Multivariate
    Time Series Anomaly Detection*, PVLDB 2023
  - Wolleb et al., *Diffusion Models for Medical Anomaly Detection*,
    MICCAI 2022
  - Nalisnick et al., *Do Deep Generative Models Know What They Don't
    Know?*, ICLR 2019
