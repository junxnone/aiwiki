-----

| Title     | ML Tasks TimeSeries Generative SyntheticData           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:00:26Z`                                 |
| Updated @ | `2026-12-03T04:00:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1292) |

-----

# 合成数据与数据增强

时序数据常常**不够用**：新设备/新品没有历史、罕见故障样本极少、隐私受限不能共享、标注昂贵。**数据增强**（对现有样本做变换）与**合成数据**（用模型/仿真生成新样本）是应对数据稀缺的两类方法。图像里增强几乎"免费"，时间序列里却要**小心不破坏时间结构与语义**。生成模型见
[TimeVAE 与
TimeGAN](1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN.md)、[扩散模型
TSDiff 与
DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md)，小数据场景见
[小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)。

## 方法谱系

``` mermaid
flowchart TD
    A["数据稀缺"] --> B["数据增强 基于现有样本变换"]
    A --> C["合成数据 生成新样本"]
    B --> B1["时域 抖动 缩放 裁剪 时间扭曲"]
    B --> B2["频域 幅度相位扰动"]
    B --> B3["分解 重组 STL 自助法"]
    B --> B4["混合 mixup cutmix"]
    C --> C1["统计模型 模拟 ARIMA GARCH"]
    C --> C2["深度生成 GAN VAE 扩散"]
    C --> C3["物理与仿真 数字孪生"]
    C --> C4["基础模型生成"]
```

图中：左侧是对已有数据的变换，右侧是从模型或仿真产生新数据。结论：**增强保持样本接近真实流形，合成可以扩展分布但需要严格评估保真度。**

## 时域增强

| 增强                       | 做法                                                               | 适用与风险                                                           |
| ------------------------ | ---------------------------------------------------------------- | --------------------------------------------------------------- |
| **抖动（jitter）**           | 加高斯噪声 $x'=x+\\epsilon,\\ \\epsilon\\sim\\mathcal N(0,\\sigma^2)$ | 噪声小于信号；对异常检测慎用（可能掩盖异常）                                          |
| **缩放（scaling）**          | 乘以随机因子 $x'=a,x$                                                  | 与归一化冲突时无效，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) |
| **幅度扭曲（magnitude warp）** | 乘一条平滑随机曲线                                                        | 保持形状总体                                                          |
| **时间扭曲（time warp）**      | 平滑改变时间轴速度                                                        | 会破坏**周期相位**，对强周期序列危险                                            |
| **窗口裁剪/切片**              | 随机起点与长度                                                          | 对分类有用，对预测要保持长度                                                  |
| **排列（permutation）**      | 打乱段顺序                                                            | 破坏时间依赖，只适合事件顺序无关的分类                                             |
| **旋转/通道置换**              | 多通道旋转、翻转                                                         | 加速度计等                                                           |
| **mixup**                | $x'=\\lambda x\_i+(1-\\lambda)x\_j$                              | 预测任务需谨慎；分类常用                                                    |
| **翻转/反转**                | 时间反转                                                             | 仅在时间反演对称时成立                                                     |

## 频域与分解增强

| 增强              | 做法                                                                                                                                  |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **频域扰动**        | FFT 后增减频率成分、调整幅度/相位，再逆变换，见 [TF-C 时频一致性对比](1287_ML_Tasks_TimeSeries_Generative_TFC.md)                                               |
| **STL + 残差自助法** | 用 STL 分解为趋势、季节、残差，对残差做\*\*块自助（moving block bootstrap）\*\*重采样后再合成；保持趋势与季节，产生合理的变体，见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md) |
| **分解重组**        | 不同序列的趋势与季节成分重组                                                                                                                      |
| **统计模型模拟**      | 拟合 ARIMA/ETS 后，从模型模拟样本路径，见 [ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)                                                     |

STL + 自助法的一个关键点：对残差用**块自助**而非独立重采样，以保留残差的短期自相关：

$$ x^{*}\_t=T\_t+S\_t+r^{*}\_t,\\qquad
r^{\*}=\\text{MovingBlockBootstrap}(r) $$

其中 $T\_t,S\_t$ 为 STL 的趋势与季节分量，$r^{\*}$
为重采样的残差序列；新序列保持原序列的趋势与季节结构，只改变噪声实现。该方法被用于
**bagged ETS**（Bergmeir et al., 2016）并显著提升了 ETS 预测的稳健性。

## 合成数据

