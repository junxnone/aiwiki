-----

| Title     | ML Tasks TimeSeries Deep LookbackWindow                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:48:02Z`                                 |
| Updated @ | `2026-12-03T03:48:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1271) |

-----

# 回看窗口长度的选择

**回看窗口**（lookback window，输入长度
$L$）是深度预测模型最重要的超参数之一：太短看不到季节与长期模式，太长引入噪声、增加计算并导致过拟合。有趣的是，LTSF
的一项重要发现是——**许多 Transformer 并不能随着回看窗口变长而变好，甚至变差**，而线性模型和 PatchTST
则可以充分利用长窗口。本文讨论如何选择与验证。窗口构造见
[滑动窗口与样本构造](1231_ML_Tasks_TimeSeries_Data_Windowing.md)。

## 窗口的作用

``` mermaid
flowchart LR
    H["历史 回看窗口 L"] --> M["模型"]
    M --> F["预测 horizon H"]
    H --> P1["太短 看不到周期 趋势"]
    H --> P2["太长 噪声 过拟合 算力大"]
```

图中：回看窗口是模型输入，长度应在"信息足够"与"噪声可控"之间折中。结论：窗口长度要**至少覆盖主要周期**，并经**验证集扫描**确定。

## 经验准则

| 准则                  | 说明                                                                                                              |
| ------------------- | --------------------------------------------------------------------------------------------------------------- |
| **覆盖主要季节周期**        | 日数据至少 7 或 28\~56；小时数据至少 24 或 168（一周）                                                                            |
| **至少与 horizon 同量级** | 常取 $L\\in\[H,\\ 5H\]$；LTSF 基准常用 336 或 512                                                                       |
| 与感受野匹配              | 卷积/RNN 的有效感受野不应远小于窗口，见 [因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md)                              |
| 数据量约束               | 样本数约 $T-L-H+1$；$L$ 过大使样本变少                                                                                      |
| 计算约束                | 注意力 $O(L^2)$；patch 化可缓解，见 [Token 化 点 token patch token 变量 token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md) |
| 基础模型                | 上下文长度另有限制与最佳点，见 [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)                          |

可以用**自相关**帮助判断：

$$ \\hat\\rho(k)=\\frac{\\sum\_{t=k+1}^{T}(y\_t-\\bar y)(y\_{t-k}-\\bar
y)}{\\sum\_{t=1}^{T}(y\_t-\\bar y)^2} $$

其中 $\\hat\\rho(k)$ 为滞后 $k$ 的样本自相关系数，$\\bar y$ 为均值；ACF 在显著峰值处对应的滞后（如
24、168）提示需要覆盖的周期长度，见
[自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)。

## 窗口长度与模型的关系

| 模型                                  | 对更长窗口的反应                                                                                   |
| ----------------------------------- | ------------------------------------------------------------------------------------------ |
| **线性（DLinear）**                     | 通常随 $L$ 增大而**改善**，直到饱和                                                                     |
| **PatchTST**                        | 随 $L$ 增大**持续改善**（patch 缩短了 token 序列）                                                       |
| 早期 Transformer（Informer、Autoformer） | 常**无明显改善甚至变差**（点 token，噪声与过拟合），见 [Autoformer](0636_ML_Tasks_TimeSeries_Deep_Autoformer.md) |
| RNN/LSTM                            | 梯度消失，**有效长度有限**                                                                            |
| TCN                                 | 取决于感受野，见 [TCN](0626_ML_Tasks_TimeSeries_Deep_TCN.md)                                       |
| 基础模型                                | 随上下文增加通常改善，但有最优段与成本                                                                        |

这一对比体现了一个检验：**一个模型是否真的在利用长历史**——把 $L$ 从 96 增到 336、720 看误差曲线，见 [MLP 与
Transformer 之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)。

## 如何选

1.  **从业务出发**设下限：覆盖 1\~2 个主要周期；
2.  **ACF/周期图**确定周期，见
    [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)；
3.  **扫描**：$L\\in{H/2,\\ H,\\ 2H,\\ 4H}$ 或
    ${96,192,336,720}$，在**验证集**上比较，各 $L$ 用相同的回测协议，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
4.  看**拐点**：误差随 $L$ 降到平台就停止，别无谓加长；
5.  固定预算时，用**多尺度输入**（近期高分辨率 + 远期下采样）替代超长窗口；
6.  加入**未来已知协变量**、季节索引，往往比拉长窗口更有效；
7.  对稳定的强季节序列，$L$ 过长可能无益，直接加入"去年同期"特征即可，见 [滞后 滚动
    日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
8.  在线与边缘端受缓冲区限制，见
    [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)。

## 窗口与训练样本

$$ N\_{\\text{samples}}=T-L-H+1 $$

其中 $T$ 为序列总长，$L$ 为回看长度，$H$ 为预测步长；$N\_{\\text{samples}}$ 为步长 1
滑窗得到的训练样本数。$L$
增大使样本数减少，对**短序列**要权衡；**多序列全局训练**可缓解，见
[全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

## 代码

``` python
import numpy as np

def eval_lookback(model_fn, series, horizon, lookbacks, val_start):
    res = {}
    for L in lookbacks:
        X, Y = [], []
        for t in range(max(L, val_start), len(series) - horizon + 1):
            X.append(series[t - L:t]); Y.append(series[t:t + horizon])
        X, Y = np.array(X), np.array(Y)
        model = model_fn(L, horizon)
        model.fit(X_train_for(L), Y_train_for(L))        # 训练集同样用窗口 L 构造（略）
        res[L] = np.mean(np.abs(model.predict(X) - Y))
    return res

# 画 误差 vs L 曲线：若曲线在 L 增大时上升或不降，说明模型没能利用长历史
```

## 实务建议

  - 报告所有模型时**使用同一 $L$ 或各自最优 $L$ 并说明**，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
  - 长窗口 + 通道混合容易过拟合，见
    [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)；
  - 窗口超参数与学习率、batch 大小联动，见 [超参数搜索与
    Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)；
  - 用 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)
    消除窗口内的水平漂移，更长窗口更稳。

## Reference

  - [Zeng et al., Are Transformers Effective for Time Series
    Forecasting? (AAAI 2023,
    arXiv 2205.13504)](https://arxiv.org/abs/2205.13504)
  - [Nie et al., A Time Series is Worth 64 Words (ICLR 2023,
    arXiv 2211.14730)](https://arxiv.org/abs/2211.14730)
  - [Zhou et al., Informer (AAAI 2021,
    arXiv 2012.07436)](https://arxiv.org/abs/2012.07436)
