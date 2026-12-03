-----

| Title     | ML Tasks TimeSeries Deep HPOOptuna                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:53:24Z`                                 |
| Updated @ | `2026-12-03T03:53:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1276) |

-----

# 超参数搜索与 Optuna

深度时序模型的超参数（学习率、回看窗口、隐藏维度、层数、dropout、patch
长度……）数量多，且对精度影响显著。**手动试错**既慢又不可复现；**网格搜索**在高维空间里代价爆炸。**自动超参数优化（HPO）**——尤其是
**Optuna** 提供的贝叶斯优化（TPE）+ 剪枝——是性价比最高的做法。需要特别强调：时序的 HPO
必须用**时间顺序**的验证，否则调出来的超参是"泄漏"出来的，见
[时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)。

## 搜索策略对比

| 策略                   | 做法                   | 优点                                 | 缺点             |
| -------------------- | -------------------- | ---------------------------------- | -------------- |
| 网格搜索                 | 枚举所有组合               | 简单、全覆盖                             | 组合爆炸；浪费在不重要参数上 |
| **随机搜索**             | 在空间里随机采样             | 高维下比网格更高效（Bergstra & Bengio, 2012） | 不利用历史          |
| **贝叶斯优化（TPE / GP）**  | 用代理模型预测哪里更优，采样更有希望的点 | 样本效率高                              | 并行度、条件空间需处理    |
| **进化 / CMA-ES**      | 种群搜索                 | 连续参数强                              | 评估次数多          |
| **Hyperband / ASHA** | 多保真度：早期淘汰差的试验        | 省算力                                | 需要可中间评估        |
| **PBT**              | 训练中动态调整超参            | 联合优化                               | 实现复杂           |
| **BOHB**             | 贝叶斯 + Hyperband      | 兼顾                                 |                |

``` mermaid
flowchart TD
    S["定义搜索空间 与 目标指标"] --> T["Optuna 采样一组超参 TPE"]
    T --> R["训练 若干 epoch"]
    R --> V["时序验证集 评估"]
    V --> P{"剪枝 中间指标差"}
    P -- "是" --> X["提前终止该试验"]
    P -- "否" --> F["完成并记录结果"]
    X --> T
    F --> T
    F --> B["最优超参 重训 测试集评估"]
```

图中：采样 → 训练 → 评估 → 判断是否剪枝 → 反馈给采样器。结论：Optuna
同时用**贝叶斯采样**与**剪枝**节省算力，最后用最优超参在训练+验证上重训并在测试集上评估一次。

## TPE 的思想

Tree-structured Parzen Estimator 将观测分为"好"（损失低于某分位
$\\gamma$）与"坏"两组，分别建模密度 $\\ell(x)$ 与
$g(x)$，选择使下式最大的点作为下一次采样：

$$ x^{\*}=\\arg\\max\_{x}\\ \\frac{\\ell(x)}{g(x)} $$

其中：

  - $x$：一组超参数；
  - $\\ell(x)$：好试验中超参的分布密度；$g(x)$：差试验中的分布密度；
  - 比值大意味着"在好试验里常见、在差试验里少见"，即更有希望的区域；
  - 相比高斯过程，TPE 天然支持**离散、条件**搜索空间（如只有选了 Transformer 才有 `n_heads`）。

## 时序模型常见搜索空间

| 超参           | 范围                    | 尺度                                                                                         |
| ------------ | --------------------- | ------------------------------------------------------------------------------------------ |
| 学习率          | $10^{-5}\\sim10^{-2}$ | **对数**                                                                                     |
| 回看窗口 $L$     | ${H,2H,4H,\\dots}$    | 离散，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)                          |
| 隐藏维度         | 32\~512               | 对数/离散                                                                                      |
| 层数           | 1\~6                  | 整数                                                                                         |
| dropout      | 0\~0.5                | 线性                                                                                         |
| weight decay | $10^{-6}\\sim10^{-1}$ | 对数                                                                                         |
| patch 长度/步长  | 8\~64                 | 离散，见 [Token 化 点 token patch token 变量 token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md) |
| 批大小          | 16\~256               | 对数                                                                                         |
| 损失/归一化       | 分类变量                  | RevIN 开关                                                                                   |

## 代码

``` python
import optuna, torch

def objective(trial):
    cfg = dict(
        lr=trial.suggest_float("lr", 1e-5, 1e-2, log=True),
        d_model=trial.suggest_categorical("d_model", [64, 128, 256]),
        n_layers=trial.suggest_int("n_layers", 1, 4),
        dropout=trial.suggest_float("dropout", 0.0, 0.5),
        lookback=trial.suggest_categorical("lookback", [96, 192, 336, 512]),
    )
    model, opt = build(cfg)
    for epoch in range(30):
        train_one_epoch(model, opt, cfg)
        val = evaluate(model, val_loader(cfg["lookback"]))             # 时间上靠后的验证集
        trial.report(val, epoch)
        if trial.should_prune():                                       # 中间结果差就剪枝
            raise optuna.TrialPruned()
    return val

study = optuna.create_study(direction="minimize", sampler=optuna.samplers.TPESampler(seed=0),
                            pruner=optuna.pruners.MedianPruner(n_warmup_steps=5))
study.optimize(objective, n_trials=60, timeout=3600)
print(study.best_params, study.best_value)
optuna.importance.get_param_importances(study)                         # 哪些超参重要
```

## 时序 HPO 的注意事项

1.  **验证集用时间靠后的一段**或滚动起点多折，不要随机划分，见
    [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)；
2.  **测试集不参与搜索**，最终只用一次；
3.  用**多个 cutoff 的平均**降低对单一时段的过拟合，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
4.  搜索指标与业务指标一致（如 MASE、WQL），见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)；
5.  固定随机种子，重要结论用多个种子复核，见
    [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)；
6.  **公平比较**：所有对比模型给**相同的搜索预算**，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
7.  先**粗搜**（大范围、少 epoch + 剪枝），再**细搜**（缩小范围）；
8.  多目标（精度 vs 延迟/参数量）用 Optuna 的多目标优化，见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)；
9.  学习率调度/早停设置也属于超参，见
    [学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md)。

## 其他工具

| 工具                        | 特点                                                                                            |
| ------------------------- | --------------------------------------------------------------------------------------------- |
| **Optuna**                | Python，TPE/CMA-ES，剪枝，可视化，分布式                                                                  |
| Ray Tune                  | 分布式调度，集成 ASHA/PBT，Nixtla NeuralForecast 支持                                                    |
| Hyperopt                  | 经典 TPE                                                                                        |
| W\&B Sweeps / MLflow      | 实验跟踪 + 搜索                                                                                     |
| NeuralForecast `Auto*` 模型 | 内置 Optuna/Ray 搜索，见 [statsforecast 与 NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md) |

## Reference

  - [Akiba et al., Optuna: A Next-generation Hyperparameter Optimization
    Framework (KDD 2019,
    arXiv 1907.10902)](https://arxiv.org/abs/1907.10902)
  - [Bergstra et al., Algorithms for Hyper-Parameter Optimization
    (NeurIPS 2011)](https://papers.nips.cc/paper/2011/hash/86e8f7ab32cfd12577bc2619bc635690-Abstract.html)
  - [Bergstra & Bengio, Random Search for Hyper-Parameter Optimization
    (JMLR, 2012)](https://jmlr.org/papers/v13/bergstra12a.html)
  - [Li et al., Hyperband
    (JMLR, 2018)](https://jmlr.org/papers/v18/16-558.html)
