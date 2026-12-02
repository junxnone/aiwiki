---
Title | LM Compress EarlyExit
-- | --
Created @ | `2026-12-02T11:24:35Z`
Updated @| `2026-12-02T11:24:35Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1037)

---
# 早退出与动态计算

标准 Transformer 对**每个 token 用同样深度**的计算，但简单 token 不需要这么多层。**早退出（Early Exit）**与**动态计算**让模型按难度自适应分配计算量，用更少层 / 参数完成"容易"的 token。属于 [LM RoadMap](0858_LM_RoadMap.md)，静态版本见 [层剪枝与深度压缩](1035_MO_Pruning_LLM_LayerPruning.md)。

## 想法

```mermaid
flowchart LR
    T["token 的隐状态"] --> L1["第 1..k 层"] --> C1{"置信度够？"}
    C1 -- "是" --> E1["早退出：用中间层输出预测"]
    C1 -- "否" --> L2["继续后面的层"] --> C2{"…"}
```

图中：在若干中间层放置"退出检查点"，置信度足够就停止，否则继续向深处计算。

## 主要路线

方法 | 思路 | 备注
-- | -- | --
**中间层退出头** | 在中间层挂 LM Head，用置信度（最大概率 / 熵 / 与上层一致）决定是否退出 | CALM、DeeBERT；需训练 / 校准
**LayerSkip** | 训练时逐层 **dropout**（深层概率高）+ **共享 LM Head 的早退出损失**；推理时**自投机解码**：浅层草稿，深层验证 | Meta，加速 1.3–2×，无额外草稿模型，见 [投机解码 Medusa EAGLE](1009_LM_Infer_MedusaEAGLE.md)
**Mixture-of-Depths（MoD）** | 每层有路由器，只选 Top-$k$ 个 token 通过该层，其余走残差跳过 | 固定计算预算，FLOPs 随 $k$ 比例下降
**Skip / 层跳过（FlexiDepth、Router-Tuning）** | 每 token 动态决定跳过哪些层 | 对已有模型微调路由器
**Universal Transformer / 递归深度（Mixture-of-Recursions）** | 共享权重，递归多次，token 自适应递归次数 | 参数效率高
**自适应计算时间（ACT）** | 学习"停止"概率 | 早期 RNN 思路
**动态宽度 / 弹性模型（Matryoshka、Flextron）** | 一个模型包含多个嵌套子网络，按预算选择 | 可在部署时按需切宽 / 深度

表中三列：方法、思路、备注。

## 置信度准则示例

对中间层 $l$ 的隐状态 $h_l$，经共享 LM Head 得到分布 $p_l$：

$$
\text{conf}_l=\max_v p_l(v)\ \ \text{或}\ \ 1-\frac{H(p_l)}{\log V},\qquad \text{若 }\text{conf}_l\ge\tau\ \text{则退出}
$$

其中：$H(p_l)$ 是分布熵；$V$ 是词表大小；$\tau$ 是阈值，用于权衡速度与质量（阈值高 → 更保守）。

## LLM 中的特殊难题

1. **KV Cache 缺失**：token 在第 $k$ 层退出，则其在第 $k{+}1..L$ 层没有 K/V，后续 token 的注意力需要这些层的 KV。解决：**复制 / 传播**退出层的隐状态到更深层以补 KV（CALM），或用后续步骤"回填"（LayerSkip 的验证阶段）；
2. **批处理困难**：同一批内 token 退出深度不同，破坏规则的批计算 → 实际加速受限，通常需要定制调度；
3. **自回归误差累积**：早退出的低质量 token 影响后续；
4. **需要训练**：直接对预训练模型加退出头效果差，应**训练时就加入**早退出损失；
5. **与投机解码相比**：LayerSkip 把"浅层草稿 + 深层验证"统一在一个模型内，保证**无损**且 KV 复用。

## 效果与现状

- 简单任务 / 简单 token 占比高时可显著减计算（CALM 报告在若干任务上 **2–3× 的平均层数下降**）；
- **MoD**：同等 FLOPs 下优于等价稠密模型，每步前向可快 50%+；
- 由于 GPU 批处理友好性与实现复杂度，**主流推理引擎尚未大规模采用**；更常见的是**静态**压缩（量化、剪枝、MoE）与投机解码；
- 在**端侧 / 低延迟 batch=1** 场景，动态计算更有价值；
- **推理模型**（长思维链）可以动态控制"思考多少"，属于另一维度的自适应计算，见 [长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)。

## 与 MoE 的区别

维度 | 早退出 / MoD | MoE
-- | -- | --
自适应维度 | **深度**（用几层 / 哪些 token 过层） | **宽度**（激活哪几个专家）
参数激活 | 层 / token 子集 | 专家子集
目的 | 对简单 token 省计算 | 在固定计算下扩大总参数
推理难点 | KV 缺失、批不规则 | 专家负载均衡、通信，见 [MoE 压缩](1038_LM_Compress_MoE.md)

表中三列：维度、早退出 / MoD、MoE。二者可以组合。

## 实践建议

1. 想低成本获得加速：优先 **量化 + 投机解码 + Prefix Cache**，见 [LM Infer](0819_LM_Infer.md)；
2. 研究 / 端侧 batch=1 场景可尝试 **LayerSkip**（Meta 开源了训练配方与检查点）；
3. 评估时看**平均退出层数、质量指标、实测延迟**（而不是理论 FLOPs）；
4. 对退出阈值做**任务级校准**；
5. 对长输出任务监控质量漂移。

## Reference

- [Confident Adaptive Language Modeling (CALM)](https://arxiv.org/abs/2207.07061)
- [LayerSkip](https://arxiv.org/abs/2404.16710)
- [Mixture-of-Depths](https://arxiv.org/abs/2404.02258)
- [Mixture-of-Recursions](https://arxiv.org/abs/2507.10524)
- [Universal Transformers](https://arxiv.org/abs/1807.03819)

