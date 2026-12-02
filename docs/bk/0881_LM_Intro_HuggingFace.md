-----

| Title     | LM Intro HuggingFace                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:18Z`                                |
| Updated @ | `2026-12-02T10:12:18Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/881) |

-----

# Hugging Face 生态入门

**Hugging Face（HF）** 是大模型领域事实上的"GitHub"：提供模型仓库（Hub）、数据集、Spaces
演示、以及一整套开源库。几乎所有开放模型都发布在这里。属于 [LM
RoadMap](0858_LM_RoadMap.md)，下载细节见
[模型下载与缓存管理](0882_LM_Intro_ModelDownload.md)。

## 核心组成

| 组件                                 | 作用                                                                    |
| ---------------------------------- | --------------------------------------------------------------------- |
| **Hub**                            | 托管模型、数据集、Spaces 的 Git 仓库，含模型卡、版本、许可证                                  |
| **transformers**                   | 统一的模型 / Tokenizer / 推理 API，支持数千种模型                                    |
| **datasets**                       | 数据集加载、流式读取、处理                                                         |
| **tokenizers**                     | 高性能 Tokenizer（Rust 实现），见 [BPE 与 SentencePiece](0910_LM_Basics_BPE.md) |
| **accelerate**                     | 多 GPU / 混合精度 / 分布式训练抽象                                                |
| **peft**                           | 参数高效微调（LoRA、Prefix Tuning 等），见 [LoRA](0406_LM_FT_LoRA.md)             |
| **trl**                            | RLHF / DPO / SFT 训练器，见 [TRL 与 Axolotl](0978_LM_FT_TRL.md)             |
| **diffusers**                      | 扩散模型管线，见 [Diffusion Model](0512_x_DM.md)                              |
| **text-generation-inference（TGI）** | 生产推理服务                                                                |
| **evaluate / lighteval**           | 评测工具                                                                  |
| **huggingface\_hub**               | Python 客户端：下载、上传、搜索                                                   |
| **Spaces**                         | 用 Gradio / Streamlit / Docker 部署演示应用                                  |

表中两列：组件、作用。

## 模型仓库结构

一个典型的模型仓库：

``` text
Qwen2.5-7B-Instruct/
├── config.json              # 架构配置（层数、隐藏维度、注意力头数等）
├── generation_config.json   # 默认生成参数
├── tokenizer.json / tokenizer_config.json   # 分词器与对话模板（chat_template）
├── model-0000x-of-0000y.safetensors         # 权重分片
├── model.safetensors.index.json             # 分片索引
├── LICENSE / README.md      # 许可证与模型卡
```

权重格式用 **safetensors**（安全、零拷贝加载，取代存在反序列化风险的 `pickle` / `.bin`），见 [模型文件格式
safetensors GGUF](1036_LM_Deploy_FileFormats.md)。

## 常用代码

``` python
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch

name = "Qwen/Qwen2.5-0.5B-Instruct"
tok = AutoTokenizer.from_pretrained(name)
model = AutoModelForCausalLM.from_pretrained(name, torch_dtype=torch.bfloat16, device_map="auto")   # device_map 自动分配多 GPU / CPU

msgs = [{"role": "user", "content": "用一句话解释什么是 Transformer"}]
text = tok.apply_chat_template(msgs, tokenize=False, add_generation_prompt=True)       # 使用模型自带的对话模板
inputs = tok(text, return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=128, do_sample=True, temperature=0.7, top_p=0.9)
print(tok.decode(out[0][inputs.input_ids.shape[1]:], skip_special_tokens=True))
```

更完整的使用见 [Transformers 推理入门](0884_LM_Intro_TransformersInfer.md)。

``` python
from datasets import load_dataset
ds = load_dataset("json", data_files="train.jsonl", split="train")      # 加载本地数据
ds = load_dataset("HuggingFaceFW/fineweb-edu", split="train", streaming=True)   # 流式读取超大数据集，不下载全量
```

``` bash
pip install -U huggingface_hub
huggingface-cli login                                # 登录（访问 gated 模型 / 私有仓库需要 token）
huggingface-cli download Qwen/Qwen2.5-7B-Instruct --local-dir ./qwen7b
huggingface-cli scan-cache                           # 查看缓存占用
```

## 实用技巧

  - **搜索**：按任务（`text-generation`）、库（`transformers`）、许可证、参数规模、语言过滤；看
    **Likes / 下载量 / 更新时间**；
  - **Open LLM Leaderboard / Arena** 帮助筛选，但要结合自有评测，见
    [如何选择模型](0864_LM_Intro_ModelSelection.md)；
  - **量化版本**：搜索 `AWQ`、`GPTQ`、`GGUF`（如 `bartowski`、`TheBloke` 等维护者），见
    [GGUF 与 llama.cpp](1013_MO_Quantization_LLM_GGUF.md)；
  - **国内访问**：使用镜像（如 `HF_ENDPOINT=https://hf-mirror.com`）或 ModelScope；
  - **Revision 固定**：生产中指定 `revision`（commit hash）保证可复现；
  - **`trust_remote_code=True`** 会执行仓库里的自定义代码，**只对可信来源开启**；
  - 把自己微调的模型 / LoRA 适配器推送到 Hub 管理版本。

## 与周边工具的关系

  - 本地运行：Ollama、llama.cpp 使用 GGUF，可从 HF 下载，见 [本地运行大模型
    Ollama](0883_LM_Intro_Ollama.md)；
  - 高吞吐服务：vLLM / SGLang 直接加载 HF 格式权重，见 [vLLM](1004_LM_Infer_vLLM.md)；
  - 训练：Axolotl、LLaMA-Factory 构建在 transformers + peft 之上，见 [LLaMA-Factory
    与 Unsloth](0977_LM_FT_LLaMAFactory.md)。

## Reference

  - [Hugging Face Documentation](https://huggingface.co/docs)
  - [Transformers 文档](https://huggingface.co/docs/transformers)
  - [Hugging Face LLM Course](https://huggingface.co/learn/llm-course)
