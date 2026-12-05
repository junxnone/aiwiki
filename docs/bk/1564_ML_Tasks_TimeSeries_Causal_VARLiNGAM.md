-----

| Title     | ML Tasks TimeSeries Causal VARLiNGAM                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:15:11Z`                                 |
| Updated @ | `2026-12-05T05:15:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1564) |

-----

# VAR-LiNGAM

**VAR-LiNGAM** 把 **VAR 向量自回归**与
**LiNGAM（线性非高斯无环模型）**结合，用于识别**同期（瞬时）因果方向**。传统格兰杰因果只能识别**滞后**关系；而
**LiNGAM**
利用**噪声的非高斯性**，在线性模型下让**因果方向可识别**（高斯情形下只能识别到马尔可夫等价类）。VAR-LiNGAM
因此能同时给出**瞬时因果图**与**滞后因果效应**。

## 模型

$$ x\_t=B\_0x\_t+\\sum\_{\\tau=1}^{p}B\_\\tau x\_{t-\\tau}+e\_t $$

其中：

  - $x\_t\\in\\mathbb{R}^{d}$：$d$
    个变量；$B\_0$：**瞬时**因果系数矩阵，可通过变量重排成**严格下三角**（因果顺序）——即瞬时因果是**有向无环**的
  - $B\_\\tau$：滞后 $\\tau$ 的因果系数；$p$：滞后阶数
  - $e\_t$：**相互独立且非高斯**的外生噪声——这是方向可识别的关键假设

求解：$x\_t=(I-B\_0)^{-1}\\bigl(\\sum\_\\tau B\_\\tau
x\_{t-\\tau}+e\_t\\bigr)$，即约化形式的 VAR，其残差是 $e\_t$ 的线性混合。

## 两步估计

``` mermaid
flowchart LR
    X["时序 x_t"] --> V["拟合 VAR 得到残差 n_t 和系数 M_tau"]
    V --> L["对残差做 LiNGAM ICA 估计 B_0 和因果顺序"]
    L --> B["B_tau = (I - B_0) M_tau"]
```

图中：先拟合普通 VAR，得到残差 $n\_t=(I-B\_0)^{-1}e\_t$ 与约化系数 $M\_\\tau$；再对残差做
LiNGAM（基于独立成分分析或 DirectLiNGAM）估计 $B\_0$ 与因果顺序；最后由
$B\_\\tau=(I-B\_0)M\_\\tau$ 恢复滞后因果系数。结论：瞬时与滞后效应被分开估计。

## 假设与局限

| 假设    | 说明                        |
| ----- | ------------------------- |
| 线性    | 因果关系为线性                   |
| 非高斯噪声 | 噪声至多一个为高斯；**高斯噪声下方向不可识别** |
| 无环瞬时图 | 同期因果无反馈环                  |
| 因果充分性 | 无未观测共同原因                  |
| 平稳    | 参数不随时间变                   |

## 与其他方法对比

| 方法                                                 | 瞬时因果     | 非线性    | 备注                                                              |
| -------------------------------------------------- | -------- | ------ | --------------------------------------------------------------- |
| 格兰杰因果                                              | 否        | 否（可扩展） | 见 [格兰杰因果进阶](1561_ML_Tasks_TimeSeries_Causal_GrangerAdvanced.md) |
| [PCMCI+](1562_ML_Tasks_TimeSeries_Causal_PCMCI.md) | 是（只到等价类） | 可选     | 不依赖非高斯                                                          |
| VAR-LiNGAM                                         | 是（方向可识别） | 否      | 依赖非高斯噪声                                                         |
| 神经格兰杰                                              | 否        | 是      | 见 [神经格兰杰](1565_ML_Tasks_TimeSeries_Causal_NeuralGranger.md)     |

## 实践

1.  先检验残差的**非高斯性**（如峰度、Shapiro-Wilk）；若接近高斯，结论不可靠。
2.  工具：`lingam` Python 包的 `VARLiNGAM`；用 bootstrap 评估边的稳定性。
3.  金融收益率有重尾，天然非高斯，是典型应用场景；与 [VAR
    向量自回归](1244_ML_Tasks_TimeSeries_Classical_VAR.md)
    的脉冲响应分析互补，见 [VAR
    脉冲响应](1340_ML_Tasks_TimeSeries_Classical_VARImpulseResponse.md)。

## Reference

  - Hyvärinen, Zhang, Shimizu & Hoyer, *Estimation of a Structural
    Vector Autoregression Model Using Non-Gaussianity*, JMLR, 2010
  - Shimizu et al., *A Linear Non-Gaussian Acyclic Model for Causal
    Discovery*, JMLR, 2006
  - Shimizu et al., *DirectLiNGAM: A Direct Method for Learning a Linear
    Non-Gaussian Structural Equation Model*, JMLR, 2011
