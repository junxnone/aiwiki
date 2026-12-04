-----

| Title     | ML Tasks TimeSeries Metrics Hierarchical               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:14:40Z`                                 |
| Updated @ | `2026-12-04T03:51:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1313) |

-----

# 分层预测的一致性指标

> **层级预测系列**：[分层
> 分组序列的组织方式](1232_ML_Tasks_TimeSeries_Data_Hierarchy.md)（数据与汇总矩阵）→
> [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)（协调方法）→
> [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)（评估）。

分层（层级）时间序列（总量 → 品类 → SKU；全国 → 区域 →
门店）有两个评估层面：①**精度**——各层预测有多准；②**一致性（coherence）**——各层预测是否满足汇总约束（下层之和等于上层）。独立预测通常**不一致**，协调之后保证一致，并往往提高精度。评估时要**同时报告各层精度、整体精度、一致性及协调的改进**，避免只看底层或只看总量。方法见
[层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)，数据组织见 [分层
分组序列的组织方式](1232_ML_Tasks_TimeSeries_Data_Hierarchy.md)。

## 一致性（Coherence）的定义

汇总矩阵 $\\mathbf S$，最底层序列 $\\mathbf b\_t$，所有节点 $\\mathbf y\_t=\\mathbf
S\\mathbf b\_t$。预测 $\\hat{\\mathbf y}\_h$ 是**一致的**当且仅当存在 $\\hat{\\mathbf
b}\_h$ 使 $\\hat{\\mathbf y}\_h=\\mathbf S\\hat{\\mathbf b}\_h$。度量不一致程度：

$$ \\text{Incoherence}(h)=\\bigl\\lVert\\hat{\\mathbf y}*h-\\mathbf
S\\mathbf G\\hat{\\mathbf y}*h\\bigr\\rVert,\\qquad \\text{或对每个汇总节点：}\\
\\Bigl\\lvert\\hat y*{\\text{parent}}-\\sum*{c\\in\\text{children}}\\hat
y\_c\\Bigr\\rvert $$

其中：

  - $\\mathbf G\\hat{\\mathbf y}\_h$：把基础预测映射到最底层的某种方式（如仅取底层预测、或 OLS 投影）；
  - 第一项衡量基础预测与其"一致化版本"之间的距离；第二项是**逐节点的汇总残差**（父节点预测与子节点预测之和的差）；
  - 协调后的预测此值严格为 0（数值误差内）。

| 指标                        | 说明                              |
| ------------------------- | ------------------------------- |
| **汇总残差（aggregation gap）** | 父节点预测与子节点预测之和的差，对各节点各步取平均/最大值   |
| **一致性比例**                 | 满足约束（在容差内）的节点所占比例               |
| **协调距离**                  | 基础预测到协调预测的平均调整量（越小说明基础预测本就接近一致） |

## 精度评估：分层汇报

``` mermaid
flowchart TD
    A["分层预测评估"] --> B["按层汇报 总量 中间层 底层"]
    A --> C["整体汇总 加权"]
    A --> D["协调前后对比 改善 比例"]
    A --> E["一致性 汇总残差"]
    B --> F["找出 哪一层受益 或 受损"]
    D --> F
```

图中：精度要分层、整体、前后对比三个视角，再加一致性。结论：协调通常使**中间层与底层**受益，总量层可能略有变化，必须逐层观察。

