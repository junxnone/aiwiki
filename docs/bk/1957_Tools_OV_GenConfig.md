-----

| Title     | Tools OV GenConfig                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:41Z`                                 |
| Updated @ | `2026-12-09T10:57:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1957) |

-----

# 生成配置与采样

语言模型在每一步输出词表上的 logits，采样策略决定从中选哪个 token。

## 采样公式

带温度的 softmax：

$$p\_i = \\frac{\\exp(z\_i / T)}{\\sum\_j \\exp(z\_j / T)}$$

其中 $z\_i$ 是第 $i$ 个 token 的 logit，$T$ 是温度。$T$ 越小分布越尖锐（更确定），越大越平坦（更随机）。

## 常用参数

| 参数                   | 含义                        |
| -------------------- | ------------------------- |
| `max_new_tokens`     | 最多生成多少个 token             |
| `do_sample`          | 是否采样；`False` 为贪心（总选概率最高的） |
| `temperature`        | 温度 $T$                    |
| `top_k`              | 只在概率最高的 k 个中采样            |
| `top_p`              | 在累计概率达到 p 的最小集合中采样（核采样）   |
| `repetition_penalty` | 抑制重复                      |
| `stop_strings`       | 遇到这些字符串就停止                |

表说明：`top_k` 与 `top_p` 都在截断低概率尾部；贪心结果确定、适合评测。

## 示例

``` python
config = ov_genai.GenerationConfig()
config.max_new_tokens = 200
config.do_sample = True
config.temperature = 0.7
config.top_p = 0.9
print(pipe.generate("写一首关于春天的短诗", config))
```

其中：设置一个 `GenerationConfig` 对象并传入 `generate`；也可用关键字参数直接传
`temperature=0.7`。

## 其他策略

支持集束搜索（`num_beams`）等，参数名见 API 文档。管线详解见 [LLMPipeline
详解](1956_Tools_OV_LLMPipeline.md)。

## Reference

  - [Generation
    Config](https://openvinotoolkit.github.io/openvino.genai/docs/use-cases/text-generation/)
