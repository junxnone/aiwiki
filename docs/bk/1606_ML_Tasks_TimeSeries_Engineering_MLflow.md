-----

| Title     | ML Tasks TimeSeries Engineering MLflow                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:30:05Z`                                 |
| Updated @ | `2026-12-05T05:30:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1606) |

-----

# MLflow 实验追踪

时序项目的实验**组合爆炸**：数据版本 × 回看窗口 × 模型 × 超参数 × 随机种子 ×
评估窗口。靠文件名和表格管理很快失控，导致"**哪个结果对应哪份代码、哪份数据、哪组参数**"无法复现。**MLflow**
是开源的 ML 生命周期平台，其 **Tracking** 组件记录每次运行的**参数、指标、产物与环境**，是实验可复现的基础。

## 核心概念

| 概念         | 含义                                |
| ---------- | --------------------------------- |
| Experiment | 一组相关运行（如"电力负荷预测"）                 |
| Run        | 一次训练/评估，记录参数、指标、标签、产物             |
| Parameters | 超参数、窗口长度、种子（键值，一次）                |
| Metrics    | 随步数变化的指标（可记录时间序列，如每个 epoch 的验证误差） |
| Artifacts  | 模型文件、图表、预测结果、环境文件                 |
| Tags       | 自定义元数据（数据版本、Git 提交、负责人）           |

## 最小用法

``` python
import mlflow

mlflow.set_experiment("load-forecast")
with mlflow.start_run(run_name="patchtst-L336"):
    mlflow.log_params({"model": "PatchTST", "lookback": 336, "horizon": 96, "seed": 42})
    for epoch in range(epochs):
        mlflow.log_metric("val_mae", val_mae, step=epoch)
    mlflow.log_metric("test_mae", test_mae)
    mlflow.log_artifact("forecast_plot.png")
    mlflow.set_tag("data_version", "2025-03-01")
```

## 时序项目要记录什么

| 类别   | 必记内容                                | 原因                                                            |
| ---- | ----------------------------------- | ------------------------------------------------------------- |
| 数据   | 数据集版本/哈希、起止时间、**划分点**、预处理（归一化、缺失处理） | 防止数据泄漏与不可比，见 [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md) |
| 评估协议 | 回看窗口、预测步长、**回测起点与折数**、指标定义          | 见 [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)      |
| 随机性  | 种子、是否多种子重复                          | 见 [随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)  |
| 环境   | 代码提交号、依赖版本、硬件                       | 复现与排查                                                         |
| 结果   | 按序列/按步长的指标，而不仅是总体平均                 | 诊断                                                            |

## 与超参数搜索结合

MLflow 与 Optuna 等配合，每个试验作为一个**子运行**（nested run）；父运行汇总最佳结果，见 [超参数搜索与
Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)。

## 注意

1.  **自动记录**（`mlflow.autolog()`）对常见框架方便，但**自定义的回测指标**仍需手动记录。
2.  实验记录要**不可变**：不要覆盖已有运行；结果修正用新运行并打标签说明。
3.  多人协作时部署**集中式跟踪服务器**（数据库 + 对象存储），而不是本地文件。
4.  好的实验管理要连接到**模型注册与上线**，见
    [模型注册与版本](1607_ML_Tasks_TimeSeries_Engineering_ModelRegistry.md)；同类工具还有
    Weights & Biases、DVC、Neptune。

## Reference

  - Zaharia et al., *Accelerating the Machine Learning Lifecycle with
    MLflow*, IEEE Data Engineering Bulletin, 2018
  - MLflow 官方文档：<https://mlflow.org/docs/latest/>
