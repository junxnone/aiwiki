-----

| Title     | LM FT ExportMerge                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:01:03Z`                                |
| Updated @ | `2026-12-02T11:01:03Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/992) |

-----

# 微调后的合并与导出

微调完成后得到的往往是**LoRA
适配器**或分片检查点。要部署，需要**合并**权重、**转换格式**、必要时**量化**。本文给出标准流程与易错点。属于
[LM RoadMap](0858_LM_RoadMap.md)，格式转换细节见
[检查点格式转换](0958_LM_Train_CheckpointConvert.md)。

## 导出路径

``` mermaid
flowchart LR
    A["LoRA 适配器 + 基座"] --> B["合并为完整权重（BF16）"]
    B --> C["保存 HF safetensors"]
    C --> D["vLLM / TGI 直接加载"]
    C --> E["转 GGUF + 量化 → llama.cpp / Ollama"]
    C --> F["AWQ / GPTQ / FP8 量化 → 高吞吐服务"]
    C --> G["OpenVINO / ONNX / TensorRT-LLM"]
    A --> H["不合并：动态加载多个适配器"]
```

图中：合并后的 HF 权重是枢纽；也可以保留适配器做多 LoRA 动态服务。

## 合并 LoRA

数学上就是把低秩增量加回原权重：

$$ W\_{\\text{merged}}=W\_0+\\frac{\\alpha}{r}BA $$

其中：$W\_0$ 是基座权重；$B,A$ 是 LoRA 矩阵；$\\alpha/r$ 是缩放。合并后推理**无任何额外开销**。

``` python
import torch
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer
base = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-7B", torch_dtype=torch.bfloat16, device_map="cpu")
model = PeftModel.from_pretrained(base, "out/lora_adapter")
merged = model.merge_and_unload()                                    # 把增量加回权重
merged.save_pretrained("merged", safe_serialization=True, max_shard_size="5GB")
AutoTokenizer.from_pretrained("out/lora_adapter").save_pretrained("merged")       # tokenizer 一并保存
```

框架命令：`llamafactory-cli export config.yaml`、`axolotl merge-lora
config.yml`、Unsloth 的 `save_pretrained_merged`，见 [LLaMA-Factory 与
Unsloth](0988_LM_FT_LLaMAFactory.md)。

### 关键注意

1.  **基座必须是训练时的同一版本**（包括精确 revision）；
2.  **QLoRA 训练的适配器**：应**加载 BF16 / FP16 基座**再合并（不要合并到 4 bit
    量化权重，会产生舍入误差）；合并后再按需量化；
3.  **dtype**：以 BF16 保存；FP16 保存注意溢出；
4.  **嵌入层与 lm\_head**：若训练了新增 token，需保存扩展后的 tokenizer 与嵌入，见
    [词表扩展与中文化](0968_LM_FT_VocabExtension.md)；
5.  **DoRA**：合并同样支持；
6.  合并是**不可逆**的，保留原适配器；
7.  全参数微调 / ZeRO-3 检查点需先用 `zero_to_fp32` 合并分片。

## 不合并：多 LoRA 动态服务

适配器小（几十 MB），可在一个基座上**热切换多个**：vLLM `--enable-lora --lora-modules a=path1
b=path2`，请求中指定 `model: a`，见 [LoRA 动态加载](1007_LM_Infer_DynamicLoRA.md)、[多
LoRA 服务](0572_LM_FT_MultiLoRAServing.md)。适合多租户 / 多任务；单任务部署合并更简单、更快。

## 导出为其他格式

### GGUF（llama.cpp / Ollama）

``` bash
python convert_hf_to_gguf.py merged --outfile model-f16.gguf --outtype f16
./llama-quantize model-f16.gguf model-Q4_K_M.gguf Q4_K_M
# Ollama：写 Modelfile（FROM ./model-Q4_K_M.gguf + TEMPLATE）后 ollama create
```

见 [GGUF 与
llama.cpp](1024_MO_Quantization_LLM_GGUF.md)、[llama.cpp](1018_LM_Infer_LlamaCpp.md)。

### AWQ / GPTQ / FP8

``` bash
# AutoAWQ 示例（需校准数据）
python -c "from awq import AutoAWQForCausalLM; m=AutoAWQForCausalLM.from_pretrained('merged'); \
m.quantize(tok, quant_config={'w_bit':4,'q_group_size':128,'zero_point':True}); m.save_quantized('merged-awq')"
```

见 [GPTQ 与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)、[FP8 与 FP4
推理](1025_MO_Quantization_LLM_FP8FP4.md)。

### OpenVINO / ONNX

``` bash
optimum-cli export openvino --model merged --weight-format int4 merged-ov
```

见 [OpenVINO GenAI](1019_LM_Infer_OpenVINOGenAI.md)。

## 导出后的验证清单

1.  **数值一致**：对同一输入比较合并前（适配器模式）与合并后的 logits / 生成结果（BF16 下应非常接近）；
2.  **对话模板**：`tokenizer_config.json` 中包含正确的
    `chat_template`，`generation_config.json` 的 EOS / 采样参数合理；
3.  **小评测**：用固定提示集或迷你基准验证没有退化；
4.  **量化后精度**：在领域评测上对比，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
5.  **加载测试**：用目标推理引擎实际加载并生成，见 [vLLM](1015_LM_Infer_vLLM.md)；
6.  **许可证与模型卡**：写明基座、数据、方法、许可证，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
7.  **上传 / 发布**：`huggingface-cli upload`，附评测与使用示例。

## 常见问题

  - **合并后效果比适配器差**：基座 dtype / 版本不一致；或合并到了量化权重；
  - **vLLM 不识别适配器**：检查 `rank` 上限（`--max-lora-rank`）与目标模块支持；
  - **GGUF 转换失败**：架构不被支持，升级 llama.cpp；
  - **体积过大**：转 FP8 / INT4，或只发布适配器。

## Reference

  - [PEFT:
    merge\_and\_unload](https://huggingface.co/docs/peft/developer_guides/lora#merge-lora-weights-into-the-base-model)
  - [llama.cpp
    convert\_hf\_to\_gguf](https://github.com/ggerganov/llama.cpp)
  - [vLLM LoRA
    adapters](https://docs.vllm.ai/en/latest/features/lora.html)
  - [AutoAWQ](https://github.com/casper-hansen/AutoAWQ)
