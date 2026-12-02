-----

| Title     | LM FT DPO                                             |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:03Z`                                |
| Updated @ | `2026-12-02T11:00:03Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/976) |

-----

# DPO 与偏好优化

**DPO（Direct Preference
Optimization，直接偏好优化）**不需要训练奖励模型，也不需要在线强化学习，直接用**偏好对**（chosen
/ rejected）以类似分类的损失优化语言模型。实现简单、训练稳定，是目前最常用的偏好对齐方法之一。属于 [LM
RoadMap](0858_LM_RoadMap.md)，对照见 [RLHF 与 PPO](0975_LM_FT_RLHF.md)。

## 从 RLHF 推导

RLHF 的 KL 约束最优策略满足：

$$ r(x,y)=\\beta\\log\\frac{\\pi^{\*}(y\\mid
x)}{\\pi\_{\\text{ref}}(y\\mid x)}+\\beta\\log Z(x) $$

其中：$\\pi^{\*}$ 是最优策略；$\\pi\_{\\text{ref}}$ 是参考模型；$Z(x)$ 是只依赖 $x$
的配分函数。把奖励用策略表示，代入 Bradley–Terry 偏好模型，$Z(x)$ 在差值中抵消，得到
DPO 损失：

$$
\\mathcal{L}*{\\text{DPO}}=-\\mathbb{E}*{(x,y\_w,y\_l)}\\Big\[\\log\\sigma\\Big(\\beta\\log\\frac{\\pi\_\\theta(y\_w\\mid
x)}{\\pi\_{\\text{ref}}(y\_w\\mid
x)}-\\beta\\log\\frac{\\pi\_\\theta(y\_l\\mid
x)}{\\pi\_{\\text{ref}}(y\_l\\mid x)}\\Big)\\Big\] $$

其中：$y\_w$ 是被偏好的回答（chosen），$y\_l$ 是被拒绝的回答（rejected）；$\\sigma$ 是
sigmoid；$\\beta$ 控制偏离参考模型的程度（常取 0.1，越大越保守）。直观上：**提高 chosen
相对参考模型的概率，降低 rejected 的概率**。

## 流程

``` mermaid
flowchart LR
    A["SFT 模型（同时作为参考模型）"] --> B["偏好数据 (prompt, chosen, rejected)"] --> C["DPO 训练：需 policy + reference 两个模型"] --> D["对齐模型"]
```

图中：只需 SFT 模型与偏好对；参考模型的对数概率可**预先算好缓存**，进一步省显存。

## 与 RLHF 对比

| 维度      | RLHF（PPO）    | DPO                |
| ------- | ------------ | ------------------ |
| 奖励模型    | 需要           | 不需要（隐式）            |
| 在线采样    | 需要           | 不需要（离线数据）          |
| 显存 / 工程 | 4 个模型，复杂     | 2 个模型（或缓存后 1 个），简单 |
| 稳定性     | 难调           | 较稳定                |
| 上限      | 在线探索，可超出数据分布 | 受限于偏好数据分布（离线）      |
| 常见问题    | 奖励黑客         | **长度偏置、似然下降、过拟合**  |

表中三列：维度、RLHF、DPO。

## 实践要点

1.  **先 SFT 再 DPO**，且参考模型就是 SFT 模型；SFT 数据最好与偏好数据同分布；
2.  **学习率很小**：全参 $5\\times10^{-7}$ 量级，LoRA $5\\times10^{-6}$，1–3 个
    epoch；
3.  **$\\beta$**：0.1 起步，若偏离太大或输出退化，增大 $\\beta$；
4.  **数据质量**：chosen / rejected 差异应清晰，噪声标签损害明显，见
    [偏好数据采集与标注](0979_LM_FT_PreferenceData.md)；
5.  **同策略（on-policy）数据**：用当前模型采样、再标注偏好，效果优于使用其他模型的离线回答；可迭代做"在线 DPO"。

<!-- end list -->

``` python
from trl import DPOTrainer, DPOConfig
cfg = DPOConfig(output_dir="dpo", beta=0.1, learning_rate=5e-7, num_train_epochs=1,
                per_device_train_batch_size=2, gradient_accumulation_steps=16, bf16=True)
DPOTrainer(model="sft_model", ref_model=None, args=cfg, train_dataset=pref_ds).train()  # 数据含 prompt/chosen/rejected
```

## 已知问题

  - **似然下降**：chosen 与 rejected 的绝对对数概率可能同时下降（只保证差距增大），导致输出变怪；缓解：加入
    chosen 上的 SFT 损失项（RPO），或改用 [KTO / ORPO /
    SimPO](0981_LM_FT_KTOORPO.md)；
  - **长度偏置**：倾向偏好更长的回答，SimPO 引入长度归一化；
  - **分布外**：对训练分布外提示泛化弱；
  - 评估：AlpacaEval、Arena-Hard、MT-Bench，并检查通用能力是否回归，见
    [灾难性遗忘](0964_LM_FT_Forgetting.md)。

## Reference

  - [Direct Preference Optimization](https://arxiv.org/abs/2305.18290)
  - [Zephyr](https://arxiv.org/abs/2310.16944)
  - [Tulu 3](https://arxiv.org/abs/2411.15124)
  - [TRL DPOTrainer](https://huggingface.co/docs/trl/dpo_trainer)
