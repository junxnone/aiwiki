-----

| Title     | LM Basics Sampling                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:23Z`                                |
| Updated @ | `2026-12-02T13:21:08Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/905) |

-----

# 采样策略 Top-k Top-p

模型给出的是词表上的概率分布，**如何从中选出下一个 token**
决定了输出的质量与多样性。常用策略：**贪心、束搜索、温度采样、Top-k、Top-p（核采样）、Min-p**。属于
[LM RoadMap](0858_LM_RoadMap.md)，温度见 [Softmax
与温度](0904_LM_Basics_SoftmaxTemperature.md)，实现细节见 [Logprobs
与采样实现](1011_LM_Infer_Logprobs.md)。

## 确定性解码

| 策略                   | 做法             | 特点                                        |
| -------------------- | -------------- | ----------------------------------------- |
| **贪心（Greedy）**       | 每步取概率最大的 token | 快速、确定；容易重复、陷入局部最优                         |
| **束搜索（Beam Search）** | 保留 $k$ 条最优候选序列 | 适合翻译 / 摘要等有"标准答案"的任务；开放生成会变得平淡重复，计算量 ×$k$ |

## 随机采样

直接按概率采样（$T=1$）会偶尔选到**低概率的"长尾"词**，造成语义漂移。于是在采样前**截断分布**：

### Top-k

只保留概率最高的 $k$ 个 token，重新归一化后采样：

$$ p'*i=\\begin{cases}p\_i/\\sum*{j\\in V\_k}p\_j & i\\in V\_k\\ 0 &
\\text{否则}\\end{cases} $$

其中：$V\_k$ 是概率最高的 $k$ 个 token 的集合；$p\_i$ 是原概率。缺点：**$k$ 是固定的**——在模型很确定时（只有
1–2 个合理词）$k=50$ 太宽；在不确定时（有上百个合理词）又太窄。

### Top-p（核采样 Nucleus）

取**累积概率恰好超过 $p$** 的最小 token 集合：

$$ V\_p=\\min\\Big{V' : \\sum\_{i\\in V'}p\_i\\ge p\\Big},\\quad
\\text{按概率降序累加} $$

其中：$p$ 是累积概率阈值（如 0.9）；$V\_p$
是满足条件的最小集合。**候选集合大小随分布自适应**：模型很自信时只有几个词，不确定时有很多。Holtzman
等（2019）证明比 Top-k 更自然。

### Min-p

保留概率不低于 $p\_{\\min}\\cdot p\_{\\max}$ 的
token（相对于最大概率设阈值）。高温度下仍能保持连贯，近年被推理框架采用。

``` mermaid
flowchart LR
    A["logits"] --> B["÷ 温度 T"] --> C["softmax"] --> D["Top-k / Top-p / Min-p 截断<br/>+ 重新归一化"] --> E["按概率采样"]
    A --> F["重复惩罚、logit bias、语法约束"] --> B
```

图中：典型流水线——先对 logits 做惩罚 / 约束，再除温度、softmax，随后截断并采样。各库的执行顺序略有差异，见下文。

## 其他控制

| 控制项                                      | 作用                                                                              |
| ---------------------------------------- | ------------------------------------------------------------------------------- |
| `repetition_penalty`                     | 对已出现 token 的 logit 除以惩罚因子（\>1），抑制重复                                             |
| `presence_penalty` / `frequency_penalty` | OpenAI 风格：按是否出现 / 出现次数减 logit                                                   |
| `no_repeat_ngram_size`                   | 禁止重复 n-gram                                                                     |
| `logit_bias`                             | 手动增减某些 token 的 logit                                                            |
| `stop` / `min_tokens` / `max_tokens`     | 长度与停止条件                                                                         |
| `seed`                                   | 固定随机数，便于复现                                                                      |
| 约束解码                                     | 语法 / JSON Schema 只允许合法 token，见 [约束解码 Grammar](1010_LM_Infer_GrammarDecoding.md) |
| `n` / best-of                            | 多采样后选最好                                                                         |

表中两列：控制项、作用。

## 代码示例

``` python
import torch
def sample(logits, T=0.8, top_k=50, top_p=0.9):
    logits = logits / max(T, 1e-5)
    if top_k:                                                    # Top-k
        kth = torch.topk(logits, top_k).values[-1]
        logits = torch.where(logits < kth, torch.full_like(logits, float("-inf")), logits)
    probs = torch.softmax(logits, -1)
    if top_p < 1.0:                                              # Top-p
        sp, si = torch.sort(probs, descending=True)
        cum = sp.cumsum(-1)
        remove = cum - sp > top_p                                # 保证至少保留 1 个 token
        sp[remove] = 0; probs = torch.zeros_like(probs).scatter(-1, si, sp)
        probs = probs / probs.sum()
    return torch.multinomial(probs, 1).item()
```

Hugging Face：`model.generate(do_sample=True, temperature=0.7, top_k=50,
top_p=0.9)`，见 [Transformers 推理入门](0884_LM_Intro_TransformersInfer.md)。

## 选择建议

| 场景             | 建议设置                                                            |
| -------------- | --------------------------------------------------------------- |
| 事实问答 / 代码 / 数学 | 温度 0–0.3，或贪心；top\_p 1.0                                         |
| 翻译 / 摘要        | 贪心或 beam=3–5                                                    |
| 聊天             | 温度 0.7，top\_p 0.9                                               |
| 创意写作           | 温度 1.0，top\_p 0.95，可加 min\_p                                    |
| 多候选 + 投票（自一致性） | 温度 0.7–1.0，采样多次，见 [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md) |

表中两列：场景、建议设置。

## 与推理的关系

  - 采样发生在 **Decode** 每一步，是推理流水线的最后一环，GPU 上的采样 kernel 需要对大词表排序 /
    前缀和，开销不可忽略；
  - 投机解码要求**验证阶段的采样分布与目标模型一致**，见 [Infer
    Speculative](0837_LM_Infer_Speculative.md)；
  - 批量服务中每个请求可有**不同的采样参数**，框架需要支持逐请求采样。

## Reference

  - [The Curious Case of Neural Text Degeneration
    (Top-p)](https://arxiv.org/abs/1904.09751)
  - [Hierarchical Neural Story Generation
    (Top-k)](https://arxiv.org/abs/1805.04833)
  - [Turning Up the Heat: Min-p
    Sampling](https://arxiv.org/abs/2407.01082)