| 来源                   | 说明                                   | 优缺点                                                           |
| -------------------- | ------------------------------------ | ------------------------------------------------------------- |
| **统计模拟**             | 由拟合的参数模型采样                           | 简单、可控；分布受模型假设限制                                               |
| **深度生成**（GAN/VAE/扩散） | 学习真实分布后采样                            | 灵活，需评估保真度与隐私                                                  |
| **物理/仿真**            | 机理模型、数字孪生（设备退化、电网仿真）                 | 可生成**罕见故障**；与现实有"仿真-现实差距（sim-to-real gap）"                    |
| **基础模型生成**           | 用预训练模型生成或补全                          | 新兴；适合冷启动，见 [基础模型预测方法](0608_ML_Tasks_TimeSeries_Foundation.md) |
| **先验合成预训练**          | 用高斯过程核、ARIMA、趋势季节程序**随机生成海量合成序列**预训练 | Chronos、ForecastPFN、TimesFM 的重要数据来源（**KernelSynth**）          |

**KernelSynth**（Chronos）：从核库中随机采样并**组合**（加/乘）高斯过程核（线性、周期、RBF、Matern
等），再从该 GP 采样序列，得到多样的合成训练集，使基础模型有更好的**零样本泛化**，见
[Chronos](0660_ML_Tasks_TimeSeries_Foundation_Chronos.md)。

## 评估合成/增强数据是否有效

| 评估       | 方法                                                                                                 |
| -------- | -------------------------------------------------------------------------------------------------- |
| **下游效用** | TSTR / 增强后在**真实验证集**上的指标（以真实时间切分的测试集为准），见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md) |
| **分布保真** | 边缘分布、自相关、功率谱、跨变量相关的对比                                                                              |
| **判别得分** | 训练分类器区分真假                                                                                          |
| **多样性**  | 样本间距离分布                                                                                            |
| **隐私**   | 最近邻距离、成员推断                                                                                         |
| **消融**   | 逐个增强方式开关对比，见 [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)                             |

重要原则：**增强/合成只用于训练集**；验证与测试用**真实**数据；合成样本不能"泄漏"到评估集，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 代码

``` python
import numpy as np
from statsmodels.tsa.seasonal import STL

def jitter(x, sigma=0.03):
    return x + np.random.normal(0, sigma * x.std(), x.shape)

def scaling(x, sigma=0.1):
    return x * np.random.normal(1.0, sigma)

def stl_bootstrap(y, period, n=10, block=None, seed=0):
    rng = np.random.default_rng(seed)
    res = STL(y, period=period, robust=True).fit()
    r, L = res.resid, len(y)
    block = block or 2 * period
    out = []
    for _ in range(n):
        nb = int(np.ceil(L / block)) + 1
        starts = rng.integers(0, L - block, nb)
        rs = np.concatenate([r[s:s + block] for s in starts])[:L]    # 移动块自助
        out.append(res.trend + res.seasonal + rs)
    return np.array(out)

# 先验合成（KernelSynth 思想，使用 sklearn 的核）
from sklearn.gaussian_process.kernels import ExpSineSquared, RBF, RationalQuadratic
t = np.arange(256)[:, None]
kernel = ExpSineSquared(length_scale=1, periodicity=24) * RBF(50) + RationalQuadratic()
K = kernel(t) + 1e-6 * np.eye(256)
sample = np.random.multivariate_normal(np.zeros(256), K)
```

## 实务建议

1.  先用**简单增强**（抖动、缩放、窗口切片）；预测任务优先 **STL 自助法**；
2.  分类任务可用 mixup、时间扭曲；异常检测任务避免破坏异常；
3.  极度稀缺时：先预训练/零样本基础模型，再少量微调，见 [微调 全参数 LoRA
    线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)；
4.  合成数据必须评估保真与效用，隐私场景要评估泄漏；
5.  增强强度作为超参数，随验证集调整，见 [超参数搜索与
    Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)。

## Reference

  - [Wen et al., Time Series Data Augmentation for Deep Learning: A
    Survey (IJCAI 2021,
    arXiv 2002.12478)](https://arxiv.org/abs/2002.12478)
  - [Bergmeir, Hyndman, Benítez, Bagging exponential smoothing methods
    using STL decomposition and Box-Cox transformation
    (IJF, 2016)](https://doi.org/10.1016/j.ijforecast.2015.07.002)
  - [Ansari et al., Chronos: Learning the Language of Time Series (2024,
    arXiv 2403.07815)](https://arxiv.org/abs/2403.07815)
  - [Um et al., Data augmentation of wearable sensor data for
    Parkinson's disease monitoring using convolutional neural networks
    (ICMI 2017, arXiv 1706.00527)](https://arxiv.org/abs/1706.00527)
