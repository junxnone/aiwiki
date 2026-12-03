-----

| Title     | ML Tasks TimeSeries Anomaly ControlChart               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:07:24Z`                                 |
| Updated @ | `2026-12-03T04:07:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1299) |

-----

# 控制图 3σ CUSUM EWMA

**统计过程控制（SPC）**是最古老、最成熟的时序异常检测方法：Shewhart 在 1920
年代为工业质量控制提出**控制图**。它不需要训练复杂模型，只需估计"正常"时的均值与波动，再给出**报警界限**。今天它仍是工业监控、AIOps
告警、质量管理的基础组件，也是任何复杂异常检测方法必须击败的**基线**。场景见
[工业设备预测性维护](1202_ML_Tasks_TimeSeries_Scenario_Maintenance.md)、[AIOps
与运维指标](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md)。

## 三种控制图

``` mermaid
flowchart TD
    X["过程观测 x_t"] --> S["Shewhart 3 sigma 单点超界"]
    X --> C["CUSUM 累积偏离 检测小而持续的漂移"]
    X --> E["EWMA 指数加权 对近期更敏感"]
    S --> A["大幅突变 快速"]
    C --> B["均值小幅漂移 灵敏"]
    E --> B
```

图中：三种图针对不同变化类型。结论：**Shewhart 抓大突变，CUSUM/EWMA 抓小而持续的偏移**；实际常组合使用。

## Shewhart 控制图（3σ）

假设过程受控时 $x\_t\\sim\\mathcal N(\\mu\_0,\\sigma\_0^2)$，控制限为：

$$ \\text{UCL}=\\mu\_0+k\\sigma\_0,\\qquad
\\text{LCL}=\\mu\_0-k\\sigma\_0,\\qquad k=3 $$

其中：

  - $\\mu\_0,\\sigma\_0$：受控（正常）状态下的均值与标准差，由历史正常数据估计；
  - $k=3$：3σ 规则，正态下误报率约 $0.27%$（每 370 个点一次误报，即 ARL$\_0\\approx370$）；
  - 点超出 $\[\\text{LCL},\\text{UCL}\]$ 即报警。

**Western Electric / Nelson 规则**补充检测非随机模式：

| 规则   | 触发条件                  |
| ---- | --------------------- |
| 规则 1 | 单点超出 3σ               |
| 规则 2 | 连续 3 点中有 2 点超过 2σ（同侧） |
| 规则 3 | 连续 5 点中有 4 点超过 1σ（同侧） |
| 规则 4 | 连续 8 点在均值同一侧          |
| 趋势规则 | 连续 6 点单调递增/递减         |

**局限**：对小幅漂移（\<1.5σ）不敏感；假设**独立同分布正态**，对自相关、季节、趋势序列会大量误报，需先去季节/去趋势，用**残差**做控制图，见
[残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)。

稳健估计：用中位数与 MAD 代替均值/标准差以抵抗历史中的异常：

$$ \\hat\\mu\_0=\\text{median}(x),\\qquad
\\hat\\sigma\_0=1.4826\\cdot\\text{MAD}(x),\\quad
\\text{MAD}=\\text{median}\\bigl(\\lvert
x-\\text{median}(x)\\rvert\\bigr) $$

其中 1.4826 为使 MAD 在正态下与标准差一致的常数。

## CUSUM

**累积和（CUSUM）**对偏离目标的量**累加**，小而持续的偏移会不断积累直至越界：

$$ S\_t^{+}=\\max\\bigl(0,\\
S\_{t-1}^{+}+(x\_t-\\mu\_0)-k\\bigr),\\qquad S\_t^{-}=\\max\\bigl(0,\\
S\_{t-1}^{-}-(x\_t-\\mu\_0)-k\\bigr) $$

当 $S\_t^{+}\>h$ 或 $S\_t^{-}\>h$ 时报警。

其中：

  - $\\mu\_0$：目标均值；$k$：**参考值（容许度）**，通常取欲检测偏移量的一半 $k=\\delta/2$（单位 σ，如检测
    1σ 偏移取 $k=0.5\\sigma$）；
  - $h$：**决策区间**（常取 4\~5σ），平衡检测速度与误报；
  - $S^{+}$ 检测向上偏移，$S^{-}$ 检测向下偏移；每次 $\\max(0,\\cdot)$ 重置使其只累积**持续**偏离；
  - 对小偏移（0.5\~1.5σ）的检测延迟远短于 Shewhart，ARL 更优。

## EWMA

