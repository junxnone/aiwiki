-----

| Title     | LM Infer Logprobs                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:09:32Z`                                 |
| Updated @ | `2026-12-02T11:09:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1011) |

-----

# Logprobs 与采样实现

模型每步输出的是词表上的 **logits**。如何从中得到下一个
token——**采样策略**——决定输出的多样性与质量；**logprobs**
则让你观察模型对每个候选的置信度，用于评估、校准与调试。属于 [LM RoadMap](0858_LM_RoadMap.md)，解码基础见
[LM Infer Basics](0834_LM_Infer_Basics.md)。

## 从 logits 到概率

$$ p\_i=\\frac{\\exp(z\_i/T)}{\\sum\_j\\exp(z\_j/T)},\\qquad \\log
p\_i=\\frac{z\_i}{T}-\\log\\sum\_j\\exp\!\\Big(\\frac{z\_j}{T}\\Big) $$

其中：$z\_i$ 是第 $i$ 个词的 logit；$T$ 是**温度**；$\\log p\_i$ 就是
**logprob**。数值上应使用 log-softmax（减去最大值）避免溢出。$T\\to0$
趋近贪心，$T=1$ 为原始分布，$T\>1$ 更平坦。

## 常用采样策略

| 策略                   | 做法                                              | 效果                  |
| -------------------- | ----------------------------------------------- | ------------------- |
| **贪心（Greedy）**       | 取 $\\arg\\max$                                  | 确定性、可能重复、缺乏多样性      |
| **温度采样**             | 按 $T$ 缩放后按概率采样                                  | $T$ 越大越随机           |
| **Top-k**            | 只在概率最高的 $k$ 个里采样                                | 截断长尾                |
| **Top-p（Nucleus）**   | 取累计概率达到 $p$ 的最小集合                               | 自适应候选数，常用 0.9–0.95  |
| **Min-p**            | 保留概率 $\\ge p\_{\\min}\\cdot p\_{\\max}$ 的 token | 对高温更稳健              |
| **Typical / Eta 采样** | 按信息量筛选                                          | 研究用                 |
| **重复惩罚 / 频率 / 存在惩罚** | 对已出现 token 降 logit                              | 抑制重复                |
| **Beam Search**      | 保留 $b$ 条最优路径                                    | 翻译 / 摘要；开放生成易产生保守文本 |
| **Mirostat**         | 控制困惑度恒定                                         | 稳定风格                |

表中三列：策略、做法、效果。

### 应用顺序（典型引擎）

``` mermaid
flowchart LR
    L["logits"] --> P["惩罚：重复 / 频率 / 存在 / logit_bias / 语法掩码"] --> T["温度缩放"] --> K["Top-k"] --> N["Top-p / Min-p"] --> S["归一化后按概率采样"]
```

图中：先应用各类惩罚与约束，再缩放温度，再逐步截断候选集合，最后采样；不同引擎顺序略有差异，会影响结果。

## Top-p 的实现要点

对概率降序排序，累积和，找到最小的集合 $S$：

$$ S=\\arg\\min\_{S'}\\ |S'|\\quad\\text{s.t.}\\quad\\sum\_{i\\in
S'}p\_i\\ge p $$

其中：$p$ 是阈值（如 0.9）；把 $S$ 之外的概率置 0 并重新归一化。GPU 上排序词表（10 万以上）较慢，引擎用 **Top-k
先裁剪、基于 bucket / 二分的 Top-p** 加速（FlashInfer 提供 sampling kernel）。

## Logprobs：用途与接口

  - **置信度 / 不确定性**：序列平均 logprob、首 token 概率可估计回答置信度，见
    [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)；
  - **分类 / 评测**：对候选选项只比较其 logprob（MMLU 的 lm-eval 做法），见 [基准测试 MMLU 与
    C-Eval](1145_LM_Eval_MMLU.md)；
  - **困惑度（Perplexity）**：$\\text{PPL}=\\exp\\big(-\\frac1n\\sum\_t\\log
    p(x\_t\\mid x\_{\<t})\\big)$，量化精度评估，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
  - **调试**：检查模型是否"犹豫"、哪个 token 引发分歧；
  - **蒸馏 / RL**：KL 散度与奖励需要 logprobs，见 [RLHF 与 PPO](0975_LM_FT_RLHF.md)；
  - **重排序**：对多个候选按总 logprob 重排。

API 示例（OpenAI 兼容）：

``` json
{"model":"MODEL","messages":[...],"logprobs":true,"top_logprobs":5,"temperature":0.7,"top_p":0.9,"seed":42,
 "frequency_penalty":0.2,"presence_penalty":0.0,"logit_bias":{"50256":-100},"max_tokens":128,"stop":["\n\n"]}
```

``` python
# vLLM
from vllm import SamplingParams
sp = SamplingParams(temperature=0.7, top_p=0.9, top_k=50, min_p=0.05, repetition_penalty=1.05,
                    logprobs=5, prompt_logprobs=1, seed=42, max_tokens=128)
```

`prompt_logprobs` 返回提示 token 的 logprob（用于评测 PPL）。

## 实践与坑

1.  **确定性输出**：`temperature=0`（或 `top_k=1`）+ 固定
    `seed`；但**批组成与并行归约顺序**会导致浮点差异，输出仍可能略有不同，见
    [Continuous Batching](1001_LM_Infer_ContinuousBatching.md)；
2.  **不要同时把 Top-p 与 Top-k 设得过严**；
3.  **重复惩罚过大**会破坏代码 / 结构化文本（正当重复被惩罚）；
4.  **推理模型**（R1、o1 类）常推荐 $T\\approx0.6$、$p\\approx0.95$，不建议贪心；
5.  **logprobs 的开销**：返回 top-$k$ logprobs 增加传输与排序开销，仅在需要时开启；
6.  **量化 / 精度**：BF16 的 logprob 有噪声，比较时使用相同设置；
7.  **与结构化输出配合**：语法掩码在温度之前应用，见 [约束解码
    Grammar](1010_LM_Infer_GrammarDecoding.md)；
8.  **投机解码**需要采样分布一致才能无损，见 [投机解码 Medusa
    EAGLE](1009_LM_Infer_MedusaEAGLE.md)。

## 参数选择参考

| 任务             | 建议                              |
| -------------- | ------------------------------- |
| 代码 / 事实问答 / 抽取 | $T=0$–0.3                       |
| 通用对话           | $T=0.7$，top-p 0.9               |
| 创意写作           | $T=0.9$–1.1，top-p 0.95，可加 min-p |
| 翻译 / 摘要        | $T\\le0.3$ 或 Beam               |
| 推理模型           | $T=0.6$，top-p 0.95              |

表中两列：任务、建议。

## Reference

  - [The Curious Case of Neural Text Degeneration
    (Top-p)](https://arxiv.org/abs/1904.09751)
  - [Min-p Sampling](https://arxiv.org/abs/2407.01082)
  - [Mirostat](https://arxiv.org/abs/2007.14966)
  - [vLLM
    SamplingParams](https://docs.vllm.ai/en/latest/api/vllm/sampling_params.html)
  - [FlashInfer sampling](https://docs.flashinfer.ai/api/sampling.html)
