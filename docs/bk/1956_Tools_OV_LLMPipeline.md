-----

| Title     | Tools OV LLMPipeline                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:39Z`                                 |
| Updated @ | `2026-12-09T11:09:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1956) |

-----

# LLMPipeline 详解

`LLMPipeline` 是 GenAI 里最核心的类：封装分词、模型推理、采样、反分词，给出一个 `generate` 接口。

## 创建与调用

``` python
import openvino_genai as ov_genai

pipe = ov_genai.LLMPipeline("model_dir", "GPU")
text = pipe.generate("Explain OpenVINO in one sentence.", max_new_tokens=100)
print(text)
```

其中：

  - 第一个参数是导出目录，第二个是设备（`CPU`、`GPU`、`NPU`）。
  - 可以传属性字典，如缓存目录、KV 缓存精度：`LLMPipeline(dir, "GPU", CACHE_DIR="cache")`。

## generate 的几种输入

| 输入                 | 说明                                              |
| ------------------ | ----------------------------------------------- |
| 字符串                | 单条提示，返回字符串（或结果对象）                               |
| 字符串列表              | 批量生成                                            |
| `GenerationConfig` | 控制采样等，见 [生成配置与采样](1957_Tools_OV_GenConfig.md)   |
| `streamer`         | 流式输出，见 [流式输出与对话历史](1958_Tools_OV_StreamChat.md) |

表说明：同一个 `generate` 通过不同参数支持多种场景。

## 内部流程

``` mermaid
flowchart LR
    A[文本] --> B[tokenizer]
    B --> C[LLM 推理 逐 token]
    C --> D[采样]
    D -->|未结束| C
    D -->|结束| E[detokenizer 输出文本]
```

图说明：生成是循环：每步得到下一个 token，直到遇到结束符或达到长度上限。

## 性能提示

  - 首 token 延迟与预填充（处理提示）有关，之后每个 token 的速度由解码阶段决定。
  - GPU 上启用缓存减少启动时间，见 [模型缓存](0943_Tools_OV_ModelCache.md)。
  - 更多加速手段见 [投机解码](1968_Tools_OV_SpecDecoding.md)。

## Reference

  - [LLMPipeline
    API](https://openvinotoolkit.github.io/openvino.genai/docs/use-cases/text-generation/)
