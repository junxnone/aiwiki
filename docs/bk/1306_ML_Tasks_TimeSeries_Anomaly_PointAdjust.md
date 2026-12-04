-----

| Title     | ML Tasks TimeSeries Anomaly PointAdjust                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:14:02Z`                                 |
| Updated @ | `2026-12-04T03:49:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1306) |

-----

# 点调整 PA 的陷阱与 VUS 指标

> **异常检测评估与落地系列**：[异常检测基准 SMD MSL SWaT
> UCR-Anomaly](1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks.md)（数据集清单）→
> [基准 TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)（基准缺陷）→
> [点调整 PA 的陷阱与 VUS
> 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)（指标）→
> [阈值选择 POT
> 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)（阈值）→
> [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)（告警）。

时序异常检测的论文几乎都报告 **F1 分数**，而其中大量使用一种叫\*\*点调整（Point Adjustment,
PA）\*\*的评估协议。2022 年起，Kim et al.（"Towards a Rigorous
Evaluation of Time-series Anomaly Detection"）等工作指出：**PA
会严重夸大性能，甚至让随机分数"击败"最先进模型**。理解 PA
的问题，并改用更合理的指标（**VUS、事件级 F1、延迟惩罚**），是评估异常检测方法的必修课。指标总览见
[时间序列评估指标](0610_ML_Tasks_TimeSeries_Metrics.md)、[异常检测指标](0711_ML_Metrics_Anomaly.md)。

## 什么是点调整（PA）

异常通常是**连续区间**（异常事件）。PA 规则：**只要在一个真实异常区间内有任何一个点被判为异常，就把整个区间的所有点都视为检出**。

``` mermaid
flowchart LR
    G["真实异常区间 100 点"] --> P["预测 只命中其中 1 点"]
    P --> A["PA 调整 整段 100 点 全部算 TP"]
    A --> F["F1 虚高"]
```

图中：真实异常区间只命中一个点，PA 却把整段都记为检出。结论：**PA
奖励"任意命中"，而非"准确、及时地定位"**，因此区间越长，越容易被夸大。

数学上设阈值 $\\theta$，异常区间 $\\mathcal A\_k$：

