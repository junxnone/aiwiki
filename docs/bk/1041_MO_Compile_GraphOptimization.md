-----

| Title     | MO Compile GraphOptimization                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:47Z`                                 |
| Updated @ | `2026-12-02T11:24:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1041) |

-----

# 推理图优化

在推理框架（OpenVINO、TensorRT、ONNX
Runtime、TVM）中，模型被表示为**计算图**，优化器会在不改变数学结果（或在可控误差内）的前提下**重写图**：常量折叠、算子融合、布局转换、精度转换、内存规划。属于
[LM RoadMap](0858_LM_RoadMap.md)，PyTorch 侧见 [编译优化
torch.compile](1039_MO_Compile_TorchCompile.md)。

## 常见的图级优化

| 优化                | 做什么                                                                                 | 效果                                                       |
| ----------------- | ----------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **常量折叠**          | 编译期计算只依赖常量的子图（如位置编码表、掩码）                                                            | 减少运行时计算                                                  |
| **死代码 / 冗余节点消除**  | 删除无用输出分支、恒等 Reshape / Cast / Transpose 对                                            | 精简图                                                      |
| **算子融合**          | `MatMul + Add + 激活`、`LayerNorm / RMSNorm` 分解子图合并、`Q·K → Softmax → ·V` 合成注意力算子（SDPA） | 少 kernel、少访存，见 [算子融合与 Triton](1040_MO_Compile_Triton.md) |
| **公共子表达式消除（CSE）** | 合并重复计算                                                                              |                                                          |
| **布局转换**          | NCHW/NHWC、权重预打包（blocked layout）以适配硬件                                                | 提升向量化 / Tensor Core 效率                                   |
| **精度转换与混合精度**     | FP32 → FP16 / BF16，插入 / 消除 Cast；量化 / 反量化节点融合                                        | 见 [GGUF 与 llama.cpp](1024_MO_Quantization_LLM_GGUF.md)   |
| **形状推理与特化**       | 静态形状下展开动态逻辑；多形状 profile                                                             |                                                          |
| **内存规划**          | 张量生命周期分析、原地复用、缓冲复用                                                                  | 降低峰值显存                                                   |
| **并行 / 切分**       | 张量并行子图自动切分、通信插入                                                                     | 多卡推理                                                     |
| **KV Cache 状态化**  | 把 KV 作为模型状态（Stateful model），避免每步输入输出拷贝                                              | OpenVINO stateful LLM                                    |

表中三列：优化、做什么、效果。

## 典型流程

``` mermaid
flowchart LR
    A["PyTorch / HF 模型"] --> B["导出：ONNX / OpenVINO IR / TorchScript / torch.export"] --> C["图优化 passes：折叠、融合、布局、精度"] --> D["后端编译：选择 kernel / 生成代码 / 构建引擎"] --> E["运行时：内存规划 + 异步执行"]
```

图中：导出得到计算图后，经过多轮 pass 优化，再由后端针对目标硬件编译。

## LLM 图优化的特殊点

1.  **注意力子图识别并替换**为**融合 SDPA / FlashAttention 算子**（OpenVINO 的
    `ScaledDotProductAttention`、TensorRT 的 MHA plugin、ORT 的
    `MultiHeadAttention` / `GroupQueryAttention` contrib
    op），这是收益最大的单项优化；
2.  **RoPE、RMSNorm、SwiGLU 的子图融合**：导出的 ONNX 里这些被拆成十几个基础算子，需要模式匹配融合；
3.  **KV Cache**：
      - 无状态：每步把 KV 作为输入输出（拷贝大）；
      - **有状态（Stateful）**：KV 作为模型内部状态，原地更新（OpenVINO
        `ReadValue/Assign`、ORT 的 IO binding / GenAI 管理）；
      - **分页 / 静态缓存**，见 [PagedAttention 与
        vLLM](1000_LM_Infer_PagedAttention.md)；
4.  **权重压缩**：INT8 / INT4 权重 + 解压融合进 MatMul（`Compressed MatMul`），见 [GPTQ
    与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)；
