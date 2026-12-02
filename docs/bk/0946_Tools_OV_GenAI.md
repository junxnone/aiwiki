-----

| Title     | Tools OV GenAI                                        |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:54Z`                                |
| Updated @ | `2026-12-02T10:47:16Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/946) |

-----

# OpenVINO GenAI

OpenVINO GenAI 是建在 OpenVINO Runtime 之上的生成式 AI
库：你给它一个模型目录和输入，它负责分词（tokenization）、生成循环（含
KV cache 管理、采样、投机解码等）、解码，一两行代码就能在 CPU、GPU、NPU 上跑 LLM、VLM、文生图、语音识别等。它对 PC
和笔记本很友好，不依赖外部库（分词用 `openvino-tokenizers`），提供 Python、C++、Node.js 三种
API。需要通过网络服务提供这些模型时见 [OpenVINO Model
Server](0945_Tools_OV_OVMS.md)，OVMS 的生成式功能就是用 GenAI 库实现的。

## 它在整个流程里的位置

``` mermaid
flowchart LR
    A[HuggingFace 模型] -->|optimum-cli 或 genai-cli 导出 并压缩| B[OpenVINO 模型目录]
    B --> C[GenAI Pipeline]
    C --> D[OpenVINO Runtime]
    D --> E[CPU GPU NPU]
    C --> F[分词 采样 KV cache 投机解码]
```

图中：

  - 左起：HuggingFace 上的模型先**导出成 OpenVINO 格式**并做权重压缩（通常是 INT4 或
    INT8），得到一个目录，里面有 IR、分词器文件和生成配置。
  - 中间是 GenAI 的各种 Pipeline，负责生成循环和各种优化；底层交给 OpenVINO Runtime 去设备上跑。
  - 关键结论：应用代码只写「模型目录 + 设备名」，换设备不用改别的代码。

## 安装和上手

``` bash
pip install openvino-genai          # Python（需要 Python 3.11 及以上）
npm install openvino-genai-node     # Node.js
```

``` bash
# 1. 导出模型：用 optimum-cli，或预览中的 genai-cli，两者的选项相同
optimum-cli export openvino --model TinyLlama/TinyLlama-1.1B-Chat-v1.0 --weight-format int4 --trust-remote-code TinyLlama_1_1b_v1_ov

pip install openvino-genai[export]
genai-cli export -m TinyLlama/TinyLlama-1.1B-Chat-v1.0 --weight-format int4 TinyLlama_1_1b_v1_ov
```

``` python
# 2. 推理
import openvino_genai as ov_genai

pipe = ov_genai.LLMPipeline("TinyLlama_1_1b_v1_ov", "CPU")     # 换成 "GPU" 或 "NPU" 即可
print(pipe.generate("What is OpenVINO?", max_new_tokens=100))
```

其中：

  - `--weight-format int4`：权重压缩成 INT4，体积和内存带宽都大幅下降，原理见 [NNCF
    权重压缩](0560_Tools_OV_NNCF_WC.md)；也可用 `int8`、`fp16`。
  - `LLMPipeline(模型目录, 设备)`：加载模型；第二个参数可以是 `CPU`、`GPU`、`NPU`。
  - 官方还提供现成的、已经转换好的模型：HuggingFace 上的 `OpenVINO/...` 系列（如
    `OpenVINO/Qwen3-4B-int4-ov`），可以省掉导出这一步。
  - 也可以不用 GenAI，直接把 HuggingFace 模型通过 Optimum Intel 以
    `OVModelForCausalLM` 形式使用，更偏研究和 Transformers 生态，生产部署多用 GenAI 或 OVMS。

## 支持的场景

