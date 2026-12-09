-----

| Title     | Tools OV LLMOnNPU                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:47Z`                                 |
| Updated @ | `2026-12-09T10:59:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1977) |

-----

# NPU 上跑 LLM

NPU 能效高，适合在笔记本上长时间、低功耗地运行小到中等规模的 LLM。它对模型形式有特殊要求。

## 用法

``` python
import openvino_genai as ov_genai
pipe = ov_genai.LLMPipeline("model_int4_sym", "NPU")
print(pipe.generate("你好", max_new_tokens=100))
```

其中：设备改为 `NPU`；GenAI 内部会按 NPU 的要求处理形状。

## 导出要求

NPU 对量化方式更挑剔，常用对称量化：

``` bash
optimum-cli export openvino --model Qwen/Qwen2.5-1.5B-Instruct \
  --weight-format int4 --sym --group-size -1 qwen_npu
```

其中：`--sym` 对称量化，`--group-size -1` 表示按通道量化（有些 NPU 版本更适合）；推荐设置以官方 NPU LLM
文档为准。

## 特点与限制

| 项     | 说明                                                       |
| ----- | -------------------------------------------------------- |
| 静态形状  | NPU 用固定的最大提示长度，见 [NPU 动态形状](1943_Tools_OV_NPUDynamic.md) |
| 首次编译慢 | 使用缓存或离线编译，见 [NPU 离线编译](1942_Tools_OV_NPUOffline.md)      |
| 模型规模  | 受 NPU 内存与算力限制，建议小模型                                      |
| 驱动版本  | 需要较新的 NPU 驱动，见 [NPU 驱动配置](1846_Tools_OV_NPUDriver.md)    |

表说明：先确认驱动与模型的兼容性。

## 适用场景

后台助手、本地离线问答、电池供电设备。追求最高吞吐时 GPU 更合适，见 [GPU 上跑
LLM](1976_Tools_OV_LLMOnGPU.md)。

## Reference

  - [Generative AI on
    NPU](https://docs.openvino.ai/2025/openvino-workflow-generative/inference-with-genai/inference-with-genai-on-npu.html)
