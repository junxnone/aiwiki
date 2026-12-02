-----

| Title     | LM Deploy FileFormats                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:32Z`                                 |
| Updated @ | `2026-12-02T11:30:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1047) |

-----

# 模型文件格式 safetensors GGUF

模型权重以什么格式存储，决定了**安全性、加载速度、跨框架兼容、能否量化**。本文比较 LLM 常见的权重格式与选择。属于 [LM
RoadMap](0858_LM_RoadMap.md)，转换见
[检查点格式转换](0958_LM_Train_CheckpointConvert.md)，部署格式总览见
[Deploy Format](0843_LM_Deploy_Format.md)。

## 格式一览

| 格式                                                                   | 扩展名                     | 结构                                        | 特点                                                                                                        |
| -------------------------------------------------------------------- | ----------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **PyTorch pickle**                                                   | `.bin`、`.pt`、`.pth`     | Python pickle 序列化的 state\_dict            | **反序列化可执行任意代码（安全风险）**；加载需全部读入内存                                                                           |
| **safetensors**                                                      | `.safetensors`          | 8 字节头长度 + JSON 头（张量名、dtype、形状、偏移）+ 连续原始数据 | **安全（不含代码）、零拷贝 / mmap、懒加载、快速**；Hugging Face 事实标准                                                          |
| **GGUF**                                                             | `.gguf`                 | 头 + 键值元数据 + 张量信息 + 对齐的张量数据                | **单文件自包含**（含 tokenizer 与超参）、支持 K-quants / I-quants，见 [GGUF 与 llama.cpp](1024_MO_Quantization_LLM_GGUF.md) |
| **ONNX**                                                             | `.onnx`                 | protobuf 计算图 + 权重（可外置 `.onnx_data`）       | 跨框架计算图；2 GB protobuf 限制，需外部数据                                                                             |
| **OpenVINO IR**                                                      | `.xml` + `.bin`         | XML 图 + 二进制权重                             | Intel 优化格式，见 [OpenVINO GenAI](1019_LM_Infer_OpenVINOGenAI.md)                                             |
| **TensorRT 引擎**                                                      | `.engine` / `.plan`     | 针对特定 GPU / 版本编译                           | 不可移植，性能最高，见 [TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md)                                                  |
| **TensorFlow SavedModel / Keras `.h5`**                              | 目录 / h5                 | 图 + 变量                                    | TF 生态                                                                                                     |
| **Core ML `.mlpackage`、TFLite / LiteRT `.tflite`、ExecuTorch `.pte`** | 各平台                     | 端侧运行时格式                                   | 见 [端侧与手机部署](1043_LM_Deploy_Mobile.md)                                                                     |
| **MLX / NPZ**                                                        | `.safetensors` / `.npz` | Apple MLX 使用 safetensors                  | 苹果芯片                                                                                                      |

表中四列：格式、扩展名、结构、特点。

## safetensors 详解

``` mermaid
flowchart LR
    A["8 字节：头长度 N（小端 uint64）"] --> B["N 字节 JSON 头：{name: {dtype, shape, data_offsets:[start,end]}, __metadata__: {...}}"] --> C["张量数据：按偏移连续排布，无需解析"]
```

图中：读头即可知道每个张量在文件中的位置，直接 mmap 或按需读取，无需反序列化。

优势：

1.  **安全**：纯数据，不含可执行代码（pickle 可被投毒，加载即执行）；
2.  **快**：mmap 零拷贝，多进程共享页缓存，大模型加载快数倍；
3.  **懒加载**：只读取需要的张量（张量并行时每个 rank 只读自己的分片）；
4.  **跨框架**：PyTorch、TensorFlow、JAX、MLX、Rust / C++ 均有实现；
5.  **分片**：大模型拆为 `model-00001-of-00030.safetensors` +
    `model.safetensors.index.json`（张量名 → 分片文件映射）。

局限：只存张量，不存结构与 tokenizer（需要 `config.json`、`tokenizer.json` 等配套文件）；dtype
支持 BF16 / FP16 / FP8 / INT 等，量化元数据（scale / zero）由上层约定（GPTQ / AWQ /
compressed-tensors）。