$$ \\hat y^{PA}*t=\\begin{cases}1,&\\text{若 }\\exists,t'\\in\\mathcal
A\_k:\\ s*{t'}\>\\theta,\\ t\\in\\mathcal A\_k\\ \\hat
y\_t,&\\text{否则}\\end{cases} $$

其中 $s\_t$ 为异常分数，$\\hat y\_t=\\mathbb 1\[s\_t\>\\theta\]$ 为原始预测。PA
把每个异常区间"调整"为全 1 或保持原样。

## PA 的问题

| 问题             | 说明                                                                                                          |
| -------------- | ----------------------------------------------------------------------------------------------------------- |
| **随机也能高分**     | 随机分数 + 足够长的异常区间 → PA 后 F1 很高；论文显示**随机预测器**在 SMD、SWaT 等数据集上得到与 SOTA 相当的 PA-F1                                |
| **未训练模型也很强**   | **随机初始化未训练**的网络的分数，PA-F1 也能超过大量已发表方法                                                                        |
| **鼓励过度敏感**     | 任何一个误报点落在区间内就奖励；阈值设低没有惩罚                                                                                    |
| **忽视延迟**       | 区间末尾才检出与开头检出得分一样；实际中**及时性**极其重要                                                                             |
| **掩盖误报**       | 区间外的误报仍计入，但在长异常占比高的数据集上，召回的虚高远大于误报的惩罚                                                                       |
| **数据集标注缺陷**    | 许多基准（SMD、SWaT、WADI、NASA）异常标注长且有问题，放大 PA 效应，见 [基准 TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md) |
| **复杂模型"进步"可疑** | 许多深度方法相对简单基线的优势在无 PA 评估下消失                                                                                  |

结论：**不要使用 PA 作为主指标**；若需要与旧论文比较，可同时报告但必须声明。

## 更合理的指标

| 指标                                            | 思路                                           | 说明                        |
| --------------------------------------------- | -------------------------------------------- | ------------------------- |
| **点级（point-wise）F1**                          | 逐点比较                                         | 严格，但对长区间中的轻微错位过于苛刻        |
| **事件级（event-wise）F1**                         | 以事件为单位：命中一个事件算 TP，区间外误报事件算 FP                | 更贴近运维视角                   |
| **PA%K**                                      | 区间内命中比例超过 $K%$ 才整段调整                         | 折中，参数 $K$ 需选              |
| **Range-based Precision/Recall**（Tatbul 2018） | 以重叠比例、存在性、位置偏置、基数惩罚加权                        | 可定制，但参数多                  |
| **延迟感知 F1 / NAB score**                       | 越早检出得分越高，晚检出降权                               | 强调时效                      |
| **Affiliation metrics**（Huet 2022）            | 以每个真实事件的"邻域"评估距离，对预测与真实的时间距离                 | 对随机/全阳性基线有区分力             |
| **AUC-ROC / AUC-PR（点级）**                      | 对阈值无关                                        | 不依赖阈值，但仍是点级               |
| **VUS-ROC / VUS-PR**（Paparrizos 2022）         | 对**缓冲区长度** $\\ell$ 取体积（Volume Under Surface） | 阈值无关 + 对标注边界误差鲁棒，**当前推荐** |

## VUS：对阈值与边界都鲁棒

时序异常标注的**边界通常有偏差**（标注员难以精确到点）。**Range-AUC** 先对真实标签的边界做一个宽度为 $\\ell$
的**平滑缓冲**（边界附近赋予 0\~1 的软标签），再计算 ROC/PR 曲线下的面积；**VUS** 对一组缓冲长度
$\\ell\\in\[0,L\]$ 求体积：

$$
\\text{VUS-ROC}=\\frac1{L}\\int\_{0}^{L}\\text{AUC-ROC}^{(\\ell)},\\mathrm
d\\ell,\\qquad
\\text{VUS-PR}=\\frac1{L}\\int\_{0}^{L}\\text{AUC-PR}^{(\\ell)},\\mathrm
d\\ell $$

其中：

  - $\\ell$：标签边界的缓冲长度（容忍度）；$L$：最大缓冲；
  - $\\text{AUC}^{(\\ell)}$：在缓冲 $\\ell$ 下的曲线下面积（用软标签计算）；
  - 对 $\\ell$ 积分使指标**不依赖具体的缓冲选择**；与阈值无关（AUC）；
  - 取值 $\[0,1\]$，越大越好。

| 优点      | 说明                            |
| ------- | ----------------------------- |
| 无需设阈值   | 评估的是分数本身的排序质量                 |
| 对边界误差鲁棒 | 轻微错位不会剧烈改变得分                  |
| 区分度高    | 在 TSB-UAD / TSB-AD 基准上能区分好坏方法 |
| 有高效实现   | 提供官方 Python 包                 |

## 如何报告

1.  **主指标**：VUS-PR（也报 VUS-ROC），说明缓冲设置；
2.  **辅助**：事件级 F1 / Affiliation-F1（需阈值时）、检测延迟；
3.  **基线必须有**：随机分数、全 1、孤立森林、Matrix Profile、简单统计，见 [Matrix Profile
    子序列异常](1302_ML_Tasks_TimeSeries_Anomaly_MatrixProfile.md)；
4.  多数据集平均 + 各数据集明细，**报告标准差**；
5.  阈值选择与分数评估**分开**：先评分数（VUS），再评阈值策略，见 [阈值选择 POT
    与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)；
6.  若同时给出 PA-F1 以兼容旧文，标注"仅供参考"。

## 代码

``` python
import numpy as np
from sklearn.metrics import precision_recall_fscore_support

def point_adjust(pred, label):
    pred = pred.copy()
    i = 0
    while i < len(label):
        if label[i] == 1:
            j = i
            while j < len(label) and label[j] == 1: j += 1
            if pred[i:j].any(): pred[i:j] = 1            # 区间内任一点命中 → 整段置 1
            i = j
        else:
            i += 1
    return pred

rng = np.random.default_rng(0)
label = np.zeros(10000, int); label[2000:2300] = 1; label[7000:7400] = 1
score = rng.random(10000)                                # 完全随机分数
pred = (score > np.quantile(score, 0.9)).astype(int)     # 取前 10% 为异常
p, r, f1, _ = precision_recall_fscore_support(label, point_adjust(pred, label), average="binary")
print("随机分数 PA-F1:", round(f1, 3))                   # 往往很高，说明 PA 不可靠
p, r, f1, _ = precision_recall_fscore_support(label, pred, average="binary")
print("随机分数 点级 F1:", round(f1, 3))

# VUS：pip install vus（或 TSB-AD 的 metrics），示例：
# from vus.metrics import get_metrics
# res = get_metrics(score, label, metric="all", slidingWindow=100)   # 含 VUS_ROC / VUS_PR
```

## 实务建议

1.  阅读论文先看**评估协议**：有没有 PA、阈值怎么选（是否用测试标签）、有没有简单基线；
2.  自己做评估用 **VUS + 事件级**，并加入随机/简单基线做 sanity check；
3.  业务上自定义**成本敏感指标**：漏报成本、误报成本、检测延迟成本；
4.  数据集标注本身可能有问题，必要时人工复核，见 [基准 TSB-AD
    与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)；
5.  告警侧用降噪度量（告警数/事件），见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。

## Reference

  - [Kim et al., Towards a Rigorous Evaluation of Time-Series Anomaly
    Detection (AAAI 2022,
    arXiv 2109.05257)](https://arxiv.org/abs/2109.05257)
  - [Paparrizos et al., Volume Under the Surface: A New Accuracy
    Evaluation Measure for Time-Series Anomaly Detection
    (PVLDB 2022)](https://doi.org/10.14778/3551793.3551830)
  - [Huet, Navarro, Rossi, Local Evaluation of Time Series Anomaly
    Detection Algorithms (KDD 2022,
    arXiv 2206.13167)](https://arxiv.org/abs/2206.13167)
  - [Tatbul et al., Precision and Recall for Time Series (NeurIPS 2018,
    arXiv 1803.03639)](https://arxiv.org/abs/1803.03639)
  - [Wu & Keogh, Current Time Series Anomaly Detection Benchmarks are
    Flawed and are Creating the Illusion of Progress (TKDE 2021,
    arXiv 2009.13807)](https://arxiv.org/abs/2009.13807)
