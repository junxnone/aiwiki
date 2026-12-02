-----

| Title     | LM Infer EngineSelection                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:13:29Z`                                 |
| Updated @ | `2026-12-02T11:13:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1021) |

-----

# 推理引擎选型

引擎众多：vLLM、SGLang、TensorRT-LLM、llama.cpp、OpenVINO GenAI、TGI、MLC、ONNX
Runtime、LMDeploy……选哪个取决于**硬件、规模、模型、功能、团队能力**。本文给出决策框架。属于 [LM
RoadMap](0858_LM_RoadMap.md)。

## 候选概览

| 引擎                                               | 主战场                    | 一句话特点                       |
| ------------------------------------------------ | ---------------------- | --------------------------- |
| [vLLM](1015_LM_Infer_vLLM.md)                    | 数据中心 GPU 通用服务          | 生态最广、模型支持最快、PagedAttention  |
| [SGLang](1016_LM_Infer_SGLang.md)                | 前缀复用多 / 结构化 / 大 MoE    | RadixAttention、DeepSeek 部署强 |
| [TensorRT-LLM](1017_LM_Infer_TensorRTLLM.md)     | NVIDIA 极致性能            | 编译优化、FP8 / FP4              |
| [llama.cpp](1018_LM_Infer_LlamaCpp.md)           | 本地 / CPU / 苹果 / 边缘     | GGUF、轻量                     |
| [OpenVINO GenAI](1019_LM_Infer_OpenVINOGenAI.md) | Intel CPU / GPU / NPU  | 轻量、INT4 压缩                  |
| [MLC / ONNX Runtime](1020_LM_Infer_MLCONNX.md)   | 浏览器 / 手机 / Windows NPU | 跨平台编译与执行提供者                 |
| **TGI**（HF Text Generation Inference）            | HF 生态服务                | 简单稳定，近年进入维护模式               |
| **LMDeploy**（上海 AI Lab）                          | 国内常用                   | TurboMind 引擎、KV 量化、W4A16    |
| **Triton + TRT-LLM / NIM**                       | NVIDIA 企业部署            | 模型服务器 + 治理能力                |
| **Ollama / LM Studio**                           | 个人本地                   | 一键使用，底层多为 llama.cpp         |

表中三列：引擎、主战场、一句话特点。

## 决策流程

``` mermaid
flowchart TD
    A["部署目标"] --> B{"硬件？"}
    B -- "NVIDIA 数据中心 GPU" --> C{"规模与目标"}
    C -- "通用在线服务，快速迭代" --> V["vLLM"]
    C -- "前缀复用多 / Agent / 结构化 / DeepSeek 类 MoE" --> S["SGLang"]
    C -- "极致性价比，模型稳定，有团队维护" --> T["TensorRT-LLM（NIM / Dynamo）"]
    B -- "Intel CPU / 集显 / NPU" --> O["OpenVINO GenAI（OVMS 服务）"]
    B -- "苹果芯片 / 消费级 / CPU-only / 边缘" --> L["llama.cpp / Ollama / MLX"]
    B -- "浏览器 / 手机 / Windows NPU" --> M["MLC·WebLLM / ONNX Runtime GenAI"]
    B -- "AMD GPU" --> R["vLLM / SGLang（ROCm）"]
```

图中：先按硬件分流，数据中心 NVIDIA 再按规模与负载特征细分。

## 选型维度打分

| 维度          | 关注点                                                                                      |
| ----------- | ---------------------------------------------------------------------------------------- |
| **硬件兼容**    | 是否支持你的 GPU / CPU / NPU / 国产卡                                                             |
| **模型支持**    | 新模型首日支持速度、架构覆盖（MoE、多模态、MLA）                                                              |
| **性能**      | 在**你的负载**（长度分布、并发）下的吞吐、P99 TTFT / TPOT，见 [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md) |
| **功能**      | 量化格式、LoRA、结构化输出、工具调用、投机解码、多模态、前缀缓存、P/D 分离                                                |
| **易用与运维**   | 部署复杂度、监控、升级、文档、社区活跃度                                                                     |
| **API 兼容**  | OpenAI 兼容、gRPC，见 [API 兼容 OpenAI 接口](1060_LM_Deploy_OpenAIAPI.md)                         |
| **可扩展性**    | 多机多卡、弹性伸缩，见 [弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)                                     |
| **许可证与稳定性** | 开源协议、版本节奏、破坏性变更                                                                          |
| **成本**      | 同样 SLO 下需要的 GPU 数，见 [推理成本估算](1014_LM_Infer_CostEstimate.md)                              |

