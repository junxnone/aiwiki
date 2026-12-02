-----

| Title     | LM Train SmallPretrain                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:32Z`                                |
| Updated @ | `2026-12-02T10:46:32Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/959) |

-----

# 预训练复现与小模型实验

理解大模型预训练的最好方式是**亲手从头训练一个小模型**。用一张到数张消费级 GPU，几小时到几天，就能走完"数据 → Tokenizer →
模型 → 训练 → 评估 → 采样"的完整闭环。属于 [LM
RoadMap](0858_LM_RoadMap.md)，与大规模实践的对应关系见各预训练文章（[Train
Pretrain](0824_LM_Train_Pretrain.md)）。

## 开源参考项目

| 项目                         | 规模              | 特点                               |
| -------------------------- | --------------- | -------------------------------- |
| **nanoGPT**（Karpathy）      | GPT-2 124M      | \~300 行训练代码，最适合入门；可复现 GPT-2 124M |
| **llm.c**                  | GPT-2 124M–1.5B | 纯 C / CUDA 实现，理解底层               |
| **nanochat**               | 小型 ChatGPT 全流程  | 预训练 + SFT + RL，几百美元内训练           |
| **minGPT / mini-LLaMA 系列** | 数十 M–数百 M       | 教学                               |
| **TinyLlama**              | 1.1B / 3T token | 公开训练日志与配置，在 16 张 A100 上约 90 天    |
| **SmolLM / SmolLM2**（HF）   | 135M–1.7B       | 开源数据、配方、评测，质量高                   |
| **OLMo / OLMo 2**（AI2）     | 1B–32B          | **完全开放**数据、代码、日志、检查点             |
| **Pythia**（EleutherAI）     | 14M–12B         | 带全过程检查点，研究训练动态                   |
| **MiniMind / MiniCPM**     | 26M–2B          | 中文友好、低成本                         |

表中三列：项目、规模、特点。

## 一个最小可行路线（单卡 / 几卡）

``` mermaid
flowchart LR
    A["1 选数据<br/>FineWeb-Edu 子集 / TinyStories"] --> B["2 训练 Tokenizer<br/>或复用 GPT-2 / LLaMA 词表"] --> C["3 Token 化并打包<br/>uint16 bin"]
    C --> D["4 定义模型<br/>Decoder-only，RoPE+RMSNorm+SwiGLU"] --> E["5 训练<br/>AdamW + 余弦调度 + BF16"] --> F["6 评估<br/>验证 PPL + 下游小基准"] --> G["7 采样 / 微调<br/>SFT 变成聊天模型"]
```

图中：整个流程可以在一个仓库里完成；每一步在前面的文章中都有对应原理。

### 步骤与对应知识

| 步骤        | 要做的事                                                      | 相关文章                                                                                        |
| --------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| 数据        | TinyStories（几百 MB，几小时能得到会讲故事的小模型）、FineWeb-Edu 10B 样本      | [数据清洗与去重](0921_LM_Train_DataCleaning.md)、[网页爬取与 Common Crawl](0926_LM_Train_CommonCrawl.md) |
| Tokenizer | 复用已有词表或用 SentencePiece / `tokenizers` 训练 8K–32K           | [BPE 与 SentencePiece](0910_LM_Basics_BPE.md)                                                |
| 打包        | 拼接 + 切分为 `seq_len=1024/2048`                              | [数据 Tokenize 与打包](0930_LM_Train_DataPacking.md)                                             |
| 模型        | 12 层、768 维（124M）；或 8 层、512 维（约 30M）                       | [Decoder-only GPT](0894_LM_Basics_GPT.md)、[参数量计算公式](0911_LM_Basics_ParamCount.md)           |
| 优化        | AdamW(0.9, 0.95)，权重衰减 0.1，峰值 LR $6\\times10^{-4}$，预热 + 余弦 | [优化器 SGD 与 Adam](0915_LM_Basics_Optimizers.md)、[学习率调度与预热](0942_LM_Train_LRSchedule.md)      |
| 批大小       | 全局 0.5M token，梯度累积                                        | [批大小与梯度累积](0944_LM_Train_BatchSize.md)                                                      |
| 精度        | BF16 + `torch.compile` + FlashAttention                   | [混合精度 FP16 BF16](0916_LM_Basics_MixedPrecision.md)                                          |
| 监控        | loss、梯度范数、吞吐                                              | [训练监控与排错](0952_LM_Train_Monitoring.md)                                                      |
| 评估        | 验证 PPL、HellaSwag / ARC 等（`lm-eval`）                       | [困惑度 Perplexity](0903_LM_Basics_Perplexity.md)                                              |
| 微调        | 用少量指令数据 SFT 得到聊天能力                                        | [指令微调 SFT 实践](0962_LM_FT_SFT.md)                                                            |

