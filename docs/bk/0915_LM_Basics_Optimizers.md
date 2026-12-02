-----

| Title     | LM Basics Optimizers                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:56Z`                                |
| Updated @ | `2026-12-02T13:21:28Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/915) |

-----

# 优化器 SGD 与 Adam

优化器决定**怎么利用梯度更新参数**。从 SGD 到 Adam / AdamW，大模型训练几乎都使用 **AdamW**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，反向传播见
[反向传播与梯度](0914_LM_Basics_Backprop.md)，大模型优化器进展见 [Train
Optimizer](0830_LM_Train_Optimizer.md)。

## SGD 与动量

**随机梯度下降（SGD）**：

$$ \\theta\_{t+1}=\\theta\_t-\\eta,g\_t $$

其中：$\\theta$ 是参数；$\\eta$ 是学习率；$g\_t=\\nabla\\mathcal L(\\theta\_t)$
是小批量梯度。简单但对各方向用同一步长，在"峡谷形"损失面上震荡缓慢。

**动量（Momentum）**：累积历史梯度，抑制震荡、加速：

$$ v\_t=\\beta v\_{t-1}+g\_t,\\qquad
\\theta\_{t+1}=\\theta\_t-\\eta,v\_t $$

其中：$v$ 是速度（梯度的指数滑动和）；$\\beta$ 是动量系数（常 0.9）。

## Adam

**Adam** 同时维护梯度的**一阶矩（均值）**和**二阶矩（未中心化方差）**，为每个参数自适应步长：

$$ m\_t=\\beta\_1 m\_{t-1}+(1-\\beta\_1)g\_t,\\qquad v\_t=\\beta\_2
v\_{t-1}+(1-\\beta\_2)g\_t^2 $$

$$ \\hat m\_t=\\frac{m\_t}{1-\\beta\_1^t},\\quad \\hat
v\_t=\\frac{v\_t}{1-\\beta\_2^t},\\qquad
\\theta\_{t+1}=\\theta\_t-\\eta,\\frac{\\hat m\_t}{\\sqrt{\\hat
v\_t}+\\epsilon} $$

其中：$m\_t$ 是梯度的指数滑动平均（动量）；$v\_t$
是梯度平方的滑动平均（衡量该参数梯度的尺度）；$\\beta\_1,\\beta\_2$
是衰减率（大模型常用 0.9 与 0.95，PyTorch 默认 0.999）；$\\hat m,\\hat v$ 是**偏差修正**（初期
$m,v$ 偏向 0）；$\\epsilon$ 防止除零（如
$10^{-8}$）。直觉：**梯度一贯很大的参数步长被缩小，梯度小的参数步长相对放大**——对稀疏、尺度差异大的参数很有效。

## AdamW：解耦权重衰减

L2 正则加入损失会和 Adam 的自适应缩放混在一起，效果变差。**AdamW**（Loshchilov & Hutter
2019）把**权重衰减直接作用在参数上**：

$$ \\theta\_{t+1}=\\theta\_t-\\eta\\Big(\\frac{\\hat m\_t}{\\sqrt{\\hat
v\_t}+\\epsilon}+\\lambda,\\theta\_t\\Big) $$

其中：$\\lambda$ 是权重衰减系数（大模型常 0.1）；它与梯度统计量**解耦**，正则作用更一致。通常**不对 bias 与 Norm
的缩放参数做衰减**。

``` python
import torch
decay, no_decay = [], []
for n, p in model.named_parameters():
    (no_decay if p.ndim < 2 or "norm" in n else decay).append(p)
opt = torch.optim.AdamW(
    [{"params": decay, "weight_decay": 0.1}, {"params": no_decay, "weight_decay": 0.0}],
    lr=3e-4, betas=(0.9, 0.95), eps=1e-8, fused=True)           # fused 实现更快
```

## 大模型常见配置

