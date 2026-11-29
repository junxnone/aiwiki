-----

| Title     | ML AutoML Tools                                       |
| --------- | ----------------------------------------------------- |
| Created @ | `2023-06-17T16:50:45Z`                                |
| Updated @ | `2026-11-29T12:26:13Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/427) |

-----

# AutoML Tools

  - AutoML
  - HPO
  - ...

AutoML 工具把「特征工程、模型选择、超参数优化、结构搜索」自动化。

## 常用工具

| 工具     | 功能                | 文章                                                |
| ------ | ----------------- | ------------------------------------------------- |
| NNI    | 特征工程、HPO、NAS、模型压缩 | [NNI](0016_ML_AutoML_Tools_NNI.md)                |
| SigOpt | 贝叶斯优化类的超参数服务      | [UseCase](0141_ML_AutoML_Tools_SIGOPT_UseCase.md) |
| Optuna | 超参数优化库            | [Optuna](0486_x_Optuna.md)                        |

## 超参数优化方法

| 方法    | 文章                                                                                                       |
| ----- | -------------------------------------------------------------------------------------------------------- |
| 网格搜索  | [Grid Search](0205_ML_AutoML_HPO_GridSearch.md)                                                          |
| 随机搜索  | [Random Search](0204_ML_AutoML_HPO_RandomSearch.md)                                                      |
| 贝叶斯优化 | [BO](0022_ML_AutoML_HPO_BO.md)、[SMAC](0220_ML_AutoML_HPO_BO_SMAC.md)、[TPE](0221_ML_AutoML_HPO_BO_TPE.md) |
| 结构搜索  | [Search Space](0392_ML_AutoML_NAS_SearchSpace.md)、[NAS Metrics](0394_ML_AutoML_NAS_Metrics.md)           |

表中：对比结论：先用随机搜索得到基线，训练代价高时再用贝叶斯优化类工具；概念见
[Hyperparameter](0368_ML_Arch_HP.md)。
