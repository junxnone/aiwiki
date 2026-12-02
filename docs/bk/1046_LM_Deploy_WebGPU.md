-----

| Title     | LM Deploy WebGPU                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:29Z`                                 |
| Updated @ | `2026-12-02T11:30:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1046) |

-----

# WebGPU 浏览器推理

**WebGPU** 是新一代浏览器 GPU API，让网页 JavaScript 能调用本地 GPU 做通用计算。借助它，LLM
可以**完全在浏览器内运行**：数据不出本机、无服务器成本、零安装。属于 [LM
RoadMap](0858_LM_RoadMap.md)，相关见 [端侧与手机部署](1043_LM_Deploy_Mobile.md)。

## 为什么是 WebGPU

| 维度        | WebGL（旧）  | **WebGPU**            | WASM（CPU）      |
| --------- | --------- | --------------------- | -------------- |
| 通用计算      | 靠"画图"hack | **原生 Compute Shader** | CPU 多线程 + SIMD |
| 性能        | 一般        | 接近原生 GPU 的 70%–80%    | 较慢（但兼容性最好）     |
| 共享内存、原子操作 | 受限        | 支持                    | —              |
| 适合 LLM    | 否         | **是**                 | 小模型兜底          |

表中四列：维度、WebGL、WebGPU、WASM。WebGPU 在 Chrome / Edge（桌面与 Android）、Safari
26+、Firefox 逐步可用，需检测 `navigator.gpu`。

## 主要方案

| 方案                                       | 技术                              | 特点                                                                      |
| ---------------------------------------- | ------------------------------- | ----------------------------------------------------------------------- |
| **WebLLM（MLC）**                          | TVM 编译 → WebGPU kernel；权重 4 bit | 支持主流开源模型（Llama、Qwen、Gemma、Phi），**OpenAI 兼容 API**，支持 Web Worker、流式、结构化输出 |
| **Transformers.js（Hugging Face）**        | ONNX Runtime Web（WebGPU / WASM） | 与 Transformers API 类似，覆盖 NLP / 视觉 / 语音 / 小 LLM                          |
| **ONNX Runtime Web**                     | WebGPU EP                       | 通用，需要导出 ONNX，见 [MLC LLM 与 ONNX Runtime](1020_LM_Infer_MLCONNX.md)       |
| **MediaPipe LLM Inference（Web）**         | WebGPU                          | Google，支持 Gemma 等                                                       |
| **wllama / llama.cpp WASM**              | CPU WASM                        | 无需 GPU，较慢                                                               |
| **Chrome 内置 AI（Gemini Nano、Prompt API）** | 浏览器内置模型                         | 无需下载，API 受浏览器控制                                                         |

表中三列：方案、技术、特点。

## WebLLM 示例

``` html
<script type="module">
import * as webllm from "https://esm.run/@mlc-ai/web-llm";
const engine = await webllm.CreateMLCEngine("Qwen2.5-1.5B-Instruct-q4f16_1-MLC", {
  initProgressCallback: p => console.log(p.text)                       // 首次下载并缓存权重（Cache API / IndexedDB）
});
const stream = await engine.chat.completions.create({
  messages: [{ role: "user", content: "用一句话介绍 WebGPU" }], stream: true });
for await (const chunk of stream) document.body.append(chunk.choices[0]?.delta?.content ?? "");
</script>
```

## 约束与优化

| 约束            | 说明 / 对策                                                              |
| ------------- | -------------------------------------------------------------------- |
| **模型下载体积**    | 1.5B INT4 约 1 GB；首次加载慢 → 分片下载、Service Worker 缓存、进度条、按需加载             |
| **显存 / 内存限制** | 浏览器单张量 / 缓冲区大小上限（常见 2–4 GB）、标签页内存限制 → 选 ≤ 3B 的 INT4 模型，**权重分片**到多个缓冲 |
| **性能**        | 相比原生 CUDA / Metal 约 70%–80%；移动端 / 集显较慢                               |
| **精度支持**      | 需 `shader-f16` 扩展才有 FP16；不支持则回退 FP32 / 反量化                           |
| **兼容性**       | 浏览器与 GPU 驱动差异大，需**特性检测与降级**（WebGPU → WASM → 提示服务器端）                  |
| **主线程阻塞**     | 在 Web Worker 中运行，保持 UI 流畅                                            |
| **上下文长度**     | KV 占显存，限制 2K–8K                                                      |
| **启动时间**      | 编译着色器耗时，缓存编译结果（`pipeline cache`）                                     |
| **安全模型**      | 沙箱，无法访问文件系统；模型文件来自 CDN，需校验完整性                                        |

表中两列：约束、说明 / 对策。

速度估算同样受带宽限制（见 [Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md)）：独显 / Apple
Silicon 上 1–3B INT4 约 30–100 tok/s；集显 10–30 tok/s。

## 适用场景

  - **隐私敏感工具**：本地文档摘要 / 翻译 / 改写，数据不上传；
  - **零成本演示 / 教学**：无需后端；
  - **离线 PWA**；
  - **浏览器扩展**：页面内总结、问答；
  - **小模型任务**：嵌入、分类、语音识别（Whisper）、**RAG 在浏览器内完成**（本地向量检索，见
    [向量数据库](1074_LM_RAG_VectorDB.md)）；
  - **渐进增强**：本地模型优先，复杂请求回退云端，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)。

不适合：大模型（\> 7B）、高并发服务、需要稳定 SLA 的场景。

## 开发注意

1.  **选择模型**：优先 0.5B–3B、4 bit 量化的 MLC 预编译版本；
2.  **缓存**：权重缓存到 Cache Storage / OPFS，避免重复下载；
3.  **多标签页**：共享 Worker / SharedWorker，避免重复加载；
4.  **取消与超时**：支持中断生成；
5.  **监控**：上报设备能力分布（是否支持 WebGPU、显存）与生成速度；
6.  **许可证**：模型分发许可，见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
7.  **安全**：浏览器内的 Agent 同样需防提示注入，见
    [提示注入与防护](1066_LM_Prompt_Injection.md)。

## Reference

  - [WebLLM](https://github.com/mlc-ai/web-llm) /
    [论文](https://arxiv.org/abs/2412.15803)
  - [Transformers.js](https://huggingface.co/docs/transformers.js)
  - [WebGPU 规范](https://www.w3.org/TR/webgpu/)
  - [ONNX Runtime Web
    WebGPU](https://onnxruntime.ai/docs/tutorials/web/ep-webgpu.html)
  - [Chrome Built-in AI](https://developer.chrome.com/docs/ai/built-in)