5.  **动态形状**：序列长度动态，Prefill / Decode 形状不同——常导出为**两个图**或使用动态形状 + 多
    profile（TensorRT optimization profile）；
6.  **多后端差异**：同一图在 CPU（oneDNN / AMX）、GPU（oneDNN /
    cuDNN）、NPU（静态形状要求）上走不同融合策略，见 [OpenVINO
    GenAI](1019_LM_Infer_OpenVINOGenAI.md)。

## 各框架的图优化入口

| 框架                          | 入口与特点                                                                                                                                               |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **OpenVINO**                | `ov.convert_model` → Model Optimizer / `ov.compile_model`；`LowLatencyTransformation`、`SDPAToPagedAttention`、MatMul 压缩；`optimum-cli export openvino` |
| **TensorRT / TensorRT-LLM** | 构建阶段做层融合、kernel auto-tuning、精度选择，生成**引擎**，见 [TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md)                                                            |
| **ONNX Runtime**            | Graph optimization levels：`ORT_ENABLE_BASIC`（常量折叠、冗余消除）/ `EXTENDED`（融合）/ `ALL`（布局）；`onnxruntime.transformers.optimizer` 专为 Transformer 融合           |
| **PyTorch**                 | `torch.export` + Inductor / AOTInductor；`torch.fx` 自定义 pass                                                                                         |
| **TVM / MLC**               | Relax / TensorIR，自动调度，见 [MLC LLM 与 ONNX Runtime](1020_LM_Infer_MLCONNX.md)                                                                          |
| **XLA**                     | HLO 图优化（融合、布局、SPMD 分区）                                                                                                                              |

表中两列：框架、入口与特点。

## 示例：ONNX Runtime 的 Transformer 优化

``` bash
python -m onnxruntime.transformers.optimizer --input model.onnx --output model_opt.onnx \
    --model_type gpt2 --num_heads 12 --hidden_size 768 --use_gpu --float16
```

``` python
import onnxruntime as ort
so = ort.SessionOptions()
so.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL
so.optimized_model_filepath = "model_ort_opt.onnx"        # 保存优化后的图以便查看 / 复用
sess = ort.InferenceSession("model.onnx", so, providers=["CUDAExecutionProvider", "CPUExecutionProvider"])
```

## 验证与排错

1.  **数值验证**：优化前后用相同输入比较 logits（FP32 下误差 $\\lt10^{-4}$，FP16 / 量化放宽）；
2.  **可视化图**：Netron 查看融合是否发生（例如注意力是否合成为一个算子）；
3.  **逐 pass 开关**：定位引起数值异常的 pass；
4.  **形状特化陷阱**：固定了形状的引擎遇到更长输入会失败 / 回退；
5.  **性能分析**：框架自带 profiler（`benchmark_app`、`trtexec --dumpProfile`、ORT
    profiling），对比融合前后的节点耗时；
6.  评估推理结果质量，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)。

## 何时需要关心

  - **用 vLLM / SGLang 等 PyTorch 系引擎时**，图优化大多由引擎内部（`torch.compile`、定制
    kernel）完成，用户无需干预；
  - **使用 OpenVINO / TensorRT / ONNX Runtime /
    端侧框架时**，导出方式与优化级别直接决定性能，需要掌握；
  - 部署选型见 [推理引擎选型](1021_LM_Infer_EngineSelection.md)。

## Reference

  - [OpenVINO: Model Optimization
    Guide](https://docs.openvino.ai/2025/openvino-workflow/model-optimization.html)
  - [ONNX Runtime Graph
    Optimizations](https://onnxruntime.ai/docs/performance/model-optimizations/graph-optimizations.html)
  - [TensorRT Best
    Practices](https://docs.nvidia.com/deeplearning/tensorrt/latest/performance/best-practices.html)
  - [Netron](https://github.com/lutzroeder/netron)
  - [torch.export](https://pytorch.org/docs/stable/export.html)
