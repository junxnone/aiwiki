-----

| Title     | ML Tasks TimeSeries Anomaly PredictionContrastive      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:07:51Z`                                 |
| Updated @ | `2026-12-03T04:07:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1304) |

-----

# 预测类 与 对比学习类

除重构外，深度时序异常检测还有两个重要范式：**预测类**——训练模型用过去预测未来，**预测误差**即异常分数；**对比学习类**——学习一个对"正常"敏感的表示空间，以**表示的差异**或**自监督任务的难度**来打分。两者与重构类互补。重构类见
[重构类 USAD 与
LSTM-AE](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)，方法总览见
[时间序列异常检测](0609_ML_Tasks_TimeSeries_Anomaly.md)。

## 预测类

核心假设：**正常序列可被预测；异常使预测失败**。用一个预测模型 $f$ 预测下一步（或未来 $H$ 步）：

$$ s\_t=\\bigl\\lVert x\_t-f(x\_{t-m:t-1})\\bigr\\rVert,\\qquad
\\text{异常：}\\ s\_t\>\\theta $$

其中 $f$ 是用正常数据训练的预测器（LSTM、TCN、Transformer、ARIMA），$m$ 为回看长度，$\\theta$ 为阈值。

``` mermaid
flowchart LR
    H["历史 x t-m 到 t-1"] --> F["预测器 f"]
    F --> P["预测 x_hat t"]
    X["实际 x t"] --> R["预测误差 绝对值"]
    P --> R
    R --> G["误差平滑 与 动态阈值"]
    G --> A["异常"]
```

图中：预测器根据历史预测当前，实际与预测的差经平滑与动态阈值后判定异常。结论：预测类**利用时间依赖**（因果），误差分数天然是**在线**可用的。

### 代表方法

| 方法                                         | 要点                                                                                                                                                |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ARIMA / ETS 残差**                         | 经典：对预测残差做控制图/阈值，见 [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)、[控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) |
| **LSTM 预测（Hundman et al., KDD 2018，NASA）** | LSTM 预测遥测数据，**非参数动态阈值**（误差的 EWMA + 阈值搜索）+ 误差**剪枝**，成为经典范式                                                                                         |
| **DeepAR / 概率预测**                          | 以**预测分布**的似然（或 CRPS）为分数：真实值落在低概率区域则异常，见 [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)                                         |
| **GDN（图偏差网络）**                             | 图结构学习传感器间关系 + 预测，按传感器偏差打分，利于定位                                                                                                                    |
| **THOC、Anomaly Transformer 的预测分支**         | 时间层级聚类 / 序列关联                                                                                                                                     |
| **TranAD**                                 | Transformer + 两阶段（粗预测→聚焦评分）+ 对抗，兼具重构与预测，见 [TranAD](0649_ML_Tasks_TimeSeries_Anomaly_TranAD.md)                                                    |
| **基础模型**                                   | 用 Chronos/TimesFM 零样本预测，以预测误差/分布偏离打分，见 [LLM 零样本异常检测](1305_ML_Tasks_TimeSeries_Anomaly_LLMZeroShot.md)                                             |

### 动态阈值（Hundman 等）

误差先做 EWMA 平滑得到 $e^{s}\_t$，再取阈值：

$$ \\theta=\\mu(e^{s})+z,\\sigma(e^{s}),\\qquad
z=\\arg\\max\_{z\\in\\mathcal
Z}\\frac{\\Delta\\mu(e^{s})/\\mu(e^{s})+\\Delta\\sigma(e^{s})/\\sigma(e^{s})}{\\lvert
e\_a\\rvert+\\lvert E\_{\\text{seq}}\\rvert^{2}} $$

其中：

  - $\\mu(e^s),\\sigma(e^s)$：平滑误差的均值与标准差；
  - $z$：从候选集合 $\\mathcal Z$ 中选择，使被剔除异常点后**均值与方差下降比例最大**，同时惩罚异常点数
    $\\lvert e\_a\\rvert$ 与连续异常序列数 $\\lvert E\_{\\text{seq}}\\rvert$；
  - 直觉：阈值应使剔除异常后误差分布明显变"干净"，同时不要报出过多零碎异常。详见 [阈值选择 POT
    与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)。

### 预测类的优缺点

| 优点          | 缺点                             |
| ----------- | ------------------------------ |
| 因果、可在线      | 对窗口**内部**短暂异常、缓慢漂移不敏感          |
| 可复用预测模型与协变量 | 噪声大的序列误差大、阈值难定                 |
| 能产生**概率**分数 | 预测器若很强（甚至把异常"预测对"，如异常是周期性的）会漏检 |
| 有预测区间时易解释   | 需要稳定的正常期训练数据                   |

## 对比学习类

通过**自监督的对比目标**学习表示，使"正常"模式的表示紧凑、异常偏离。

