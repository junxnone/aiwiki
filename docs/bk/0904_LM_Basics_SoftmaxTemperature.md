-----

| Title     | LM Basics SoftmaxTemperature                          |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:20Z`                                |
| Updated @ | `2026-12-02T10:26:20Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/904) |

-----

# Softmax 与温度

语言模型最后一层输出每个词的**原始分数（logits）**，**Softmax** 把它们变成概率分布；**温度（temperature）**
通过缩放 logits 控制分布的"尖锐程度"，从而控制生成的随机性。属于 [LM
RoadMap](0858_LM_RoadMap.md)，采样策略见 [采样策略 Top-k
Top-p](0905_LM_Basics_Sampling.md)。

## Softmax

$$ p\_i = \\text{softmax}(\\mathbf{z})*i =
\\frac{e^{z\_i}}{\\sum*{j=1}^{V} e^{z\_j}} $$

其中：$\\mathbf z\\in\\mathbb{R}^V$ 是 logits（$V$ 为词表大小）；$z\_i$ 是第 $i$ 个
token 的分数；$p\_i$ 是概率，满足 $p\_i\>0,\\ \\sum\_i p\_i=1$。性质：**平移不变**（所有 $z$
同加常数结果不变），所以实现时先减最大值保证数值稳定：

``` python
import torch
z = torch.tensor([2.0, 1.0, 0.1])
p = torch.softmax(z - z.max(), dim=-1)           # 减 max 防止 exp 溢出
```

## 温度

引入温度 $T$（也记 $\\tau$）：

$$ p\_i(T) = \\frac{e^{z\_i/T}}{\\sum\_j e^{z\_j/T}} $$

其中：$T\>0$ 是温度；$T=1$ 为原始分布。

| 温度 $T$         | 分布                        | 行为                   |
| -------------- | ------------------------- | -------------------- |
| $T\\to 0$      | 趋向 one-hot（最大 logit 概率→1） | 等价**贪心解码**，确定、保守、易重复 |
| $T\<1$         | 更尖锐                       | 更集中、更确定、更"稳"         |
| $T=1$          | 模型原始分布                    | 按模型信念采样              |
| $T\>1$         | 更平坦                       | 更多样、更有"创意"，也更易出错、胡言  |
| $T\\to\\infty$ | 趋向均匀分布                    | 近乎随机                 |

表中三列：温度、分布、行为。

例：$\\mathbf z=(2,1,0)$：$T=1$ 时 $p\\approx(0.665,0.245,0.090)$；$T=0.5$ 时
$p\\approx(0.867,0.117,0.016)$（更尖）；$T=2$ 时
$p\\approx(0.506,0.307,0.186)$（更平）。

``` mermaid
flowchart LR
    L["logits z"] --> D["除以温度 T"] --> S["softmax"] --> P["概率分布 p"] --> M["采样 / 贪心"]
```

图中：温度作用在 softmax 之前；它只改变分布形状，不改变各 token 的**排序**（贪心结果不变）。

## 实际使用建议

| 场景                 | 推荐温度               |
| ------------------ | ------------------ |
| 代码生成、数学、信息抽取、结构化输出 | 0–0.3              |
| 问答、摘要、翻译           | 0.2–0.7            |
| 聊天、写作              | 0.7–1.0            |
| 创意写作、头脑风暴          | 1.0–1.3（并配合 top-p） |
| 需要多样候选（如自一致性采样）    | 0.7–1.0            |

表中两列：场景、推荐温度。其他注意：

  - 温度与 **Top-p / Top-k** 同时使用，通常**先温度、再截断、再采样**，见 [采样策略 Top-k
    Top-p](0905_LM_Basics_Sampling.md)；
  - 许多 API 建议**只调温度或 top\_p 其一**；
  - **推理模型**（o1 / R1 类）往往固定或建议特定温度（如 0.6），不要随意调高；
  - $T=0$ 在 API 中常实现为贪心，但仍可能因并行计算的浮点非确定性而输出不完全一致，见 [Logprobs
    与采样实现](1000_LM_Infer_Logprobs.md)。

## 温度在其他场景

1.  **知识蒸馏**：用高温 $T$ 让教师输出软标签，暴露类间相似性，学生再用同温度匹配，见 [知识蒸馏](0207_MO_KD.md)；
2.  **对比学习（CLIP）**：可学习的温度控制相似度分布的锐度，见 [CLIP 对比学习](1104_LM_VLM_CLIP.md)；
3.  **注意力**：缩放 $1/\\sqrt{d\_k}$ 本质上就是一个温度，防止点积过大使 softmax 饱和，见
    [SDPA](0499_ML_Attention_SDPA.md)；
4.  **校准**：Temperature Scaling 用一个标量温度校正分类器过度自信；
5.  **MoE 门控**：路由 softmax 的温度影响专家选择的均衡性，见 [Train
    MoE](0828_LM_Train_MoE.md)。

## 数值与工程细节

  - **在 FP32 里做 softmax**：BF16/FP16 的 logits 直接 softmax 可能精度不足，输出头常转为
    FP32；
  - **词表很大**（15 万）时，softmax 与 logits 的显存也不小：$B\\times T\\times
    V$，长序列训练时常用 chunked loss 或融合交叉熵（如 Liger Kernel）；
  - **Logit 软上限（soft-capping）**：Gemma 2 对 logits 做 $\\tanh$ 限幅，避免极端值；
  - **Log-softmax**：计算概率对数（用于损失与 logprobs）时直接用 `log_softmax`，比
    `log(softmax)` 稳定。

## Reference

  - [The Curious Case of Neural Text
    Degeneration](https://arxiv.org/abs/1904.09751)
  - [Distilling the Knowledge in a Neural
    Network](https://arxiv.org/abs/1503.02531)
  - [On Calibration of Modern Neural
    Networks](https://arxiv.org/abs/1706.04599)
