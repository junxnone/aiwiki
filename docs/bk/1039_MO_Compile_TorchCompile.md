-----

| Title     | MO Compile TorchCompile                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:41Z`                                 |
| Updated @ | `2026-12-02T11:24:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1039) |

-----

# 编译优化 torch.compile

**`torch.compile`**（PyTorch 2.x）把 Eager 模式的 Python 模型**即时编译**成优化后的融合
kernel，通常无需改模型就能获得 1.3–2× 加速。是现代 LLM 训练与推理（vLLM、SGLang、Hugging
Face）的重要组成。属于 [LM RoadMap](0858_LM_RoadMap.md)，算子级优化见 [算子融合与
Triton](1040_MO_Compile_Triton.md)。

## 为什么需要编译

Eager 模式逐个算子执行，每个算子一次 kernel 启动 + 一次显存读写。LLM 中大量**逐元素 / 归一化 /
激活**小算子是**访存受限**的，数量多时开销（kernel 启动、重复读写）显著，见 [Roofline
与访存瓶颈](0996_LM_Infer_MemoryBound.md)。编译把相邻算子**融合**成一个
kernel，减少访存与启动次数。

## 工作流程

``` mermaid
flowchart LR
    A["Python 模型"] --> B["TorchDynamo：捕获字节码为 FX 图（遇到不支持的写法产生 graph break）"] --> C["AOTAutograd：生成前向 + 反向图"] --> D["TorchInductor：算子分解、融合、调度，生成 Triton / C++ 代码"] --> E["编译后的 kernel（缓存）"]
```

图中：Dynamo 抓图 → AOTAutograd 处理自动微分 → Inductor 生成融合 kernel（GPU 用
Triton，CPU 用 C++/OpenMP）。

## 基本使用

``` python
import torch
model = AutoModelForCausalLM.from_pretrained(name, torch_dtype=torch.bfloat16).cuda().eval()
compiled = torch.compile(model, mode="max-autotune", fullgraph=False, dynamic=False)
with torch.no_grad():
    out = compiled(**inputs)                       # 首次调用触发编译（慢），之后复用
```

`mode` 选项：

| 模式                           | 含义                                        | 适用               |
| ---------------------------- | ----------------------------------------- | ---------------- |
| `default`                    | 平衡编译时间与性能                                 | 默认               |
| `reduce-overhead`            | 使用 **CUDA Graph** 降低 launch 开销            | 小批 / Decode，延迟敏感 |
| `max-autotune`               | 对 GEMM / 卷积做 Triton 模板自动调优，并启用 CUDA Graph | 追求极致性能，编译很久      |
| `max-autotune-no-cudagraphs` | 同上但不用 CUDA Graph                          | 动态形状 / 内存受限      |

表中三列：模式、含义、适用。

## 在 LLM 中的要点

1.  **动态形状**：序列长度、批大小变化会触发**重编译**。对策：
      - \*\*分桶（bucket）\*\*并 padding 到固定长度；
      - `dynamic=True` / `torch._dynamo.mark_dynamic(x, dim)` 标注动态维度；
      - Decode 阶段形状固定（批 × 1），适合 CUDA Graph；
2.  **KV Cache**：用**静态 KV Cache**（预分配、原地更新）才能与 CUDA Graph / compile
    配合，Transformers 的 `cache_implementation="static"`；
3.  **graph break**：数据依赖的控制流、`.item()`、打印、第三方库调用会打断图，降低收益；用
    `torch._dynamo.explain` 或 `TORCH_LOGS=graph_breaks`
    查看；`fullgraph=True` 可强制无 break（遇到即报错，便于排查）；
4.  **编译时间**：大模型首次编译数十秒到数分钟；使用**编译缓存**（`TORCHINDUCTOR_CACHE_DIR`、`torch.compiler`
    的 mega-cache），区域编译（只编译重复的 Transformer
    层，`torch.compile(layer)`，再复用，显著缩短时间）；
5.  **与自定义 kernel**：FlashAttention 等通过 `torch.library.custom_op`
    注册后可被图捕获；
