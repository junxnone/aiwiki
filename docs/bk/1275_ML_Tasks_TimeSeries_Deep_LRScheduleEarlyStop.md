-----

| Title     | ML Tasks TimeSeries Deep LRScheduleEarlyStop           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:53:19Z`                                 |
| Updated @ | `2026-12-03T03:53:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1275) |

-----

# 学习率调度与早停

训练时序深度模型，**学习率**与**何时停止**是影响最终精度和稳定性的两个关键因素。时序数据噪声大、验证集小、损失曲线抖动明显，**早停**和**学习率调度**尤其重要：它们既是优化技巧，也是最便宜的**正则化**。小数据过拟合问题见
[小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)，超参数搜索见 [超参数搜索与
Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)。

## 学习率的作用

参数更新 $\\theta\\leftarrow\\theta-\\eta,\\hat g$，其中学习率 $\\eta$
过大则发散或震荡，过小则收敛慢并易卡在次优点。大多数时序模型使用
**Adam/AdamW**，初始 $\\eta$ 在 $10^{-4}\\sim10^{-3}$。

## 常见调度策略

| 调度                    | 公式/做法                                                                                               | 特点                          |
| --------------------- | --------------------------------------------------------------------------------------------------- | --------------------------- |
| **固定**                | $\\eta\_t=\\eta\_0$                                                                                 | 简单，常需配合早停                   |
| **阶梯衰减**              | 每 $s$ 轮乘 $\\gamma$（如 0.5）                                                                           | LTSF 中常用 `lr × 0.5^{epoch}` |
| **指数衰减**              | $\\eta\_t=\\eta\_0\\gamma^{t}$                                                                      | 平滑                          |
| **余弦退火**              | $\\eta\_t=\\eta\_{\\min}+\\tfrac12(\\eta\_0-\\eta\_{\\min})\\bigl(1+\\cos\\tfrac{\\pi t}{T}\\bigr)$ | 平滑下降到最小值，常用                 |
| **热身 Warmup**         | 前若干步 $\\eta$ 从 0 线性增到 $\\eta\_0$                                                                    | Transformer 稳定训练必备          |
| **Warmup + 余弦**       | 上两者结合                                                                                               | 现代默认                        |
| **ReduceLROnPlateau** | 验证损失 $p$ 轮不降则 $\\eta\\leftarrow\\gamma\\eta$                                                        | **自适应**，适合小数据               |
| **OneCycle**          | 先升后降的单周期                                                                                            | 快速收敛                        |
| **循环学习率 / 重启（SGDR）**  | 周期性重启余弦                                                                                             | 跳出局部极小，可做快照集成               |

余弦退火的公式：

$$
\\eta\_t=\\eta\_{\\min}+\\frac12\\bigl(\\eta\_{\\max}-\\eta\_{\\min}\\bigr)\\Bigl(1+\\cos\\frac{\\pi,t}{T}\\Bigr)
$$

其中：

  - $t$：当前步（或轮）；$T$：总步数（或一个周期）；
  - $\\eta\_{\\max}$：起始学习率；$\\eta\_{\\min}$：下限；
  - 前期学习率大、加快探索；后期缓慢下降、精细收敛。

<!-- end list -->

``` mermaid
flowchart LR
    W["Warmup 线性升高"] --> P["高学习率 快速下降"]
    P --> C["余弦衰减 精细收敛"]
    C --> E["早停 验证不再改善"]
```

图中：典型训练曲线的四个阶段。结论：先小步热身避免初期不稳定，再用大学习率探索，后期衰减收敛，早停负责在过拟合前停止。

## Warmup 为什么重要

Transformer 在训练初期参数随机，注意力与 LayerNorm
的梯度方差大，直接用大学习率易发散；**热身**让优化器统计量（Adam
的二阶矩）先稳定。对时序 Transformer 尤其明显，见 [Transformer](0229_ML_Transformer.md)。典型
warmup 占总步数的 1%\~10%。

## 早停

**早停（early stopping）**：监控验证损失，若连续 `patience` 个 epoch
没有改善就停止，并回滚到**最佳检查点**。

