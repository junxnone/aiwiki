-----

| Title     | LM Train LRSchedule                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:48Z`                                |
| Updated @ | `2026-12-02T13:22:14Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/942) |

-----

# 学习率调度与预热

**学习率（Learning Rate, LR）** 是训练中最重要的超参数。大模型几乎都使用\*\*"预热（Warmup）+
衰减（Decay）"\*\*的调度：开头从很小的 LR 线性升高，之后按余弦或线性等方式降低。属于 [LM
RoadMap](0858_LM_RoadMap.md)，优化器见 [优化器 SGD 与
Adam](0915_LM_Basics_Optimizers.md)，稳定性见 [Train
Stability](0831_LM_Train_Stability.md)。

## 为什么需要预热

训练初期：

  - 参数随机初始化，梯度方向噪声大；
  - Adam 的二阶矩估计 $v\_t$ 尚不准确（样本很少），自适应步长不可靠，容易出现**过大的更新**；
  - Post-LN / 深层模型在初期梯度更大，见 [Pre-LN 与 Post-LN](0890_LM_Basics_PreLN.md)。

所以前 $T\_w$ 步把 LR 从 0（或很小）线性升到峰值 $\\eta\_{\\max}$：

$$ \\eta\_t=\\eta\_{\\max}\\cdot\\frac{t}{T\_w},\\qquad 0\\le t\\le T\_w
$$

其中：$t$ 是当前步数；$T\_w$ 是预热步数（常取总步数的 0.1%–1%，或 2000 步左右）；$\\eta\_{\\max}$
是峰值学习率。

## 常见衰减策略

### 余弦衰减（Cosine）

$$
\\eta\_t=\\eta\_{\\min}+\\frac12(\\eta\_{\\max}-\\eta\_{\\min})\\Big(1+\\cos\\frac{\\pi(t-T\_w)}{T-T\_w}\\Big)
$$

其中：$T$ 是总训练步数；$\\eta\_{\\min}$ 是最低学习率（常取 $\\eta\_{\\max}$ 的 10%，或衰减到
0）。曲线平滑，是 GPT-3、LLaMA、Chinchilla 的默认选择。**缺点：必须事先知道总步数
$T$**，中途改变训练长度需要重新规划。

### 线性衰减

$$ \\eta\_t=\\eta\_{\\max}\\cdot\\Big(1-\\frac{t-T\_w}{T-T\_w}\\Big) $$

其中：线性降到 0；研究显示"线性衰减到 0"在固定预算下略优或相当。

### WSD（Warmup-Stable-Decay）

``` mermaid
flowchart LR
    W["Warmup<br/>线性升高"] --> S["Stable 稳定阶段<br/>恒定 η_max（占大部分）"] --> D["Decay 衰减阶段<br/>最后约 10% 步数快速衰减"]
```

图中：预热后保持恒定学习率，仅在最后一小段快速衰减。**不需要预先固定总步数**：可以在稳定阶段随时保存检查点，并随时开始"退火"得到最终模型；MiniCPM、DeepSeek-V3
等采用。优势：便于持续训练、复用同一次稳定训练做多个规模 / 数据实验，见
[小模型消融实验](0939_LM_Train_Ablation.md)。

### 其他

  - **常数学习率 + 周期性重启**（SGDR）；
  - **逆平方根衰减**（Transformer 原论文）：$\\eta\_t\\propto 1/\\sqrt t$；
  - **基于 Schedule-Free 的优化**（无调度）；
  - **多阶段阶梯降低**（DeepSeek LLM：在 80% 和 90% 总 token 处各降一次）。

## 峰值学习率怎么选

经验（AdamW）：

| 模型规模   | 峰值 LR                                                                       |
| ------ | --------------------------------------------------------------------------- |
| 约 125M | $6\\times10^{-4}$                                                           |
| 约 1B   | $3\\times10^{-4}$ \~ $4\\times10^{-4}$                                      |
| 约 7B   | $3\\times10^{-4}$ \~ $1.5\\times10^{-4}$                                    |
| 约 70B  | $1.5\\times10^{-4}$ \~ $2\\times10^{-4}$（LLaMA-2-70B 为 $1.5\\times10^{-4}$） |
| 400B+  | $\\sim8\\times10^{-5}$（LLaMA-3-405B）                                        |

