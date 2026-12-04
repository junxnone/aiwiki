-----

| Title     | ML Tasks TimeSeries ML CatBoost                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:15:13Z`                                 |
| Updated @ | `2026-12-04T10:15:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1428) |

-----

# CatBoost 预测

**CatBoost**（Yandex，2017/2018）是另一个主流 GBDT 实现，两个标志性设计：**有序提升（ordered
boosting）**——解决梯度估计中的**预测偏移（prediction shift）**；**有序目标统计（ordered target
statistics）**——**原生、防泄漏地处理类别特征**，并用**对称（oblivious）树**作为基学习器。对**类别多、样本不大、希望少调参**的时序预测（零售门店-商品、设备型号、地区）特别友好。本文说明它的核心机制、与
XGBoost/LightGBM 的差异、在时序中的用法与注意。对比见 [XGBoost
时序实战](1427_ML_Tasks_TimeSeries_ML_XGBoost.md)、[LightGBM
全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)。

## 有序目标统计：类别特征的防泄漏编码

对类别特征，CatBoost 随机排列样本，对第 $k$ 个样本的编码只用**排在它前面**的同类样本：

$$ \\hat x\_k=\\frac{\\sum\_{j\<k}\\mathbb
1\[c\_j=c\_k\],y\_j+a,p}{\\sum\_{j\<k}\\mathbb 1\[c\_j=c\_k\]+a} $$

其中 $c\_j$ 为样本 $j$ 的类别值，$y\_j$ 为目标，$p$ 为先验（全局均值），$a\>0$
为先验权重；分子分母都**只含排列中早于 $k$
的样本**，因此不会把样本自己的目标泄漏进自己的编码。与
[目标编码与类别特征](1425_ML_Tasks_TimeSeries_ML_TargetEncoding.md)
的"扩展均值"思想一致——**区别在于排列是随机的，不是真实时间顺序**。

**时序注意**：对时序数据，应让 CatBoost
的排列**对应时间顺序**（`has_time=True`，按数据行顺序作为"时间"），否则编码可能用到"未来"样本。设置
`has_time=True` 时不打乱，保证只用过去。

CatBoost 还会自动生成**类别特征的组合**（贪心构造特征交叉，如"门店×星期"），自动捕捉交互。

## 有序提升与对称树

| 机制                 | 说明                                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------------------- |
| **预测偏移**           | 标准 GBDT 用同一批样本既算梯度又拟合树，造成梯度的条件分布偏离，导致过拟合；CatBoost 的**有序提升**为每个样本使用"**不含该样本**训练的模型"来计算其梯度（实现上用排列与多个支持模型） |
| **对称（oblivious）树** | 同一层所有节点使用**相同的分裂条件**，树是平衡的；预测只需查表，**推理极快**，且是强正则（限制了表达形态，抗过拟合）                                          |
| 对齐的缺点              | 对强交互/局部结构不如 leaf-wise 灵活                                                                                |

``` mermaid
flowchart LR
    A["训练样本 加 时间顺序"] --> B["有序目标统计 编码类别特征"]
    A --> C["有序提升 无偏梯度"]
    B --> D["对称树 集成"]
    C --> D
    D --> E["预测 快速查表"]
```

图中：有序目标统计处理类别，有序提升处理梯度偏移，对称树集成。结论：CatBoost 的"默认参数就不错"来自这些**内置的防过拟合设计**。

## 对比

| 维度      | CatBoost             | XGBoost | LightGBM                     |
| ------- | -------------------- | ------- | ---------------------------- |
| 类别特征    | **原生、防泄漏，最强**        | 需编码     | 原生，基于梯度统计，可能过拟合              |
| 默认超参稳健性 | **高**                | 中       | 中（leaf-wise 需调 `num_leaves`） |
| 训练速度    | 中（CPU 较慢，GPU 快）      | 中       | **快**                        |
| 推理速度    | **极快（对称树）**          | 中       | 中                            |
| 小样本     | **好**（有序提升）          | 中       | 易过拟合                         |
| 过拟合检测   | 内置 `od_type`（过拟合检测器） | 早停      | 早停                           |
| 多分位数    | `MultiQuantile` 一次训练 | 多模型     | 多模型                          |
| 缺失值     | 内置处理                 | 内置      | 内置                           |
| 生态      | 与 Yandex 生态、可导出      | 最广      | 广                            |

