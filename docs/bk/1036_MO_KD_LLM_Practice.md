-----

| Title     | MO KD LLM Practice                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:32Z`                                 |
| Updated @ | `2026-12-02T11:24:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1036) |

-----

# 蒸馏小模型实战

**知识蒸馏（KD）**让小模型（学生）学习大模型（教师）的行为。LLM 蒸馏分**白盒**（访问教师 logits /
隐状态）与**黑盒**（只有生成文本）。本文给出可操作的实践流程。属于 [LM
RoadMap](0858_LM_RoadMap.md)，原理见
[白盒蒸馏](0696_MO_KD_LLM_WhiteBox.md)、[黑盒蒸馏](0697_MO_KD_LLM_BlackBox.md)。

## 选择路线

``` mermaid
flowchart TD
    A["有教师权重吗？"] -- "有（开源）" --> B["白盒：logits 蒸馏 / 隐状态对齐"]
    A -- "无（API）" --> C["黑盒：教师生成数据 → SFT / 偏好"]
    B --> D{"词表相同？"}
    D -- "是" --> E["直接 KL 蒸馏"]
    D -- "否" --> F["用生成数据 SFT，或词表对齐方法（ULD、DSKD）"]
```

图中：有开源教师且词表一致时白盒最强；否则走黑盒（生成数据）路线。

## 白盒：logits 蒸馏

学生最小化与教师 next-token 分布的散度，加上真实标签损失：

$$
\\mathcal{L}=\\alpha,\\mathcal{L}*{\\text{CE}}(y,,p\_s)+(1-\\alpha),T^{2},D*{\\text{KL}}\\big(p\_t^{(T)}\\
\\Vert\\ p\_s^{(T)}\\big),\\qquad p^{(T)}=\\text{softmax}(z/T) $$

其中：$p\_t,p\_s$ 是教师 / 学生的输出分布；$z$ 是 logits；$T$ 是**温度**（常用
1–2，软化分布以传递"暗知识"）；$\\alpha$ 是硬标签权重；$T^2$
补偿温度对梯度的缩放。

LLM 蒸馏的特殊点：

  - **KL 方向**：前向 KL（$D(p\_t\\Vert p\_s)$）使学生"覆盖"教师所有模式；\*\*反向
    KL（MiniLLM）\*\*更偏向"模式寻优"，减少学生生成低质量 / 幻觉，适合生成任务；\*\*广义
    JSD（GKD）**折中，并**使用学生自己生成的序列（on-policy）\*\*训练以缓解训练—推理分布失配；
  - **词表 Top-k 截断**：词表大（10 万+），存 / 算全分布昂贵——只保存教师 Top-k（如 20–100）logits
    与对应概率，足够有效；
  - **离线 vs 在线**：提前把教师 logits 缓存到磁盘（离线，便宜）或训练时实时前向教师（在线，灵活但显存 / 算力翻倍）；
  - **隐状态 / 注意力对齐**：额外 MSE 项对齐中间层（需处理维度差异）；
  - **剪枝 + 蒸馏**：从教师结构化剪枝得到学生初始化，再蒸馏（Minitron），见
    [层剪枝与深度压缩](1035_MO_Pruning_LLM_LayerPruning.md)。

## 黑盒：教师生成数据

与 [蒸馏式对齐](0985_LM_FT_DistillAlignment.md) 同一思路：

1.  收集多样提示（真实 + 合成）；
2.  教师生成回答（可附思维链、多次采样 + 验证器筛选）；
3.  **SFT 学生**；可再用教师给偏好做 DPO；
4.  推理能力蒸馏用**长 CoT 数据**（R1 蒸馏、OpenThoughts），1k–100 万条不等。

黑盒的好处是**简单、与学生词表无关**；缺点是丢失教师的概率信息（"暗知识"），需要**更多数据**弥补。

## 实战流程（白盒，7B → 1.5B 示例）

1.  **准备**：教师 `Qwen2.5-7B-Instruct`，学生 `Qwen2.5-1.5B`（同词表）；数据 50 万–200
    万条混合 SFT 数据；
2.  **缓存教师 logits**（Top-64）：

<!-- end list -->

``` python
# 离线：对每条样本，保存教师 top-k logits（节省显存与时间）
with torch.no_grad():
    logits = teacher(**batch).logits                        # [B, T, V]
    topv, topi = logits.topk(64, dim=-1)                    # 只存 Top-64
```

3.  **训练**：

<!-- end list -->

``` python
def kd_loss(student_logits, topv, topi, labels, T=1.0, alpha=0.5):
    ce = F.cross_entropy(student_logits.view(-1, V), labels.view(-1), ignore_index=-100)
    t_prob = F.softmax(topv / T, dim=-1)                                       # 教师 Top-k 概率（重新归一化）
    s_logp = F.log_softmax(student_logits / T, dim=-1).gather(-1, topi)       # 学生在这些词上的 log 概率
    kd = -(t_prob * s_logp).sum(-1).mean() * T * T
    return alpha * ce + (1 - alpha) * kd
```

4.  **超参**：学习率 $1$–$2\\times10^{-5}$（全参），$T=1$–2，$\\alpha=0.1$–0.5，2–3
    epoch；
5.  **评测**：对比学生 SFT 基线、教师；看**下游基准与教师—学生一致率**，见
    [评测总览](1145_LM_Eval_MMLU.md)；
6.  **迭代**：对薄弱任务加数据、增加 on-policy 蒸馏、再叠加量化，见 [GPTQ 与
    AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)。

## 经验与坑

1.  **容量差距（capacity gap）**：教师过大反而学不好，使用**中间助教模型**或渐进蒸馏；
2.  **数据比方法更重要**：多样、高质量、覆盖目标任务；
3.  **on-policy**（学生自采样、教师打分 / 给 logits）显著缓解曝光偏差；
4.  **温度与 KL 方向**需调；
5.  **学生要有足够容量**：太小的学生无法承载（\< 0.5B 做复杂推理困难）；
6.  **许可合规**：闭源教师条款可能限制训练竞品，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
7.  **评估污染**：训练数据与测试集去重，见 [评测集污染](1153_LM_Eval_Contamination.md)；
8.  工具：`TRL`（GKDTrainer）、`DistillKit`（Arcee）、`LLaMA-Factory`、Megatron /
    NeMo 的 distillation；见 [微调框架对比](0986_LM_FT_Frameworks.md)。

## 蒸馏效果例子

  - **Llama 3.2 1B / 3B**：剪枝 + 来自 Llama 3.1 8B / 70B 的 logits 蒸馏；
  - **Gemma 2 2B / 9B**：用大教师的蒸馏替代纯 next-token 训练；
  - **DeepSeek-R1-Distill-Qwen-1.5B/7B/14B/32B**：黑盒（教师长 CoT 数据）SFT，数学 /
    推理大幅提升；
  - **Minitron 4B / 8B**：剪枝 + 蒸馏，训练 token 仅为从头训练的约 1/40。

## Reference

  - [Distilling the Knowledge in a Neural
    Network](https://arxiv.org/abs/1503.02531)
  - [MiniLLM](https://arxiv.org/abs/2306.08543)
  - [On-Policy Distillation of Language Models
    (GKD)](https://arxiv.org/abs/2306.13649)
  - [Minitron](https://arxiv.org/abs/2407.14679)
  - [DistillKit](https://github.com/arcee-ai/DistillKit)
  - [A Survey on Knowledge Distillation of
    LLMs](https://arxiv.org/abs/2402.13116)
