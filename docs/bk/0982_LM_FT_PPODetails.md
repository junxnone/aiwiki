-----

| Title     | LM FT PPODetails                                      |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:27Z`                                |
| Updated @ | `2026-12-02T11:00:27Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/982) |

-----

# PPO 实现细节

[RLHF 与 PPO](0975_LM_FT_RLHF.md) 给出了算法框架。真正把 PPO
在大模型上训稳，靠的是大量实现细节。本文汇总最关键的几项。属于
[LM RoadMap](0858_LM_RoadMap.md)。

## 训练循环

``` mermaid
flowchart LR
    A["采样一批 prompt"] --> B["Actor 生成回答（rollout）"] --> C["Reward Model 打分<br/>Reference 算 KL<br/>Critic 估价值"] --> D["计算优势 GAE"] --> E["多个 mini-batch epoch 更新 Actor 与 Critic"] --> A
```

图中：每轮先 rollout（生成），再打分算优势，最后用同一批数据做若干次小批更新。

## 1\. 奖励塑形与 KL

奖励是**序列末尾**才有的稀疏信号，同时每个 token 有 KL 惩罚：

$$ r\_t=-\\beta\\big(\\log\\pi\_\\theta(a\_t\\mid
s\_t)-\\log\\pi\_{\\text{ref}}(a\_t\\mid
s\_t)\\big)+\\mathbb{1}\[t=T\],r\_\\phi(x,y) $$

其中：$a\_t$ 是第 $t$ 个 token；$T$ 是最后一个 token 位置；$r\_\\phi(x,y)$
是奖励模型对整条回答的打分；每个 token 的 KL
项让策略不要偏离参考模型。常用**自适应 KL 控制器**：目标 KL（如
6）高于时增大 $\\beta$，低于时减小。

## 2\. 优势估计 GAE

$$ \\delta\_t=r\_t+\\gamma V(s\_{t+1})-V(s\_t),\\qquad \\hat
A\_t=\\sum\_{l\\ge0}(\\gamma\\lambda)^l,\\delta\_{t+l} $$

其中：$V$ 是 Critic 的价值估计；$\\gamma$ 是折扣（RLHF 通常取 1.0）；$\\lambda$ 是 GAE 参数（常取
0.95）；$\\delta\_t$ 是 TD 误差。**优势要在 batch 内标准化**（减均值、除标准差），显著稳定训练。

## 3\. 关键超参与经验值

| 项目               | 常用值                            | 说明                                           |
| ---------------- | ------------------------------ | -------------------------------------------- |
| Actor 学习率        | $1\\times10^{-6}$ 级            | 比 SFT 小很多                                    |
| Critic 学习率       | 略大于 Actor（如 $5\\times10^{-6}$） | Critic 需要更快跟上                                |
| 裁剪范围 $\\epsilon$ | 0.2                            | 策略概率比裁剪                                      |
| 价值裁剪             | 0.2                            | 防止价值剧烈变化                                     |
| KL 系数 $\\beta$   | 0.01–0.1                       | 自适应                                          |
| 每批 PPO epoch     | 1–4                            | 更多易过拟合 rollout                               |
| rollout 批大小      | 128–1024 个回答                   | 越大越稳，越贵                                      |
| 生成温度             | 1.0                            | 保持探索                                         |
| 最大回答长度           | 按任务                            | 过长增加成本                                       |
| 梯度裁剪             | 1.0                            | 防爆炸，见 [梯度裁剪与数值稳定](0953_LM_Train_GradClip.md) |

表中三列：项目、常用值、说明。

## 4\. 工程细节

  - **Critic 初始化**：用奖励模型初始化，价值预热（先只训练 Critic 若干步）；
  - **价值头**：与 Actor 共享主干可省显存但易互相干扰；独立 Critic 更稳；
  - **掩码**：只对**回答 token**计算策略与价值损失，prompt 与 padding 屏蔽；
  - **EOS 处理**：回答未结束（被截断）通常给惩罚或固定奖励，避免模型学会"永不结束"；
  - **长度惩罚**：防止通过变长刷分；
  - **奖励归一化 / 裁剪**：对 RM 分数做运行均值方差归一化，限制极端值；
  - **左 padding 生成**：生成与训练的批处理对齐；
  - **推理引擎加速 rollout**：用 vLLM 生成、训练框架更新，需同步权重，见
    [vLLM](1015_LM_Infer_vLLM.md)；
  - **权重同步与显存**：Actor / Critic / RM / Ref 四个模型 + 生成引擎，用 ZeRO-3 与 offload
    管理，见 [数据并行与 ZeRO
    FSDP](0949_LM_Train_ZeROFSDP.md)、[微调显存估算](0987_LM_FT_MemoryEstimate.md)；
  - **种子与可复现**：RL 方差大，多种子跑。

## 5\. 必须监控的指标

| 指标             | 正常 / 异常                                               |
| -------------- | ----------------------------------------------------- |
| 平均奖励           | 上升后趋于平稳；暴涨且回答怪异 = [奖励黑客](0983_LM_FT_RewardHacking.md) |
| KL（对参考模型）      | 缓慢增长并在目标值附近；过大说明偏离太多                                  |
| 回答长度           | 剧烈变长 / 变短都值得警惕                                        |
| 策略熵            | 快速下降 = 熵塌缩、缺乏探索                                       |
| 裁剪比例（clipfrac） | 过高（\>0.3）说明更新太激进                                      |
| 价值损失 / 解释方差    | Critic 学不好会让优势噪声大                                     |
| 优势均值与方差        | 标准化后应接近 0 / 1                                         |

表中两列：指标、正常 / 异常。结合 [训练监控与排错](0952_LM_Train_Monitoring.md) 与定期抽样阅读生成内容。

## 常见失败与对策

1.  **奖励上升但回答变差** → 增大 $\\beta$、换更鲁棒的 RM、早停；
2.  **训练发散** → 降低学习率、减少 PPO epoch、价值预热；
3.  **熵塌缩** → 提高温度、加熵奖励、放宽裁剪上界；
4.  **显存 OOM** → 减 rollout 批、offload、LoRA 训练 Actor；
5.  过于复杂时改用 [DPO](0976_LM_FT_DPO.md) 或 [GRPO](0977_LM_FT_GRPO.md)。

## Reference

  - [The N Implementation Details of RLHF with
    PPO](https://arxiv.org/abs/2403.17031)
  - [Secrets of RLHF in Large Language Models Part I:
    PPO](https://arxiv.org/abs/2307.04964)
  - [High-Dimensional Continuous Control Using
    GAE](https://arxiv.org/abs/1506.02438)
  - [OpenRLHF](https://github.com/OpenRLHF/OpenRLHF)
