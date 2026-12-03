-----

| Title     | ML Tasks TimeSeries ML Multistep                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:34:18Z`                                 |
| Updated @ | `2026-12-03T03:34:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1252) |

-----

# 滑窗与多步预测策略

把时间序列预测交给机器学习模型（GBDT、MLP、线性回归等），第一步是把序列**改写成监督学习问题**：用过去一段**窗口**作为输入，预测未来的值。预测未来**多步**时又面临一个选择：**一个模型滚动预测**，还是**每个步长一个模型**？这些选择叫**多步预测策略**，对精度、误差累积与成本影响很大。模型见
[机器学习预测方法](0605_ML_Tasks_TimeSeries_ML.md)，窗口样本构造见
[滑动窗口与样本构造](1231_ML_Tasks_TimeSeries_Data_Windowing.md)。

## 滑窗转监督学习

对序列 $y\_1,\\dots,y\_T$，取回看窗口长度 $L$（lookback）、预测步数 $H$（horizon）。每个时刻 $t$
构造一条样本：

$$ \\mathbf x\_t=(y\_{t-L+1},\\dots,y\_t),\\qquad \\mathbf
y\_t=(y\_{t+1},\\dots,y\_{t+H}) $$

其中：

  - $\\mathbf x\_t$：输入，最近 $L$ 个观测（可再拼接协变量、日历特征）；
  - $\\mathbf y\_t$：目标，未来 $H$ 步；
  - 滑动步长通常为 1，样本数约为 $T-L-H+1$；
  - 窗口不能越过**预测起点**使用未来信息，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 四种多步策略

``` mermaid
flowchart TD
    S["多步预测 H 步"] --> R["递归 Recursive 一个单步模型 反复滚动"]
    S --> D["直接 Direct 每个步长一个模型"]
    S --> M["多输出 MIMO 一个模型一次输出 H 步"]
    S --> DR["DirRec 直接加递归 每步模型用前面步的预测"]
```

图中：四种策略的分叉。结论：核心差别是**模型数量**与**误差如何传递**——递归会把误差喂回输入，直接策略相互独立，MIMO 一次输出整段。

| 策略                           | 做法                                         | 优点                         | 缺点                                                               |
| ---------------------------- | ------------------------------------------ | -------------------------- | ---------------------------------------------------------------- |
| **递归（Recursive / Iterated）** | 训练一个预测 $y\_{t+1}$ 的单步模型，把预测值当作输入继续预测下一步    | 只训一个模型；数据利用充分；horizon 可任意长 | **误差累积**；预测值喂回输入使分布偏移；长 horizon 偏差大                              |
| **直接（Direct）**               | 为每个 $h=1..H$ 训练一个模型 $f\_h$ 直接预测 $y\_{t+h}$ | 无误差累积；每步针对性优化              | $H$ 个模型，成本高；各步预测之间**可能不一致**；不共享信息                                |
| **多输出（MIMO）**                | 一个模型输出向量 $(y\_{t+1},\\dots,y\_{t+H})$      | 保持步间相关结构；一次推理；深度模型天然支持     | 对 GBDT 不原生支持（需多输出封装）；需固定 $H$                                     |
| **DirRec**                   | 第 $h$ 个模型的输入包含前 $h-1$ 步的预测                 | 兼顾两者                       | 复杂，仍有误差传递                                                        |
| **混合/集成**                    | 把递归与直接的结果平均                                | 常更稳                        | 成本更高，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md) |

关键概念：**递归**的预测函数是 $\\hat y\_{t+h}=f(\\hat y\_{t+h-1},\\dots,\\hat
y\_{t+1},y\_t,\\dots)$，误差随 $h$ 累积；**直接**的是 $\\hat
y\_{t+h}=f\_h(y\_t,\\dots,y\_{t-L+1})$，每个 $f\_h$ 独立。

## 误差累积

设单步预测的误差为 $\\varepsilon$，递归 $h$ 步时输入里混入了预测值而非真值，误差沿链路传播。对线性 AR(1)
$y\_t=\\phi y\_{t-1}+\\epsilon\_t$，$h$ 步预测的方差为：

$$
\\text{Var}\\bigl(e\_{t+h}\\bigr)=\\sigma^2\\sum\_{i=0}^{h-1}\\phi^{2i}
$$

