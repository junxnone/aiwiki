-----

| Title     | LM FT GRPO                                            |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:07Z`                                |
| Updated @ | `2026-12-02T11:00:07Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/977) |

-----

# GRPO 与 RLVR

**GRPO（Group Relative Policy Optimization）**由 DeepSeek 提出：对同一个 prompt
采样**一组**回答，用组内奖励的**相对排名**作为优势，**省掉价值模型（Critic）**。配合
**RLVR（Reinforcement Learning with Verifiable Rewards，可验证奖励强化学习）**，用规则
/ 程序直接判定对错，成为训练推理模型（DeepSeek-R1 等）的主流方法。属于 [LM
RoadMap](0858_LM_RoadMap.md)，PPO 基础见 [RLHF 与 PPO](0975_LM_FT_RLHF.md)。

## GRPO 的做法

对每个 prompt $x$，从旧策略采样 $G$ 个回答 ${y\_1,\\dots,y\_G}$，得到奖励
${r\_1,\\dots,r\_G}$，优势用组内标准化：

$$ \\hat A\_i=\\frac{r\_i-\\text{mean}({r\_j})}{\\text{std}({r\_j})} $$

其中：$G$ 是组大小（常取 8–64）；$r\_i$ 是第 $i$ 个回答的奖励；组内均值充当"基线"，标准差做归一化——**不再需要
Critic 来估计基线**。目标函数：

$$
\\mathcal{J}=\\mathbb{E}\\Big\[\\frac1G\\sum\_{i=1}^{G}\\frac{1}{|y\_i|}\\sum\_{t}\\min\\big(\\rho\_{i,t}\\hat
A\_i,\\ \\text{clip}(\\rho\_{i,t},1-\\epsilon,1+\\epsilon)\\hat
A\_i\\big)\\Big\]-\\beta,\\mathbb{D}*{\\text{KL}}(\\pi*\\theta\\Vert\\pi\_{\\text{ref}})
$$

其中：$\\rho\_{i,t}=\\pi\_\\theta(y\_{i,t}\\mid
x,y\_{i,\<t})/\\pi\_{\\text{old}}(\\cdot)$ 是 token 级概率比；$\\epsilon$
是裁剪范围；$\\beta$ 是 KL 系数（部分实现设为 0）。整个回答共享同一个优势 $\\hat A\_i$。

``` mermaid
flowchart LR
    P["prompt"] --> S["采样 G 个回答"] --> R["规则 / 验证器打分"] --> A["组内标准化得优势"] --> U["PPO 式裁剪更新策略"] --> P
```

图中：采样 → 验证 → 组内相对优势 → 更新，循环迭代；没有 Critic 与奖励模型，显存与工程大幅简化。

## RLVR：可验证奖励

奖励来自**确定性验证器**，而非学习得到的奖励模型：

| 任务      | 验证方式                           |
| ------- | ------------------------------ |
| 数学      | 最终答案与标准答案匹配（常要求 `\boxed{}` 格式） |
| 代码      | 运行单元测试，通过率                     |
| 逻辑 / 谜题 | 规则校验                           |
| 指令遵循    | 程序检查约束（字数、格式）                  |
| 格式奖励    | 是否包含 `<think>…</think>` 等结构    |

表中两列：任务、验证方式。好处：**难以被黑客**（相比神经 RM）、无需人工标注；局限：仅适用于**有明确对错**的任务。

## DeepSeek-R1 的启示

  - **R1-Zero**：直接在基座上用 GRPO + 规则奖励，无需 SFT，模型自发涌现出**长思维链、自我反思与"顿悟"**；
  - **R1**：冷启动少量长 CoT 数据 → 推理 RL → 拒绝采样 SFT → 全场景 RL；
  - 回答长度随训练自然增长，见 [推理模型 o1 与
    R1](1178_LM_Frontier_ReasoningModels.md)、[长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)。

## 实践与改进

1.  **组大小与采样温度**：温度约 1.0 保证多样性；若一组全对或全错，优势为 0，样本无信号 →
    用**难度过滤**，保留通过率在中间的题；
2.  **DAPO、Dr.GRPO**
    等改进：去掉长度归一化与标准差归一化的偏置、动态采样、**Clip-Higher**（放宽上界防熵塌缩）、token
    级损失；
3.  **KL**：很多推理 RL 去掉 KL 项以释放探索；
4.  **长度控制**：避免无意义变长或重复；
5.  **推理引擎**：采样占大头，使用 vLLM / SGLang 加速，见 [vLLM](1015_LM_Infer_vLLM.md)；
6.  框架：TRL（GRPOTrainer）、veRL、OpenRLHF、Unsloth，见
    [微调框架对比](0986_LM_FT_Frameworks.md)。

<!-- end list -->

``` python
from trl import GRPOTrainer, GRPOConfig
def reward_fn(completions, answer, **kw):                       # 规则奖励：答案匹配得 1 分
    return [1.0 if str(a) in c else 0.0 for c, a in zip(completions, answer)]
cfg = GRPOConfig(output_dir="grpo", num_generations=8, learning_rate=1e-6, beta=0.0, max_completion_length=1024, bf16=True)
GRPOTrainer(model="Qwen/Qwen2.5-1.5B-Instruct", reward_funcs=reward_fn, args=cfg, train_dataset=ds).train()
```

## 局限

  - 只适用于可验证任务；开放式对话仍需奖励模型 / 偏好数据，见 [奖励模型](0978_LM_FT_RewardModel.md)；
  - 稀疏奖励（只看最终答案）对长链推理的信用分配粗糙，可用[过程奖励 PRM](0984_LM_FT_PRM.md)；
  - 容易出现**奖励黑客**（如硬编码测试用例），见 [奖励黑客与过优化](0983_LM_FT_RewardHacking.md)。

## Reference

  - [DeepSeekMath（提出 GRPO）](https://arxiv.org/abs/2402.03300)
  - [DeepSeek-R1](https://arxiv.org/abs/2501.12948)
  - [DAPO](https://arxiv.org/abs/2503.14476)
  - [Tulu 3（RLVR）](https://arxiv.org/abs/2411.15124)
