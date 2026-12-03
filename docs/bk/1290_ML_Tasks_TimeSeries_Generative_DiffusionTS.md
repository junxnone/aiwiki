-----

| Title     | ML Tasks TimeSeries Generative DiffusionTS             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:00:15Z`                                 |
| Updated @ | `2026-12-03T04:00:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1290) |

-----

# 扩散模型 TSDiff 与 DiffusionTS

**扩散模型**在图像生成中取得了压倒性优势，近年也被系统引入时间序列：**概率预测**（TimeGrad、CSDI）、**缺失值插补**（CSDI）、**无条件生成**与**合成数据**（Diffusion-TS）、以及把预测当作**条件生成**的统一框架（**TSDiff**）。扩散模型的优势是**样本质量高、分布覆盖好、训练稳定**；代价是**推理需多步去噪，较慢**。与
GAN/VAE 的对比见 [TimeVAE 与
TimeGAN](1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN.md)，早期工作见
[TimeGrad](0645_ML_Tasks_TimeSeries_Generative_TimeGrad.md)、[CSDI](0647_ML_Tasks_TimeSeries_Generative_CSDI.md)。

## 扩散模型原理

**前向过程**：逐步向数据 $x\_0$ 加高斯噪声，$T$ 步后接近纯噪声：

$$ q(x\_t\\mid x\_{t-1})=\\mathcal
N\\bigl(\\sqrt{1-\\beta\_t},x\_{t-1},\\ \\beta\_t I\\bigr),\\qquad
x\_t=\\sqrt{\\bar\\alpha\_t},x\_0+\\sqrt{1-\\bar\\alpha\_t},\\epsilon,\\
\\ \\epsilon\\sim\\mathcal N(0,I) $$

其中：

  - $\\beta\_t$：第 $t$
    步的噪声强度（噪声调度）；$\\alpha\_t=1-\\beta\_t$，$\\bar\\alpha\_t=\\prod\_{s\\le
    t}\\alpha\_s$；
  - 第二个式子是**闭式**：可直接由 $x\_0$ 一步得到任意 $t$ 的加噪样本；
  - $\\epsilon$：标准高斯噪声。

**反向过程**：训练神经网络 $\\epsilon\_\\theta(x\_t,t)$ 预测噪声，**去噪损失**：

$$ \\mathcal L=\\mathbb
E\_{x\_0,\\epsilon,t}\\Bigl\[\\lVert\\epsilon-\\epsilon\_\\theta(x\_t,t)\\rVert^2\\Bigr\]
$$

其中 $\\epsilon\_\\theta$ 的输入是加噪样本 $x\_t$ 与步数 $t$；训练好后，从
$x\_T\\sim\\mathcal N(0,I)$ 出发逐步去噪得到 $x\_0$。

``` mermaid
flowchart LR
    X0["数据 x0"] -->|"逐步加噪"| XT["纯噪声 xT"]
    XT -->|"逐步去噪 噪声预测网络"| X0H["生成样本"]
    C["条件 历史 协变量 掩码"] -.-> XT
```

图中：上面是固定的加噪过程，下面是学习的去噪过程，可注入条件。结论：**条件生成**使扩散模型自然用于预测与插补。

## 时序扩散模型家族

| 模型                                 | 任务                   | 要点                                                                   |
| ---------------------------------- | -------------------- | -------------------------------------------------------------------- |
| **TimeGrad**（2021）                 | 多变量概率预测              | **自回归**：每个时间步的分布用条件扩散建模（RNN 状态作条件），样本路径逐步生成                          |
| **CSDI**（2021）                     | 概率**插补** + 预测        | 条件分数扩散；用 **2D 注意力**（时间 + 特征）；把观测值作为条件，缺失处生成                          |
| **SSSD**（2022）                     | 插补/预测                | 用 **S4**（SSM）作去噪网络，处理长序列，见 [S4](0642_ML_Tasks_TimeSeries_Deep_S4.md) |
| **TSDiff**（Kollovieh 2023）         | 无条件生成 + **预测/插补/细化** | **自引导（self-guidance）**：无条件训练，推理时用观测约束                                |
| **Diffusion-TS**（Yuan & Qiao 2024） | **合成数据生成**           | 趋势-季节分解的 Transformer 去噪器 + 傅里叶损失，可解释                                 |
| **TimeDiff**（2023）                 | 预测                   | 未来混合（future mixup）+ 自回归初始化，非自回归条件扩散                                  |
| **ScoreGrad**                      | 连续时间扩散（SDE）          | 基于分数的生成                                                              |

### TSDiff：一个无条件模型解决多任务

核心思想：**只训练一个无条件扩散模型**（生成整条序列），在**推理时**通过**自引导**满足观测约束：

$$ \\nabla\_{x\_t}\\log p\\bigl(x\_t\\mid y\_{\\text{obs}}\\bigr)\\
\\approx\\ \\nabla\_{x\_t}\\log p(x\_t)+s,\\nabla\_{x\_t}\\log
p\\bigl(y\_{\\text{obs}}\\mid x\_t\\bigr) $$

