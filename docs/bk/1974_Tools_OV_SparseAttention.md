-----

| Title     | Tools OV SparseAttention                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:41Z`                                 |
| Updated @ | `2026-12-09T10:59:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1974) |

-----

# 稀疏注意力

标准注意力的计算量与序列长度 $L$ 的平方成正比：

$$\\mathrm{Attention}(Q, K, V) =
\\mathrm{softmax}\\left(\\frac{QK^{\\top}}{\\sqrt{d}}\\right)V$$

其中 $Q, K, V$ 是查询、键、值矩阵，$d$ 是每头维度；$QK^{\\top}$ 是 $L \\times L$
的矩阵。长上下文（数万 token）时预填充非常慢。稀疏注意力只计算部分重要的位置，降低计算量。

## 常见模式

| 模式    | 说明                   |
| ----- | -------------------- |
| 局部窗口  | 每个 token 只看附近的 token |
| 全局加窗口 | 少数全局 token 加局部窗口     |
| 动态稀疏  | 按内容选择重要的块，如只计算分数大的块  |

表说明：静态模式简单，动态稀疏对不同输入适应更好。

## 在 OpenVINO GenAI

较新的 GenAI
为预填充阶段提供了稀疏注意力选项，只计算被选中的注意力块，以加速长提示的处理（具体可用方法、参数与支持的设备以对应版本文档为准）：

``` python
config = ov_genai.SchedulerConfig()
config.use_sparse_attention = True    # 示意：具体字段名随版本而异
```

## 评估

稀疏化会带来精度损失，需要在长上下文任务（检索、摘要、问答）上对比完整注意力。收益主要体现在预填充，首 token 延迟下降最明显。

## 相关

  - 缓存管理见 [KV 缓存淘汰](1973_Tools_OV_KVEviction.md)。
  - 长上下文综合见 [长上下文与内存](1978_Tools_OV_LongContext.md)。

## Reference

  - [Jiang et al., MInference: Accelerating Pre-filling for Long-Context
    LLMs](https://arxiv.org/abs/2407.02490)
