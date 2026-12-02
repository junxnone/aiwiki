-----

| Title     | LM Basics Autoregressive                              |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:14Z`                                |
| Updated @ | `2026-12-02T10:26:14Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/902) |

-----

# 自回归语言建模

**自回归语言建模**（Autoregressive Language Modeling）是 GPT
类大模型的核心训练目标：把一段文本的联合概率分解为"逐
token 条件概率"的乘积，模型每次根据已有前缀预测下一个 token。属于 [LM
RoadMap](0858_LM_RoadMap.md)，结构见 [Decoder-only
GPT](0894_LM_Basics_GPT.md)。

## 概率分解

对 token 序列 $x\_1,\\dots,x\_T$，由链式法则：

$$ p(x\_1,\\dots,x\_T)=\\prod\_{t=1}^{T}p(x\_t\\mid
x\_1,\\dots,x\_{t-1}) $$

其中：$p(x\_t\\mid x\_{\<t})$ 是在前 $t-1$ 个 token 给定时，第 $t$ 个 token 的条件概率；模型
$p\_\\theta$ 用神经网络近似它，输出词表上的概率分布。**这是一种精确的分解（无近似）**，唯一的近似来自 $p\_\\theta$
的表达能力。

## 训练目标

最大化训练语料的对数似然，等价于最小化交叉熵（见 [交叉熵损失](0908_LM_Basics_CrossEntropy.md)）：

$$ \\mathcal{L}(\\theta) = -\\frac{1}{T}\\sum\_{t=1}^{T}\\log
p\_\\theta(x\_t\\mid x\_{\<t}) $$

其中：$\\theta$ 是模型参数；每个位置都产生一个监督信号（预测它自己的"下一个 token"），因此一条长度 $T$ 的序列提供 $T$
个训练样本——**训练效率很高**。

## Teacher Forcing 与因果掩码

训练时，输入是真实序列 $x\_{1:T-1}$，目标是向左错一位的 $x\_{2:T}$：

``` text
输入：   <bos> 我   爱   北京
目标：   我    爱   北京 <eos>
```

模型一次前向并行算出**所有位置**的预测，靠**因果掩码**保证位置 $t$ 看不到 $t$ 之后的内容，见 [Encoder 与
Decoder 架构](0887_LM_Basics_EncoderDecoder.md)。这叫 **teacher
forcing**（用真实前缀而不是模型自己的预测）。

## 生成（推理）

逐 token 生成，把预测的 token 追加到输入，循环：

``` mermaid
flowchart LR
    A["前缀 x_1..x_t"] --> B["模型前向"] --> C["logits → softmax<br/>词表概率分布"] --> D["采样 / 取最大<br/>得到 x_{t+1}"]
    D --> E["追加到前缀"] --> A
    D --> F{"遇到 EOS 或达到长度上限?"}
    F -- 是 --> G["结束"]
```

图中：每一步用当前前缀预测下一个 token，采样后追加，直到遇到结束符。采样方式见 [采样策略 Top-k
Top-p](0905_LM_Basics_Sampling.md)；用 KV Cache 避免重复计算，见 [Infer
KVCache](0838_LM_Infer_KVCache.md)。

## 为什么这个简单目标能学到那么多

预测下一个 token
要求模型**压缩并理解**前文：语法、事实、逻辑、风格、代码语义、因果关系都有助于降低预测损失。当损失足够低，模型就隐含了世界知识与推理能力——这是"预训练即压缩"的观点（Sutskever）。

## 局限

1.  **暴露偏差（Exposure Bias）**：训练时看到真实前缀，推理时看到自己生成的（可能有错）前缀，误差会累积；
2.  **串行生成**：无法并行生成多个 token，延迟与长度成正比，这是推理优化（投机解码、多 Token 预测）的出发点，见 [投机解码
    Medusa EAGLE](0998_LM_Infer_MedusaEAGLE.md)、[多 Token
    预测](1164_LM_Frontier_MultiTokenPrediction.md)；
3.  **单向**：只用左侧上下文，对"填空"任务不如双向模型，可用 FIM（Fill-in-the-Middle）训练补足（代码补全常用）；
4.  **不保证事实**：学的是分布而非真值，见 [大模型的局限与幻觉](0874_LM_Intro_Limitations.md)；
5.  **错误的"反转诅咒"**：学到"A 是 B 的 X"不一定能推出"B 的 X 是 A"。

## 相关目标对照

| 目标        | 做法          | 代表                                                 |
| --------- | ----------- | -------------------------------------------------- |
| 自回归 CLM   | 预测下一个 token | GPT、LLaMA                                          |
| 掩码 MLM    | 预测被遮蔽 token | BERT，见 [Encoder-only BERT](0893_LM_Basics_BERT.md) |
| 去噪 / Span | 恢复被破坏的文本    | T5、BART                                            |
| **FIM**   | 给定前后缀预测中间   | 代码模型                                               |
| 前缀 LM     | 前缀双向，后文自回归  | GLM、UL2                                            |

详见 [语言模型的训练目标 CLM 与 MLM](0907_LM_Basics_TrainingObjective.md)。

## Reference

  - [Language Models are Unsupervised Multitask
    Learners](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)
  - [Efficient Training of Language Models to Fill in the
    Middle](https://arxiv.org/abs/2207.14255)
  - [The Reversal Curse](https://arxiv.org/abs/2309.12288)