其中：

  - $\\nabla\_{x\_t}\\log p(x\_t)$：无条件扩散模型给出的分数；
  - $y\_{\\text{obs}}$：观测到的部分（历史窗口 → 预测；非缺失点 → 插补）；
  - $\\log p(y\_{\\text{obs}}\\mid x\_t)$：用去噪后的 $\\hat x\_0(x\_t)$
    与观测的距离近似（如高斯似然），其梯度把样本**拉向与观测一致**的方向；
  - $s$：引导强度。

结果：同一个无条件模型可用于**预测**（观测=历史）、**插补**（观测=已知点）与**细化**其他预测器的输出，且不必为每个任务重新训练。

### Diffusion-TS：面向合成的结构

  - 去噪网络直接预测**样本** $x\_0$（而非噪声）；
  - 编码器-解码器 Transformer，解码器**显式分解为趋势项（多项式）与季节项（傅里叶基）**，结果可解释；
  - 附加**傅里叶损失**，保证频谱保真；
  - 可通过**梯度引导**做条件生成（预测、插补）而无需重训。

## 优缺点

| 优点                 | 缺点                                                                          |
| ------------------ | --------------------------------------------------------------------------- |
| **分布质量高**，覆盖多模态    | **推理慢**（数十\~上千步去噪），需 DDIM 等加速                                               |
| 训练稳定（对比 GAN）       | 自回归扩散（TimeGrad）逐步采样更慢                                                       |
| 天然**概率**输出，可采样多条路径 | 点预测精度常**不如**强点预测模型（对 MSE/MAE）                                               |
| 条件化灵活（预测/插补/生成）    | 需要大量采样来估计分位数                                                                |
| 适合插补与合成            | 评估需 CRPS 等分布指标，见 [概率预测评估 CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md) |

在概率预测上，扩散模型常在 CRPS 上优于 DeepAR 等；但是**在许多基准上线性/patch 模型 + 分位数输出已非常有竞争力**，见
[分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

## 评估

1.  **预测**：CRPS、分位数损失、点预测的 MAE/RMSE（取样本中位数/均值），见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；
2.  **插补**：被遮蔽点上的 MAE/RMSE、CRPS；
3.  **生成**：判别得分、TSTR、边缘/自相关/谱的对比，见 [TimeVAE 与
    TimeGAN](1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN.md)；
4.  采样数、去噪步数需固定并报告；
5.  与更便宜的基线（ETS、分位数 GBDT）比较是否值得，见 [分位数回归与
    NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)。

## 代码（DDPM 训练核心）

``` python
import torch, torch.nn as nn

T = 100
betas = torch.linspace(1e-4, 0.02, T)
alphas = 1 - betas
abar = torch.cumprod(alphas, 0)

def train_step(model, x0, cond=None):
    B = x0.size(0)
    t = torch.randint(0, T, (B,))
    eps = torch.randn_like(x0)
    xt = abar[t].sqrt().view(B, 1, 1) * x0 + (1 - abar[t]).sqrt().view(B, 1, 1) * eps
    return ((eps - model(xt, t, cond)) ** 2).mean()                 # 噪声预测损失

@torch.no_grad()
def sample(model, shape, cond=None):
    x = torch.randn(shape)
    for t in reversed(range(T)):
        eps = model(x, torch.full((shape[0],), t), cond)
        mean = (x - betas[t] / (1 - abar[t]).sqrt() * eps) / alphas[t].sqrt()
        x = mean + (betas[t].sqrt() * torch.randn_like(x) if t > 0 else 0)
    return x                                                         # 多次采样得到样本路径
```

## 实务建议

1.  只要**点预测**别用扩散，简单模型更快更准；需要**多模态分布、插补、合成**时扩散才有优势；
2.  加速：DDIM / 少步采样 / 一致性模型；
3.  **条件生成**优于无条件后再筛选；
4.  在线业务预测需权衡延迟，见
    [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)；
5.  流匹配（Flow Matching）是更快的替代，见
    [流匹配与时间序列](1291_ML_Tasks_TimeSeries_Generative_FlowMatching.md)。

## Reference

  - [Rasul et al., Autoregressive Denoising Diffusion Models for
    Multivariate Probabilistic Time Series Forecasting (TimeGrad,
    ICML 2021, arXiv 2101.12072)](https://arxiv.org/abs/2101.12072)
  - [Tashiro et al., CSDI: Conditional Score-based Diffusion Models for
    Probabilistic Time Series Imputation (NeurIPS 2021,
    arXiv 2107.03502)](https://arxiv.org/abs/2107.03502)
  - [Kollovieh et al., Predict, Refine, Synthesize: Self-Guiding
    Diffusion Models for Probabilistic Time Series Forecasting (TSDiff,
    NeurIPS 2023, arXiv 2307.11494)](https://arxiv.org/abs/2307.11494)
  - [Yuan & Qiao, Diffusion-TS: Interpretable Diffusion for General Time
    Series Generation (ICLR 2024,
    arXiv 2403.01742)](https://arxiv.org/abs/2403.01742)
  - [Ho, Jain, Abbeel, Denoising Diffusion Probabilistic Models
    (NeurIPS 2020, arXiv 2006.11239)](https://arxiv.org/abs/2006.11239)
