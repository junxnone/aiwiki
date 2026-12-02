---
Title | LM Train DataMixing
-- | --
Created @ | `2026-12-02T10:31:42Z`
Updated @| `2026-12-02T13:21:45Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/922)

---
# 数据配比与课程学习

预训练数据来自网页、代码、书籍、论文、数学、多语言等多个来源。**各来源的比例（数据配比，Data Mixture）**和**喂数据的顺序（课程学习，Curriculum）**对最终能力影响很大。属于 [LM RoadMap](0858_LM_RoadMap.md)，总览见 [Train Data](0821_LM_Train_Data.md)。

## 数据配比

模型能力与数据结构强相关：代码比例高，代码与推理能力强；数学与书籍比例高，逻辑与长文本更好；多语言配比决定各语言水平。

典型公开配比（量级，仅作参考）：

模型 | 网页 | 代码 | 书籍 / 论文 | 维基 / 对话 / 其他
-- | -- | -- | -- | --
GPT-3 | 约 60%（CC）+ WebText2 约 22% | 极少 | Books 16% | Wiki 3%
LLaMA-1 | 约 67%（CC）+ C4 15% | 4.5%（GitHub） | 书 4.5%、arXiv 2.5%、StackExchange 2% | Wikipedia 4.5%
LLaMA-3 | 公开未细分 | 约 17% | 数学 / 推理约 25%（含高质量合成） | 多语言约 8%
Phi 系列 | 少量过滤网页 | 较多 | 大量**教科书式合成数据** | —

表中各列为数据来源类别占比的量级；各家披露口径不同。

## 如何确定配比

方法 | 思路
-- | --
**经验 + 小模型消融** | 在 100M–1B 小模型上网格 / 贝叶斯搜索不同配比，看下游评测，再外推，见 [小模型消融实验](0939_LM_Train_Ablation.md)
**DoReMi** | 用小代理模型 + Group DRO 学习各领域权重，再训练大模型，提升多领域平均表现
**数据混合定律（Data Mixing Laws）** | 拟合"配比 → 损失"函数，预测最优配比
**RegMix** | 训练大量小模型，用回归预测最优配比
**按目标能力倒推** | 想要强代码 / 数学，则提高对应比例，同时避免挤占通用语料

DoReMi 的思想：最小化**最差领域**相对于参考模型的超额损失：

$$
\min_\theta\ \max_{\alpha\in\Delta}\ \sum_{i}\alpha_i\,\big(\mathcal L_i(\theta)-\mathcal L_i^{\text{ref}}\big)
$$

其中：$i$ 是数据领域；$\alpha_i$ 是领域权重（在概率单纯形 $\Delta$ 上优化）；$\mathcal L_i(\theta)$ 是代理模型在领域 $i$ 的损失；$\mathcal L_i^{\text{ref}}$ 是参考模型的损失。结果得到的 $\alpha$ 作为大模型的采样权重。

## 上采样与下采样

- **高质量小语料**（维基、书籍、数学）**多 epoch** 重复；低质量大语料**单次**或下采样；
- **温度采样**用于多语言：按 $p_i\propto n_i^{\,\tau}$（$\tau<1$）平滑语言比例，防止低资源语言被淹没，同时避免过度重复；
- 重复次数与收益递减见 [Epoch 与过训练](0934_LM_Train_Overtraining.md)；
- 代码按语言（Python、JS、C++…）再细分。

## 课程学习与阶段式训练

**课程学习**：由易到难、或由通用到专业安排数据顺序。大模型实践：

```mermaid
flowchart LR
    A["阶段 1 主体预训练<br/>大规模通用数据，高学习率"] --> B["阶段 2 退火 Annealing<br/>学习率衰减期换成高质量 / 数学 / 代码 / 指令风格数据"] --> C["阶段 3 长上下文扩展<br/>较少 token，长文档"] --> D["后训练 SFT / 对齐"]
```

图中：**退火阶段**（学习率衰减到 0 的最后一段）用高质量、与目标能力对齐的数据，往往能显著提升基准成绩（MiniCPM、LLaMA-3、DeepSeek 都采用）。最终阶段的数据"最后被记住"，影响最大。

常见做法：

- **WSD 学习率**（Warmup-Stable-Decay）便于在稳定期后选择何时退火、注入哪些数据，见 [学习率调度与预热](0942_LM_Train_LRSchedule.md)；
- **长度课程**：先短序列（4K）高效训练，最后少量 token 扩展到 32K–128K，见 [Train LongContext](0829_LM_Train_LongContext.md)；
- **难度课程**：数据按难度 / 质量评分排序，由易到难（收益在大模型上有争议，通常不如好的配比与质量过滤）；
- **持续预训练**时混入**重放数据**防遗忘，见 [持续预训练](0963_LM_FT_ContinualPretrain.md)。

## 实践建议

1. 先固定一个**基线配比**（网页为主 + 5%–20% 代码 + 少量数学 / 书籍），再用小模型调整；
2. 评测要覆盖各能力维度，避免只优化平均分，见 [Train Eval](0827_LM_Train_Eval.md)；
3. 配比不是越多样越好：**每类数据都要达到足够 token 量**才能学会；
4. 注意**数据泄漏**与基准污染，见 [数据去毒与过滤](0928_LM_Train_DataFiltering.md)；
5. 记录配比版本、每个来源的 token 数与 epoch 数，便于复现与归因；
6. 合成数据可补足稀缺能力（数学、推理、指令），见 [合成数据](0923_LM_Train_SyntheticData.md)。

## Reference

- [DoReMi: Optimizing Data Mixtures Speeds Up Language Model Pretraining](https://arxiv.org/abs/2305.10429)
- [Data Mixing Laws](https://arxiv.org/abs/2403.16952)
- [RegMix](https://arxiv.org/abs/2407.01492)
- [MiniCPM (WSD)](https://arxiv.org/abs/2404.06395)


