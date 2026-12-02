-----

| Title     | LM Basics CrossEntropy                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:33Z`                                |
| Updated @ | `2026-12-02T10:26:33Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/908) |

-----

# 交叉熵损失

交叉熵（Cross-Entropy）是语言模型训练的标准损失：衡量**模型预测分布**与**真实分布**的差距。对 next-token
预测，它就是"真实 token 的负对数概率"。属于 [LM RoadMap](0858_LM_RoadMap.md)，与
[困惑度 Perplexity](0903_LM_Basics_Perplexity.md) 直接相关。

## 定义

对真实分布 $q$ 与模型分布 $p$：

$$ H(q,p) = -\\sum\_{i=1}^{V} q\_i\\log p\_i $$

其中：$V$ 是词表大小；$q\_i$ 是真实分布中 token $i$ 的概率；$p\_i$ 是模型预测概率。语言模型的真实标签是
**one-hot**（只有真实 token $y$ 的 $q\_y=1$），于是：

$$ \\mathcal{L} = -\\log p\_y = -\\log\\frac{e^{z\_y}}{\\sum\_j
e^{z\_j}} = -z\_y + \\log\\sum\_j e^{z\_j} $$

其中：$z$ 是 logits；$y$ 是目标 token id；右侧是**log-sum-exp** 形式，数值稳定，PyTorch 的
`F.cross_entropy` 直接以 logits 为输入（内部做 log\_softmax + NLL），**不要手工先 softmax
再取 log**。

## 梯度

对 logits 的梯度非常简洁：

$$ \\frac{\\partial\\mathcal L}{\\partial z\_i}=p\_i-\\mathbb 1\[i=y\]
$$

其中：$p\_i$ 是预测概率；$\\mathbb 1\[i=y\]$ 在 $i$ 是目标 token 时为 1，否则为 0。含义：**把目标
token 的 logit 往上推（$p\_y-1\<0$），把其他 token 的 logit
往下压（$p\_i\>0$）**，误差大小等于预测概率与目标的差。

## 与相关概念的关系

  - **KL 散度**：$D\_{KL}(q|p)=H(q,p)-H(q)$。one-hot 标签下 $H(q)=0$，所以交叉熵等于
    KL，最小化交叉熵 = 最大似然；
  - **困惑度**：$\\text{PPL}=e^{\\mathcal L}$，见 [困惑度
    Perplexity](0903_LM_Basics_Perplexity.md)；
  - **比特 / 字节**：用 $\\log\_2$ 得到每 token 的比特数（bits），除以每 token 字节数得 BPB；
  - **压缩视角**：交叉熵是用模型作算术编码时每 token 的平均码长——**语言建模 = 压缩**。

## 实现细节

``` python
import torch, torch.nn.functional as F
logits = model(input_ids)                            # (B, T, V)
loss = F.cross_entropy(
    logits[:, :-1].reshape(-1, logits.size(-1)),     # 位置 t 的 logits 预测 t+1
    input_ids[:, 1:].reshape(-1),                    # 向左错一位的目标
    ignore_index=-100,                                # 被 mask 的位置（提示、padding）不计入
    reduction="mean",
)
```

要点：

1.  **错位对齐**：位置 $t$ 的输出对应 $x\_{t+1}$；
2.  **`ignore_index=-100`**：SFT 时提示部分和 padding 不参与损失，见 [指令微调 SFT
    实践](0951_LM_FT_SFT.md)；
3.  **归一化方式**：按有效 token 数平均，而非按序列平均；**梯度累积**时要对总 token 数归一化，否则长序列权重失衡，见
    [批大小与梯度累积](0936_LM_Train_BatchSize.md)；
4.  **FP32 计算损失**：logits 在 BF16 下 `logsumexp` 精度不足，通常转 FP32；
5.  **大词表显存**：$B\\times T\\times V$ 的 logits 很大（如 8×4096×152K×4B ≈ 20
    GB），可用**分块 / 融合交叉熵**（Liger Kernel、`torch.compile`、Cut
    Cross-Entropy）避免实体化；
6.  **Label Smoothing**：把 one-hot 稍微"软化"，在大模型预训练中一般不用；
7.  **z-loss**：额外惩罚 $\\log^2\\sum\_j e^{z\_j}$，抑制 logits
    过大，提高稳定性（PaLM、Gemma 使用），见 [Train
    Stability](0831_LM_Train_Stability.md)。

## 常见数值的直觉

| 交叉熵（nats）                     | 对应 PPL | 说明                         |
| ----------------------------- | ------ | -------------------------- |
| $\\ln V\\approx 10.9$（$V=5$万） | 约 $V$  | 随机猜测，训练初始值（应接近该值，否则初始化有问题） |
| 3.0                           | 约 20   | 普通小模型                      |
| 2.0                           | 约 7.4  | 较好的中型模型                    |
| 1.5                           | 约 4.5  | 强模型（英文文本）                  |
| 1.0                           | 约 2.7  | 非常强                        |

表中三列：交叉熵、对应 PPL、说明。**训练起点的损失应接近 $\\ln V$**，这是快速排查初始化与数据管线 bug 的常用检查，见
[损失曲线解读](0937_LM_Train_LossCurve.md)。

## 其他损失（对比）

| 损失            | 用于                                                      |
| ------------- | ------------------------------------------------------- |
| 交叉熵           | 预训练、SFT                                                 |
| DPO / 偏好损失    | 对齐，见 [DPO 与偏好优化](0965_LM_FT_DPO.md)                     |
| KL 散度         | 蒸馏、RLHF 中的参考约束，见 [LLM 白盒蒸馏](0696_MO_KD_LLM_WhiteBox.md) |
| 对比损失（InfoNCE） | Embedding / CLIP                                        |
| MSE           | 回归、扩散模型噪声预测                                             |

## Reference

  - [Deep Learning Book - Chapter 3 Information
    Theory](https://www.deeplearningbook.org/contents/prob.html)
  - [PyTorch
    CrossEntropyLoss](https://pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html)
  - [Cut Your Losses in Large-Vocabulary Language
    Models](https://arxiv.org/abs/2411.09009)
