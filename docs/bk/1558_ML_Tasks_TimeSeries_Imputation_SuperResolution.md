-----

| Title     | ML Tasks TimeSeries Imputation SuperResolution         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:13:05Z`                                 |
| Updated @ | `2026-12-05T05:13:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1558) |

-----

# 时间序列超分辨率

**时间序列超分辨率**从**低采样率**的序列恢复**高采样率**的序列，例如把小时级电表数据恢复为分钟级，把低频传感器信号上采样。它与插补相关——低采样率相当于"规律性的缺失"——但目标是**恢复丢失的高频细节**。与图像超分辨率类似，这是个**不适定问题**：同一条低分辨率序列对应多条合理的高分辨率序列。

## 问题定义

设高分辨率序列 $x\_H\\in\\mathbb{R}^{rT}$，低分辨率序列由\*\*下采样（或平均池化）\*\*得到：

$$ x\_L=D(x\_H),\\ \\ x\_L\[i\]=\\frac1r\\sum\_{j=0}^{r-1}x\_H\[ir+j\]\\
\\ (\\text{平均下采样}),\\qquad \\hat x\_H=f\_\\theta(x\_L),\\ \\
\\min\_\\theta\\ |\\hat x\_H-x\_H|\_1 $$

其中：

  - $r$：超分倍数（如 60 表示从小时到分钟）；$D$：下采样算子（平均、抽取或带抗混叠滤波的抽取）
  - $f\_\\theta$：超分网络；用成对的（低、高）分辨率序列做监督训练
  - **采样定理**限制：若下采样**丢弃了高于奈奎斯特频率的成分**，这部分信息理论上无法精确恢复，见
    [采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)

## 方法

| 方法          | 说明                     | 特点                                                                                 |
| ----------- | ---------------------- | ---------------------------------------------------------------------------------- |
| 插值（线性/样条）   | 无训练                    | 只能平滑，无新增细节，见 [线性与样条插值](1549_ML_Tasks_TimeSeries_Imputation_Interpolation.md)       |
| 卷积/残差超分网络   | 如 1D 版 SRCNN/EDSR，监督训练 | 简单有效，易产生过平滑                                                                        |
| 生成式（GAN/扩散） | 生成与数据分布一致的细节           | 细节逼真，但可能与真值不一致，见 [DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md) |
| 守恒约束        | 要求高分辨率序列平均回到低分辨率序列     | 能量/总量**必须守恒**的场景（用电量、降水）                                                           |
| 多变量引导       | 借助其他**高频**协变量          | 如用高频气象数据引导低频负荷                                                                     |

守恒约束（均值一致性）通常通过**后处理投影**或损失项实现：

$$ \\mathcal{L}\_{\\text{cons}}=\\Bigl|D(\\hat
x\_H)-x\_L\\Bigr|\_2^2,\\qquad \\tilde x\_H=\\hat
x\_H+U\\bigl(x\_L-D(\\hat x\_H)\\bigr) $$

其中：

  - 第一式惩罚"下采样后偏离输入"；第二式把残差通过上采样 $U$ 加回，使 $D(\\tilde x\_H)=x\_L$ 严格成立
  - 守恒对**用电总量、降水量**等累积量尤为重要

## 评估与注意

1.  指标：MAE/RMSE，加上**频谱距离**（高频能量是否合理）与**自相关**保持度，见
    [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。
2.  **不适定性**：生成式方法应给出**多样本**与不确定性，评估要看 CRPS，见
    [CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)。
3.  训练数据的**下采样方式必须与真实低分辨率采集方式一致**（平均 vs 抽取），否则域差异大。
4.  与重采样对齐的工程问题见
    [采样率转换](1385_ML_Tasks_TimeSeries_Data_SampleRateConversion.md)。

## Reference

  - Dong et al., *Image Super-Resolution Using Deep Convolutional
    Networks*, IEEE TPAMI, 2016（SRCNN）
  - Li et al., *Time series super-resolution / generative
    approaches*（请以具体论文检索，方法随应用差异大）
  - Oppenheim & Schafer, *Discrete-Time Signal Processing*, Pearson,
    2010