| 超参数                   | 典型值                                         | 说明                                                    |
| --------------------- | ------------------------------------------- | ----------------------------------------------------- |
| 优化器                   | AdamW                                       | 事实标准                                                  |
| $\\beta\_1,\\beta\_2$ | 0.9, 0.95（或 0.999）                          | 小 $\\beta\_2$ 使二阶矩更跟随，缓解 loss spike                   |
| $\\epsilon$           | $10^{-8}$（BF16 常 $10^{-5}$）                 | 太小可能数值不稳                                              |
| 权重衰减                  | 0.1                                         | Norm / bias 不衰减                                       |
| 学习率                   | $10^{-4}$ \~ $6\\times10^{-4}$（小模型更大，大模型更小） | 配合预热 + 余弦衰减，见 [学习率调度与预热](0942_LM_Train_LRSchedule.md) |
| 梯度裁剪                  | 1.0                                         | 见 [梯度裁剪与溢出](0953_LM_Train_GradClip.md)                |

表中三列：超参数、典型值、说明。

## 显存开销

Adam 为每个参数多存 $m$、$v$ 两份 FP32 状态（共 8 B/参数），加上主权重 4 B，占训练显存大头，见
[显存占用估算](0913_LM_Basics_MemoryEstimate.md)。降低方法：

  - **8-bit Adam**（bitsandbytes）：状态量化到 8 bit；
  - **Adafactor**：二阶矩分解为行列因子，近似省显存（T5、PaLM）；
  - **Lion**：只保留动量（符号更新），省一份状态；
  - **ZeRO 分片 / CPU 卸载** 优化器状态，见 [数据并行与 ZeRO
    FSDP](0949_LM_Train_ZeROFSDP.md)；
  - **GaLore**：梯度低秩投影后再更新，见 [GaLore ReLoRA](0569_LM_FT_GaLoreReLoRA.md)。

## 其他优化器

| 优化器                | 特点                                                    |
| ------------------ | ----------------------------------------------------- |
| **Adafactor**      | 省显存，无需一阶矩，可自适应学习率                                     |
| **Lion**           | 符号动量，省内存，需要更小学习率                                      |
| **LAMB / LARS**    | 层级自适应，超大批量训练                                          |
| **Sophia**         | 二阶近似（对角 Hessian），声称更快                                 |
| **Muon**           | 对动量更新做正交化（Newton-Schulz），在大模型上显示更高效（Kimi / Moonlight） |
| **Shampoo / SOAP** | 预条件器，二阶方法                                             |
| **SGD + 动量**       | CV 里仍常用；LLM 上通常不如 Adam                                |

表中两列：优化器、特点。

## 实用建议

1.  默认 **AdamW (0.9, 0.95)**，权重衰减 0.1，预热 + 余弦；
2.  **学习率随批大小缩放**（平方根或线性），大批量要更长预热；
3.  微调用更小学习率：全参数 $10^{-5}\\sim10^{-6}$，LoRA $10^{-4}\\sim10^{-3}$，见
    [LoRA 秩与目标层选择](0972_LM_FT_LoRARank.md)；
4.  使用 `fused=True` 或 `torch.compile` 加速优化器；
5.  优化器状态要随**检查点**保存，否则续训会跳变，见 [断点续训与容错](0951_LM_Train_Checkpoint.md)；
6.  不稳定时：降低 $\\beta\_2$、增大 $\\epsilon$、降低学习率、加 QK-Norm，见 [Train
    Stability](0831_LM_Train_Stability.md)。

## Reference

  - [Adam: A Method for Stochastic
    Optimization](https://arxiv.org/abs/1412.6980)
  - [Decoupled Weight Decay Regularization
    (AdamW)](https://arxiv.org/abs/1711.05101)
  - [Muon is Scalable for LLM
    Training](https://arxiv.org/abs/2502.16982)
  - [An overview of gradient descent optimization
    algorithms](https://arxiv.org/abs/1609.04747)
