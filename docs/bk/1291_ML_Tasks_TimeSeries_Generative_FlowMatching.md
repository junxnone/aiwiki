-----

| Title     | ML Tasks TimeSeries Generative FlowMatching            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:00:20Z`                                 |
| Updated @ | `2026-12-03T04:00:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1291) |

-----

# 流匹配与时间序列

扩散模型生成质量高但**推理慢**（几十到上千步去噪）。**流匹配（Flow Matching）**（Lipman et al., ICLR
2023）提供一种更简单的训练范式：学习一个**速度场**，把简单分布（高斯噪声）沿**连续路径**搬运到数据分布；推理时只需对 **ODE**
数值积分，**步数少、训练稳定**。它已在图像/音频（Stable Diffusion
3、Voicebox）中成为主流，也开始用于时间序列的**概率预测、插补与生成**。扩散的基础见
[扩散模型 TSDiff 与
DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md)。

## 核心思想：学习速度场

定义一条从噪声 $x\_0\\sim p\_0=\\mathcal N(0,I)$ 到数据 $x\_1\\sim
p\_{\\text{data}}$ 的连续概率路径 $p\_t$。流匹配训练网络 $v\_\\theta(x,t)$
拟合**目标速度场**。最简单的**条件流匹配**用**线性插值路径**：

$$ x\_t=(1-t),x\_0+t,x\_1,\\qquad u\_t(x\_t\\mid
x\_0,x\_1)=x\_1-x\_0,\\qquad t\\in\[0,1\] $$

训练损失：

$$ \\mathcal L\_{\\text{CFM}}=\\mathbb
E\_{t,,x\_0,,x\_1}\\Bigl\[\\bigl\\lVert
v\_\\theta(x\_t,t)-(x\_1-x\_0)\\bigr\\rVert^2\\Bigr\] $$

其中：

  - $x\_0$：噪声样本；$x\_1$：真实数据；$t$：均匀采样的时间；
  - $x\_t$：线性插值得到的路径点；$u\_t=x\_1-x\_0$：该路径的**恒定速度**；
  - $v\_\\theta$：神经网络，输入当前点和时间，输出速度；
  - 训练就是**回归一个简单目标**，不需要模拟 SDE，也不需要噪声调度设计。

**生成**：从 $x\_0\\sim\\mathcal N(0,I)$ 出发，解 ODE：

$$ \\frac{\\mathrm d x\_t}{\\mathrm d t}=v\_\\theta(x\_t,t),\\qquad
t:0\\to1 $$

用欧拉法或高阶 ODE 求解器积分若干步（常 10\~50 步）即可得到样本 $x\_1$。

``` mermaid
flowchart LR
    N["噪声 x0 服从 高斯"] -->|"速度场 v 积分 ODE"| D["数据样本 x1"]
    T["训练 回归 x1 减 x0"] -.-> V["网络 v"]
    V --> N
    C["条件 历史 协变量"] -.-> V
```

图中：网络学到的速度场把噪声沿近似直线路径搬到数据；条件可注入速度网络。结论：路径**近似直线**使少步积分就足够精确，所以比扩散采样更快。

## 与扩散模型对比

| 维度    | 扩散（DDPM）            | 流匹配                                |
| ----- | ------------------- | ---------------------------------- |
| 训练目标  | 预测噪声（或分数）           | **回归速度** $x\_1-x\_0$               |
| 路径    | 由方差调度决定的曲线（SDE）     | **可选**：线性/最优传输直线（ODE）              |
| 采样步数  | 数十\~上千（DDIM 可降）     | **常 10\~50**，更少可行                  |
| 噪声调度  | 需要设计与调参             | 基本不需要                              |
| 训练稳定性 | 好                   | 好，实现更简单                            |
| 理论    | 分数匹配                | 连续归一化流（CNF）的**无仿真**训练              |
| 条件生成  | 引导（classifier-free） | 同样适用                               |
| 加速方向  | DDIM、一致性模型          | 整流（rectified flow）：重复拉直路径，**一步生成** |

