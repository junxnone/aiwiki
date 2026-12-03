-----

| Title     | ML Tasks TimeSeries Data Windowing                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:19:20Z`                                 |
| Updated @ | `2026-12-03T03:19:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1231) |

-----

# 滑窗与样本构造

机器学习和深度学习模型处理的是**独立的样本**（输入 $X$，标签
$y$），而时间序列是**一条连续的流**。要把它们接起来，就要用**滑窗**（sliding
window）把序列切成许多"过去窗口 →
未来窗口"的样本。窗口怎么切、步长多大、训练样本怎么组织，会直接影响样本数量、泄漏风险和模型效果。多步预测策略见
[滑窗与多步预测四种策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)。

## 基本构造

对一条长度为 $T$ 的序列 $y\_1,\\dots,y\_T$，设回看窗口长度 $L$，预测步长 $H$，滑动步长（stride）$s$。第
$i$ 个样本为：

$$ \\mathbf x^{(i)}=\\bigl(y\_{t\_i-L+1},\\dots,y\_{t\_i}\\bigr),\\qquad
\\mathbf y^{(i)}=\\bigl(y\_{t\_i+1},\\dots,y\_{t\_i+H}\\bigr),\\qquad
t\_i=L+(i-1),s $$

其中：

  - $L$：输入（回看）窗口长度；$H$：预测窗口长度；
  - $t\_i$：第 $i$ 个样本的**预测起点**（"现在"），输入止于 $t\_i$，标签始于 $t\_i+1$；
  - $s$：滑动步长；$s=1$ 时样本最多、相邻样本高度重叠；
  - 样本总数约为 $N=\\lfloor (T-L-H)/s\\rfloor+1$。

<!-- end list -->

``` mermaid
flowchart LR
    S["序列 y1 到 yT"] --> W1["样本1 输入 1到L 标签 L+1到L+H"]
    S --> W2["样本2 输入 2到L+1 标签 L+2到L+H+1"]
    S --> W3["样本3 输入 3到L+2 标签 ..."]
    W1 --> B["堆叠成批 B 个样本 x B乘L乘C y B乘H乘C"]
    W2 --> B
    W3 --> B
```

图中：窗口沿时间轴逐步滑动，每个位置产生一个（输入，标签）样本；多个样本堆叠成训练批。结论：**一条序列可以生成上千个高度重叠的样本**，这些样本并不独立，必须在切分训练/验证/测试时处理好。

## 实现

``` python
import numpy as np

def make_windows(y, L, H, stride=1):
    """y: (T,) 或 (T, C)。返回 X: (N, L[, C])，Y: (N, H[, C])。"""
    T = len(y)
    idx = np.arange(0, T - L - H + 1, stride)
    X = np.stack([y[i:i + L] for i in idx])
    Y = np.stack([y[i + L:i + L + H] for i in idx])
    return X, Y

# 更省内存：numpy sliding_window_view（返回视图）
from numpy.lib.stride_tricks import sliding_window_view
Xv = sliding_window_view(y, L)[: len(y) - L - H + 1]        # (N, L)
```

PyTorch 中用 `Dataset` 按需切片，避免提前展开占用内存：

``` python
import torch
from torch.utils.data import Dataset

class WindowDS(Dataset):
    def __init__(self, y, L, H):                 # y: (T, C) 的 tensor
        self.y, self.L, self.H = y, L, H
    def __len__(self):  return len(self.y) - self.L - self.H + 1
    def __getitem__(self, i):
        return self.y[i:i + self.L], self.y[i + self.L:i + self.L + self.H]
```

## 窗口参数怎么选

