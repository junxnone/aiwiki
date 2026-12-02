-----

| Title     | LM Infer SGLang                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:13:12Z`                                 |
| Updated @ | `2026-12-02T11:13:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1016) |

-----

# SGLang

**SGLang** 是 LMSYS 开发的高性能 LLM 推理引擎与**结构化生成语言**。运行时以 **RadixAttention**
自动复用前缀、**零开销 CPU 调度器**、高效的约束解码著称；在 DeepSeek 等 MoE 与大规模并行部署上表现突出。属于
[LM RoadMap](0858_LM_RoadMap.md)，机制见
[RadixAttention](1005_LM_Infer_RadixAttention.md)。

## 两层设计

| 层              | 内容                                                              |
| -------------- | --------------------------------------------------------------- |
| **前端语言（DSL）**  | 在 Python 里用 `gen`、`select`、`fork`、`join` 描述多步、分支、并行的 LLM 程序     |
| **后端运行时（SRT）** | RadixAttention、连续批、Chunked Prefill、PD 分离、约束解码（XGrammar）、多种并行与量化 |

前端把复杂的多轮 / 分支调用交给运行时一次优化，运行时通过共享前缀大幅减少重复计算。

## 前端示例

``` python
import sglang as sgl

@sgl.function
def qa(s, question):
    s += sgl.system("你是一个严谨的助手。")
    s += sgl.user(question)
    s += sgl.assistant(sgl.gen("answer", max_tokens=128))

@sgl.function
def tree_of_thought(s, q):                                   # 分支并行，共享前缀
    s += sgl.user(q)
    forks = s.fork(3)
    for f in forks:
        f += sgl.assistant(sgl.gen("thought", max_tokens=64, temperature=0.8))
    s += sgl.assistant("综合：" + sgl.gen("final", max_tokens=64))

sgl.set_default_backend(sgl.RuntimeEndpoint("http://localhost:30000"))
print(qa.run(question="什么是 RadixAttention？")["answer"])
```

多数用户直接使用 **OpenAI 兼容接口**，不必使用 DSL。

## 启动服务

``` bash
pip install "sglang[all]"
python -m sglang.launch_server --model-path Qwen/Qwen2.5-7B-Instruct --host 0.0.0.0 --port 30000 \
     --tp 1 --mem-fraction-static 0.88 --chunked-prefill-size 4096
curl http://localhost:30000/v1/chat/completions -H 'Content-Type: application/json' \
     -d '{"model":"default","messages":[{"role":"user","content":"你好"}]}'
```

## 特色能力

1.  **RadixAttention**：基于基数树的前缀 KV 复用，多轮 / Agent / Few-shot 场景命中率高，见
    [Prefix Cache](1002_LM_Infer_PrefixCache.md)；
2.  **零开销批调度器**：CPU 调度与 GPU 计算重叠，减少 GPU 空转；
3.  **约束解码**：基于 XGrammar 的 JSON / 正则 / EBNF，提供 **jump-forward**
    加速（一次推进多个确定 token），见 [约束解码
    Grammar](1010_LM_Infer_GrammarDecoding.md)；
4.  **PD 分离与大规模 EP**：支持 Prefill / Decode 分离、专家并行与 DeepEP，用于部署
    DeepSeek-V3 / R1 等超大 MoE，见 [Prefill Decode
    分离](1003_LM_Infer_Disaggregation.md)；
5.  **量化与精度**：FP8、INT4（AWQ / GPTQ）、KV FP8；
6.  **多 LoRA**、**多模态**（Qwen-VL、LLaVA 等）、Embedding / Reward 模型；
7.  **缓存感知路由（SGLang Router）**：多实例按前缀命中分流；
8.  **RL 友好**：与 veRL 等框架集成，支持权重热更新用于 rollout，见 [GRPO 与
    RLVR](0977_LM_FT_GRPO.md)。

## 与 vLLM 的比较

| 维度                | SGLang                          | vLLM                               |
| ----------------- | ------------------------------- | ---------------------------------- |
| 前缀复用              | RadixAttention（树，缓存感知调度）        | 块哈希前缀缓存                            |
| 结构化输出             | 一等公民，jump-forward               | 支持（XGrammar / Outlines / guidance） |
| 大规模 MoE（DeepSeek） | 优化突出（EP、DeepEP、PD 分离）           | 也在快速跟进                             |
| API / 生态          | OpenAI 兼容，生态略小                  | 生态最广，集成最多                          |
| 前端语言              | 有（DSL）                          | 无                                  |
| 易用性               | 良好                              | 非常成熟                               |
| 适合                | 前缀重复多、Agent / 结构化、DeepSeek 类大模型 | 通用高并发服务                            |

表中三列：维度、SGLang、vLLM。性能优劣随版本、模型与负载变化很大，**务必用自己的工作负载实测**，见
[推理引擎选型](1021_LM_Infer_EngineSelection.md)。

## 调优要点

  - `--mem-fraction-static`：权重 + KV 池占比，其余留给激活；
  - `--chunked-prefill-size`：Prefill 块大小，见 [Chunked
    Prefill](1004_LM_Infer_ChunkedPrefill.md)；
  - `--schedule-policy`：`lpm`（最长前缀匹配优先，最大化缓存命中）/ `fcfs`；
  - `--tp` / `--dp` / `--ep`：并行配置；
  - 开启 `--enable-torch-compile`、CUDA Graph 批大小列表（`--cuda-graph-max-bs`）；
  - 监控 `/metrics`：缓存命中率、队列、吞吐，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

## 适用场景

  - **Agent / 多轮 / RAG / 多路径采样**：公共前缀多；
  - **结构化抽取 / 函数调用**；
  - **DeepSeek-V3 / R1 / Kimi 等 MoE 大模型的多机部署**；
  - **RL rollout 引擎**。

## Reference

  - [SGLang 论文](https://arxiv.org/abs/2312.07104)
  - [SGLang GitHub](https://github.com/sgl-project/sglang)
  - [SGLang 文档](https://docs.sglang.ai/)
  - [Deploying DeepSeek with PD Disaggregation and Large-scale
    EP](https://lmsys.org/blog/2025-05-05-large-scale-ep/)
