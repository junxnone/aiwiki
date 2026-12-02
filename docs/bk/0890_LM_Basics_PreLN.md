-----

| Title     | LM Basics PreLN                                       |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:17:51Z`                                |
| Updated @ | `2026-12-02T13:20:33Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/890) |

-----

# Pre-LN 与 Post-LN

LayerNorm 放在子层**之前**还是**之后**，对深层 Transformer 的训练稳定性影响巨大。原论文用
**Post-LN**，现代大模型几乎都改用 **Pre-LN**（或其变体）。属于 [LM
RoadMap](0858_LM_RoadMap.md)，基础见
[残差连接与归一化](0888_LM_Basics_ResidualNorm.md)。

## 两种排布

$$ \\text{Post-LN:}\\quad \\mathbf{x}\_{l+1} =
\\text{LN}\\big(\\mathbf{x}\_l + F(\\mathbf{x}\_l)\\big) $$

$$ \\text{Pre-LN:}\\quad \\mathbf{x}\_{l+1} = \\mathbf{x}\_l +
F\\big(\\text{LN}(\\mathbf{x}\_l)\\big) $$

其中：$\\mathbf{x}\_l$ 是第 $l$ 层输入；$F$ 是子层（注意力或 FFN）；LN 是层归一化。Post-LN
先相加再归一化——归一化在**残差主干上**；Pre-LN 只归一化子层输入，**主干保持纯加法**。

``` mermaid
flowchart LR
    subgraph Post[Post-LN 原始 Transformer]
      A1["x"] --> B1["子层 F"] --> C1(("+")) --> D1["LN"] --> E1["输出"]
      A1 --> C1
    end
    subgraph Pre[Pre-LN GPT-2 / LLaMA]
      A2["x"] --> B2["LN"] --> C2["子层 F"] --> D2(("+")) --> E2["输出"]
      A2 --> D2
    end
```

图中：Post-LN 的残差路径经过 LN，输出被重新缩放；Pre-LN 的残差路径是纯恒等映射
$\\mathbf{x}+F(\\cdot)$，梯度可以无损地直达底层。

## 训练稳定性差异

Xiong 等（2020）分析表明：

  - **Post-LN**：输出层附近的梯度范数**随深度增大**，初始化时梯度很大，必须用**学习率预热（warmup）**，并且深层（\>
    12–24 层）时容易发散；
  - **Pre-LN**：各层梯度范数基本一致，**可以不用或少用 warmup**，深层训练稳定，因此成为大模型默认。

但是 Pre-LN 也有缺点：

  - 随着深度增加，**主干的幅值不断累加增长**，高层子层的贡献相对变小（"表示塌缩"，深层作用被削弱）；
  - 最终质量在某些设置下略逊于调好的 Post-LN。

## 折中与变体

| 方案                     | 做法                                          | 使用                                                              |
| ---------------------- | ------------------------------------------- | --------------------------------------------------------------- |
| **Pre-LN**             | 子层前归一化                                      | GPT-2/3、LLaMA、Qwen、DeepSeek 等主流                                 |
| **Post-LN**            | 子层后归一化                                      | 原始 Transformer、BERT                                             |
| **Sandwich / Peri-LN** | 子层前后都归一化（输入和输出）                             | Gemma 2、Chameleon 等，稳定大规模训练                                     |
| **DeepNorm**           | Post-LN + 放大残差 $\\alpha\\mathbf{x}$ + 特殊初始化 | 可训练 1000 层，见 DeepNet                                            |
| **QK-Norm**            | 对 Q、K 额外归一化                                 | 防止注意力 logits 爆炸，见 [Train Stability](0831_LM_Train_Stability.md) |
| **最终 LN**              | Pre-LN 在最后一层输出前加一个 LN                       | 几乎必需                                                            |

表中三列：方案、做法、使用。

## 实践建议

1.  **默认 Pre-LN + RMSNorm**，见 [RMSNorm](0891_LM_Basics_RMSNorm.md)；
2.  别忘了**最后的归一化层**（final norm）；
3.  训练不稳（loss spike）时可考虑 QK-Norm、Peri-LN、降低学习率，见 [Loss Spike
    排查](0954_LM_Train_LossSpike.md)；
4.  做**量化**时，Pre-LN 的残差流含有少数**极大幅值的离群维度**，是激活量化的难点，见
    [SmoothQuant](1023_MO_Quantization_LLM_SmoothQuant.md)；
5.  微调一般沿用原结构，不改变 Norm 位置。

## Reference

  - [On Layer Normalization in the Transformer
    Architecture](https://arxiv.org/abs/2002.04745)
  - [DeepNet: Scaling Transformers to 1,000
    Layers](https://arxiv.org/abs/2203.00555)
  - [Gemma 2 Technical Report](https://arxiv.org/abs/2408.00118)