## 在时序预测中的使用

| 要点       | 做法                                                                                                        |
| -------- | --------------------------------------------------------------------------------------------------------- |
| **特征**   | 滞后、滚动、日历、价格、促销；**类别列**（序列 ID、门店、品类、星期）直接以类别传入，见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md) |
| **时间顺序** | 数据按时间排序，设 `has_time=True`（或传入时间戳列），保证有序统计只用过去                                                             |
| **损失**   | `RMSE`、`MAE`、`Tweedie`、`Poisson`、`Quantile`、**`MultiQuantile`**（一次训练多个分位数）、`Huber`                        |
| **趋势外推** | 同样不外推，用差分/比率目标，见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)                                |
| **多步策略** | 直接或递归，见 [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)；CatBoost 的多输出（MultiRMSE）可一次预测多步（MIMO）       |
| **验证**   | 时序验证集 + 过拟合检测器 + 早停                                                                                       |
| **冷启动**  | 新类别回退到先验                                                                                                  |
| **全局模型** | 序列 ID 作为类别特征，学习个体效应，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)                             |

## 关键参数

| 参数                             | 说明                                    | 建议                          |
| ------------------------------ | ------------------------------------- | --------------------------- |
| `iterations` + `learning_rate` | 树数与步长                                 | 1000~~5000 + 0.03~~0.1 + 早停 |
| `depth`                        | 对称树深度                                 | 4\~8（默认 6）                  |
| `l2_leaf_reg`                  | 叶 $L\_2$ 正则                           | 3\~30                       |
| `cat_features`                 | 类别特征列                                 | 指定                          |
| `one_hot_max_size`             | 低基数用独热                                | 默认 2                        |
| `border_count`                 | 数值特征分桶                                | 默认 254                      |
| `bootstrap_type`/`subsample`   | 采样                                    | Bernoulli 0.7\~0.9          |
| `loss_function`                | 见上                                    |                             |
| `has_time`                     | 时间有序                                  | **时序必设**                    |
| `grow_policy`                  | SymmetricTree / Depthwise / Lossguide | 默认对称                        |

## 局限与建议

| 局限                 | 说明                      |
| ------------------ | ----------------------- |
| CPU 训练较慢，特别是类别组合多时 | 用 GPU 或限制组合             |
| 对称树表达力有限           | 强局部结构场景用 LightGBM       |
| 内存占用               | 类别统计较大                  |
| 有序统计的随机排列          | 与真实时间顺序不同，务必 `has_time` |
| 与其他库不同的 API/默认值    | 对比时统一设置                 |

实务建议：

1.  类别多、样本不大、要快上线：**优先试 CatBoost**；
2.  与 LightGBM、XGBoost 做公平对比（统一特征、预算、时序验证），见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
3.  利用 `MultiQuantile` 得到分位数，再做共形校准，见 [分位数回归与
    NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)；
4.  保存模型与特征清单，确保线上线下一致，见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)；
5.  用 SHAP 做解释，见 [SHAP 与时序可解释](1424_ML_Tasks_TimeSeries_ML_SHAP.md)。

## Reference

  - [Prokhorenkova et al., CatBoost: unbiased boosting with categorical
    features (NeurIPS 2018,
    arXiv 1706.09516)](https://arxiv.org/abs/1706.09516)
  - [Dorogush, Ershov, Gulin, CatBoost: gradient boosting with
    categorical features support (2018,
    arXiv 1810.11363)](https://arxiv.org/abs/1810.11363)
  - [CatBoost 文档](https://catboost.ai/docs/)
  - [Micci-Barreca, A Preprocessing Scheme for High-Cardinality
    Categorical Attributes (SIGKDD
    Explorations, 2001)](https://doi.org/10.1145/507533.507538)
