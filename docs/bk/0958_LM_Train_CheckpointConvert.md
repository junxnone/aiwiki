-----

| Title     | LM Train CheckpointConvert                            |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:28Z`                                |
| Updated @ | `2026-12-02T10:46:28Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/958) |

-----

# 检查点格式转换

大模型的权重有多种**存储格式**：Hugging Face（`safetensors` 分片）、PyTorch 原生（`.pt` / DCP
分片）、Megatron 分布式格式、DeepSpeed ZeRO 分片、GGUF（llama.cpp）、ONNX / OpenVINO
IR / TensorRT 引擎。训练、微调、推理往往用不同框架，**格式转换**是日常工作。属于 [LM
RoadMap](0858_LM_RoadMap.md)，保存机制见
[断点续训与容错](0951_LM_Train_Checkpoint.md)，文件格式见 [模型文件格式
safetensors GGUF](1047_LM_Deploy_FileFormats.md)。

## 常见格式

| 格式                                                                                   | 内容                                                       | 使用场景                                                             |
| ------------------------------------------------------------------------------------ | -------------------------------------------------------- | ---------------------------------------------------------------- |
| **HF safetensors**（`model-0000x-of-0000y.safetensors` + `config.json` + `tokenizer`） | 完整权重分片，安全零拷贝                                             | **事实标准**：分享、微调、推理（vLLM、TGI）                                      |
| PyTorch `.bin` / `.pt`（pickle）                                                       | 完整 state\_dict                                           | 旧格式，**有任意代码执行风险**，应转 safetensors                                 |
| **FSDP / DCP 分片检查点**                                                                 | 每个 rank 一个分片 + 元数据，可重分片                                  | PyTorch 训练续训                                                     |
| **DeepSpeed ZeRO**                                                                   | `mp_rank_xx` 分片 + 优化器状态                                  | DeepSpeed 续训，需 `zero_to_fp32.py` 合并                              |
| **Megatron（`torch` / `torch_dist`）**                                                 | 按 TP/PP 切分的分片                                            | Megatron 训练                                                      |
| **GGUF**                                                                             | 单文件，含量化权重与元数据（Tokenizer、超参）                              | llama.cpp / Ollama，见 [llama.cpp](1018_LM_Infer_LlamaCpp.md)      |
| **ONNX**                                                                             | 计算图 + 权重                                                 | 跨框架部署                                                            |
| **OpenVINO IR**（`.xml` + `.bin`）                                                     | 优化后图与权重                                                  | Intel 推理，见 [Infer OpenVINOGenAI](1019_LM_Infer_OpenVINOGenAI.md) |
| **TensorRT-LLM engine**                                                              | 针对特定 GPU / 并行度编译的引擎                                      | NVIDIA 高性能推理，见 [TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md)      |
| **量化格式**：AWQ / GPTQ（safetensors + 量化参数）、bitsandbytes、FP8                             | 量化部署，见 [GPTQ 与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md) |                                                                  |

表中三列：格式、内容、使用场景。

## 典型转换路径

``` mermaid
flowchart LR
    M["Megatron 分片"] <--> H["HF safetensors"]
    D["DeepSpeed ZeRO 分片"] --> F["完整 FP32/BF16 权重"] --> H
    P["PyTorch FSDP / DCP 分片"] --> H
    H --> G["GGUF（llama.cpp / Ollama）"]
    H --> Q["AWQ / GPTQ / FP8 量化权重"]
    H --> O["ONNX / OpenVINO IR"]
    H --> T["TensorRT-LLM 引擎"]
    L["LoRA 适配器"] --> H
```

图中：**HF 格式是枢纽**——训练框架的分片先转成 HF，再派生出各种推理 / 量化格式；LoRA 适配器合并后也回到 HF。

## 常用转换命令

### DeepSpeed ZeRO → 完整权重

``` bash
cd checkpoint_dir && python zero_to_fp32.py . pytorch_model.bin                  # 合并所有分片为单个 fp32 state_dict
# 或在 Python：from deepspeed.utils.zero_to_fp32 import get_fp32_state_dict_from_zero_checkpoint
```

### FSDP / DCP → 单文件

``` python
from torch.distributed.checkpoint.format_utils import dcp_to_torch_save
dcp_to_torch_save("ckpt/step_1000", "model.pt")                  # 分片 → 完整 torch 文件（需足够 CPU 内存）
```

### Megatron ↔ HF