| 方法                      | 思路                                                                                                                                                                                             |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **TS2Vec / 表示 + 距离**    | 用预训练表示做 kNN / 重构，见 [TS2Vec](0646_ML_Tasks_TimeSeries_Generative_TS2Vec.md)、[CoST 与 TNC](1286_ML_Tasks_TimeSeries_Generative_CoSTTNC.md)                                                        |
| **Anomaly Transformer** | **序列关联差异（association discrepancy）**：正常点的注意力集中于**相邻点**（先验关联，高斯核），异常点难与邻近建立关联；分数 = 先验关联与序列关联的 **KL 散度**差异 × 重构误差，见 [Anomaly Transformer](0648_ML_Tasks_TimeSeries_Anomaly_AnomalyTransformer.md) |
| **DCdetector**          | 双注意力对比（patch 内/间），无需负样本、无需重构                                                                                                                                                                   |
| **COCA / CARLA**        | 对比学习 + 增强，异常表示被推离                                                                                                                                                                              |
| **Deep SVDD 类**         | 把正常样本映射到超球内，距中心远者异常：$\\min\\sum\\lVert\\phi(x)-c\\rVert^2$                                                                                                                                     |
| **NeuTraL AD（可学习变换）**   | 对样本施加多种可学习变换，要求变换后的版本在表示空间**彼此可辨且接近原样本**；异常样本无法满足                                                                                                                                              |
| **TS-TCC / TF-C 的表示**   | 预训练表示 + 异常头，见 [TF-C 时频一致性对比](1287_ML_Tasks_TimeSeries_Generative_TFC.md)                                                                                                                       |

### Anomaly Transformer 的关联差异

$$ \\text{AssDis}(P,S;X)=\\frac1L\\sum\_{t}\\bigl\[\\text{KL}(P\_t\\Vert
S\_t)+\\text{KL}(S\_t\\Vert P\_t)\\bigr\],\\qquad
\\text{score}=\\text{Softmax}\\bigl(-\\text{AssDis}\\bigr)\\odot\\lVert
X-\\hat X\\rVert^2 $$

其中：

  - $P\_t$：时刻 $t$ 的**先验关联**（以 $t$
    为中心的可学习高斯核，反映"与邻近点的关联"）；$S\_t$：自注意力得到的**序列关联**；
  - 正常点的 $S\_t$ 与 $P\_t$ 相近（关联差异小），异常点 $S\_t$ 难以与邻近点建立强关联，差异大 → 取负后
    softmax 使"差异小"的权重高，因此对重构误差加权后异常更突出（论文对 AssDis 取负，使用 minimax
    训练拉大正常与异常的差距）。

**重要提醒**：Anomaly Transformer 论文使用\*\*点调整（PA）\*\*评估，后续研究表明其真实性能被严重高估，见
[点调整 PA 的陷阱与 VUS
指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## 三类范式比较

| 范式          | 分数来源       | 擅长        | 弱点       | 代表                             |
| ----------- | ---------- | --------- | -------- | ------------------------------ |
| **重构**      | 窗口重构误差     | 形状/相关结构异常 | 泛化过强     | USAD、LSTM-AE                   |
| **预测**      | 预测误差/分布似然  | 点异常、因果在线  | 窗口内异常    | LSTM-NASA、GDN、DeepAR           |
| **对比 / 表示** | 表示距离、自监督差异 | 复杂模式、少标签  | 增强设计、解释性 | Anomaly Transformer、DCdetector |
| **统计/距离**   | 距离、密度、残差   | 简单、强基线    | 参数与窗口敏感  | PCA、Matrix Profile、LOF         |

## 代码

``` python
import numpy as np, torch, torch.nn as nn

class LSTMPredictor(nn.Module):
    def __init__(self, d, h=64, layers=2):
        super().__init__()
        self.rnn = nn.LSTM(d, h, layers, batch_first=True)
        self.out = nn.Linear(h, d)
    def forward(self, x):                                    # x: (B, m, d)
        o, _ = self.rnn(x)
        return self.out(o[:, -1])                            # 预测下一时刻

def anomaly_scores(model, X, m):
    model.eval(); errs = []
    with torch.no_grad():
        for t in range(m, len(X)):
            xin = torch.tensor(X[t - m:t][None], dtype=torch.float32)
            pred = model(xin)[0].numpy()
            errs.append(np.linalg.norm(X[t] - pred))
    e = np.array(errs)
    alpha = 0.05                                             # EWMA 平滑
    es = np.zeros_like(e); es[0] = e[0]
    for i in range(1, len(e)): es[i] = alpha * e[i] + (1 - alpha) * es[i - 1]
    return es

# 阈值：mu + z * sigma；z 在 2~10 内网格搜索，使剔除异常后均值方差下降最大（Hundman）
```

## 实务建议

1.  新项目先用**预测类 + 动态阈值**或 **PCA/Matrix Profile** 做基线；
2.  预测器要**强且稳**（含季节与协变量），否则正常波动也被判异常，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
3.  概率分数优于单点误差，可用校准的分位数，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
4.  评估必须用**无 PA 指标**与多基准，见 [基准 TSB-AD
    与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)；
5.  最终把分数接入告警降噪与根因分析流程，见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。

## Reference

  - [Hundman et al., Detecting Spacecraft Anomalies Using LSTMs and
    Nonparametric Dynamic Thresholding (KDD 2018,
    arXiv 1802.04431)](https://arxiv.org/abs/1802.04431)
  - [Xu et al., Anomaly Transformer: Time Series Anomaly Detection with
    Association Discrepancy (ICLR 2022,
    arXiv 2110.02642)](https://arxiv.org/abs/2110.02642)
  - [Deng & Hooi, Graph Neural Network-Based Anomaly Detection in
    Multivariate Time Series (GDN, AAAI 2021,
    arXiv 2106.06947)](https://arxiv.org/abs/2106.06947)
  - [Ruff et al., Deep One-Class Classification
    (ICML 2018)](http://proceedings.mlr.press/v80/ruff18a.html)
  - [Yang et al., DCdetector: Dual Attention Contrastive Representation
    Learning for Time Series Anomaly Detection (KDD 2023,
    arXiv 2306.10347)](https://arxiv.org/abs/2306.10347)
