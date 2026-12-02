-----

| Title     | LM Intro TransformersInfer                            |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:28Z`                                |
| Updated @ | `2026-12-02T13:20:18Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/884) |

-----

# Transformers 推理入门

Hugging Face **transformers** 是最通用的大模型推理与研究库。本文覆盖：加载模型、对话模板、`generate`
的常用参数、流式输出、批量推理、显存优化。属于 [LM RoadMap](0858_LM_RoadMap.md)，生态见
[Hugging Face 生态入门](0881_LM_Intro_HuggingFace.md)；生产服务建议用
[vLLM](1015_LM_Infer_vLLM.md) 等引擎。

## 最小示例

``` python
import torch
from transformers import AutoTokenizer, AutoModelForCausalLM

name = "Qwen/Qwen2.5-1.5B-Instruct"
tok = AutoTokenizer.from_pretrained(name)
model = AutoModelForCausalLM.from_pretrained(name, torch_dtype=torch.bfloat16, device_map="auto")

messages = [
    {"role": "system", "content": "你是一个乐于助人的助手。"},
    {"role": "user", "content": "什么是 KV Cache？"},
]
prompt = tok.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
inputs = tok(prompt, return_tensors="pt").to(model.device)
with torch.no_grad():
    out = model.generate(**inputs, max_new_tokens=256, do_sample=True, temperature=0.7, top_p=0.9)
print(tok.decode(out[0][inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

要点：

  - `device_map="auto"`：自动把层分配到可用 GPU / CPU（需 `accelerate`）；
  - `torch_dtype=torch.bfloat16`：用 BF16 加载，显存减半；默认会用 FP32，**务必指定**；
  - `apply_chat_template`：按模型的对话模板拼接，**不要手写拼接**，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
  - 切片 `out[0][prompt_len:]` 去掉提示部分，只解码新生成的 token。

## 对话模板

不同模型使用不同的特殊 token，例如：

``` text
<|im_start|>system
你是一个乐于助人的助手。<|im_end|>
<|im_start|>user
什么是 KV Cache？<|im_end|>
<|im_start|>assistant
```

`add_generation_prompt=True` 会在末尾加上 `assistant` 开头，让模型接着生成回答。

## generate 常用参数

| 参数                                          | 含义                                                                 |
| ------------------------------------------- | ------------------------------------------------------------------ |
| `max_new_tokens`                            | 最多生成的 token 数（不含提示）                                                |
| `do_sample`                                 | `False` 贪心 / 束搜索；`True` 采样                                         |
| `temperature` / `top_p` / `top_k`           | 采样随机性，见 [采样策略 Top-k Top-p](0905_LM_Basics_Sampling.md)             |
| `repetition_penalty`                        | 抑制重复                                                               |
| `num_beams`                                 | 束搜索宽度（生成式对话一般不用）                                                   |
| `eos_token_id` / `stop_strings`             | 结束条件                                                               |
| `use_cache`                                 | 是否使用 KV Cache（默认 True），见 [Infer KVCache](0838_LM_Infer_KVCache.md) |
| `streamer`                                  | 流式输出                                                               |
| `return_dict_in_generate` + `output_scores` | 返回每步 logits / 概率，见 [Logprobs 与采样实现](1011_LM_Infer_Logprobs.md)     |

表中两列：参数、含义。

## 流式输出

``` python
from transformers import TextStreamer, TextIteratorStreamer
import threading

streamer = TextStreamer(tok, skip_prompt=True, skip_special_tokens=True)
model.generate(**inputs, max_new_tokens=256, streamer=streamer)                   # 边生成边打印

it = TextIteratorStreamer(tok, skip_prompt=True, skip_special_tokens=True)         # 迭代器版，用于 Web 服务
threading.Thread(target=model.generate, kwargs=dict(**inputs, max_new_tokens=256, streamer=it)).start()
for piece in it: print(piece, end="", flush=True)
```

## 批量推理

``` python
tok.padding_side = "left"                 # 解码器模型必须左填充，否则生成位置错误
if tok.pad_token is None: tok.pad_token = tok.eos_token
prompts = [tok.apply_chat_template([{"role": "user", "content": q}], tokenize=False, add_generation_prompt=True) for q in ["你好", "解释 LoRA", "什么是 RAG"]]
batch = tok(prompts, return_tensors="pt", padding=True).to(model.device)
outs = model.generate(**batch, max_new_tokens=128)
for o in outs: print(tok.decode(o[batch["input_ids"].shape[1]:], skip_special_tokens=True))
```

静态批处理在长度差异大时浪费算力；生产使用连续批处理，见 [Continuous
Batching](1001_LM_Infer_ContinuousBatching.md)。

## 省显存与加速

``` python
# 4-bit / 8-bit 量化（bitsandbytes）
from transformers import BitsAndBytesConfig
cfg = BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4", bnb_4bit_compute_dtype=torch.bfloat16)
model = AutoModelForCausalLM.from_pretrained(name, quantization_config=cfg, device_map="auto")   # 见 [LLM.int8 与 NF4]

# FlashAttention 2 / SDPA
model = AutoModelForCausalLM.from_pretrained(name, torch_dtype=torch.bfloat16, attn_implementation="flash_attention_2")   # 或 "sdpa"

# torch.compile / 静态 KV Cache 加速
model.generation_config.cache_implementation = "static"
model.forward = torch.compile(model.forward, mode="reduce-overhead")
```

也可加载 AWQ / GPTQ 量化模型（`autoawq`、`auto-gptq`），见 [GPTQ 与
AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)。

## pipeline 快捷接口

``` python
from transformers import pipeline
pipe = pipeline("text-generation", model=name, torch_dtype=torch.bfloat16, device_map="auto")
print(pipe([{"role": "user", "content": "你好"}], max_new_tokens=64)[0]["generated_text"][-1]["content"])
```

适合快速试验；需要精细控制时用 `AutoModel` + `generate`。

## 排错

1.  **输出重复 / 乱码**：采样参数不当、对话模板错误、FP16 溢出（改 BF16）；
2.  **OOM**：减少 `max_new_tokens`、批大小，使用量化，见
    [显存占用估算](0913_LM_Basics_MemoryEstimate.md)；
3.  **生成不停止**：没有设置正确的 `eos_token_id`（Instruct 模型的结束标记如 `<|im_end|>`）；
4.  **速度慢**：没用 GPU（`model.device`）、没开 `use_cache`、批次太小，见 [Prefill 与
    Decode](0993_LM_Infer_PrefillDecode.md)；
5.  **`pad_token` 警告**：设置 `pad_token = eos_token`。

## Reference

  - [Transformers - Text
    generation](https://huggingface.co/docs/transformers/llm_tutorial)
  - [Generation
    strategies](https://huggingface.co/docs/transformers/generation_strategies)
  - [Chat
    templates](https://huggingface.co/docs/transformers/chat_templating)
