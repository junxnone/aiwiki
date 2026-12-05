-----

| Title     | ML Tasks TimeSeries Anomaly SyntheticInjection         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:03:44Z`                                 |
| Updated @ | `2026-12-05T05:03:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1522) |

-----

# 合成异常注入方法

真实异常稀少、标注昂贵，因此常**人为在正常序列中注入异常**来**训练**（把无监督问题变成有监督）或**评估**检测器。**合成异常注入**的好坏取决于：注入的异常**是否像真的**，以及是否**覆盖业务关心的类型**。它是
[半监督异常检测](1520_ML_Tasks_TimeSeries_Anomaly_SemiSupervised.md) 与
[少样本异常检测](1523_ML_Tasks_TimeSeries_Anomaly_FewShot.md)
的重要数据来源，也是 [TSB-AD](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)
一类基准里常见的构造方式。

## 常见异常类型与注入方式

| 类型                | 形态           | 注入方式                     |
| ----------------- | ------------ | ------------------------ |
| 点异常（spike）        | 单点尖峰/凹陷      | 对某点加 $\\pm k\\sigma$ 的偏移 |
| 水平漂移（level shift） | 一段内均值整体抬升/下降 | 对区间加常数偏移                 |
| 趋势异常              | 斜率突变         | 对区间叠加线性斜坡                |
| 季节/形态异常           | 周期形态被破坏      | 区间内替换为平滑/反相/打乱相位的片段      |
| 方差异常              | 噪声突然变大       | 对区间叠加更大方差的噪声             |
| 缺失/卡死（flatline）   | 取值恒定         | 区间内重复同一值                 |
| 剪切粘贴（CutAddPaste） | 复制一段并粘贴到别处   | 保持局部统计量但破坏上下文            |

注入点异常与区间偏移的统一写法：

$$ \\tilde
x\_t=x\_t+\\mathbb{1}\[t\\in\\mathcal{I}\]\\cdot\\bigl(\\alpha,\\sigma\_{\\text{loc}}\\
\\cdot g(t)\\bigr),\\qquad \\text{标签
}y\_t=\\mathbb{1}\[t\\in\\mathcal{I}\] $$

其中：

  - $\\mathcal{I}$：被注入的时间区间（长度可为
    1）；$\\sigma\_{\\text{loc}}$：该区域局部标准差，使幅度随局部尺度缩放
  - $\\alpha$：幅度系数；$g(t)$：形状函数（常数→水平漂移，线性→趋势异常，$\\pm1$ 尖峰→点异常）
  - $y\_t$：注入时同时生成的**点级标签**，可以直接用于监督训练或评估

## 使用场景

| 场景   | 做法                        | 注意                          |
| ---- | ------------------------- | --------------------------- |
| 训练   | 用注入异常训练二分类器（如 NCAD 的异常暴露） | 若测试异常与注入类型差异大，会**过拟合到注入模式** |
| 评估   | 在已知正常的数据上注入并计算指标          | 容易**过于简单**，使指标虚高；应与真实标注基准结合 |
| 数据增强 | 提升少样本时的覆盖                 | 需要与领域专家确认异常的合理形态            |

## 注意

1.  **不要用同一注入协议既训练又评估**，否则只测到"是否识别了你自己注入的模式"。
2.  幅度要覆盖**从明显到微弱**，否则评估只反映简单情形。
3.  注入后的序列要**检查合理性**（不要超出物理范围，如负的功率）。
4.  评估指标仍要避免点调整的虚高，见 [点调整的陷阱与
    VUS](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## Reference

  - Carmona et al., *Neural Contextual Anomaly Detection for Time Series
    (NCAD)*, IJCAI 2022
  - Wang et al., *CutAddPaste: Time Series Anomaly Detection by
    Exploiting Abnormal Knowledge*, KDD 2023
  - Lai et al., *Revisiting Time Series Outlier Detection: Definitions
    and Benchmarks*, NeurIPS Datasets and Benchmarks 2021
