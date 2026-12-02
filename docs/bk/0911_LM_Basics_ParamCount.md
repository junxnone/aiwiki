-----

| Title     | LM Basics ParamCount                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:44Z`                                |
| Updated @ | `2026-12-02T10:26:44Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/911) |

-----

# 参数量计算公式

知道一个模型"7B"是怎么来的，能让你在拿到 `config.json` 时立刻估出参数量、显存和算力。本文给出 Decoder-only
Transformer 的参数量公式并用 LLaMA 校验。属于 [LM RoadMap](0858_LM_RoadMap.md)，后续估算见
[训练 FLOPs
估算](0912_LM_Basics_TrainFLOPs.md)、[显存占用估算](0913_LM_Basics_MemoryEstimate.md)。

## 符号

| 符号        | 含义                        |
| --------- | ------------------------- |
| $L$       | Transformer 层数            |
| $d$       | 隐藏维度（hidden size）         |
| $h$       | 注意力头数（Q 头数）；$d\_h=d/h$    |
| $h\_{kv}$ | KV 头数（MHA 时 $=h$，GQA 时更小） |
| $d\_{ff}$ | FFN 中间维度                  |
| $V$       | 词表大小                      |

表中两列：符号、含义。

## 每层参数

**注意力**（带 GQA，线性层无偏置）：

$$ P\_{\\text{attn}} = d\\cdot d \\ (W\_Q) + d\\cdot (h\_{kv}d\_h)\\
(W\_K) + d\\cdot (h\_{kv}d\_h)\\ (W\_V) + d\\cdot d\\ (W\_O) = 2d^2 +
2,d,h\_{kv}d\_h $$

其中：$W\_Q,W\_O$ 都是 $d\\times d$；$W\_K,W\_V$ 是 $d\\times(h\_{kv}d\_h)$。MHA
时 $h\_{kv}d\_h=d$，得 $4d^2$。

**FFN（SwiGLU，三个矩阵）**：

$$ P\_{\\text{ffn}} = 3,d,d\_{ff} $$

其中：gate、up、down 三个矩阵各 $d\\times d\_{ff}$。若是标准 FFN（两个矩阵）则为 $2,d,d\_{ff}$。

**归一化**：每层两个 RMSNorm，共 $2d$（可忽略）。

## 总参数

$$ P = L,(P\_{\\text{attn}}+P\_{\\text{ffn}}+2d) + V,d\\
(\\text{Embedding}) + V,d\\ (\\text{输出头}) + d\\ (\\text{最终 Norm}) $$

其中：Embedding 与输出头各 $V d$；**若输入输出共享权重（tied
embedding），只算一份**。经验近似（MHA、$d\_{ff}=4d$ 或
SwiGLU 的 $\\frac83 d$）：

$$ P \\approx 12,L,d^2\\ +\\ V,d \\quad(\\text{忽略小项}) $$

其中：$12Ld^2$ 来自每层 $4d^2$（注意力）+ $8d^2$（FFN）。

## 用 LLaMA-2-7B 校验

配置：$L=32,\\ d=4096,\\ h=h\_{kv}=32,\\ d\_h=128,\\ d\_{ff}=11008,\\
V=32000$（不共享）：

| 项目        | 计算                         | 参数           |
| --------- | -------------------------- | ------------ |
| 每层注意力     | $4\\times4096^2$           | 67.1 M       |
| 每层 FFN    | $3\\times4096\\times11008$ | 135.3 M      |
| 每层合计      |                            | 202.4 M      |
| 32 层      | $32\\times202.4$ M         | 6476 M       |
| Embedding | $32000\\times4096$         | 131 M        |
| 输出头       | $32000\\times4096$         | 131 M        |
| **合计**    |                            | **约 6.74 B** |

表中三列：项目、计算、参数。与官方 6.74B 吻合。

## LLaMA-3-8B（GQA）

$L=32,\\ d=4096,\\ h=32,\\ h\_{kv}=8,\\ d\_h=128,\\ d\_{ff}=14336,\\
V=128256$：

  - 每层注意力：$2d^2+2dh\_{kv}d\_h = 2\\times16.78\\text{M} +
    2\\times4096\\times1024 = 33.6\\text{M}+8.4\\text{M}=41.9\\text{M}$；
  - 每层 FFN：$3\\times4096\\times14336=176.2$ M；
  - 32 层：$(41.9+176.2)\\times32\\approx 6980$ M；
  - Embedding + 头：$2\\times128256\\times4096\\approx 1051$ M；
  - 合计约 **8.03 B**。

可见**大词表**使 Embedding 占比不小（约 13%）。

## 脚本

``` python
def llm_params(L, d, h, h_kv, d_ff, V, tie=False, gated=True):
    dh = d // h
    attn = 2 * d * d + 2 * d * h_kv * dh
    ffn = (3 if gated else 2) * d * d_ff
    emb = V * d * (1 if tie else 2)
    return L * (attn + ffn + 2 * d) + emb + d

print(llm_params(32, 4096, 32, 32, 11008, 32000) / 1e9)      # 6.74
print(llm_params(32, 4096, 32, 8, 14336, 128256) / 1e9)      # 8.03
```

也可以直接从模型对象统计：`sum(p.numel() for p in model.parameters())`。

## MoE 的参数量

MoE 把 FFN 换成 $E$ 个专家，每个 token 激活 $k$ 个：

$$ P\_{\\text{total}}\\approx L,(P\_{\\text{attn}}+E\\cdot
3,d,d\_{ff}^{\\text{expert}}+\\text{路由}) + \\text{Emb},\\qquad
P\_{\\text{active}}\\approx L,(P\_{\\text{attn}}+k\\cdot
3,d,d\_{ff}^{\\text{expert}}) + \\text{Emb} $$

其中：$E$ 是专家总数；$k$ 是每 token 激活专家数；$d\_{ff}^{\\text{expert}}$
是单个专家的中间维度。**总参数决定显存，激活参数决定每 token
计算量**。例：Mixtral 8×7B 总参数约 46.7B，激活约 12.9B；DeepSeek-V3 总
671B，激活 37B，见 [Train MoE](0828_LM_Train_MoE.md)。

## 用途

  - 看到新模型 config，**快速判断规模**与显存，见
    [模型与硬件匹配](0866_LM_Intro_HardwareMatch.md)；
  - 估算**训练算力**：$C\\approx 6PD$，见 [训练 FLOPs
    估算](0912_LM_Basics_TrainFLOPs.md)；
  - 设计**自己的模型**：给定参数预算选 $L,d$（宽深比约 $d\\approx 100L$ 左右的经验，大模型随规模增大），见
    [Train Architecture](0823_LM_Train_Architecture.md)；
  - 对比"参数量"与"有效参数"：LoRA 只训练 0.1%–1% 参数，见 [LoRA](0406_LM_FT_LoRA.md)。

## Reference

  - [LLaMA](https://arxiv.org/abs/2302.13971) /
    [Llama 3](https://arxiv.org/abs/2407.21783)
  - [Scaling Laws for Neural Language
    Models](https://arxiv.org/abs/2001.08361)
  - [Mixtral of Experts](https://arxiv.org/abs/2401.04088)