| 场景           | Pipeline                                                        | 典型模型                                        |
| ------------ | --------------------------------------------------------------- | ------------------------------------------- |
| 文本生成（LLM）    | `LLMPipeline`                                                   | Llama、Phi、Qwen、Gemma 等                      |
| 视觉语言（VLM）    | `VLMPipeline`                                                   | LLaVA、MiniCPM-V、Qwen-VL 等；可输入图片、视频，部分模型支持音频 |
| 文生图、图生图、局部重绘 | `Text2ImagePipeline`、`Image2ImagePipeline`、`InpaintingPipeline` | Stable Diffusion、Flux                       |
| 文生视频         | Diffusers 系列                                                    | LTX                                         |
| 语音识别         | `WhisperPipeline`                                               | Whisper、Qwen3-ASR；支持词级时间戳                   |
| 语音合成         | `Text2SpeechPipeline`                                           | SpeechT5、Kokoro 等                           |
| 文本嵌入、重排      | `TextEmbeddingPipeline`、`TextRerankPipeline`                    | RAG 检索用的嵌入和重排模型                             |

表中：同一套 Pipeline 模式：构造时给「模型目录、设备、可选配置」，之后调用 `generate()`。LoRA
适配器在文本、图像、视频生成中都可以加载多个、按次选择、按系数混合。

## 常用代码

### 文本生成与对话

``` python
import openvino_genai

pipe = openvino_genai.LLMPipeline("model_dir", "GPU")
config = openvino_genai.GenerationConfig()
config.max_new_tokens = 100
config.temperature = 0.7
config.do_sample = True

def streamer(subword):
    print(subword, end="", flush=True)
    return openvino_genai.StreamingStatus.RUNNING     # 想中止生成时返回 STOP

chat_history = openvino_genai.ChatHistory()
chat_history.append({"role": "user", "content": "OpenVINO 是什么？"})
result = pipe.generate(chat_history, config, streamer)
chat_history.append({"role": "assistant", "content": result.texts[0]})
```

其中：

  - `GenerationConfig`：生成参数，常用 `max_new_tokens`（最多生成多少
    token）、`do_sample`、`temperature`、`top_p`、`top_k`、`num_beams`（束搜索）等。
  - `streamer`：每产生一段文本就回调一次，实现「边生成边显示」；返回值控制是否继续。
  - 对话：直接把 `ChatHistory` 对象传给 `generate()`，由应用自己维护历史。旧的 `start_chat()` /
    `finish_chat()` 已被标记为弃用，将在未来的大版本移除。
  - 2026.0 起，旧的预置生成配置、`StreamerBase.put` 方法、回调的 `bool` 返回值等已被移除，用
    `StreamingStatus`。

### 投机解码（Speculative Decoding）

``` python
draft = openvino_genai.draft_model("draft_model_dir", "CPU")
pipe = openvino_genai.LLMPipeline("main_model_dir", "GPU", draft_model=draft)
config = openvino_genai.GenerationConfig()
config.max_new_tokens = 100
config.num_assistant_tokens = 4     # 草稿模型每轮提出 4 个候选 token
print(pipe.generate(["你好"], config).texts[0])
```

其中：

  - 小的**草稿模型**先快速猜出若干个 token，大的**主模型**一次性验证；猜对的 token
    一次通过，不改变最终输出的分布，因此是「无损加速」。
  - `num_assistant_tokens`：每轮提出的候选数；也可以改用
    `assistant_confidence_threshold`，候选概率高于阈值时才继续提出（只有 continuous
    batching 后端支持）。
  - 主模型和草稿模型可以放在不同设备上；NPU 上推荐两个都用 NPU。结果里的 `extended_perf_metrics`
    能查看接受率、被拒绝的 token 数等。
  - 近两年新增的同类方法：EAGLE-3（树形草稿）、多 token 预测（MTP，用于 Gemma 4、Qwen3.5
    等）、DFlash、提示词查找解码（Prompt Lookup）；2026.5 起 MTP 和 DFlash
    支持前缀缓存。

### 视觉语言模型

``` python
import numpy as np
import openvino as ov
import openvino_genai
from PIL import Image

pipe = openvino_genai.VLMPipeline("vlm_model_dir", "GPU")
image = ov.Tensor(np.array(Image.open("cat.jpg").convert("RGB")))
print(pipe.generate("描述这张图片", images=[image], max_new_tokens=100))
```

### 文生图

