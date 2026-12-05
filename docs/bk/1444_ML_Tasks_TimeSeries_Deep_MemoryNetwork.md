-----

| Title     | ML Tasks TimeSeries Deep MemoryNetwork                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:46Z`                                 |
| Updated @ | `2026-12-05T04:42:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1444) |

-----

# 记忆网络与外部知识

标准 RNN 的隐状态容量有限，Transformer
的窗口有限。**记忆网络**给模型一块**可读写的外部记忆**，使它能存储长期模式、读取与当前上下文最相关的内容。在时序里，记忆可以保存"典型形态/原型""长期历史摘要""领域知识"。与
[检索增强时序预测](1443_ML_Tasks_TimeSeries_Deep_RetrievalAugmented.md)
的区别是：记忆通常是**可学习的参数化存储**，而检索面向**真实历史样本**。

## 基本读写机制

读取通常是对记忆槽做软注意力：

$$
a\_i=\\frac{\\exp(q^{\\top}m\_i)}{\\sum\_j\\exp(q^{\\top}m\_j)},\\qquad
r=\\sum\_i a\_i,m\_i $$

其中：

  - $q$：由当前输入产生的查询向量；$m\_i$：第 $i$ 个记忆槽（向量）
  - $a\_i$：读取权重，和为 1；$r$：读出的记忆内容，随后与当前表示拼接或相加
  - 写入可以是可学习参数（训练时更新）、或推理时用门控/滑动方式更新

## 常见形式

| 形式               | 记忆内容               | 时序用途          |
| ---------------- | ------------------ | ------------- |
| 原型记忆             | 可学习的典型形态（如日周期、周周期） | 捕获重复模式，提升长期预测 |
| 神经图灵机 / DNC      | 可读写矩阵              | 需要显式存取的长依赖    |
| Transformer-XL 式 | 缓存上一段的隐状态          | 扩展有效上下文长度     |
| 知识注入             | 领域规则、物理方程、日历知识     | 小样本下的先验约束     |

## 使用建议

1.  先确认长期模式是否真的存在：若通过
    [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)
    加周期特征就能达到效果，则无需引入记忆。
2.  记忆容量与槽数是超参数，过大易过拟合，需要用
    [回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md) 验证。
3.  周期原型的另一种轻量实现是 [CycleNet](1458_ML_Tasks_TimeSeries_Deep_CycleNet.md)
    的可学习周期参数。

## Reference

  - Weston, Chopra & Bordes, *Memory Networks*, ICLR 2015
  - Graves et al., *Neural Turing Machines*, 2014; *Hybrid computing
    using a neural network with dynamic external memory*, Nature 2016
  - Dai et al., *Transformer-XL*, ACL 2019