## 在时间序列中的应用

| 任务        | 做法                                                                                                                         |
| --------- | -------------------------------------------------------------------------------------------------------------------------- |
| **概率预测**  | 以历史窗口与协变量为条件，生成未来路径；多次采样得到分位数。代表工作：**TSFlow**（条件流匹配 + 高斯过程先验）、**FlowTS**、以及把 Flow Matching 用于 **TimesFM/Chronos 风格**模型的概率头 |
| **插补**    | 以观测点为条件，生成缺失段                                                                                                              |
| **合成/生成** | 无条件生成训练分布样本                                                                                                                |
| **异常检测**  | 用生成模型似然/重构误差                                                                                                               |
| **基础模型**  | 部分基础模型使用流匹配/扩散作为概率输出头，见 [基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md)                                                 |

**TSFlow**
的一个关键设计：把起点分布从标准高斯换成**以高斯过程（GP）为先验**的分布，使**起点样本自带时间相关性**（平滑、周期），降低网络需要学习的传输距离，提高样本质量。

## 优缺点

| 优点                        | 缺点                                                                    |
| ------------------------- | --------------------------------------------------------------------- |
| 训练简单（回归损失）                | 在时序领域的研究和工具**较新**，基准较少                                                |
| 采样快，少步即可                  | 少步采样的误差与步数选择需验证                                                       |
| 路径可设计（OT、GP 先验）           | 条件设计仍需经验                                                              |
| 与扩散共享大量工具与经验              | 长序列、高维多变量的生成仍昂贵                                                       |
| 易与 Transformer/SSM 去噪网络结合 | 评估要用分布指标，见 [概率预测评估 CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md) |

## 代码

``` python
import torch, torch.nn as nn

def cfm_loss(vnet, x1, cond=None):
    B = x1.size(0)
    x0 = torch.randn_like(x1)                              # 噪声
    t = torch.rand(B, 1, 1)
    xt = (1 - t) * x0 + t * x1                             # 线性路径
    target = x1 - x0                                       # 恒定速度
    return ((vnet(xt, t.view(B), cond) - target) ** 2).mean()

@torch.no_grad()
def sample(vnet, shape, cond=None, steps=20):
    x = torch.randn(shape)
    dt = 1.0 / steps
    for i in range(steps):                                 # 欧拉积分
        t = torch.full((shape[0],), i * dt)
        x = x + vnet(x, t, cond) * dt
    return x

# 预测：cond = 历史窗口编码；多次 sample 得到样本路径，再取 10%/50%/90% 分位数
```

## 实务建议

1.  需要**分布预测/插补/合成**且想要比扩散更快的采样时考虑流匹配；
2.  先拿**分位数头**或共形校准的点模型作基线，见
    [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)、[共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
3.  采样步数做**精度-延迟**曲线，见
    [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)；
4.  评估指标 CRPS 与覆盖率，见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；
5.  生成数据的质量检验见 [TimeVAE 与
    TimeGAN](1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN.md)
    中的三类评估。

## Reference

  - [Lipman et al., Flow Matching for Generative Modeling (ICLR 2023,
    arXiv 2210.02747)](https://arxiv.org/abs/2210.02747)
  - [Liu, Gong, Liu, Flow Straight and Fast: Learning to Generate and
    Transfer Data with Rectified Flow (ICLR 2023,
    arXiv 2209.03003)](https://arxiv.org/abs/2209.03003)
  - [Kollovieh et al., Flow Matching with Gaussian Process Priors for
    Probabilistic Time Series Forecasting (TSFlow, ICLR 2025,
    arXiv 2410.03024)](https://arxiv.org/abs/2410.03024)
  - [Esser et al., Scaling Rectified Flow Transformers for
    High-Resolution Image Synthesis (2024,
    arXiv 2403.03206)](https://arxiv.org/abs/2403.03206)
