-----

| Title     | LM Basics Perplexity                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:17Z`                                |
| Updated @ | `2026-12-02T10:26:17Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/903) |

-----

# 困惑度 Perplexity

**困惑度（Perplexity，PPL）** 是评估语言模型最经典的指标：衡量模型对一段文本的"意外程度"。PPL
越低，说明模型对文本的预测越准。属于 [LM
RoadMap](0858_LM_RoadMap.md)，更多指标见 [LLMs
Metrics](0503_LM_LLMs_Metrics.md)。

## 定义

对测试文本 $x\_1,\\dots,x\_T$：

$$ \\text{PPL} = \\exp\!\\Big(-\\frac{1}{T}\\sum\_{t=1}^{T}\\log
p\_\\theta(x\_t\\mid x\_{\<t})\\Big)=\\exp(\\mathcal{L}) $$

其中：$\\mathcal{L}$ 是平均交叉熵损失（以自然对数计，见
[交叉熵损失](0908_LM_Basics_CrossEntropy.md)）；$p\_\\theta$
是模型预测概率。**PPL 是交叉熵的指数**。

直觉："**模型在每个位置平均相当于在多少个等可能的候选词里犹豫**"——PPL=10 表示平均像在 10 个词里随机选；PPL=1
是完美预测；PPL=词表大小 $V$ 则等同于随机猜。

例：某模型对每个 token 平均给真实词 25% 的概率，则 $\\mathcal{L}=\\ln 4$，$\\text{PPL}=4$。

## 使用场景

  - 比较**同一份数据、同一 Tokenizer** 下的语言模型质量（如 WikiText-2、C4）；
  - **训练监控**：预训练的验证集 PPL 随训练下降；
  - **量化 / 剪枝 / 蒸馏评估**：压缩后 PPL 上升多少是最快的质量检查，见
    [量化精度评估](1018_MO_Quantization_LLM_Evaluation.md)；
  - **数据过滤**：用小模型的 PPL 过滤低质量文本（KenLM / 小 LM 打分），见
    [数据质量评估](0924_LM_Train_DataQuality.md)；
  - **检测机器生成文本 / 污染**（PPL 异常低可能是见过的数据），见
    [评测集污染](1142_LM_Eval_Contamination.md)。

## 计算方法

``` python
import torch, math
from transformers import AutoTokenizer, AutoModelForCausalLM
tok = AutoTokenizer.from_pretrained("gpt2"); m = AutoModelForCausalLM.from_pretrained("gpt2").eval().cuda()
text = open("wiki.test.txt").read()
ids = tok(text, return_tensors="pt").input_ids.cuda()
ctx, stride = 1024, 512                               # 滑动窗口，避免超过上下文长度，每个 token 尽量有足够前文
nll_sum, n_tok, prev_end = 0.0, 0, 0
for begin in range(0, ids.size(1), stride):
    end = min(begin + ctx, ids.size(1)); trg = end - prev_end            # 只对新增部分计算损失
    x = ids[:, begin:end]; y = x.clone(); y[:, :-trg] = -100              # -100 = 忽略
    with torch.no_grad(): loss = m(x, labels=y).loss
    nll_sum += loss.item() * trg; n_tok += trg; prev_end = end
    if end == ids.size(1): break
print("PPL =", math.exp(nll_sum / n_tok))
```

要点：

  - **滑动窗口**评估能更接近"每个 token 都有足够上下文"的真实水平，不分段（不重叠）会高估 PPL；
  - 只统计**被预测的 token**，忽略 padding；
  - `lm-evaluation-harness`、`llama.cpp perplexity` 工具可直接评测。

## 注意事项（容易误用）

1.  **不同 Tokenizer 的 PPL 不可比**：词表不同，每个 token 的信息量不同。可改用\*\*每字节比特数（bits
    per byte, BPB）\*\*或按字符归一化：

$$ \\text{BPB} = \\frac{\\sum\_t -\\log\_2 p\_\\theta(x\_t\\mid
x\_{\<t})}{\\text{文本字节数}} $$

其中：分子是总信息量（比特）；分母是原文的字节数；BPB 与 Tokenizer 无关，可以跨模型比较； 2. **PPL 低 ≠
对话好**：对齐后的 Chat 模型 PPL 通常**高于**Base 模型，因为它们偏离了自然文本分布； 3. **PPL
与下游任务相关但不等价**：小幅 PPL 差异未必体现在任务表现上，需配合基准评测，见 [基准测试 MMLU 与
C-Eval](1134_LM_Eval_MMLU.md)； 4. **数据域依赖**：在维基文本上 PPL 低，不代表代码或医学文本上好；
5. **上下文长度**：评估长上下文能力时，看 PPL 随位置的变化曲线（长文本末尾 PPL 不应上升），见
[长上下文评测](1137_LM_Eval_LongContext.md)； 6.
**数据泄漏**：评测集进入训练集会使 PPL 虚低。

## 典型数值（WikiText-2，仅作量级参考）

| 模型                          | PPL（约）    |
| --------------------------- | --------- |
| GPT-2 small                 | 25–30     |
| LLaMA-2-7B（FP16）            | 约 5.5     |
| LLaMA-2-7B INT4（GPTQ / AWQ） | 约 5.7–5.9 |
| LLaMA-2-70B                 | 约 3.3     |

表中两列：模型、PPL；量级随评测设置（窗口、数据版本）变化。量化后 PPL 上升 0.1–0.3 通常可接受，见 [GPTQ 与
AWQ](1011_MO_Quantization_LLM_GPTQAWQ.md)。

## Reference

  - [Perplexity of fixed-length models - Hugging
    Face](https://huggingface.co/docs/transformers/perplexity)
  - [Evaluation Metrics for Language Modeling (The
    Gradient)](https://thegradient.pub/understanding-evaluation-metrics-for-language-models/)