其中：

  - $\\sigma^2$：单步新息方差；$\\phi$：AR 系数；
  - 这是**理论上不可避免**的预测不确定性（随 $h$ 增大），与模型训练方式无关；
  - 但对**非线性**模型，递归还会产生额外的**偏差**（预测值分布与训练时的真值分布不同），直接策略可避免这部分。

## 选择建议

| 场景                         | 推荐                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------- |
| 短 horizon（$H\\le$ 数步），模型简单 | 递归                                                                                    |
| 长 horizon，GBDT             | **直接**（每步一个模型，或把步长 $h$ 作为特征，见下）                                                       |
| 深度模型（MLP、Transformer、TCN）  | **MIMO**（一次输出）                                                                        |
| 有未来已知协变量（节假日、价格）           | 直接或 MIMO（可对每步传入对应协变量）                                                                 |
| 需要概率预测                     | 直接/MIMO + 分位数损失，见 [分位数回归与 NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md) |
| 数据少、模型数受限                  | 递归，或把 $h$ 当特征的单一直接模型                                                                  |

**把步长当特征**（"stacked direct"）：将不同 $h$ 的样本堆叠，加一列 $h$ 作为特征，只训一个模型——比 $H$
个独立模型便宜，且能共享信息。

## 代码

``` python
import numpy as np
import lightgbm as lgb

def make_xy(y, L, H):
    X, Y = [], []
    for t in range(L, len(y) - H + 1):
        X.append(y[t - L:t])
        Y.append(y[t:t + H])
    return np.array(X), np.array(Y)

X, Y = make_xy(series, L=48, H=24)
n = int(len(X) * 0.8)
Xtr, Ytr, Xte = X[:n], Y[:n], X[n:]

# 1) 直接策略：每个 h 一个模型
direct = [lgb.LGBMRegressor(n_estimators=300, learning_rate=0.05).fit(Xtr, Ytr[:, h]) for h in range(24)]
pred_direct = np.column_stack([m.predict(Xte) for m in direct])

# 2) 递归策略：一个单步模型反复滚动
one = lgb.LGBMRegressor(n_estimators=300, learning_rate=0.05).fit(Xtr, Ytr[:, 0])
def recursive(x, H):
    x = x.copy(); out = []
    for _ in range(H):
        p = one.predict(x[None])[0]
        out.append(p); x = np.r_[x[1:], p]            # 预测值回填到窗口
    return np.array(out)
pred_rec = np.vstack([recursive(x, 24) for x in Xte])

# 3) MIMO：用 sklearn 多输出封装，或直接用神经网络
from sklearn.multioutput import MultiOutputRegressor
mimo = MultiOutputRegressor(lgb.LGBMRegressor(n_estimators=300, learning_rate=0.05)).fit(Xtr, Ytr)

# 使用 mlforecast 一键切换
# from mlforecast import MLForecast
# fcst = MLForecast(models=[lgb.LGBMRegressor()], freq="D", lags=[1, 7, 14])
# fcst.fit(df); fcst.predict(h=28)                       # 默认递归
# fcst.fit(df, max_horizon=28); fcst.predict(h=28)       # 直接策略
```

## 实践要点

1.  **窗口长度 $L$ 是超参数**：至少覆盖一个季节周期；用回测选择，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
2.  对不同序列尺度差异大时，先做归一化或差分，见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)、[归一化
    RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)；
3.  递归策略时，滞后/滚动特征要用**预测值**重新计算，工程上易出错，见 [滞后 滚动
    日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
4.  直接策略每个 $h$ 的**有效训练样本略少**，且不同 $h$ 的误差尺度不同，评估要按 $h$ 分组；
5.  训练/验证的切分要尊重时间顺序，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
6.  对多序列用全局模型共享参数，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)；
7.  深度模型的多步输出（MIMO）与自回归解码的比较，见
    [深度学习预测方法](0606_ML_Tasks_TimeSeries_Deep.md)。

## Reference

  - [Taieb et al., A review and comparison of strategies for multi-step
    ahead time series forecasting based on the NN5 forecasting
    competition (2012)](https://arxiv.org/abs/1108.3259)
  - [Forecasting: Principles and Practice - Time series
    regression](https://otexts.com/fpp3/regression.html)
  - [Nixtla mlforecast](https://nixtlaverse.nixtla.io/mlforecast/)