$$ \\text{停止条件：}\\quad
\\text{val\_loss}*t\>\\min*{s\<t}\\text{val\_loss}\_s-\\delta\\quad\\text{连续
}p\\text{ 轮} $$

其中：

  - $\\delta$：最小改善阈值（避免浮点噪声）；$p$：patience（耐心轮数）；
  - 本质上是通过限制训练轮数来限制模型复杂度，是一种**隐式正则**。

| 要点       | 建议                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------ |
| 监控指标     | 验证集上的**最终业务指标**（如 MASE、WQL），而非只看训练损失，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md) |
| patience | 3\~10（LTSF 常用 3）；小数据抖动大可更大                                                                             |
| 验证集      | 时间上居后，不与测试重叠，见 [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)                          |
| 保存最佳     | 保存并最终恢复最佳 epoch 的权重                                                                                    |
| 与调度配合    | 若用 ReduceLROnPlateau，早停 patience 要**大于**调度 patience                                                    |
| 多次种子     | 每个种子独立早停，再集成                                                                                           |

## 时序训练的其他稳定性技巧

| 技巧              | 说明                                                                             |
| --------------- | ------------------------------------------------------------------------------ |
| **梯度裁剪**        | 范数上限 1.0，防止 RNN/Transformer 梯度爆炸                                               |
| **权重衰减（AdamW）** | 解耦权重衰减，正则化                                                                     |
| **混合精度**        | 加速，注意损失缩放                                                                      |
| **批量大小**        | 大 batch 配大学习率（线性缩放），小数据用较小 batch                                               |
| **SWA / EMA**   | 对权重做平均，提高泛化                                                                    |
| **损失归一化**       | 对每条序列的尺度做归一化，避免大尺度序列主导梯度，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) |

## 代码

``` python
import torch, math

opt = torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=1e-2)
total_steps, warmup = epochs * steps_per_epoch, int(0.05 * epochs * steps_per_epoch)

def lr_lambda(step):
    if step < warmup:
        return step / max(1, warmup)                                 # 线性热身
    p = (step - warmup) / max(1, total_steps - warmup)
    return 0.5 * (1 + math.cos(math.pi * p))                         # 余弦衰减

sched = torch.optim.lr_scheduler.LambdaLR(opt, lr_lambda)
# 或 sched = torch.optim.lr_scheduler.ReduceLROnPlateau(opt, factor=0.5, patience=2)

best, bad, patience = float("inf"), 0, 5
for epoch in range(epochs):
    for x, y in train_loader:
        loss = criterion(model(x), y)
        opt.zero_grad(); loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        opt.step(); sched.step()
    v = evaluate(model, val_loader)
    if v < best - 1e-4:
        best, bad = v, 0; torch.save(model.state_dict(), "best.pt")
    else:
        bad += 1
        if bad >= patience: break
model.load_state_dict(torch.load("best.pt"))                         # 恢复最佳
```

## 实务建议

1.  默认：**AdamW + warmup + 余弦 + 早停 + 梯度裁剪**；
2.  学习率用**学习率范围测试**（LR range test）或搜索确定数量级，见 [超参数搜索与
    Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)；
3.  验证集过小导致早停抖动时，用滑动平均验证损失，或增大 patience；
4.  与种子相关：固定随机种子并报告多次均值，见
    [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)；
5.  概率模型（NLL）对学习率更敏感，可先预热点预测，见
    [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)；
6.  微调基础模型要用更小的学习率，见 [微调 全参数 LoRA
    线性探测](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md)。

## Reference

  - [Loshchilov & Hutter, SGDR: Stochastic Gradient Descent with Warm
    Restarts (ICLR 2017,
    arXiv 1608.03983)](https://arxiv.org/abs/1608.03983)
  - [Loshchilov & Hutter, Decoupled Weight Decay Regularization
    (ICLR 2019, arXiv 1711.05101)](https://arxiv.org/abs/1711.05101)
  - [Smith, Cyclical Learning Rates for Training Neural Networks (2017,
    arXiv 1506.01186)](https://arxiv.org/abs/1506.01186)
  - [Prechelt, Early Stopping - But When?
    (1998)](https://doi.org/10.1007/3-540-49430-8_3)
