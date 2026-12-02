-----

| Title     | LM Infer TensorRTLLM                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:13:15Z`                                 |
| Updated @ | `2026-12-02T11:13:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1017) |

-----

# TensorRT-LLM

**TensorRT-LLM** 是 NVIDIA 的 LLM 推理库：把模型**编译**成针对特定 GPU 与并行配置优化的 TensorRT
引擎，配合高度优化的 kernel（FlashAttention、FP8、In-flight Batching、Paged KV
Cache），在 NVIDIA GPU 上通常能给出**最高的性能**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，选型见
[推理引擎选型](1021_LM_Infer_EngineSelection.md)。

## 核心特性

| 特性                        | 说明                                                                                                                    |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **图编译与融合**                | 构建阶段做算子融合、kernel 选择自动调优，生成引擎                                                                                          |
| **In-flight Batching**    | 连续批，见 [Continuous Batching](1001_LM_Infer_ContinuousBatching.md)                                                      |
| **Paged KV Cache**        | 分页 KV 管理，见 [PagedAttention 与 vLLM](1000_LM_Infer_PagedAttention.md)                                                   |
| **量化**                    | FP8、INT8（SmoothQuant）、INT4 AWQ / GPTQ、FP4（Blackwell）、KV Cache 量化，见 [FP8 与 FP4 推理](1025_MO_Quantization_LLM_FP8FP4.md) |
| **并行**                    | TP / PP / EP；多机多卡                                                                                                     |
| **注意力**                   | FlashAttention 风格 kernel、MQA / GQA、滑动窗口、Chunked Prefill                                                               |
| **投机解码**                  | Draft-target、Medusa、EAGLE、n-gram、MTP                                                                                  |
| **KV Cache 重用与卸载**        | 前缀重用、host offload                                                                                                     |
| **LoRA**                  | 多 LoRA                                                                                                                |
| **Disaggregated Serving** | Prefill / Decode 分离，见 [Prefill Decode 分离](1003_LM_Infer_Disaggregation.md)                                            |
| **部署**                    | `trtllm-serve`（OpenAI 兼容）、Triton Inference Server 后端、NVIDIA NIM、NVIDIA Dynamo                                         |

表中两列：特性、说明。

## 新旧工作流

较新版本的 **PyTorch 后端**（`LLM` API）无需手动构建引擎，兼顾易用与性能；传统 **TensorRT
引擎**流程需要先转换检查点再 `trtllm-build`。

### 高层 LLM API

``` python
from tensorrt_llm import LLM, SamplingParams
llm = LLM(model="meta-llama/Llama-3.1-8B-Instruct")           # 自动加载 / 编译
outs = llm.generate(["介绍一下 TensorRT-LLM"], SamplingParams(max_tokens=128, temperature=0.7))
print(outs[0].outputs[0].text)
```

``` bash
trtllm-serve meta-llama/Llama-3.1-8B-Instruct --host 0.0.0.0 --port 8000     # OpenAI 兼容服务
```

### 传统引擎构建（概念步骤）

``` mermaid
flowchart LR
    A["HF 检查点"] --> B["convert_checkpoint：转 TRT-LLM 格式 + 量化 + 设定 TP/PP"] --> C["trtllm-build：编译引擎（指定 max_batch_size / max_input_len / max_seq_len）"] --> D["运行时 / Triton 部署"]
```

图中：编译时就固定了最大批、最大长度、并行度与精度；引擎只适用于编译所用的 GPU 架构。

``` bash
python convert_checkpoint.py --model_dir HF_DIR --output_dir ckpt --dtype bfloat16 --tp_size 2
trtllm-build --checkpoint_dir ckpt --output_dir engine --gemm_plugin bfloat16 \
    --max_batch_size 64 --max_input_len 4096 --max_seq_len 8192 --use_paged_context_fmha enable
```

## 性能特点

  - 在 H100 / B200 上结合 **FP8 / FP4** 通常显著优于未优化的通用引擎；
  - 吞吐与延迟在固定硬件与配置上调优后可达到最优水平；
  - 代价：**编译时间长**（分钟到数十分钟）、**引擎与 GPU 型号 / TensorRT 版本绑定**、灵活性较低（改变批 /
    长度上限要重建）。

## 与其他引擎对比

| 维度           | TensorRT-LLM                     | vLLM | SGLang            |
| ------------ | -------------------------------- | ---- | ----------------- |
| 硬件           | 仅 NVIDIA                         | 多厂商  | NVIDIA 为主，AMD 支持中 |
| 峰值性能（NVIDIA） | 通常最高                             | 高    | 高                 |
| 易用性          | 偏复杂（新版 LLM API 改善）               | 最易用  | 易用                |
| 模型适配速度       | 较慢，需官方支持                         | 最快   | 快                 |
| 灵活性          | 编译式，较固定                          | 高    | 高                 |
| 生态           | NVIDIA 全栈（Triton / NIM / Dynamo） | 社区最广 | 增长中               |

表中四列：维度、TensorRT-LLM、vLLM、SGLang。见
[vLLM](1015_LM_Infer_vLLM.md)、[SGLang](1016_LM_Infer_SGLang.md)。

## 部署实践

1.  **容器**：使用 NVIDIA NGC 镜像，避免依赖冲突，见
    [容器镜像与依赖](1049_LM_Deploy_Container.md)；
2.  **与 Triton 结合**：`tensorrtllm_backend` 提供模型仓库、动态批、HTTP / gRPC；
3.  **NIM（NVIDIA Inference Microservices）**：预优化容器，开箱即用；
4.  **规格固定**：按线上真实长度分布设置 `max_*`，过大浪费显存、过小会拒绝；
5.  **量化流程**：用 ModelOpt（`nvidia-modelopt`）做 FP8 / INT4 校准与导出，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
6.  **基准**：`trtllm-bench` 测吞吐与延迟；
7.  **升级成本**：TRT-LLM 版本、CUDA、驱动需匹配。

## 适用建议

  - **NVIDIA 数据中心 GPU、追求极致性价比、模型相对稳定** → 值得投入；
  - **模型频繁更换、快速上新、多硬件** → vLLM / SGLang 更灵活；
  - 先用 vLLM 跑通基线，再评估 TensorRT-LLM 的增益是否值得迁移成本。

## Reference

  - [TensorRT-LLM GitHub](https://github.com/NVIDIA/TensorRT-LLM)
  - [TensorRT-LLM 文档](https://nvidia.github.io/TensorRT-LLM/)
  - [NVIDIA Triton TensorRT-LLM
    Backend](https://github.com/triton-inference-server/tensorrtllm_backend)
  - [NVIDIA Model
    Optimizer](https://github.com/NVIDIA/TensorRT-Model-Optimizer)
