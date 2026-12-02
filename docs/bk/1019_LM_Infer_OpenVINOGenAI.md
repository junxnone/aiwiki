-----

| Title     | LM Infer OpenVINOGenAI                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:13:22Z`                                 |
| Updated @ | `2026-12-02T11:13:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1019) |

-----

# OpenVINO GenAI

**OpenVINO GenAI** 是 Intel 提供的轻量生成式 AI 推理库，基于 OpenVINO 运行时，在 **Intel
CPU、集成 / 独立 GPU（Arc）、NPU** 上高效运行 LLM、VLM、语音与扩散模型，API 简洁（C++ / Python /
JS），不依赖 PyTorch。属于 [LM RoadMap](0858_LM_RoadMap.md)，相关见 [Deploy
OpenVINO](0848_LM_Deploy_OpenVINO.md)。

## 能力

| 能力                           | 说明                                                                                                   |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| **管线**                       | `LLMPipeline`、`VLMPipeline`、`WhisperPipeline`、`Text2ImagePipeline`、`TextEmbeddingPipeline`、`Speech`… |
| **设备**                       | `CPU`、`GPU`（Intel 集显 / Arc / 数据中心 GPU）、`NPU`（Core Ultra），支持 `AUTO` 与异构                               |
| **权重压缩**                     | INT8 / INT4（对称 / 非对称，分组量化，AWQ / 数据感知），由 NNCF 提供                                                      |
| **KV Cache 优化**              | 前缀缓存、KV 量化（INT8 / U8）、滑动窗口、分页（动态）                                                                    |
| **连续批**                      | `ContinuousBatchingPipeline` 面向服务场景                                                                  |
| **投机解码**                     | 草稿模型 / Prompt Lookup                                                                                 |
| **流式输出、采样、Beam**、结构化输出（新版支持） |                                                                                                      |
| **部署友好**                     | 体积小、无 Python 重依赖、可打包进桌面 / 边缘应用                                                                       |

表中两列：能力、说明。

## 工作流

``` mermaid
flowchart LR
    A["Hugging Face 模型"] --> B["optimum-cli export openvino：转换 + INT4 压缩"] --> C["OpenVINO IR（.xml + .bin）+ tokenizer IR"] --> D["openvino_genai.LLMPipeline(model_dir, device)"] --> E["generate / chat / 流式"]
```

图中：先用 Optimum Intel 导出并压缩为 IR，再由 GenAI 管线加载运行。

### 导出

``` bash
pip install optimum[openvino] openvino-genai
optimum-cli export openvino --model Qwen/Qwen2.5-7B-Instruct --weight-format int4 \
    --group-size 128 --ratio 0.8 --sym qwen7b-int4-ov                  # INT4 权重压缩（80% 层 INT4，其余 INT8）
```

### 推理

``` python
import openvino_genai as ov_genai
pipe = ov_genai.LLMPipeline("qwen7b-int4-ov", "GPU")               # "CPU" / "GPU" / "NPU" / "AUTO"
cfg = ov_genai.GenerationConfig(max_new_tokens=256, temperature=0.7, top_p=0.9, do_sample=True)
print(pipe.generate("介绍一下 OpenVINO GenAI", cfg))

pipe.start_chat()                                                  # 多轮对话
print(pipe.generate("它支持哪些设备？", max_new_tokens=128))
pipe.finish_chat()

# 流式
pipe.generate("讲个笑话", max_new_tokens=100, streamer=lambda t: print(t, end="", flush=True))
```

## 设备与量化建议

| 设备                       | 适用           | 建议                                            |
| ------------------------ | ------------ | --------------------------------------------- |
| **CPU**                  | 服务器 / PC，无独显 | INT8 / INT4；带宽决定速度；启用 AMX（Sapphire Rapids+）更快 |
| **集成 GPU（Xe）/ Arc 独显**   | 笔记本 / 工作站    | INT4 / INT8 权重压缩；共享内存带宽有限                     |
| **数据中心 GPU（Flex / Max）** | 服务器          | 大模型与较高吞吐                                      |
| **NPU（Core Ultra）**      | 低功耗常驻任务      | 静态形状，对 INT4 对称量化、较小模型友好；注意提示长度上限与编译           |

表中三列：设备、适用、建议。

Decode 速度受内存带宽限制，估算见 [Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md)；INT4
把读取量降为 BF16 的约 1/4，是 Intel 平台提速最关键的手段，见 [GPTQ 与
AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)。

## 服务化

  - **OpenVINO Model Server（OVMS）**：OpenAI 兼容 API（Chat / Completions /
    Embeddings），基于 `ContinuousBatchingPipeline`，支持多模型与容器部署，见
    [容器镜像与依赖](1049_LM_Deploy_Container.md)；
  - 也可在应用内直接嵌入 GenAI 库。

## 与其他引擎对比

| 维度         | OpenVINO GenAI          | llama.cpp     | vLLM             |
| ---------- | ----------------------- | ------------- | ---------------- |
| Intel 硬件优化 | **最佳**（CPU / GPU / NPU） | SYCL / CPU 可用 | XPU 支持在发展        |
| 体积与依赖      | 小，无 PyTorch             | 极小            | 重                |
| 并发服务       | OVMS / 连续批              | 轻量            | **强**            |
| 量化         | NNCF INT4 / INT8        | GGUF 多级       | AWQ / GPTQ / FP8 |
| 适合         | Intel PC / 边缘 / 服务器     | 通用本地          | 数据中心 GPU         |

表中四列：维度、OpenVINO GenAI、llama.cpp、vLLM。见
[llama.cpp](1018_LM_Infer_LlamaCpp.md)、[vLLM](1015_LM_Infer_vLLM.md)。

## 常见问题

1.  **首次加载慢**：GPU / NPU 需要编译，设置 `CACHE_DIR` 缓存编译结果；
2.  **NPU 不支持动态长度**：设置最大提示长度，使用官方转换脚本；
3.  **输出乱码 / 模板不对**：确认导出时带了 chat template 与 tokenizer；
4.  **精度下降**：调整 `--ratio`、`--group-size`，用 AWQ / 数据感知压缩，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
5.  **版本匹配**：`openvino`、`openvino-genai`、`optimum-intel`、`nncf` 版本要兼容；
6.  **性能分析**：`benchmark_app` 与 GenAI 的 `perf_metrics`（TTFT、TPOT、吞吐）。

## Reference

  - [OpenVINO GenAI
    GitHub](https://github.com/openvinotoolkit/openvino.genai)
  - [OpenVINO GenAI
    文档](https://docs.openvino.ai/2025/openvino-workflow-generative.html)
  - [Optimum Intel](https://huggingface.co/docs/optimum-intel)
  - [OpenVINO Model
    Server](https://github.com/openvinotoolkit/model_server)
  - [NNCF](https://github.com/openvinotoolkit/nncf)