表中三列：步骤、要做的事、相关文章。

## 以 nanoGPT 复现 GPT-2 124M 为例

``` bash
git clone https://github.com/karpathy/nanoGPT && cd nanoGPT
pip install torch numpy transformers datasets tiktoken wandb tqdm
python data/openwebtext/prepare.py                     # 下载 OpenWebText 并 token 化为 train.bin / val.bin（约 9B token，约 17 GB 临时磁盘）
# 8×A100 40GB，约 4 天；单卡可用更小配置
torchrun --standalone --nproc_per_node=8 train.py config/train_gpt2.py
# 小实验：莎士比亚字符级模型，CPU / 单卡几分钟
python data/shakespeare_char/prepare.py && python train.py config/train_shakespeare_char.py
python sample.py --out_dir=out-shakespeare-char                      # 采样
```

预期：GPT-2 124M 在 OpenWebText 上验证损失约 2.85（GPT-2 官方权重在该数据上 3.11，因分布不同），可对照
[损失曲线解读](0947_LM_Train_LossCurve.md) 检查起点（$\\ln
50257\\approx10.8$）与下降趋势。

## 更接近现代配方的小模型（约 100–400M）

  - 架构：RoPE、RMSNorm、SwiGLU、GQA、无偏置、权重绑定，见
    [LLaMA](0504_LM_LLMs_LLaMA.md)；
  - 数据：FineWeb-Edu 的 20–100B token（小模型过训练：$D\\gg20N$），见 [Epoch
    与过训练](0934_LM_Train_Overtraining.md)；
  - 技巧：QK-Norm、$\\mu$P、WSD 学习率、Muon 优化器，见
    [小模型消融实验](0939_LM_Train_Ablation.md)；
  - 吞吐：单张 H100 训练 100M 级模型约 50–100 万 tokens/s，MFU 可达 40%+，见 [训练吞吐
    MFU](0955_LM_Train_MFU.md)；
  - 估算算力：124M、10B token →
    $C=6\\times1.24\\times10^8\\times10^{10}=7.4\\times10^{18}$
    FLOPs，A100（40% MFU）约 16 小时。

## 做实验的建议

1.  **先让一个极小模型过拟合一小批数据**（loss → 0），验证管线无 bug；
2.  **每次只改一个变量**，保留基线，多种子；
3.  记录配置与曲线（W\&B）；
4.  复现已知结果（如 GPT-2 124M 的验证损失）作为**正确性校验**；
5.  然后做**自己的消融**：换激活 / 位置编码 / 数据过滤，看对损失与基准的影响；
6.  学会**读训练曲线**与排查问题，见 [Loss Spike 排查](0954_LM_Train_LossSpike.md)；
7.  最后接上 SFT 与评测，形成完整闭环，见 [LM FT](0410_LM_FT.md)。

## 小模型能学到什么

  - **TinyStories**（Eldan & Li）：用合成的儿童故事训练 ≤ 10M
    参数的模型即可生成连贯故事——说明**数据质量与分布窄化**能让很小模型表现出语言能力；
  - **Phi 系列**：小模型 + 教科书式数据可达到较强推理，见
    [合成数据](0923_LM_Train_SyntheticData.md)；
  - **grokking 与训练动态**：Pythia 的中间检查点可研究能力何时出现；
  - 成本参考：Karpathy 的 nanochat 宣称约 100 美元（8×H100 四小时）训练出一个可对话的小型
    ChatGPT；GPT-2 124M 复现在现代 H100 上约 1–2 小时即可。

## Reference

  - [nanoGPT](https://github.com/karpathy/nanoGPT) /
    [llm.c](https://github.com/karpathy/llm.c) /
    [nanochat](https://github.com/karpathy/nanochat)
  - [TinyLlama](https://arxiv.org/abs/2401.02385)
  - [SmolLM2](https://arxiv.org/abs/2502.02737)
  - [OLMo](https://arxiv.org/abs/2402.00838) /
    [Pythia](https://arxiv.org/abs/2304.01373)
  - [TinyStories](https://arxiv.org/abs/2305.07759)
