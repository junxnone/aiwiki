-----

| Title     | ML Tasks TimeSeries Deep TimeEmbedding                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:51Z`                                 |
| Updated @ | `2026-12-05T04:42:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1445) |

-----

# 时间嵌入与日历嵌入

时序模型除了数值，还需要知道\*\*"现在是什么时间"\*\*：几点、星期几、是否节假日、一年中的第几天。**时间嵌入**把这些信息转成向量并与数值表示相加或拼接，是
Informer、Autoformer 等模型的标配输入，也是处理多周期与节假日效应的最低成本手段。日历特征的构造见
[节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md)。

## 三类编码方式

| 方式               | 做法                                  | 特点                 |
| ---------------- | ----------------------------------- | ------------------ |
| 可学习嵌入            | 小时(24)、星期(7)、月(12)等离散字段各做 Embedding | 简单，可学习任意模式；不保证周期连续 |
| 正弦/余弦编码          | $\\sin,\\cos$ 编码周期，使 23 点与 0 点相邻    | 周期连续，无参数           |
| 连续时间编码（Time2Vec） | 线性项 + 多个可学习周期的 $\\sin$ 项            | 可学习周期，适合不规则采样      |

## 公式

周期编码与 Time2Vec：

$$ \\bigl\[\\sin\\tfrac{2\\pi h}{P},\\ \\cos\\tfrac{2\\pi
h}{P}\\bigr\],\\qquad
\\mathrm{t2v}(\\tau)\[i\]=\\begin{cases}\\omega\_0\\tau+\\varphi\_0,&
i=0\\ \\sin(\\omega\_i\\tau+\\varphi\_i),& 1\\le i\\le k\\end{cases} $$

其中：

  - $h$：周期内位置（例如小时 0 到 23），$P$：周期长度（24、7、365 等）
  - $\\tau$：连续时间；$\\omega\_i,\\varphi\_i$：可学习的频率与相位
  - $i=0$ 的线性项捕捉非周期趋势；其余项捕捉不同周期的震荡

## 使用要点

  - **需要未来协变量**：预测未来时，日历特征是已知的，应当作为"已知未来输入"传入，见
    [协变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)。
  - 节假日需要国家/地区日历，并包含**节前节后窗口**特征；移动节日（春节、复活节）不能用固定周期近似。
  - 在 PatchTST 一类通道独立模型里，时间嵌入常被省略；强日历效应的数据（零售、电力）加回去往往有明显收益。
  - 与 [位置编码](0213_ML_Attention_PE.md) 的区别：位置编码表示"序列内第几步"，时间嵌入表示"真实日历时间"。

## Reference

  - Kazemi et al., *Time2Vec: Learning a Vector Representation of Time*,
    2019
  - Zhou et al., *Informer*, AAAI 2021（时间戳嵌入）
  - Wu et al., *Autoformer*, NeurIPS 2021
