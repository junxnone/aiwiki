-----

| Title     | LM Intro Ollama                                       |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:25Z`                                |
| Updated @ | `2026-12-02T10:12:25Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/883) |

-----

# 本地运行大模型 Ollama

**Ollama** 是在个人电脑上运行开放权重大模型的最简方式：一条命令拉取并运行，自带 REST API（含 OpenAI
兼容接口），底层使用 llama.cpp，支持 macOS、Linux、Windows，CPU /
NVIDIA / AMD / Apple GPU。属于 [LM RoadMap](0858_LM_RoadMap.md)，模型选择见
[模型与硬件匹配](0866_LM_Intro_HardwareMatch.md)。

## 安装与快速开始

``` bash
curl -fsSL https://ollama.com/install.sh | sh        # Linux；macOS / Windows 下载安装包
ollama --version
ollama run qwen2.5:7b                                 # 首次会自动下载（默认 Q4 量化），之后进入交互对话
ollama pull llama3.1:8b                               # 仅下载
ollama list                                           # 已下载模型
ollama ps                                             # 正在内存中的模型及占用
ollama show qwen2.5:7b                                # 模型信息：参数、量化、上下文、模板
ollama rm qwen2.5:7b                                  # 删除
```

模型标签形如 `名称:规模-量化`，如 `qwen2.5:7b-instruct-q4_K_M`；省略时用默认量化。

## 作为服务使用

Ollama 启动后监听 `127.0.0.1:11434`：

``` bash
curl http://localhost:11434/api/generate -d '{"model":"qwen2.5:7b","prompt":"你好","stream":false}'
curl http://localhost:11434/api/chat -d '{"model":"qwen2.5:7b","messages":[{"role":"user","content":"介绍一下 RAG"}]}'
# OpenAI 兼容接口：现有 SDK 只需改 base_url
curl http://localhost:11434/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"model":"qwen2.5:7b","messages":[{"role":"user","content":"Hi"}]}'
```

``` python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")      # api_key 随意
r = client.chat.completions.create(model="qwen2.5:7b", messages=[{"role": "user", "content": "你好"}])
print(r.choices[0].message.content)
```

对外提供服务：`OLLAMA_HOST=0.0.0.0:11434 ollama
serve`（注意安全，默认**无认证**，应放在内网或加反向代理鉴权）。

## Modelfile：自定义模型

``` text
# Modelfile
FROM qwen2.5:7b
SYSTEM """你是一名简洁的技术助手，回答不超过 3 句话。"""
PARAMETER temperature 0.3
PARAMETER num_ctx 8192
PARAMETER stop "<|im_end|>"
```

``` bash
ollama create tech-helper -f Modelfile
ollama run tech-helper
# 导入自己的 GGUF
#   FROM ./my-model.Q4_K_M.gguf
```

也可用 `ADAPTER` 加载 LoRA，`TEMPLATE` 指定对话模板。

## 重要参数与环境变量

| 参数 / 变量                                        | 作用                                                                         |
| ---------------------------------------------- | -------------------------------------------------------------------------- |
| `num_ctx`                                      | 上下文长度（默认较小，如 2048–4096，需要长文档时调大，显存随之增加）                                    |
| `num_gpu`                                      | 卸载到 GPU 的层数；显存不够时部分层在 CPU                                                  |
| `temperature` `top_p` `top_k` `repeat_penalty` | 采样参数，见 [采样策略 Top-k Top-p](0905_LM_Basics_Sampling.md)                      |
| `OLLAMA_MODELS`                                | 模型存放目录                                                                     |
| `OLLAMA_KEEP_ALIVE`                            | 模型在内存中保留时长（默认 5 分钟）                                                        |
| `OLLAMA_NUM_PARALLEL`                          | 并发请求数                                                                      |
| `OLLAMA_MAX_LOADED_MODELS`                     | 同时加载的模型数                                                                   |
| `OLLAMA_FLASH_ATTENTION=1`                     | 开启 FlashAttention                                                          |
| `OLLAMA_KV_CACHE_TYPE=q8_0`                    | KV Cache 量化，省显存，见 [KV Cache 压缩](1017_MO_Quantization_LLM_KVCompression.md) |

表中两列：参数 / 变量、作用。

## 常见生态

  - **WebUI**：Open WebUI、LobeChat、AnythingLLM、Chatbox 等图形界面，连接 Ollama；
  - **开发框架**：LangChain、LlamaIndex、Dify 都有 Ollama 集成，见 [LangChain 与
    LlamaIndex](1088_LM_App_LangChain.md)；
  - **Embedding**：`ollama pull nomic-embed-text` / `bge-m3`，用于 RAG，见
    [Embedding 模型选型](1067_LM_RAG_EmbeddingModels.md)；
  - **多模态**：`llava`、`qwen2.5vl`、`llama3.2-vision`；
  - **工具调用**：新版支持 `tools` 参数。

## 限制与对比

| 维度 | Ollama       | vLLM / SGLang           |
| -- | ------------ | ----------------------- |
| 目标 | 单机易用、个人 / 开发 | 高并发生产服务                 |
| 吞吐 | 一般（并发有限）     | 高（连续批处理、PagedAttention） |
| 量化 | GGUF 为主      | AWQ / GPTQ / FP8 等      |
| 部署 | 一键           | 需 GPU 与配置               |
| 适合 | 本地体验、原型、小团队  | 线上服务                    |

表中三列：维度、Ollama、vLLM / SGLang。生产高并发改用 [vLLM](1004_LM_Infer_vLLM.md)。

## 常见问题

1.  **速度慢**：模型没完全放进显存，部分层在 CPU；选更小模型 / 更低量化，查看 `ollama ps` 的 PROCESSOR
    列；
2.  **显存不足 / 加载失败**：降低 `num_ctx`、换小模型；
3.  **回答被截断或忘了前文**：`num_ctx` 太小；
4.  **中文乱码或模板错误**：自导入 GGUF 时指定正确的 `TEMPLATE`；
5.  **下载慢**：设置镜像或手动下载 GGUF 后用 Modelfile 导入，见
    [模型下载与缓存管理](0882_LM_Intro_ModelDownload.md)。

## Reference

  - [Ollama](https://ollama.com/) /
    [GitHub](https://github.com/ollama/ollama)
  - [Ollama API](https://github.com/ollama/ollama/blob/main/docs/api.md)
  - [Modelfile
    参考](https://github.com/ollama/ollama/blob/main/docs/modelfile.md)