| 评估方式                 | 做法                                                                                                                |
| -------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **按层报告**             | 对每一层（总量、区域、品类、SKU）分别计算 MASE/RMSSE/WQL，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)           |
| **整体汇总**             | 对所有节点汇总：直接平均（所有序列等权，底层序列数量多会主导）；或**按层先平均再跨层平均**；或按业务权重加权                                                          |
| **相对基础预测的改善**        | $\\text{Skill}=1-\\dfrac{\\text{Err}(\\text{协调})}{\\text{Err}(\\text{基础})}$，按层                                    |
| **WRMSSE**           | M5：按各序列销售额加权的 RMSSE，覆盖 12 个聚合层                                                                                    |
| **GMRAE / 几何平均相对误差** | 对基础/基准模型相对化后几何平均，抗尺度                                                                                              |
| **概率层级**             | 对各节点用 CRPS/WQL，见 [分位数损失 覆盖率 与 CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；多变量联合用能量得分/Variogram 得分 |

**汇总权重的选择**会改变结论：

| 加权方式     | 偏向                    |
| -------- | --------------------- |
| 所有节点等权   | 底层（节点最多）              |
| 每层等权     | 各层同等重要                |
| 按销量/收入加权 | 业务价值高的节点（M5 的 WRMSSE） |

必须事先声明权重方案。

## 协调是否"免费"提高精度

协调方法的理论保证：**在基础预测无偏的条件下，MinT 的协调预测在均方误差意义上不劣于基础预测**。但：

| 情形       | 说明                                                                        |
| -------- | ------------------------------------------------------------------------- |
| 基础预测有偏   | 协调可能把某层的偏差传播到其他层，改善不保证                                                    |
| 协方差估计差   | MinT 对 $\\mathbf W\_h$ 估计敏感，用收缩估计                                         |
| 层间预测质量悬殊 | 底层很差、总量很好时，自底向上会拖累总量                                                      |
| 非负约束     | 协调后产生负值需 NNLS                                                             |
| 概率预测     | 需要对样本路径协调，见 [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md) |

因此要**实测**：协调 vs 不协调，逐层对比，并检验改善是否显著，见 [基线对比与显著性检验
Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## 代码

``` python
import numpy as np

def aggregation_gap(Y_hat, S):
    """Y_hat: (n_nodes, H) 所有节点预测；S: (n_nodes, n_bottom)
    底层预测取最后 n_bottom 行，检查 S @ b 与 Y_hat 的差。"""
    nb = S.shape[1]
    b = Y_hat[-nb:]
    return np.abs(Y_hat - S @ b)                       # (n_nodes, H) 逐节点汇总残差

def per_level_error(err_by_node, level_of_node):
    out = {}
    for lvl in sorted(set(level_of_node)):
        idx = [i for i, l in enumerate(level_of_node) if l == lvl]
        out[lvl] = float(np.mean(err_by_node[idx]))
    return out

def skill(err_rec, err_base):
    return 1 - err_rec / err_base                       # >0 表示协调后更好

# 典型流程：对每个预测起点，得到基础预测 → 协调 → 逐节点误差 → 按层平均 → 对比
```

## 实务建议

1.  **先把基础预测做好**，协调不能凭空变好，见 [LightGBM
    全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)；
2.  评估三件套：**一致性（应为 0）**、**按层精度**、**协调相对基础的改善**；
3.  用**滚动起点**多折评估，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
4.  业务系统（库存、预算）通常**要求一致性**，即使精度提升不显著也值得协调；
5.  概率层级预测要保证**一致的分布**，评估对 CRPS 并检查覆盖率，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
6.  层级频繁变化（新品、关店）时更新 $\\mathbf S$ 并重新评估。

## Reference

  - [Wickramasuriya, Athanasopoulos, Hyndman, Optimal forecast
    reconciliation for hierarchical and grouped time series through
    trace minimization
    (JASA, 2019)](https://doi.org/10.1080/01621459.2018.1448825)
  - [Panagiotelis, Athanasopoulos, Gamakumara, Hyndman, Forecast
    reconciliation: A geometric view with new insights on bias
    correction
    (IJF, 2021)](https://doi.org/10.1016/j.ijforecast.2020.06.004)
  - [Panagiotelis, Gamakumara, Athanasopoulos, Hyndman, Probabilistic
    forecast reconciliation: Properties, evaluation and score
    optimisation
    (EJOR, 2023)](https://doi.org/10.1016/j.ejor.2022.07.040)
  - [Forecasting: Principles and Practice - Forecasting hierarchical and
    grouped time series](https://otexts.com/fpp3/hierarchical.html)