| 参数       | 影响             | 选择思路                                                                                              |
| -------- | -------------- | ------------------------------------------------------------------------------------------------- |
| 回看长度 $L$ | 决定模型能"看到"多远的历史 | 至少覆盖主要周期（日 24、周 168）；用 ACF/谱估计有效记忆；见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md) |
| 预测长度 $H$ | 业务需要多远         | 由决策周期决定，见 [短期 中期 长期预测](1197_ML_Tasks_TimeSeries_Intro_Horizon.md)                                 |
| 步长 $s$   | 样本数与重叠         | 数据少用 $s=1$ 最大化样本；数据多用大步长降相关与加速                                                                    |
| 起点对齐     | 样本是否对齐某个时间点    | 日度预测常对齐到每天零点；与日历特征一致                                                                              |
| 是否含协变量窗口 | 未来协变量覆盖 $H$ 步  | 日历、促销这类"未来已知"要提供预测窗口内的值，见 [单变量 多变量 与协变量](1198_ML_Tasks_TimeSeries_Intro_Variates.md)              |

## 多条序列与全局模型

多条序列可以**混合**所有序列的窗口训练一个全局模型：

  - 为每个窗口附带序列 ID 或静态特征；
  - 序列长度不同：长序列窗口多，短序列窗口少，需要**采样平衡**（否则长序列主导训练）；
  - 过短的序列（长度 $\<L+H$）：用 padding + mask，或丢弃；
  - 冷启动序列：填充后加 mask 指示，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

## 窗口切分与泄漏

这是滑窗最容易出错的地方。**先按时间切分序列，再切窗口**——而不是先切窗口再随机打乱划分：

``` python
# 正确：按时间边界切分原序列，窗口不跨越边界；两个集合之间留出 gap
train_y = y[:t_train]                         # 训练只用此前的数据
val_y   = y[t_train - L : t_val]              # 验证窗口的输入可以回看训练末尾，但标签只在验证期内
test_y  = y[t_val - L : ]
```

| 错误                | 后果                                                      |
| ----------------- | ------------------------------------------------------- |
| 先切窗口再**随机**划分     | 相邻重叠窗口分到训练与测试，近乎复制，指标虚高                                 |
| 验证窗口的**标签**落在训练期内 | 训练期标签被用于验证                                              |
| 窗口跨越训练/测试边界       | 测试标签进入训练样本                                              |
| 归一化统计量用全序列        | 见 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md) |

输入窗口可以回看到前一段（不算泄漏，因为这是已知历史），**但标签必须严格落在各自的时间段内**，见
[时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)、[滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)。

## 样本构造的变体

| 变体       | 说明                                                                                                              |
| -------- | --------------------------------------------------------------------------------------------------------------- |
| 随机起点采样   | 每个 epoch 随机抽窗口，适合序列很长、重叠样本太多                                                                                    |
| 变长窗口     | 不同样本不同回看长度（需 padding 与 mask），或让模型学习用多长                                                                          |
| 多分辨率     | 同时给日窗口与周窗口（N-HiTS 的多速率输入思想，见 [N-HiTS](0629_ML_Tasks_TimeSeries_Deep_NHiTS.md)）                                  |
| 目标是差分/比率 | 标签用 $y\_{t+h}-y\_t$ 等，见 [差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)                           |
| Patch 切分 | 把输入窗口再切成 patch 作为 token，见 [Token 化 点 token patch token 变量 token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md) |
| 缺失 mask  | 额外输入 0/1 掩码，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)                                             |
| 数据增强     | 抖动、缩放、窗口扭曲，见 [合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)                                  |

## 在不同模型里的对应

  - **GBDT**：把窗口展开成特征行（滞后列），见 [滞后 滚动 日历
    傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
  - **深度模型**：直接用 $(B,L,C)$ 张量；
  - **ARIMA/ETS**：不需要滑窗，直接在整条序列上拟合；
  - **基础模型**：上下文窗口即回看窗口，长度受模型限制，见
    [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)。

## Reference

  - [Forecasting: Principles and Practice - Time series
    cross-validation](https://otexts.com/fpp3/tscv.html)
  - [Nixtla NeuralForecast -
    窗口与采样](https://nixtlaverse.nixtla.io/neuralforecast/)
  - [numpy -
    sliding\_window\_view](https://numpy.org/doc/stable/reference/generated/numpy.lib.stride_tricks.sliding_window_view.html)