6.  **训练**：配合 FSDP / DDP 编译（`compile` 每个 FSDP 单元），反向也融合；
7.  **推理引擎**：vLLM 使用 `torch.compile` + 分段 CUDA Graph（piecewise），见
    [vLLM](1015_LM_Infer_vLLM.md)；SGLang 提供 `--enable-torch-compile`，见
    [SGLang](1016_LM_Infer_SGLang.md)。

## CUDA Graph 与低延迟 Decode

Decode 单步计算量小，**CPU 启动大量 kernel 的开销**可能占主要时间（GPU 在"等 CPU"）。**CUDA
Graph** 把整个步骤的 kernel 序列录制为一张图，一次提交重放：

$$ T\_{\\text{step}}\\approx T\_{\\text{GPU}}\\quad(\\text{而非}\\
T\_{\\text{GPU}}+N\_{\\text{kernels}}\\cdot t\_{\\text{launch}}) $$

其中：$N\_{\\text{kernels}}$ 是步骤内的 kernel 数；$t\_{\\text{launch}}$
是单次启动开销（约数微秒）。CUDA Graph
要求**形状与内存地址固定**，所以引擎预捕获多个批大小的图。小模型、小批时加速可达
1.5–3×，见 [GPU 利用率分析](0998_LM_Infer_GPUUtilization.md)。

## 收益预期

| 场景                        | 加速（经验）                |
| ------------------------- | --------------------- |
| 训练（含融合优化器 / 激活）           | 1.2–1.5×              |
| 推理 Prefill                | 1.1–1.3×（GEMM 主导，收益小） |
| 推理 Decode 小批 + CUDA Graph | 1.5–3×                |
| CPU 推理（Inductor C++）      | 视模型而定                 |

表中两列：场景、加速。

## 调试与问题

  - **编译慢 / 反复重编译**：`TORCH_LOGS=recompiles` 查看原因（形状、guard 失败），限制
    `torch._dynamo.config.cache_size_limit`；
  - **结果不一致**：编译会改变浮点融合顺序，数值有微小差异（用 `torch.testing.assert_close` 带容差对比）；
  - **内存增加**：CUDA Graph 为各形状保留静态缓冲；
  - **版本兼容**：PyTorch / Triton / CUDA 需匹配；
  - **Windows 支持有限**（Triton）；
  - **性能分析**：`torch.profiler` 对比编译前后 kernel 数量与时间。

## 与其他编译 / 优化方案

| 方案                          | 特点                                                            |
| --------------------------- | ------------------------------------------------------------- |
| **torch.compile（Inductor）** | 通用、易用、PyTorch 原生                                              |
| **TensorRT / TensorRT-LLM** | NVIDIA 专用，极致性能，见 [TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md) |
| **OpenVINO**                | Intel 平台，图优化，见 [推理图优化](1041_MO_Compile_GraphOptimization.md)  |
| **TVM / MLC**               | 跨平台编译，见 [MLC LLM 与 ONNX Runtime](1020_LM_Infer_MLCONNX.md)    |
| **XLA（JAX / PyTorch-XLA）**  | TPU / 通用                                                      |
| **手写 Triton / CUDA kernel** | 针对热点算子，见 [算子融合与 Triton](1040_MO_Compile_Triton.md)            |

表中两列：方案、特点。

## Reference

  - [torch.compile
    官方教程](https://pytorch.org/tutorials/intermediate/torch_compile_tutorial.html)
  - [PyTorch 2
    论文（ASPLOS'24）](https://dl.acm.org/doi/10.1145/3620665.3640366)
  - [Accelerating LLM inference with torch.compile
    (gpt-fast)](https://github.com/pytorch-labs/gpt-fast)
  - [Hugging Face: Static cache &
    torch.compile](https://huggingface.co/docs/transformers/en/llm_optims)
  - [CUDA Graphs in
    PyTorch](https://pytorch.org/blog/accelerating-pytorch-with-cuda-graphs/)
