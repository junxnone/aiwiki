-----

| Title     | Tools OV SpecDecoding                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:29Z`                                 |
| Updated @ | `2026-12-09T10:59:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1968) |

-----

# 投机解码

LLM 逐 token 生成，每步都要读一遍全部权重，受带宽限制。投机解码（Speculative
Decoding）用一个小的草稿模型一次猜多个
token，再由大模型一次性验证，通过减少大模型的前向次数来加速，且输出分布与原模型一致。

## 流程

``` mermaid
flowchart LR
    A[草稿模型 小] -->|生成 k 个候选 token| B[目标模型 大]
    B -->|一次前向并行验证| C{接受几个?}
    C -->|接受前 m 个并补一个| D[继续]
```

图说明：草稿快但可能出错，目标模型一次前向同时检查 k 个位置，接受正确的前缀，从第一个错误处纠正。

## 加速比估计

设草稿每个 token 被接受的概率为 $\\alpha$，每轮猜 $\\gamma$ 个，则每轮期望生成的 token 数为：

$$\\mathbb{E}\[n\] = \\frac{1 - \\alpha^{\\gamma + 1}}{1 - \\alpha}$$

其中 $\\alpha$ 越接近 1，每轮收益越大。实际加速还要扣除草稿模型自身的耗时。

## GenAI 用法

``` python
import openvino_genai as ov_genai

draft = ov_genai.draft_model("qwen_0_5b_ov", "CPU")
pipe = ov_genai.LLMPipeline("qwen_7b_ov", "GPU", draft_model=draft)

config = ov_genai.GenerationConfig()
config.max_new_tokens = 200
config.num_assistant_tokens = 5
print(pipe.generate("解释量子计算", config))
```

其中：

  - 草稿模型要与目标模型使用同一词表，通常选同系列的小模型。
  - `num_assistant_tokens` 是每轮猜测的 token 数。
  - 草稿与目标可以放在不同设备。

## 适用

接受率高的任务（代码、重复性强的文本）收益大；创意写作收益小。无需额外草稿模型的办法见
[提示词查找解码](1969_Tools_OV_PromptLookup.md)。

## Reference

  - [Leviathan et al., Fast Inference from Transformers via Speculative
    Decoding](https://arxiv.org/abs/2211.17192)
