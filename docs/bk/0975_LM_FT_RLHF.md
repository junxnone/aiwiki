-----

| Title     | LM FT RLHF                                            |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:00Z`                                |
| Updated @ | `2026-12-02T11:00:00Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/975) |

-----

# RLHF 与 PPO

\*\*RLHF（Reinforcement Learning from Human
Feedback，基于人类反馈的强化学习）\*\*用人类偏好训练奖励模型，再用强化学习（常用
PPO）优化语言模型，使其输出更有用、诚实、无害。是 InstructGPT / ChatGPT 的核心流程。属于 [LM
RoadMap](0858_LM_RoadMap.md)，对齐总览见 [对齐
Alignment](0568_LM_FT_Alignment.md)。

## 三阶段流程

``` mermaid
flowchart LR
    A["1 SFT：指令数据监督微调"] --> B["2 训练奖励模型 RM：人类对回答排序"] --> C["3 PPO：以 RM 为奖励优化策略<br/>+ KL 约束到 SFT 模型"]
```

图中：SFT 提供起点；奖励模型把"人的偏好"变成标量信号；PPO 以此信号优化策略，同时用 KL 惩罚防止偏离 SFT 模型太远。

1.  [SFT](0962_LM_FT_SFT.md)：得到参考策略 $\\pi\_{\\text{ref}}$；
2.  [奖励模型](0978_LM_FT_RewardModel.md)：对同一 prompt 的多个回答排序，学习打分
    $r\_\\phi(x,y)$；
3.  PPO：采样回答 → 打分 → 更新策略。

## 优化目标

$$ \\max\_{\\theta}\\
\\mathbb{E}*{x\\sim\\mathcal{D},,y\\sim\\pi*\\theta(\\cdot\\mid
x)}\\Big\[r\_\\phi(x,y)\\Big\]-\\beta,\\mathbb{D}*{\\text{KL}}\!\\big\[\\pi*\\theta(\\cdot\\mid
x),\\Vert,\\pi\_{\\text{ref}}(\\cdot\\mid x)\\big\] $$

其中：$\\pi\_\\theta$ 是正在优化的策略（语言模型）；$r\_\\phi$ 是奖励模型；$\\pi\_{\\text{ref}}$
是 SFT 参考模型；$\\beta$ 控制 KL 惩罚强度（常见 0.01–0.2）。**KL
项**防止策略为了刷奖励而退化成乱码或偏离语言分布，是抑制[奖励黑客](0983_LM_FT_RewardHacking.md)的第一道防线。

## PPO 要点

**PPO（Proximal Policy Optimization）** 用**裁剪**限制每次更新幅度：

$$
\\mathcal{L}^{\\text{CLIP}}(\\theta)=\\mathbb{E}*t\\Big\[\\min\\big(\\rho\_t(\\theta),\\hat
A\_t,\\ \\text{clip}(\\rho\_t(\\theta),,1-\\epsilon,,1+\\epsilon),\\hat
A\_t\\big)\\Big\],\\quad \\rho\_t=\\frac{\\pi*\\theta(a\_t\\mid
s\_t)}{\\pi\_{\\theta\_{\\text{old}}}(a\_t\\mid s\_t)} $$

其中：$a\_t$ 是第 $t$ 个生成 token，$s\_t$ 是此前的上下文；$\\rho\_t$ 是新旧策略概率比；$\\hat
A\_t$ 是**优势估计**（由 GAE 与价值模型给出）；$\\epsilon$ 是裁剪范围（常取 0.2）。当更新使概率比超出
$\[1-\\epsilon,1+\\epsilon\]$ 时，梯度被截断，保证稳定。

细节与工程实现见 [PPO 实现细节](0982_LM_FT_PPODetails.md)。

## 需要同时维护的四个模型

| 模型               | 作用                  | 是否更新 |
| ---------------- | ------------------- | ---- |
| **Actor（策略）**    | 生成回答，被优化            | 是    |
| **Critic（价值）**   | 估计每个 token 的价值，用于优势 | 是    |
| **Reward Model** | 对完整回答打分             | 否    |
| **Reference**    | 计算 KL               | 否    |

表中四列：模型、作用、是否更新。**四个模型同时占显存**，是 RLHF 训练昂贵的主要原因（对 7B 模型需数百 GB 级显存与多卡并行，见
[微调显存估算](0987_LM_FT_MemoryEstimate.md)）。

## 与 DPO / GRPO 比较

| 方法                         | 是否需要奖励模型  | 是否在线采样   | 复杂度        |
| -------------------------- | --------- | -------- | ---------- |
| **PPO（RLHF）**              | 是         | 是        | 高，4 模型     |
| [DPO](0976_LM_FT_DPO.md)   | 否（隐式）     | 否（离线偏好对） | 低          |
| [GRPO](0977_LM_FT_GRPO.md) | 可用规则 / RM | 是        | 中，无 Critic |

表中四列：方法、是否需要奖励模型、是否在线采样、复杂度。

## 常见问题

1.  **奖励黑客**：策略学会钻 RM 漏洞（过长、讨好、特定短语），见
    [奖励黑客与过优化](0983_LM_FT_RewardHacking.md)；
2.  **训练不稳定**：学习率、$\\beta$、裁剪范围、价值模型预热；
3.  **KL 失控**：监控 KL 并自适应调 $\\beta$；
4.  **探索不足 / 熵塌缩**：加入熵奖励；
5.  **成本高**：用 DPO / GRPO 替代，或使用 vLLM 加速采样；
6.  工具：TRL、OpenRLHF、veRL、DeepSpeed-Chat，见
    [微调框架对比](0986_LM_FT_Frameworks.md)。

## Reference

  - [InstructGPT: Training language models to follow
    instructions](https://arxiv.org/abs/2203.02155)
  - [PPO](https://arxiv.org/abs/1707.06347)
  - [Learning to summarize from human
    feedback](https://arxiv.org/abs/2009.01325)
  - [Fine-Tuning Language Models from Human
    Preferences](https://arxiv.org/abs/1909.08593)
  - [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF)
