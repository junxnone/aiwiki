-----

| Title     | ML Tasks TimeSeries Foundation ChronosBolt             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:55:01Z`                                 |
| Updated @ | `2026-12-05T04:55:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1495) |

-----

# Chronos-Bolt

**Chronos-Bolt** 是 Amazon 对
[Chronos](0660_ML_Tasks_TimeSeries_Foundation_Chronos.md) 的**提速版本**。原版
Chronos 把数值量化成 token，按语言模型的方式**逐 token 自回归采样**，精度好但慢。Bolt 改为：**把输入切成
patch**，用 **T5
编码器—解码器**，并**直接输出多个分位数**——不再逐点自回归采样，因此**推理速度大幅提升、内存更省**（官方称最高可达数十倍的加速）。具体速度与精度数字请以官方报告为准。

## 与原版 Chronos 的区别

| 方面   | Chronos          | Chronos-Bolt       |
| ---- | ---------------- | ------------------ |
| 输入表示 | 量化为离散 token      | 按 patch 嵌入（连续值）    |
| 骨干   | T5（语言模型式）        | T5 编码器—解码器         |
| 输出   | 采样 token 序列，再反量化 | 一次输出**未来多步的多个分位数** |
| 多步预测 | 自回归，步数多则慢        | 直接多步，速度快           |
| 损失   | 交叉熵（分类）          | 分位数损失              |

## 训练目标

直接预测一组分位数 $\\tau\\in{0.1,\\dots,0.9}$，使用分位数（pinball）损失：

$$
\\mathcal{L}=\\sum\_{h=1}^{H}\\sum\_{\\tau\\in\\mathcal{T}}\\rho\_\\tau\\bigl(y\_{t+h}-\\hat
q^{\\tau}*{t+h}\\bigr),\\qquad \\rho*\\tau(u)=\\begin{cases}\\tau
u,\&u\\ge0\\ (\\tau-1)u,\&u\<0\\end{cases} $$

其中：

  - $H$：预测步数；$\\mathcal{T}$：分位数水平集合；$\\hat q^{\\tau}\_{t+h}$：对第 $t+h$ 步
    $\\tau$ 分位数的预测
  - $\\rho\_\\tau$：非对称线性损失，$\\tau$ 越大越惩罚低估
  - 分位数天然给出预测区间，评估见 [分位数损失 覆盖率与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)

## 使用

| 要点             | 说明                                                                                       |
| -------------- | ---------------------------------------------------------------------------------------- |
| 规模             | 提供从 tiny 到 base 的多个尺寸（官方模型卡标明各自参数量）                                                      |
| 零样本            | 可直接预测；也可微调，见 [微调](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)                     |
| 与 AutoGluon 集成 | 作为模型池成员，见 [AutoGluon-TimeSeries](1433_ML_Tasks_TimeSeries_ML_AutoGluonTS.md)             |
| CPU 部署         | 速度快、可在 CPU 上运行，利于低成本部署，见 [选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md) |

局限：分位数之间可能交叉，需要检查，见
[分位数交叉与修正](1395_ML_Tasks_TimeSeries_Metrics_QuantileCrossing.md)；多变量协变量需借助
[Chronos-2](0682_ML_Tasks_TimeSeries_Foundation_Chronos2.md) 一类的后续模型。

## Reference

  - Ansari et al., *Chronos: Learning the Language of Time Series*, TMLR
    2024
  - Amazon Science, *Fast and accurate zero-shot forecasting with
    Chronos-Bolt*（AutoGluon 官方博客与模型卡，2024）