**指数加权移动平均**：

$$ z\_t=\\lambda,x\_t+(1-\\lambda),z\_{t-1},\\qquad z\_0=\\mu\_0,\\qquad
\\text{控制限：}\\ \\mu\_0\\pm
L\\sigma\_0\\sqrt{\\frac{\\lambda}{2-\\lambda}\\bigl\[1-(1-\\lambda)^{2t}\\bigr\]}
$$

其中：

  - $\\lambda\\in(0,1\]$：平滑系数（0.05\~0.25 检测小偏移，$\\lambda=1$ 退化为
    Shewhart）；
  - $L$：控制限宽度（常 2.7\~3）；
  - 控制限的根号项是 $z\_t$ 的标准差，随 $t$ 增大趋于
    $\\sigma\_0\\sqrt{\\lambda/(2-\\lambda)}$；
  - 权重按指数衰减，近期观测影响更大，对**缓慢漂移**灵敏，对单点离群稳健。

## 比较与选择

| 方法                                | 擅长           | 弱点                | 参数                                                                |
| --------------------------------- | ------------ | ----------------- | ----------------------------------------------------------------- |
| **Shewhart 3σ**                   | 大突变、单点尖峰     | 小偏移不敏感            | $k$                                                               |
| **CUSUM**                         | 持续小偏移，检测延迟最优 | 对大突变反应不如 Shewhart | $k,h$                                                             |
| **EWMA**                          | 小偏移，兼顾单点稳健   | 需选 $\\lambda$     | $\\lambda,L$                                                      |
| 多变量（Hotelling $T^2$、MEWMA、MCUSUM） | 相关多变量        | 需协方差估计            | 见 [PCA 与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md)    |
| 动态阈值                              | 随时间/负载自适应    |                   | 见 [阈值选择 POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md) |

评价控制图的指标是 **ARL**（平均运行长度）：受控时 $\\text{ARL}\_0$（越长越好，误报少）与失控时
$\\text{ARL}\_1$（越短越好，检测快）。

## 代码

``` python
import numpy as np

def shewhart(x, mu, sigma, k=3):
    return (x > mu + k * sigma) | (x < mu - k * sigma)

def cusum(x, mu, sigma, k=0.5, h=5.0):
    sp = sn = 0.0
    alarms = np.zeros(len(x), bool)
    for t, v in enumerate(x):
        z = (v - mu) / sigma
        sp = max(0.0, sp + z - k); sn = max(0.0, sn - z - k)
        if sp > h or sn > h:
            alarms[t] = True; sp = sn = 0.0                   # 报警后重置
    return alarms

def ewma(x, mu, sigma, lam=0.2, L=3.0):
    z, alarms = mu, np.zeros(len(x), bool)
    for t, v in enumerate(x, 1):
        z = lam * v + (1 - lam) * z
        lim = L * sigma * np.sqrt(lam / (2 - lam) * (1 - (1 - lam) ** (2 * t)))
        alarms[t - 1] = abs(z - mu) > lim
    return alarms

# 稳健估计 + 对残差检测（去季节/趋势后）
med = np.median(train); mad = 1.4826 * np.median(np.abs(train - med))
alarms = cusum(resid, med, mad)
```

## 实务建议

1.  **对残差而非原始值**做控制图（先 STL/ETS 去趋势季节），见 [STL
    季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)；
2.  参数用**正常期**数据估计，剔除历史异常，见
    [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
3.  同时部署 Shewhart + CUSUM/EWMA 覆盖不同变化类型；
4.  报警后需要**确认与抑制**，避免告警风暴，见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)；
5.  评估用延迟与误报率，不要简单照搬点级 F1，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)；
6.  与复杂方法比较时，SPC 是必备的简单基线，见 [基准 TSB-AD
    与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)。

## Reference

  - [Montgomery, Introduction to Statistical Quality Control
    (Wiley)](https://www.wiley.com/en-us/Introduction+to+Statistical+Quality+Control%2C+8th+Edition-p-9781119399308)
  - [Page, Continuous Inspection Schemes
    (Biometrika, 1954)](https://doi.org/10.1093/biomet/41.1-2.100)
  - [Roberts, Control Chart Tests Based on Geometric Moving Averages
    (Technometrics, 1959)](https://doi.org/10.1080/00401706.1959.10489860)
  - [NIST/SEMATECH e-Handbook of Statistical Methods - Process or
    Product Monitoring and
    Control](https://www.itl.nist.gov/div898/handbook/pmc/pmc.htm)