表中两列：维度、关注点。

## 典型场景推荐

| 场景                          | 推荐方案                                                                          |
| --------------------------- | ----------------------------------------------------------------------------- |
| 公司内部 RAG / 助手，几十到几百并发       | vLLM + 量化（AWQ / FP8）                                                          |
| Agent 平台，工具调用多轮             | SGLang 或 vLLM + Prefix Cache                                                  |
| 大规模对外服务，成本敏感                | TensorRT-LLM / vLLM + FP8 + PD 分离                                             |
| 部署 DeepSeek-V3 / R1 等超大 MoE | SGLang、vLLM（EP）、TensorRT-LLM                                                  |
| 笔记本 / 开发机本地模型               | Ollama / llama.cpp / LM Studio                                                |
| Intel AI PC 常驻助手            | OpenVINO GenAI（NPU / GPU）                                                     |
| 手机端、车机                      | MLC / llama.cpp / ONNX Runtime / 厂商 SDK，见 [端侧与手机部署](1043_LM_Deploy_Mobile.md) |
| 浏览器内演示                      | WebLLM，见 [WebGPU 浏览器推理](1046_LM_Deploy_WebGPU.md)                             |
| RL 训练的 rollout              | vLLM / SGLang（与 veRL / TRL 集成）                                                |

表中两列：场景、推荐方案。

## 评估方法（务必实测）

1.  **准备真实负载**：从线上日志采样输入 / 输出长度分布与到达模式；
2.  **统一设置**：相同模型、精度、硬件、并发，记录引擎版本与参数；
3.  **扫并发**，画吞吐–延迟曲线，对比 **goodput（满足 SLO 的吞吐）**；
4.  **功能验证**：量化精度（PPL / 下游任务）、结构化输出、工具调用、长上下文；
5.  **稳定性**：长时间压测、显存碎片、错误率；
6.  **运维评估**：监控指标、日志、升级与回滚，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
7.  再综合成本，见 [GPU 选型与成本](1042_LM_Deploy_GPUSelection.md)。

## 避免的误区

  - 只看**别人发布的 benchmark**：负载、硬件、版本不同，结论常常相反；
  - 只比峰值吞吐而不比 P99 延迟；
  - 忽视**模型支持速度**：新模型发布后能否尽快上线；
  - 忽视**运维成本**：极致性能的引擎编译 / 升级成本更高；
  - 把单一引擎绑死：保持 **OpenAI 兼容接口**与网关抽象，便于以后切换，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)。

## 一个务实的路线

1.  **起步**：vLLM（或 SGLang）+ 开源模型 + AWQ / FP8，快速跑通与上线；
2.  **优化**：开启 Prefix Cache、Chunked Prefill、投机解码；监控并发与 SLO；
3.  **规模化**：评估 PD 分离、TensorRT-LLM、多机并行；
4.  **端侧 / 边缘**：另走 llama.cpp / OpenVINO / MLC；
5.  持续关注引擎演进，定期复测。

## Reference

  - [vLLM](https://docs.vllm.ai/) / [SGLang](https://docs.sglang.ai/) /
    [TensorRT-LLM](https://nvidia.github.io/TensorRT-LLM/)
  - [llama.cpp](https://github.com/ggerganov/llama.cpp) / [OpenVINO
    GenAI](https://github.com/openvinotoolkit/openvino.genai)
  - [LMDeploy](https://github.com/InternLM/lmdeploy) /
    [TGI](https://github.com/huggingface/text-generation-inference)
  - [A Survey on Efficient Inference for Large Language
    Models](https://arxiv.org/abs/2404.14294)
