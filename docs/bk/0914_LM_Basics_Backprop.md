-----

| Title     | LM Basics Backprop                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:53Z`                                |
| Updated @ | `2026-12-02T10:26:53Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/914) |

-----

# 反向传播与梯度

神经网络通过**梯度下降**学习：先**前向**算出预测与损失，再用**反向传播（Backpropagation）**高效计算损失对每个参数的**梯度**，最后沿梯度反方向更新参数。属于
[LM RoadMap](0858_LM_RoadMap.md)，优化器见 [优化器 SGD 与
Adam](0915_LM_Basics_Optimizers.md)，损失见
[交叉熵损失](0908_LM_Basics_CrossEntropy.md)。

## 训练一步的流程

``` mermaid
flowchart LR
    A["前向<br/>输入 → 层 1 → … → 层 L → 损失 𝓛"] --> B["反向<br/>从 𝓛 出发逐层链式求梯度"] --> C["梯度汇总 / 裁剪"] --> D["优化器更新<br/>θ ← θ − η·更新量"]
    D --> A
```

图中：前向时每层保存必要的中间结果（激活）；反向时利用它们计算每个参数的梯度；优化器据此更新参数，循环往复。

## 链式法则

设网络为层的复合 $y=f\_L(\\dots f\_2(f\_1(x)))$，$\\mathcal L$ 是标量损失。第 $l$
层的参数梯度：

$$ \\frac{\\partial\\mathcal
L}{\\partial\\theta\_l}=\\frac{\\partial\\mathcal L}{\\partial
h\_L}\\cdot\\frac{\\partial h\_L}{\\partial
h\_{L-1}}\\cdots\\frac{\\partial h\_{l+1}}{\\partial
h\_l}\\cdot\\frac{\\partial h\_l}{\\partial\\theta\_l} $$

其中：$h\_l$ 是第 $l$ 层输出；$\\theta\_l$ 是第 $l$
层参数；乘积中的每一项是相邻层的**雅可比矩阵**。反向传播的关键：**从后往前复用已经算好的
$\\partial\\mathcal L/\\partial h\_{l}$**，每层只需局部计算，总代价与一次前向同量级（约 2
倍），而不必对每个参数单独求导。

## 线性层的例子

$y=Wx$，上游传来的梯度 $g=\\partial\\mathcal L/\\partial y$，则：

$$ \\frac{\\partial\\mathcal L}{\\partial W}=g,x^\\top,\\qquad
\\frac{\\partial\\mathcal L}{\\partial x}=W^\\top g $$

其中：第一个是**权重梯度**（外积，需要保存的输入 $x$ 即激活）；第二个是**输入梯度**（传给前一层）。两次矩阵乘各约 $2mn$
FLOPs，所以反向 ≈ 前向的 2 倍，总计 $6ND$，见 [训练 FLOPs
估算](0912_LM_Basics_TrainFLOPs.md)。

## 自动微分

框架（PyTorch / JAX）通过**自动微分**实现：前向时记录计算图，反向时按图自动求导。

``` python
import torch
w = torch.randn(3, requires_grad=True)
x = torch.tensor([1., 2., 3.])
loss = ((w * x).sum() - 5) ** 2          # 前向，自动构建计算图
loss.backward()                           # 反向传播，w.grad 被填充
print(w.grad)                             # = 2*(w·x - 5) * x
with torch.no_grad(): w -= 0.01 * w.grad  # 手动梯度下降一步
w.grad = None                             # 清零；优化器里用 optimizer.zero_grad()
```

要点：`backward()` 会**累加**梯度，每步前要清零（或有意利用累加实现梯度累积，见
[批大小与梯度累积](0936_LM_Train_BatchSize.md)）；推理时用
`torch.no_grad()` 不建图，节省显存。

## 梯度消失与爆炸

深层网络的梯度是许多雅可比的连乘：

  - 每个因子的范数 \< 1 → 乘积指数衰减（**梯度消失**），底层几乎不学习；

  - > 1 → 指数增长（**梯度爆炸**），loss 变成 NaN。

缓解手段（Transformer 中全部在用）：

| 方法                      | 作用                                  | 参见                                                 |
| ----------------------- | ----------------------------------- | -------------------------------------------------- |
| **残差连接**                | 提供恒等梯度路径                            | [残差连接与归一化](0888_LM_Basics_ResidualNorm.md)         |
| **归一化**                 | 稳定各层激活尺度                            | [RMSNorm](0891_LM_Basics_RMSNorm.md)               |
| **合理初始化**               | 保持前向 / 反向方差（Xavier / He / GPT-2 缩放） | [Train Stability](0831_LM_Train_Stability.md)      |
| **梯度裁剪**                | 限制全局范数，如 1.0                        | [梯度裁剪与溢出](0942_LM_Train_GradClip.md)               |
| **平滑激活**                | 避免饱和                                | [GELU Swish 激活函数](0892_LM_Basics_Activation.md)    |
| **学习率预热**               | 初期小步长                               | [学习率调度与预热](0935_LM_Train_LRSchedule.md)            |
| **混合精度 + Loss Scaling** | 防止 FP16 梯度下溢                        | [混合精度 FP16 BF16](0916_LM_Basics_MixedPrecision.md) |

表中三列：方法、作用、参见。

## 激活重计算

反向需要前向的激活，激活占大量显存。**梯度检查点（Gradient
Checkpointing）**：只保存部分层的输入，反向时**重新前向**这些层得到激活——用约
33% 额外计算换大幅显存下降，见 [显存占用估算](0913_LM_Basics_MemoryEstimate.md)。

``` python
from torch.utils.checkpoint import checkpoint
y = checkpoint(block, x, use_reentrant=False)       # 该 block 的激活不保存，反向时重算
# Hugging Face: model.gradient_checkpointing_enable()
```

## 梯度的实用诊断

  - **全局梯度范数**随训练的曲线：突然尖峰往往预示 loss spike，见 [Loss Spike
    排查](0943_LM_Train_LossSpike.md)；
  - **逐层梯度范数**：看哪层梯度异常大 / 小；
  - **梯度为 NaN / Inf**：学习率过大、除零、`log(0)`、FP16 溢出；
  - 数值检查：`torch.autograd.gradcheck`
    对比数值梯度；`torch.autograd.set_detect_anomaly(True)` 定位
    NaN 来源。

## 和 LLM 训练的关系

  - 所有预训练、SFT、RLHF 的更新都基于反向传播；
  - 参数高效微调（LoRA）只对少量参数求梯度，**冻结的权重仍参与梯度传播**（输入梯度），见
    [LoRA](0406_LM_FT_LoRA.md)；
  - RL 中的策略梯度用 REINFORCE 类估计器，梯度通过 $\\log\\pi$ 回传，见 [RLHF 与
    PPO](0964_LM_FT_RLHF.md)。

## Reference

  - [Learning representations by back-propagating
    errors](https://www.nature.com/articles/323533a0)
  - [Deep Learning Book - Chapter 6.5
    Back-Propagation](https://www.deeplearningbook.org/contents/mlp.html)
  - [Andrej Karpathy - micrograd](https://github.com/karpathy/micrograd)
  - [PyTorch Autograd](https://pytorch.org/docs/stable/autograd.html)