使用官方 / 社区脚本：Megatron-LM 的 `tools/checkpoint/convert.py`（`--loader
llama_mistral --saver mcore`）、**Megatron-Bridge**、NeMo 的
`convert_*_to_nemo.py`，需要指定 TP/PP 度。转换要点：QKV 权重的排布（是否交错）、GQA 的头分组、RoPE
的维度排列顺序（HF 的 `rotate_half` 与原始交错式不同）、SwiGLU 的 gate/up 合并顺序、词表
padding。

### HF → GGUF（llama.cpp）

``` bash
git clone https://github.com/ggerganov/llama.cpp && cd llama.cpp && pip install -r requirements.txt
python convert_hf_to_gguf.py /models/Qwen2.5-7B-Instruct --outfile qwen7b-f16.gguf --outtype f16
./llama-quantize qwen7b-f16.gguf qwen7b-Q4_K_M.gguf Q4_K_M          # 量化，见 [GGUF 与 llama.cpp]
```

### 合并 LoRA

``` python
from peft import PeftModel
from transformers import AutoModelForCausalLM
base = AutoModelForCausalLM.from_pretrained("base", torch_dtype="bfloat16")
model = PeftModel.from_pretrained(base, "lora_adapter").merge_and_unload()        # 把低秩增量加回权重
model.save_pretrained("merged", safe_serialization=True)                           # 保存为 safetensors
```

见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)。

### pickle `.bin` → safetensors

``` python
from transformers import AutoModelForCausalLM
m = AutoModelForCausalLM.from_pretrained("old_repo")
m.save_pretrained("new_repo", safe_serialization=True, max_shard_size="5GB")
# 或使用 `safetensors` 的 convert 空间 / `python -m safetensors.torch`
```

### 导出 OpenVINO / ONNX

``` bash
optimum-cli export openvino --model Qwen/Qwen2.5-7B-Instruct --weight-format int4 qwen-ov        # 见 [Deploy OpenVINO]
optimum-cli export onnx --model gpt2 gpt2_onnx/
```

## 转换时的注意事项

1.  **数值验证（最重要）**：转换后用同一输入对比**logits 或生成结果**（最大绝对误差、前几个 token 一致），防止权重排布
    / 词表映射错误；
2.  **dtype**：保存为 BF16 还是 FP16 / FP32？注意 FP16 溢出风险，见 [混合精度 FP16
    BF16](0916_LM_Basics_MixedPrecision.md)；
3.  **Tokenizer 与 `config.json` 一起迁移**：特殊
    token、对话模板、`rope_theta`、`rope_scaling`、`tie_word_embeddings`；
4.  **词表大小 padding**：训练时为对齐到 128 的倍数，导出需裁剪或同步 `vocab_size`；
5.  **权重绑定**（embedding 与输出头共享）是否保留；
6.  **分片大小与索引**：`model.safetensors.index.json` 必须与分片文件一致；
7.  **内存**：合并分片需要大量 CPU 内存（70B ≈ 140 GB BF16），可用逐分片流式转换；
8.  **优化器状态**：推理不需要；续训要保留原格式，不要转换后丢失；
9.  **可重现**：记录转换脚本版本、源 / 目标格式、校验和；
10. **许可证**：转换后的权重仍受原模型许可证约束，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)。

## 校验示例

``` python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
tok = AutoTokenizer.from_pretrained("hf_ref")
ref = AutoModelForCausalLM.from_pretrained("hf_ref", torch_dtype=torch.float32).eval()
cvt = AutoModelForCausalLM.from_pretrained("converted", torch_dtype=torch.float32).eval()
x = tok("The capital of France is", return_tensors="pt")
with torch.no_grad():
    a, b = ref(**x).logits, cvt(**x).logits
print("max abs diff:", (a - b).abs().max().item())            # FP32 下应 < 1e-4；量化模型对比 top-k 一致性与 PPL
```

## Reference

  - [safetensors](https://github.com/huggingface/safetensors)
  - [llama.cpp -
    convert\_hf\_to\_gguf](https://github.com/ggerganov/llama.cpp)
  - [DeepSpeed -
    zero\_to\_fp32](https://www.deepspeed.ai/tutorials/zero/#extracting-weights)
  - [Megatron-LM checkpoint
    conversion](https://github.com/NVIDIA/Megatron-LM/tree/main/tools/checkpoint)
  - [Hugging Face Optimum](https://huggingface.co/docs/optimum)
