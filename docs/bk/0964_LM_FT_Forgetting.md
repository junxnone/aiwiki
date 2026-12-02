-----

| Title     | LM FT Forgetting                                      |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:52:22Z`                                |
| Updated @ | `2026-12-02T10:52:22Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/964) |

-----

# 灾难性遗忘

\*\*灾难性遗忘（Catastrophic Forgetting）\*\*指模型在新数据上微调后，**在旧任务 /
通用能力上显著退化**。大模型微调中表现为：领域指标上升的同时，MMLU、推理、多语言、安全对齐等能力下降。属于
[LM RoadMap](0858_LM_RoadMap.md)，相关场景见
[持续预训练](0963_LM_FT_ContinualPretrain.md)、[指令微调 SFT
实践](0962_LM_FT_SFT.md)。

## 为什么会遗忘

参数在新任务梯度下被改写，偏离了对旧任务有利的区域。

$$ \\theta^{\*}=\\theta\_0+\\Delta\\theta,\\qquad
\\mathcal{L}*{\\text{old}}(\\theta\_0+\\Delta\\theta)\\gg\\mathcal{L}*{\\text{old}}(\\theta\_0)
$$

其中：$\\theta\_0$ 是预训练参数；$\\Delta\\theta$ 是微调带来的更新；若 $\\Delta\\theta$
足够大或方向与旧任务损失曲面冲突，旧任务损失 $\\mathcal{L}\_{\\text{old}}$
就会升高。**学习率越大、训练越久、数据分布越窄，遗忘越严重。**

## 如何度量

  - **通用基准回归**：微调前后的 MMLU / HellaSwag / GSM8K / HumanEval 差值；
  - **旧任务验证集 loss / PPL**；
  - **指令遵循与安全**：IFEval、拒答率、有害输出率，见 [安全对齐](0568_LM_FT_Alignment.md)；
  - **语言能力**：多语言基准（如英文微调后中文能力）。

建议在微调开始前就建立"**能力回归套件**"，每个 checkpoint 都跑一遍，见
[评测总览](1145_LM_Eval_MMLU.md)。

## 缓解手段

| 手段                          | 原理                                                   | 代价                                                   |
| --------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| **降低学习率 / 减少 epoch**        | 缩小 $\\Delta\\theta$                                  | 可能学不够                                                |
| **PEFT（LoRA）**              | 冻结主干，更新量被低秩约束                                        | 新知识容量有限，见 [全参数与 PEFT](0960_LM_FT_FullVsPEFT.md)      |
| **数据回放（replay）**            | 混入通用 / 旧任务数据                                         | 需要额外数据，见 [数据混合与领域适配](0965_LM_FT_DomainAdaptation.md) |
| **正则化**                     | L2-SP（拉向 $\\theta\_0$）、EWC（按 Fisher 信息加权）、KL 约束到参考模型 | 实现复杂，EWC 在大模型上较少用                                    |
| **模型合并**                    | 微调权重与原模型线性插值 / TIES / DARE                           | 需调权重                                                 |
| **冻结部分层**                   | 只训顶层 / 注意力投影                                         | 灵活度下降                                                |
| **自蒸馏 / 自生成数据**             | 用原模型回答构造训练数据，保持其输出分布                                 | 多一步生成                                                |
| **KL 惩罚（RLHF / DPO 的参考模型）** | 约束策略不偏离参考                                            | 见 [RLHF 与 PPO](0975_LM_FT_RLHF.md)                   |

表中三列：手段、原理、代价。

### 模型合并（权重插值）

$$
\\theta\_{\\text{merged}}=(1-\\alpha),\\theta\_0+\\alpha,\\theta\_{\\text{ft}},\\quad
\\alpha\\in\[0,1\] $$

其中：$\\theta\_{\\text{ft}}$ 是微调后参数；$\\alpha$ 越小越接近原模型。常取
$\\alpha=0.5\\sim0.8$，往往能保住大部分新能力并找回大部分旧能力（WiSE-FT 思路）。

## 实践清单

1.  先用 LoRA 小学习率试一轮，看回归套件；
2.  微调数据**至少混入 10%–30% 通用指令数据**；
3.  优先用 Base 做领域适配，再用少量通用 SFT 恢复对话；
4.  保存多个 checkpoint，选**领域与通用的折中点**，而不是 loss 最低点；
5.  必要时做权重插值；
6.  安全对齐也会遗忘：用少量安全数据混入，或微调后重新做安全对齐。

## 一个常见误区

微调损失持续下降 ≠
模型变好。窄数据上训练过久，模型会**过拟合到训练分布**，输出变得僵化、事实性与泛化下降。要看**留出集与通用基准**，见
[微调失败排查](0991_LM_FT_Troubleshooting.md)。

## Reference

  - [Overcoming catastrophic forgetting in neural networks
    (EWC)](https://arxiv.org/abs/1612.00796)
  - [An Empirical Study of Catastrophic Forgetting in LLMs During
    Continual Fine-tuning](https://arxiv.org/abs/2308.08747)
  - [Robust fine-tuning of zero-shot models
    (WiSE-FT)](https://arxiv.org/abs/2109.01903)
  - [LoRA Learns Less and Forgets
    Less](https://arxiv.org/abs/2405.09673)
