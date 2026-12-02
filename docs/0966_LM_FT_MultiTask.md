---
Title | LM FT MultiTask
-- | --
Created @ | `2026-12-02T10:52:28Z`
Updated @| `2026-12-02T10:52:28Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/966)

---
# 多任务微调

**多任务微调（Multi-task Fine-tuning）**把多种任务（问答、摘要、翻译、抽取、代码、数学……）的数据放在同一次训练里，让一个模型同时具备多种能力。FLAN、T0 证明了：**任务种类越多，对未见任务的泛化越好**。属于 [LM RoadMap](0858_LM_RoadMap.md)，数据配比见 [数据混合与领域适配](0965_LM_FT_DomainAdaptation.md)。

## 基本做法

把所有任务统一成"**指令 + 输入 → 输出**"的文本格式，混合后一起训练：

```mermaid
flowchart LR
    T1["分类 / 抽取"] --> M["统一为指令格式"]
    T2["问答 / 摘要"] --> M
    T3["代码 / 数学"] --> M
    T4["对话 / 创作"] --> M
    M --> S["按权重混合采样"] --> F["单次 SFT"] --> E["分任务评测"]
```

图中：多种任务经统一模板混合采样后一起 SFT，最后**分任务**评测，看各任务是否都达标。

## 任务冲突与平衡

不同任务在梯度上可能互相拉扯（输出风格不同、长度不同），常见问题：

- **数据量悬殊**：大任务淹没小任务；对策：温度采样（小任务上采样）、按任务设置权重，见 [数据混合与领域适配](0965_LM_FT_DomainAdaptation.md)；
- **负迁移**：某任务指标下降。对策：检查标签噪声、模板歧义；必要时拆分为多个模型 / 多个 LoRA；
- **输出格式串扰**：用清晰的任务指令与格式约束；
- **长度偏置**：短答任务与长文生成任务混合时，监控输出长度分布。

加权损失（可选）：

$$
\mathcal{L}=\sum_{k=1}^{K}\lambda_k\,\mathcal{L}_k
$$

其中：$K$ 是任务数；$\mathcal{L}_k$ 是第 $k$ 个任务的损失；$\lambda_k$ 是任务权重，可手工设定或按不确定性自动学习。多数 SFT 实践直接通过**采样比例**实现加权，更简单。

## 与单任务 / 多适配器的比较

方案 | 优点 | 缺点
-- | -- | --
单任务单模型 | 每个任务可极致优化 | 模型数量多、维护成本高
**多任务单模型** | 部署简单、任务间正迁移、泛化好 | 任务冲突，需调配比
**一个基座 + 多个 LoRA** | 各任务独立训练，互不干扰；按需切换 | 需要适配器路由，见 [多 LoRA 服务](0572_LM_FT_MultiLoRAServing.md)
模型合并（Task Arithmetic） | 单独训练后合并，免联合训练 | 合并可能损失精度

表中三列：方案、优点、缺点。

### 任务向量与合并

$$
\theta_{\text{merged}}=\theta_0+\sum_{k}\alpha_k\,(\theta_k-\theta_0)
$$

其中：$\theta_0$ 是基座；$\theta_k$ 是在任务 $k$ 上微调后的参数；$\tau_k=\theta_k-\theta_0$ 是任务向量；$\alpha_k$ 是缩放系数。TIES、DARE 等方法进一步处理符号冲突与稀疏化。

## 实践建议

1. 先做**单任务基线**，作为多任务的对照；
2. 用统一对话模板，任务指令表述多样化（同一任务写 5–10 种说法），提升鲁棒性；
3. 每个任务保留独立验证集，分别监控；
4. 加入少量通用数据防遗忘，见 [灾难性遗忘](0964_LM_FT_Forgetting.md)；
5. 数据比例先均衡，再依据弱项调整；
6. 任务彼此冲突严重时改用多 LoRA。

## Reference

- [FLAN: Finetuned Language Models Are Zero-Shot Learners](https://arxiv.org/abs/2109.01652)
- [Scaling Instruction-Finetuned Language Models](https://arxiv.org/abs/2210.11416)
- [T0: Multitask Prompted Training](https://arxiv.org/abs/2110.08207)
- [Editing Models with Task Arithmetic](https://arxiv.org/abs/2212.04089)