``` python
from safetensors import safe_open
from safetensors.torch import save_file, load_file
with safe_open("model.safetensors", framework="pt", device="cpu") as f:
    print(list(f.keys())[:5], f.get_slice("lm_head.weight").get_shape())    # 只读元数据，不读数据
tensors = load_file("model.safetensors")                                    # 完整加载
save_file({k: v.contiguous() for k, v in tensors.items()}, "out.safetensors", metadata={"format": "pt"})
```

## pickle 的风险与迁移

`torch.load` 默认使用 pickle，**恶意权重文件可在加载时执行任意代码**。缓解：

  - 用 `torch.load(..., weights_only=True)`（新版本默认）；
  - 来源不明的 `.bin` 先转成 safetensors（在隔离环境），Hugging Face 提供转换机器人与安全扫描；
  - 优先下载 `.safetensors` 文件；
  - 见 [LM Deploy
    Safety](0847_LM_Deploy_Safety.md)、[后门与投毒攻击](1155_LM_Safety_Poisoning.md)。

## GGUF 与 safetensors 对比

| 维度         | safetensors                                      | GGUF                       |
| ---------- | ------------------------------------------------ | -------------------------- |
| 定位         | 通用训练 / 推理权重                                      | llama.cpp 生态的**推理**格式      |
| 自包含        | 否（配套 config / tokenizer）                         | **是**（元数据含 tokenizer 与模板）  |
| 量化         | 由上层方案定义（GPTQ / AWQ / FP8）                        | 内置多种块量化类型（Q4\_K\_M 等）      |
| 主要引擎       | Transformers、vLLM、SGLang、TGI、MLX                 | llama.cpp、Ollama、LM Studio |
| 训练 / 微调    | **支持**                                           | 不适合                        |
| CPU / 混合推理 | 一般                                               | **优化最好**                   |
| 转换         | `convert_hf_to_gguf.py` 可从 HF safetensors 转 GGUF | 反向转换不常见                    |

表中三列：维度、safetensors、GGUF。

## 如何选择

| 场景                         | 格式                                                                             |
| -------------------------- | ------------------------------------------------------------------------------ |
| 训练 / 微调 / 分享（Hugging Face） | **safetensors（BF16）**                                                          |
| GPU 服务（vLLM / SGLang）      | safetensors（BF16 / FP8 / AWQ / GPTQ）                                           |
| 本地 / CPU / 消费级，Ollama      | **GGUF**                                                                       |
| Intel 平台                   | OpenVINO IR（由 Optimum 导出）                                                      |
| NVIDIA 极致性能                | TensorRT-LLM 引擎（从 safetensors 编译）                                              |
| 跨框架 / 浏览器 / Windows        | ONNX（ORT GenAI / ORT-Web），见 [MLC LLM 与 ONNX Runtime](1020_LM_Infer_MLCONNX.md) |
| 苹果芯片                       | MLX（safetensors）/ Core ML                                                      |

表中两列：场景、格式。

## 实用提示

1.  **分片大小**：5–10 GB 一片便于下载与断点续传；`max_shard_size` 控制；
2.  **校验**：保存 SHA256，下载后核对；
3.  **dtype 一致性**：BF16 保存、FP16 保存的数值范围不同，见 [混合精度 FP16
    BF16](0916_LM_Basics_MixedPrecision.md)；
4.  **权重绑定**（embedding 与 lm\_head 共享）在保存时可能重复或丢失，转换后需验证；
5.  **元数据**：写入 `__metadata__`（框架、版本、训练信息）；
6.  **许可证**：模型文件需随附 LICENSE 与模型卡，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
7.  转换后务必**数值比对**，见 [检查点格式转换](0958_LM_Train_CheckpointConvert.md)；
8.  **加载速度**：NVMe + mmap；容器内用 `hf_transfer`、预拉取到镜像 / 缓存卷，见
    [容器镜像与依赖](1049_LM_Deploy_Container.md)。

## Reference

  - [safetensors](https://github.com/huggingface/safetensors)
  - [Audit of safetensors (Trail of
    Bits)](https://huggingface.co/blog/safetensors-security-audit)
  - [GGUF
    规范](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md)
  - [PyTorch: Pickle
    安全注意事项](https://pytorch.org/docs/stable/notes/serialization.html#security)
  - [ONNX 外部数据](https://onnx.ai/onnx/repo-docs/ExternalData.html)