``` python
import openvino_genai
from PIL import Image

pipe = openvino_genai.Text2ImagePipeline("sd_model_dir", "GPU")
tensor = pipe.generate("a cat in a spacesuit", width=512, height=512, num_inference_steps=20)
Image.fromarray(tensor.data[0]).save("image.png")
```

## 优化方法

| 方法                  | 作用                       | 备注                                                                     |
| ------------------- | ------------------------ | ---------------------------------------------------------------------- |
| 权重压缩                | 减小模型体积和内存带宽，INT4 / INT8  | 导出时指定，见 [NNCF](0451_Tools_OV_NNCF.md)                                  |
| Continuous batching | 把多个请求的生成过程动态拼成一批，提高吞吐    | OVMS 靠它同时服务多个请求；前缀缓存复用重复前缀的 KV cache                                   |
| 投机解码                | 用草稿模型加速                  | 见上                                                                     |
| KV cache 淘汰         | 剪掉影响小的 token，缩小 KV cache | 长上下文用                                                                  |
| 稀疏注意力               | 只关注注意力矩阵里重要的区域，加速预填充     | 支持 Tri-shape 和 XAttention                                              |
| 动态 LoRA             | 运行时切换适配器，不用重新加载基础模型      | 文本、图像、视频、VLM 都可以                                                       |
| 模型缓存                | 缩短第二次加载时间                | 见 [模型缓存](0943_Tools_OV_ModelCache.md)，GenAI 的 GPU 场景下 blob 缓存可明显缩短加载时间 |
| 加密模型                | 模型权重不以明文放在磁盘             | 官方有 `encrypted_model_causal_lm.py` 示例                                  |

表中：权重压缩和模型缓存对所有场景都有用；投机解码、continuous batching 和前缀缓存主要面向 LLM。

## 设备选择提示

  - **CPU**：兼容性最好，可作为基线；2026.0 起要求至少支持 AVX2。
  - **GPU**：集成和独立显卡；吞吐量通常最好。GPU 驱动要装好，见
    [安装与环境配置](0933_Tools_OV_Install.md)。
  - **NPU**：功耗低；新模型按版本逐步扩展，支持范围以发行说明为准。NPU 上有一些约束，比如动态形状只有有限的预览支持，见 [OPs
    NPU Impl](0575_Tools_OV_OPs_NPUImpl.md)。
  - 模型第一次编译较慢，用缓存或提前导出 blob 能显著改善启动时间，见
    [Blob](0183_Tools_OV_CompileTool.md)。
  - 性能测量：官方自带 `benchmark_genai.py`；通用基准的注意事项见
    [基准与对比方法](0938_Tools_OV_Benchmark.md)，生成式场景关注 TTFT（首
    token 时间）和 TPOT（每个 token 的时间）。

## 版本变化提示

  - 2026.5：新增 GGUF 前端（预览），可以读取只有 GGUF 格式的模型；`genai-cli`
    作为原生导出工具（预览）；Gemma 4 支持音频输入；MTP / DFlash /
    DSpark 支持前缀缓存。
  - 2026.0 起：`openvino.runtime` 旧命名空间被移除；Whisper 的 stateless decoder
    被移除，要用 stateful 模型；`StaticWhisperPipeline`（NPU 上
    `STATIC_PIPELINE=True`）已弃用，用默认的 stateful 管线。
  - 从 2026.5 起不再提供 Python 3.10 的安装包。

## Reference

  - [OpenVINO
    GenAI（GitHub）](https://github.com/openvinotoolkit/openvino.genai)
  - [OpenVINO GenAI
    文档](https://openvinotoolkit.github.io/openvino.genai/)
  - [Install OpenVINO
    GenAI](https://docs.openvino.ai/2026/get-started/install-openvino/install-openvino-genai.html)
  - [OpenVINO Generative AI
    workflow](https://docs.openvino.ai/2026/openvino-workflow-generative.html)
  - [OpenVINO 2026.5 Release
    Notes](https://github.com/openvinotoolkit/openvino/releases/tag/2026.5.0)
  - [OpenVINO Notebooks（含 GenAI
    示例）](https://openvinotoolkit.github.io/openvino_notebooks/?libraries=OpenVINO+GenAI)
