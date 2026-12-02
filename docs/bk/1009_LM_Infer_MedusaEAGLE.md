-----

| Title     | LM Infer MedusaEAGLE                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:09:15Z`                                 |
| Updated @ | `2026-12-02T11:09:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1009) |

-----

# 投机解码 Medusa EAGLE

Decode 每步只出 1 个 token，却要读一遍全部权重。**投机解码（Speculative
Decoding）**先用便宜的方式**猜测**未来若干个
token，再让大模型**一次前向并行验证**；猜对的全部接收。**输出分布与大模型完全一致**，却能提速
2–4 倍。属于 [LM RoadMap](0858_LM_RoadMap.md)，基础见 [LM Infer
Speculative](0837_LM_Infer_Speculative.md)。

## 基本机制

``` mermaid
flowchart LR
    D["草稿：生成 k 个候选 token"] --> V["目标模型：一次前向并行验证 k+1 个位置"] --> A["按接受规则取最长被接受前缀 + 1 个新 token"] --> D
```

图中：每轮"草稿 → 验证"可能产出多个 token；只要接受率足够高，就比逐个解码快。

**接受规则**（保证无损）：对草稿 token $x$，草稿分布 $q(x)$，目标分布 $p(x)$，以概率
$\\min(1,,p(x)/q(x))$ 接受；被拒绝时从修正分布 $\\text{norm}(\\max(0,,p-q))$
重新采样。该规则使最终样本**严格服从目标模型分布**。

**加速比**：设每个草稿 token 的平均接受率为 $\\alpha$，草稿长度 $k$，每轮期望产出的 token 数：

$$ \\mathbb{E}\[\\text{tokens/轮}\]=\\frac{1-\\alpha^{k+1}}{1-\\alpha} $$

其中：$\\alpha$ 是接受率（0–1）；$k$ 是推测长度。例如
$\\alpha=0.8,k=4$：$\\frac{1-0.8^5}{0.2}\\approx3.36$ 个 token /
轮。总加速还要扣除草稿成本 $c$（草稿一次相对目标一步的耗时比）：加速比约为
$\\dfrac{\\mathbb{E}\[\\text{tokens}\]}{1+ck}$。

## 草稿的几种来源

| 方法                         | 草稿从哪来                                                                                 | 特点                             |
| -------------------------- | ------------------------------------------------------------------------------------- | ------------------------------ |
| **独立小模型**                  | 同系列小模型（如 1B 给 70B 当草稿）                                                                | 简单；需词表一致；要维护两个模型               |
| **Prompt Lookup / N-gram** | 从提示 / 历史里匹配 n-gram 复制                                                                 | 零额外模型；摘要、代码编辑、RAG 等"抄原文"场景很有效  |
| **Medusa**                 | 在目标模型顶部加**多个解码头**，每头预测未来第 $i$ 个 token                                                 | 无需草稿模型；用**树形注意力**同时验证多个候选；需训练头 |
| **EAGLE / EAGLE-2/3**      | 轻量自回归头预测\*\*特征（倒数第二层隐状态）\*\*再出 token，利用特征更平滑                                          | 接受率高、加速 3–4×；EAGLE-2 用动态草稿树    |
| **Lookahead Decoding**     | Jacobi 迭代并行猜 n-gram                                                                   | 无需额外模型                         |
| **MTP（多 Token 预测）头**       | 模型训练时自带，DeepSeek-V3 / Qwen 等，见 [多 Token 预测](1175_LM_Frontier_MultiTokenPrediction.md) | 随模型提供，作为草稿                     |
| **推测树（Tree Speculation）**  | 每步提出多个分支候选，统一验证                                                                       | 提高每轮被接受长度，如 SpecInfer          |

表中三列：方法、草稿从哪来、特点。

### Medusa

在最后一层隐状态上并行接 $K$ 个小 MLP 头，第 $i$ 个头预测位置 $t+i$ 的 token（每头给 top-$m$
候选）。候选的笛卡尔积组成**树**，用特殊的树注意力掩码一次前向验证所有路径，选最长可接受路径。训练只需冻结主干训练头（Medusa-1）或联合微调（Medusa-2），头的参数量小。

### EAGLE

观察到在**特征层面**做自回归比在 token 层面更易预测。EAGLE 用一个小 Transformer 层，输入"当前特征 + 上一个
token 的嵌入"，预测下一个特征，再用目标模型的 LM Head 得到 token。EAGLE-2
用草稿模型的置信度**动态扩展草稿树**；EAGLE-3
融合多层特征，进一步提升接受率。

## 何时有效

  - **Decode 受带宽限制**且批较小：验证 $k$ 个 token 的算力几乎免费，见 [Roofline
    与访存瓶颈](0996_LM_Infer_MemoryBound.md)；
  - **大批高并发**时算力已接近饱和，投机的额外验证计算会抵消收益，甚至变慢——引擎需根据负载自适应关闭；
  - **低温度 / 确定性输出**（代码、结构化）接受率高；高温创意写作接受率低；
  - 与 **KV / 权重量化**可叠加；
  - 与连续批、Chunked Prefill 的联合调度较复杂。

## 使用（vLLM 示例）

``` bash
# 独立草稿模型
vllm serve meta-llama/Llama-3.1-70B-Instruct --speculative-config '{"model":"meta-llama/Llama-3.2-1B-Instruct","num_speculative_tokens":5}'
# EAGLE
vllm serve meta-llama/Llama-3.1-8B-Instruct --speculative-config '{"method":"eagle","model":"yuhuili/EAGLE-LLaMA3.1-Instruct-8B","num_speculative_tokens":4}'
# N-gram（免模型）
vllm serve MODEL --speculative-config '{"method":"ngram","num_speculative_tokens":5,"prompt_lookup_max":4}'
```

## 注意事项

1.  草稿模型与目标模型**词表必须相同**（扩词表后不兼容，见
    [词表扩展与中文化](0968_LM_FT_VocabExtension.md)）；
2.  微调后的目标模型分布变了，**草稿 / EAGLE 头需要跟着重新对齐训练**，否则接受率下降；
3.  额外显存用于草稿模型 / 头与草稿 KV；
4.  采样参数相同才能保证无损；某些实现对 top-p / top-k 有约束；
5.  评测要看**接受长度与端到端 TPOT**，不是只看接受率。

## Reference

  - [Fast Inference from Transformers via Speculative
    Decoding](https://arxiv.org/abs/2211.17192)
  - [Medusa](https://arxiv.org/abs/2401.10774)
  - [EAGLE](https://arxiv.org/abs/2401.15077) /
    [EAGLE-2](https://arxiv.org/abs/2406.16858) /
    [EAGLE-3](https://arxiv.org/abs/2503.01840)
  - [SpecInfer](https://arxiv.org/abs/2305.09781)
  - [Lookahead Decoding](https://arxiv.org/abs/2402.02057)
