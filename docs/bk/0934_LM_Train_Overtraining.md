-----

| Title     | LM Train Overtraining                                 |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:09Z`                                |
| Updated @ | `2026-12-02T10:45:09Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/934) |

-----

# Epoch 与过训练

**Epoch** 是把整个训练集过一遍的次数。大模型预训练传统上"数据足够多，每份数据只看 1
遍"，但随着高质量数据见底，以及为了降低推理成本，**多
epoch 训练**与\*\*过训练（Overtraining，$D\\gg20N$）\*\*成为常态。属于 [LM
RoadMap](0858_LM_RoadMap.md)，规划见 [Scaling Law
与算力预算](0931_LM_Train_ScalingLaw.md)、[Chinchilla
最优配比](0932_LM_Train_Chinchilla.md)。

## 多 epoch：重复数据的收益

Muennighoff 等（2023）《Scaling Data-Constrained Language Models》系统研究了数据重复：

  - **约 4 个 epoch 内**，重复数据的效果几乎与新数据相同；
  - 之后收益**快速递减**：到约 16 个 epoch 以上，增加算力几乎无增益，甚至出现**损失回升**；
  - 引入"有效数据量"：

$$
D\_{\\text{eff}}=D\_{\\text{unique}}\\Big(1+R^{*}\\big(1-e^{-R/R^{*}}\\big)\\Big),\\qquad
R=\\frac{\\text{epoch 数}-1}{1} $$

其中：$D\_{\\text{unique}}$ 是独立数据量；$R$ 是重复次数；$R^\*$ 是拟合的"重复半衰期"（约 15）；随着
$R$ 增大 $D\_{\\text{eff}}$ 趋于饱和。

结论：**数据不足时，宁可多 epoch 高质量数据，也不要掺入大量低质量数据**；代码数据也可以和自然语言数据一同重复。

## 过训练

定义：训练 token 数远超 Chinchilla 最优（$D/N\\gg20$）：

| 模型               | $D/N$  |
| ---------------- | ------ |
| Chinchilla 最优    | 20     |
| LLaMA-2-7B       | 约 290  |
| LLaMA-3-8B       | 约 1900 |
| Qwen2.5-7B       | 约 2500 |
| SmolLM2-1.7B     | 约 6000 |
| Phi-3-mini（3.8B） | 约 1300 |

表中两列：模型、$D/N$。动机：模型训练一次、服务无数次，**总成本**由推理主导，见 [Scaling Law
与算力预算](0931_LM_Train_ScalingLaw.md)：

$$ \\min\_{N,D}\\ \\big(6ND +
2N,D\_{\\text{served}}\\big)\\quad\\text{s.t.}\\quad L(N,D)\\le
L\_{\\text{target}} $$

其中：$6ND$ 是训练算力；$2N D\_{\\text{served}}$ 是推理总算力；$L\_{\\text{target}}$
是目标质量。对确定的目标损失，推理量越大，最优解越偏向**更小 $N$、更大 $D$**。

### 过训练的收益与代价

| 方面       | 说明                                                                                                                                                        |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **收益**   | 同等质量下推理成本更低、可端侧部署；小模型的损失随 $D$ 继续下降（LLaMA-3-8B 在 15T token 后仍未饱和）                                                                                          |
| **代价**   | 训练算力超出"训练最优"；对数据量与质量要求高；回报递减（损失随 $D$ 按幂律缓慢下降）                                                                                                             |
| **风险**   | 超大 epoch 导致记忆（隐私与版权，见 [成员推理与数据抽取](1143_LM_Safety_MembershipInference.md)）；**后训练 / 量化变难**（Kumar 等 2024 "Scaling Laws for Precision"：过训练的模型对量化更敏感）；微调时更容易遗忘 |
| **数据来源** | 需要新数据：合成、多语言、代码、多模态，见 [合成数据](0923_LM_Train_SyntheticData.md)                                                                                              |

表中两列：方面、说明。

## 实践建议

1.  **先估算推理量**：高流量产品→过训练；研究或一次性模型→接近 Chinchilla 最优；
2.  预训练尽量**不重复**，高质量子集（书籍、维基、数学、代码）可重复 2–4 遍，见
    [数据配比与课程学习](0922_LM_Train_DataMixing.md)；
3.  **监控验证损失**：多 epoch 时训练损失下降而验证集损失停滞 / 上升是过拟合信号；
4.  使用**去重**（重复文档本身会造成隐性多 epoch）与**去污染**，见
    [数据清洗与去重](0921_LM_Train_DataCleaning.md)；
5.  学习率调度要**匹配总步数**：WSD / 余弦衰减到总步数，见
    [学习率调度与预热](0935_LM_Train_LRSchedule.md)；
6.  **Dropout 在多 epoch 下有帮助**（现代单 epoch 训练一般不用）；
7.  大 epoch 的 **SFT**：1–3 个 epoch 常见，超过 3 个易过拟合，见 [指令微调 SFT
    实践](0951_LM_FT_SFT.md)；
8.  过训练模型之后**量化**要重新评估，见
    [量化精度评估](1018_MO_Quantization_LLM_Evaluation.md)。

## 观察示例

``` python
# 训练日志中同时记录：epoch 进度、训练损失、验证损失
for step, batch in enumerate(loader):
    loss = train_step(batch)
    if step % 1000 == 0:
        val = evaluate(val_loader)                       # 在从未见过的数据上评估
        print(f"step {step} epoch {step/len(loader):.2f} train {loss:.3f} val {val:.3f}")
# 重复数据到某个 epoch 后若 val 开始上升 → 停止或降低重复
```

## 小结

  - 数据足够：单 epoch 训练，规模按 Chinchilla 或推理需求设定；
  - 数据受限：多 epoch（≤ 4）高质量数据 + 合成数据；
  - 目标是低成本部署：适度过训练小模型。

## Reference

  - [Scaling Data-Constrained Language
    Models](https://arxiv.org/abs/2305.16264)
  - [Scaling Laws for Precision](https://arxiv.org/abs/2411.04330)
  - [To Repeat or Not To Repeat: Insights from Scaling LLM under
    Token-Crisis](https://arxiv.org/abs/2305.13230)
  - [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783)