表中两列：模型规模、峰值 LR；随规模增大，最优 LR 下降。**批大小增大时 LR 也应适当增大**（平方根或线性缩放规则），见
[批大小与梯度累积](0944_LM_Train_BatchSize.md)。μP 可使 LR 在不同宽度间迁移，见
[小模型消融实验](0939_LM_Train_Ablation.md)。

最终学习率 $\\eta\_{\\min}$：常为峰值的 **10%**（LLaMA）或 0（部分线性衰减 / WSD 退火）。

## 实现

``` python
import math, torch
def lr_lambda(step, warmup=2000, total=100_000, min_ratio=0.1, kind="cosine"):
    if step < warmup: return step / warmup                          # 预热
    p = (step - warmup) / max(1, total - warmup)
    if kind == "cosine": return min_ratio + (1 - min_ratio) * 0.5 * (1 + math.cos(math.pi * p))
    if kind == "linear": return max(0.0, 1 - p) * (1 - min_ratio) + min_ratio
    if kind == "wsd":    return 1.0 if p < 0.9 else 1.0 - (p - 0.9) / 0.1 * (1 - min_ratio)    # 最后 10% 衰减

opt = torch.optim.AdamW(model.parameters(), lr=3e-4)
sched = torch.optim.lr_scheduler.LambdaLR(opt, lambda s: lr_lambda(s))
for step, batch in enumerate(loader):
    loss = train_step(batch); loss.backward()
    torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
    opt.step(); sched.step(); opt.zero_grad()
```

Hugging Face：`get_cosine_schedule_with_warmup(opt, num_warmup_steps,
num_training_steps)`。

## 微调的学习率

| 阶段           | 常见 LR                                                                           |
| ------------ | ------------------------------------------------------------------------------- |
| 全参数 SFT      | $1\\times10^{-5}$ \~ $2\\times10^{-5}$，预热 3%                                    |
| LoRA / QLoRA | $1\\times10^{-4}$ \~ $3\\times10^{-4}$，见 [LoRA 秩与目标层选择](0972_LM_FT_LoRARank.md) |
| DPO          | $5\\times10^{-7}$ \~ $5\\times10^{-6}$（非常小），见 [DPO 与偏好优化](0976_LM_FT_DPO.md)    |
| RLHF（PPO）    | 策略 $1\\times10^{-6}$ 量级                                                         |
| 继续预训练        | 峰值的 1/10–1/3，重新预热，见 [持续预训练](0963_LM_FT_ContinualPretrain.md)                    |

表中两列：阶段、常见 LR。

## 诊断

1.  **loss 初期爆炸 / NaN**：LR 过大或预热太短；
2.  **损失下降缓慢**：LR 过小；
3.  **后期损失抖动、不收敛**：衰减不足；
4.  **曲线出现"悬崖"**：调度切换点附近，检查 WSD 的衰减阶段；
5.  **loss spike**：见 [Loss Spike 排查](0954_LM_Train_LossSpike.md)；
6.  在 W\&B 上同时画 **LR、梯度范数、loss**，判断三者关系，见
    [损失曲线解读](0947_LM_Train_LossCurve.md)。

## 续训与调度

断点续训要保存并恢复**调度器状态与全局步数**，否则 LR 跳变，见
[断点续训与容错](0951_LM_Train_Checkpoint.md)。

## Reference

  - [Attention Is All You
    Need（预热与逆平方根）](https://arxiv.org/abs/1706.03762)
  - [SGDR: Stochastic Gradient Descent with Warm
    Restarts](https://arxiv.org/abs/1608.03983)
  - [MiniCPM (WSD)](https://arxiv.org/abs/2404.06395)
  - [Scaling Laws and Compute-Optimal Training Beyond Fixed Training
    Durations](https://arxiv.org/abs/2405.18392)
