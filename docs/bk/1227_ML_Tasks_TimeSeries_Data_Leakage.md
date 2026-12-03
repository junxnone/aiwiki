-----

| Title     | ML Tasks TimeSeries Data Leakage                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:19:00Z`                                 |
| Updated @ | `2026-12-03T03:19:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1227) |

-----

# 数据泄漏与前视偏差

**数据泄漏**（data
leakage）指训练或评估时，模型**接触到了上线后不可能获得的信息**。时间序列里最典型的形式是**前视偏差**（look-ahead
bias）：用到了预测时刻**之后**的数据。它会让离线指标漂亮得离谱，上线后却一落千丈——这是时间序列项目失败的头号原因。本文系统梳理泄漏的来源与检查方法。切分见
[时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)、[滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 核心原则

在每一个预测时刻 $t$，模型可用的信息只能是**时刻 $t$ 之前（含当时已知）的数据**，且是**当时真实可得的版本**。预测起点 $t$
的输入特征 $\\mathbf x\_t$ 必须只由信息集 $\\mathcal F\_t$ 构造：

$$ \\mathbf x\_t=g(\\mathcal F\_t),\\qquad \\mathcal F\_t={\\text{到时刻
}t\\text{ 已知的观测与外生信息}} $$

其中：

  - $t$：预测起点（"现在"）；
  - $\\mathcal F\_t$：到 $t$ 为止当时已经可获得的全部信息（含**当时的数据版本**，不是日后修订的版本）；
  - $g$：特征构造函数；任何让 $g$ 依赖 $\\mathcal F\_{t'}$（$t'\>t$）的操作都是泄漏。

## 泄漏的常见来源

``` mermaid
flowchart TD
    L["泄漏来源"] --> A["特征构造 滚动统计窗口包含未来 滞后不足 使用未来协变量"]
    L --> B["预处理 全量归一化 全量填补 全量平滑"]
    L --> C["数据切分 随机切分 时间重叠 同一实体跨集"]
    L --> D["目标相关 目标编码 全量统计"]
    L --> E["模型选择 在测试集上调参 选 epoch 阈值"]
    L --> F["数据版本 使用事后修订的数据 复权价格"]
```

图中：六类来源，覆盖从特征到评估的全流程。结论：泄漏不是只发生在一个地方，**每一步都要检查**。

### 1\. 特征构造

| 错误                                     | 正确做法                                                                                                                      |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| 滚动均值用 `rolling(7, center=True)`（窗口含未来） | 用**因果窗口** `rolling(7)`，并 `shift(1)` 保证不含当前待预测值                                                                            |
| 预测 $h=7$ 步，特征用了 $y\_{t+3}$             | 滞后至少为 $h$（直接策略），见 [滑窗与多步预测四种策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)                                                 |
| 把"未来的实际气温"作为特征，上线只有预报                  | 训练也用**当时的预报值**，见 [单变量 多变量 与协变量](1198_ML_Tasks_TimeSeries_Intro_Variates.md)                                               |
| 预测销量时使用当天才可知的同日客流                      | 确认该变量在预测时刻已知                                                                                                              |
| 双侧平滑/插值（线性插值使用右端点）                     | 用因果滤波，见 [自适应滤波与平滑](1217_ML_Tasks_TimeSeries_Math_AdaptiveFilter.md)、[缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md) |

### 2\. 预处理泄漏

在**切分之前**用**全数据**计算的任何统计量都会泄漏：

``` python
# 错误：先对全数据标准化，再切分
scaler = StandardScaler().fit(df)                # 均值方差包含测试期
df_scaled = scaler.transform(df)
train, test = df_scaled[:n], df_scaled[n:]

# 正确：只用训练集拟合
scaler = StandardScaler().fit(train)
train_s, test_s = scaler.transform(train), scaler.transform(test)
```

同理：缺失值填补的均值、异常值阈值、PCA、特征选择、目标编码，**都要在训练集上拟合，再应用到测试集**；Pipeline
与交叉验证内部要重复这一过程，见
[数据归一化](0251_ML_PreP_DataNorm.md)、[RevIN
可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。

### 3\. 切分泄漏

| 错误                   | 说明                                                                       |
| -------------------- | ------------------------------------------------------------------------ |
| **随机划分**训练/测试        | 相邻时间点高度相关，等于用"邻居"预测邻居，指标虚高                                               |
| 窗口样本重叠               | 滑窗样本的输入/标签与测试集重叠；训练与测试之间应留**间隔（gap/embargo）**                            |
| **同一实体跨集**（患者、设备、门店） | 个体特征泄漏，见 [医疗信号 ECG EEG 分类](1204_ML_Tasks_TimeSeries_Scenario_Medical.md) |
| 交叉验证用普通 K 折          | 应用时间序列专用的滚动起点，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md) |
| 多条序列同一时间点跨集          | 全局模型训练期看到了测试期的"同时刻"其他序列                                                  |

### 4\. 目标/统计泄漏

  - 目标编码（类别的目标均值）用了全数据；
  - 对每条序列做"全历史均值"作为静态特征，却包含测试期；
  - 层级预测中用上层（含测试期）汇总值做下层特征。

### 5\. 模型选择泄漏

  - 在**测试集**上调超参数、选 epoch、选阈值（包括异常检测里的阈值）；
  - 报告"最佳 epoch 的测试指标"；
  - 反复在同一测试集上比较、挑选最好者（选择偏差）。应保留一个**从不参与任何决策**的最终测试期。

### 6\. 数据版本泄漏

  - 经济数据会被**事后修订**（GDP 初值与终值）；财务数据有披露延迟；价格有**复权**；
  - 训练用的是"今天看到的历史"，而预测时刻看到的是"当时的版本"；
  - 解决：保存**数据快照**（vintage / as-of），做 point-in-time 数据集。

## 检查清单

| 检查     | 方法                                                                                 |
| ------ | ---------------------------------------------------------------------------------- |
| 未来信息   | 对每个特征问："预测起点 $t$ 时，这个值我已经知道吗？"                                                     |
| 切分     | 训练期严格早于验证期，验证期早于测试期；有间隔                                                            |
| 预处理    | 所有拟合都在训练集内，放进 Pipeline                                                             |
| 指标过好   | 比基线好得**离谱**（如 MAPE 从 20% 到 1%）→ 先怀疑泄漏                                              |
| 特征重要性  | 某个特征重要性异常高 → 检查是否含目标信息                                                             |
| 随机打乱标签 | 打乱目标后性能仍好 → 泄漏                                                                     |
| 上线对比   | 影子模式运行，比较线上与离线指标，见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md) |

## 泄漏的症状

1.  离线结果好得离谱，而季节朴素基线明显更差；
2.  加入了"未来"特征后性能暴涨；
3.  上线后指标远低于离线；
4.  训练集与测试集误差几乎相等且都极低；
5.  特征重要性被某个看似合理但实则含未来信息的特征垄断。

## 一个典型例子：滚动统计

``` python
# 预测第 t 天的销量 y_t，特征用"近 7 天平均"

# 错误：窗口居中，包含 t 之后的数据
df["ma7"] = df["y"].rolling(7, center=True).mean()

# 错误：窗口包含当天 y_t 本身（样本行的目标就是 y_t）
df["ma7"] = df["y"].rolling(7).mean()

# 正确：先 shift(1) 再 rolling，确保只用 t-1 及更早的值
df["ma7"] = df["y"].shift(1).rolling(7).mean()
```

关键是：构造特征时，**样本行的目标是 $y\_t$，则特征只能来自 $t-1$ 及更早**（对 $h$ 步直接预测，来自 $t-h$
及更早）。

## 在不同模型里的体现

  - GBDT：特征表构造时最容易泄漏，见 [滞后 滚动 日历
    傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
  - 深度模型：归一化统计量、窗口切分；RevIN 在**窗口内**计算统计量，避免全局泄漏；
  - 基础模型：预训练语料可能包含测试集（**训练-测试污染**），评估基准要核查，见 [零样本评估与基准
    GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)；
  - 异常检测：阈值在测试集上调、点调整评估，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## Reference

  - [Kaufman et al., Leakage in data mining: Formulation, detection, and
    avoidance (ACM TKDD, 2012)](https://doi.org/10.1145/2382577.2382579)
  - [Bergmeir & Benítez, On the use of cross-validation for time series
    predictor evaluation (Information
    Sciences, 2012)](https://doi.org/10.1016/j.ins.2011.12.028)
  - [Forecasting: Principles and Practice - Evaluating forecast
    accuracy](https://otexts.com/fpp3/accuracy.html)
