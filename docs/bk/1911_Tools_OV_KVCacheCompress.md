-----

| Title     | Tools OV KVCacheCompress                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:13Z`                                 |
| Updated @ | `2026-12-09T10:49:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1911) |

-----

# KV 缓存压缩

自回归生成时，每个已生成 token 的键值（KV）都要缓存。序列长、批大时，KV 缓存占用的内存可以超过权重。压缩 KV
缓存能降低显存与带宽压力。

## 占用估计

$$M\_{\\mathrm{KV}} = 2 \\cdot L \\cdot n\_{\\mathrm{kv}} \\cdot d\_h
\\cdot T \\cdot B \\cdot b$$

其中：

  - 系数 2 对应 K 和 V 两份；
  - $L$ 是层数，$n\_{\\mathrm{kv}}$ 是 KV 头数，$d\_h$ 是每头维度；
  - $T$ 是序列长度，$B$ 是并发序列数；
  - $b$ 是每个元素的字节数（FP16 为 2，INT8 为 1）。

把 FP16 改成 INT8 或 INT4，缓存体积减半或再减半。

## 方法

| 方法    | 说明                      |
| ----- | ----------------------- |
| 低精度存储 | KV 以 INT8、INT4 保存，用时反量化 |
| 分组量化  | 按头或按 token 分组共用缩放       |
| 缓存淘汰  | 丢弃不重要的 token，见相关淘汰文章    |

表说明：压缩精度与减少 token 数是两条互补的路线。

## 在 OpenVINO 中

GenAI 与 CPU、GPU 插件提供 KV 缓存精度相关的配置，如 `KV_CACHE_PRECISION`（可选 `u8`、`f16`
等，取决于版本与设备）：

``` python
pipe = ov_genai.LLMPipeline("./model", "CPU", KV_CACHE_PRECISION="u8")
```

其中该属性控制缓存的存储精度；是否可用以所用版本的文档为准。GenAI 概览见 [GenAI](0946_Tools_OV_GenAI.md)。

## 注意

长上下文下评估精度，如困惑度或任务得分，见 [量化精度评估](1901_Tools_OV_QuantEval.md)。

## Reference

  - [OpenVINO
    GenAI](https://docs.openvino.ai/2025/openvino-workflow-generative.html)
