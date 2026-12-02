-----

| Title     | LM Infer MLCONNX                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:13:25Z`                                 |
| Updated @ | `2026-12-02T11:13:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1020) |

-----

# MLC LLM 与 ONNX Runtime

在 PyTorch / vLLM 之外，还有两类面向**跨平台部署**的 LLM 推理方案：**MLC LLM**（基于 TVM
的编译式、通用部署，覆盖手机、浏览器、各类 GPU）和 **ONNX Runtime（含
GenAI）**（微软，基于 ONNX 标准，多执行提供者）。属于 [LM
RoadMap](0858_LM_RoadMap.md)，选型见
[推理引擎选型](1021_LM_Infer_EngineSelection.md)。

## MLC LLM

**Machine Learning Compilation for LLMs**：用 **Apache TVM**
把模型编译成目标平台的原生库，一次建模、到处部署。

| 特性                 | 说明                                                         |
| ------------------ | ---------------------------------------------------------- |
| **统一引擎 MLCEngine** | OpenAI 兼容 API，支持连续批、投机解码                                   |
| **广泛后端**           | CUDA、ROCm、Metal（苹果）、Vulkan、OpenCL、WebGPU、iOS、Android       |
| **WebLLM**         | 浏览器内用 WebGPU 运行，见 [WebGPU 浏览器推理](1046_LM_Deploy_WebGPU.md) |
| **量化**             | q4f16\_1、q4f32\_1、q0f16 等（分组量化）                            |
| **手机端**            | iOS / Android 应用，见 [端侧与手机部署](1043_LM_Deploy_Mobile.md)     |

表中两列：特性、说明。

### 流程

``` mermaid
flowchart LR
    A["HF 权重"] --> B["mlc_llm convert_weight：量化转换"] --> C["mlc_llm gen_config：生成 mlc-chat-config（模板、上下文）"] --> D["mlc_llm compile：针对目标平台编译模型库"] --> E["运行：CLI / Python / REST / 移动端 / 浏览器"]
```

图中：权重转换、配置生成、按平台编译三步之后即可在多种环境中运行。

``` bash
mlc_llm chat HF://mlc-ai/Llama-3.1-8B-Instruct-q4f16_1-MLC               # 使用预编译模型直接聊天
mlc_llm serve HF://mlc-ai/Llama-3.1-8B-Instruct-q4f16_1-MLC --port 8000   # OpenAI 兼容服务
```

``` python
from mlc_llm import MLCEngine
engine = MLCEngine("HF://mlc-ai/Llama-3.1-8B-Instruct-q4f16_1-MLC")
for r in engine.chat.completions.create(messages=[{"role":"user","content":"你好"}], stream=True):
    for c in r.choices: print(c.delta.content or "", end="")
```

**优点**：真正跨平台（尤其手机与浏览器）、编译优化；**局限**：新模型支持依赖社区适配、调试门槛高、数据中心高并发性能不如 vLLM /
TensorRT-LLM。

## ONNX Runtime 与 ONNX Runtime GenAI

**ONNX**（开放神经网络交换格式）+ **ONNX Runtime（ORT）**：通过\*\*执行提供者（Execution
Provider）\*\*适配 CPU、CUDA、TensorRT、DirectML（Windows GPU /
NPU）、OpenVINO、CoreML、QNN（高通 NPU）、NNAPI（Android）等。

**ONNX Runtime GenAI** 在其上提供生成循环（KV Cache、采样、Beam、流式）：

``` bash
pip install onnxruntime-genai
python -m onnxruntime_genai.models.builder -m microsoft/Phi-3.5-mini-instruct -o phi35-int4 -p int4 -e cpu   # 导出并量化
```

``` python
import onnxruntime_genai as og
model = og.Model("phi35-int4"); tok = og.Tokenizer(model)
params = og.GeneratorParams(model); params.set_search_options(max_length=256, temperature=0.7)
gen = og.Generator(model, params)
gen.append_tokens(tok.encode("介绍一下 ONNX Runtime"))
stream = tok.create_stream()
while not gen.is_done():
    gen.generate_next_token(); print(stream.decode(gen.get_next_tokens()[0]), end="", flush=True)
```

| 特性            | 说明                                                     |
| ------------- | ------------------------------------------------------ |
| **多平台 / 多硬件** | Windows（DirectML）、Linux、macOS、Android、iOS、Web（ORT-Web） |
| **量化**        | INT4（RTN / AWQ / GPTQ）、INT8、FP16                       |
| **生态**        | Phi 系列官方支持；Windows Copilot+ PC 本地模型；Olive 优化工具链        |
| **服务**        | 适合嵌入桌面 / 移动应用；高并发服务能力弱于专用引擎                            |

表中两列：特性、说明。

## 对比

| 维度                     | MLC LLM                | ONNX Runtime GenAI      | llama.cpp     |
| ---------------------- | ---------------------- | ----------------------- | ------------- |
| 技术路线                   | TVM 编译                 | ONNX 图 + 执行提供者          | 手写 C++ kernel |
| 浏览器                    | **强（WebLLM / WebGPU）** | ORT-Web（支持有限）           | WASM 版本       |
| 手机                     | 强（iOS / Android 一体化）   | 强（NNAPI / CoreML / QNN） | 可用            |
| Windows NPU / DirectML | 一般                     | **强**                   | 一般            |
| 模型覆盖                   | 主流模型，需适配               | 主流 + Phi 官方             | **最广，更新最快**   |
| 服务并发                   | 中                      | 弱到中                     | 轻量            |
| 易用性                    | 中                      | 中                       | 高             |

表中四列：维度、MLC LLM、ONNX Runtime GenAI、llama.cpp。见
[llama.cpp](1018_LM_Infer_LlamaCpp.md)。

## 选择建议

  - **要在浏览器里跑** → MLC / WebLLM；
  - **Windows 应用 / Copilot+ PC / 高通 NPU** → ONNX Runtime GenAI（DirectML
    / QNN）；
  - **手机 App** → MLC LLM 或 ORT（视平台生态），也可 llama.cpp；
  - **Intel 平台** → ORT 的 OpenVINO EP 或直接 [OpenVINO
    GenAI](1019_LM_Infer_OpenVINOGenAI.md)；
  - **数据中心** → vLLM / SGLang / TensorRT-LLM，见
    [vLLM](1015_LM_Infer_vLLM.md)。

## 注意

1.  导出 ONNX 时要处理 KV Cache、动态形状、位置编码，GenAI builder 已封装；
2.  量化后务必评测精度，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
3.  跨平台常需**为每个目标分别编译 / 导出**；
4.  关注模型许可证与分发（端侧打包体积）。

## Reference

  - [MLC LLM](https://github.com/mlc-ai/mlc-llm) /
    [文档](https://llm.mlc.ai/docs/)
  - [WebLLM](https://github.com/mlc-ai/web-llm)
  - [ONNX Runtime GenAI](https://github.com/microsoft/onnxruntime-genai)
  - [Olive](https://github.com/microsoft/Olive)
