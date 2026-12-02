-----

| Title     | Tools OV OVMS                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:52Z`                                |
| Updated @ | `2026-12-02T10:45:52Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/945) |

-----

# OpenVINO Model Server

OpenVINO Model Server（OVMS）是用 C++ 写的模型服务器：把 OpenVINO
模型通过标准的网络接口提供出去，客户端不用安装
OpenVINO，发请求就能推理。它既能服务**传统深度学习模型**（分类、检测、OCR 等），也能服务**生成式
AI**（LLM、VLM、文生图、语音、嵌入、重排）。当前版本是 2026.5（2026-11-30 发布），支持 Linux 和
Windows，可在 Docker、裸机、Kubernetes / OpenShift 上运行。想直接在 Python
里调用大模型，不需要服务，见 [OpenVINO
GenAI](0940_Tools_OV_GenAI.md)；OVMS 的生成式能力正是基于 GenAI 库。

## 架构和接口

``` mermaid
flowchart LR
    C1[OpenAI 客户端] -->|REST /v3 /v1| S[OVMS 服务器]
    C2[KServe 客户端] -->|gRPC 或 REST| S
    S --> R[模型仓库 本地 S3 GCS Azure HuggingFace]
    S --> O[OpenVINO Runtime]
    O --> D1[CPU]
    O --> D2[GPU]
    O --> D3[NPU]
```

图中：

  - 左边是两类客户端：生成式场景用 **OpenAI 兼容 API**（聊天补全、嵌入、图像生成、音频等）；传统模型用 **KServe
    API**（gRPC 和 REST）。
  - OVMS 从模型仓库读取模型（本地目录，或 S3、Google Cloud Storage、Azure Blob、HuggingFace
    Hub），交给 OpenVINO Runtime 在 CPU / GPU / NPU 上执行。
  - 关键结论：同一个服务进程里，按模型分别指定设备，客户端只通过标准协议访问。

| 场景             | 接口                                                     | 例子                                 |
| -------------- | ------------------------------------------------------ | ---------------------------------- |
| LLM / VLM 文本生成 | OpenAI 兼容：`chat/completions`、`completions`、`responses` | 聊天、Agent（可接 MCP 服务器）、结构化输出、投机解码    |
| 嵌入、重排          | `v1/embeddings`；重排（Cohere 兼容）                          | RAG 检索                             |
| 图像             | `v1/images/generations`，图像编辑                           | 文生图、局部重绘（inpainting / outpainting） |
| 语音             | 语音转文字、文字转语音（OpenAI 兼容音频 API）                           | Whisper、Qwen3-ASR、Kokoro TTS       |
| 传统模型           | KServe gRPC / REST                                     | ResNet 分类、目标检测                     |
| 嵌入原生应用         | C API                                                  | 把 OVMS 作为库使用                       |

表中：当前版本的 OpenAI 兼容端点统一在 `/v1/` 下，例如
`http://localhost:8000/v1/chat/completions`（2026.3 起统一了 REST
端点）；较旧版本的文档里生成式端点写的是 `/v3/` 前缀，升级或对照旧文档时要注意。

## 快速开始：服务一个 LLM

``` bash
mkdir -p ${HOME}/models
docker run --rm -p 8000:8000 \
  --user $(id -u):$(id -g) -v ${HOME}/models:/models:rw \
  openvino/model_server:latest \
  --source_model OpenVINO/Qwen3-4B-int4-ov \
  --model_repository_path /models \
  --rest_port 8000
```

``` python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="unused")
stream = client.chat.completions.create(
    model="OpenVINO/Qwen3-4B-int4-ov",
    messages=[{"role": "user", "content": "巴黎有哪三个主要景点？"}],
    stream=True,
)
for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

其中：

  - `--source_model`：HuggingFace 上已经转换好的 OpenVINO 模型，第一次启动会自动下载到
    `--model_repository_path`（拉取模式）。
  - `--rest_port`：HTTP 端口；不设或设为 0 就不启动 REST 服务。
  - GPU 加速用 `latest-gpu` 镜像，并加 `--device /dev/dri --group-add $(stat -c
    '%g' /dev/dri/render* | head -n1)` 把设备挂进容器。
  - Windows 用二进制包：`ovms.exe --source_model ... --model_repository_path
    c:\models --rest_port 8000`。
  - `api_key_file` 或环境变量 `API_KEY` 可以给生成式端点加访问密钥；不设置则不需要授权。

## 快速开始：服务一个传统模型

``` bash
curl -L https://huggingface.co/OpenVINO/resnet50-int8-ov/resolve/main/resnet50.bin -O
curl -L https://huggingface.co/OpenVINO/resnet50-int8-ov/resolve/main/resnet50.xml -O

docker run --rm -d -u $(id -u) -v ${PWD}:/models -p 9000:9000 \
  openvino/model_server:latest \
  --model_name resnet --model_path /models/resnet50.xml --batch_size 1 \
  --mean "[123.675,116.28,103.53]" --scale "[58.395,57.12,57.375]" --layout "NHWC:NCHW" \
  --port 9000
```

其中：

  - `--model_name`：对外暴露的模型名；`--model_path`：模型文件（也可以是目录）。
  - `--mean`、`--scale`、`--layout "NHWC:NCHW"`：把预处理放进服务器，等价于
    [PrePostProcessor](0509_Tools_OV_Optimizations.md)；`NHWC:NCHW`
    的写法是「目标布局:源布局」。
  - `--port` 是 gRPC 端口；客户端可以用 `tritonclient` 的 gRPC
    客户端访问，输入名、输出名取模型的张量名（或
    `mapping_config.json` 里改的名字）。

## 模型仓库与多模型

传统模型按目录规则放置：

``` text
models/
├── model1
│   ├── 1
│   │   ├── ir_model.bin
│   │   └── ir_model.xml
│   └── 2
│       ├── ir_model.bin
│       └── ir_model.xml
└── model3
    └── 1
        └── model.onnx
```

  - 每个模型一个目录；目录下每个版本一个子目录，子目录名是正整数；版本目录里必须有模型文件（文件名任意）。
  - 支持的格式：OpenVINO IR、ONNX、PaddlePaddle、TensorFlow（SavedModel /
    MetaGraph / frozen pb）、TensorFlow Lite。
  - `mapping_config.json` 可以把难读的张量名映射成好记的名字。
  - 同时服务多个模型：用 `config.json`。可以手写，也可以用命令维护：`ovms --add_to_config
    --config_path config.json --model_name model1 --target_device GPU
    --batch_size 1 --model_path models/model1`；`config_path`
    和命令行里的单模型参数互斥。
  - 版本策略（`model_version_policy`）：默认只服务最新版本；`{"latest":
    {"num_versions": 2}}` 服务最近两个，`{"specific": {"versions": [1, 3]}}`
    指定版本，`{"all": {}}`
    服务全部。往目录里添加新的数字子目录会被自动加载，删除版本目录会释放内存；默认每秒轮询一次文件系统（`file_system_poll_wait_seconds`，设为
    0 关闭）。
  - Windows 上默认用 mmap 加载 IR，模型加载后文件不能被删除，要先卸载模型。

## 常用参数

| 参数                                | 作用                                                                                |
| --------------------------------- | --------------------------------------------------------------------------------- |
| `--target_device`                 | `CPU`、`GPU`、`NPU`、`HETERO`、`AUTO`；不指定时按 独立 GPU、集成 GPU、CPU 的顺序选                    |
| `--batch_size` / `--shape`        | 改批大小或输入形状；`shape` 优先；动态维度可用，见 [静态 Shape vs 动态 Shape](0581_Tools_OV_InputShape.md) |
| `--nireq`                         | 内部请求队列大小；0 或不设则按资源自动计算，见 [异步推理与多流](0937_Tools_OV_AsyncInfer.md)                   |
| `--plugin_config`                 | 设备插件参数，如性能提示、流数                                                                   |
| `--cache_dir`                     | 模型缓存目录，加速启动和重新加载，见 [模型缓存](0938_Tools_OV_ModelCache.md)                            |
| `--cpu_extension`                 | 含自定义算子的库，见 [自定义算子](0941_Tools_OV_CustomOp.md)                                     |
| `--metrics_enable`                | 在 REST 端口开 Prometheus 兼容的 `/metrics`                                              |
| `--idle_unload_timeout_seconds`   | 一段时间没有推理请求就卸载模型释放内存，下次请求自动重新加载；建议配合缓存，让重新加载只是导入缓存                                 |
| `--rest_workers`、`--grpc_workers` | HTTP 线程数、gRPC 实例数                                                                 |
| `--log_level`                     | `DEBUG`、`INFO`、`ERROR`                                                            |

表中：服务器级别的参数（端口、日志、缓存、指标）只能用命令行设；模型级别的参数既可以写命令行（单模型），也可以写在 `config.json`
里（多模型）。

## 生成式任务的拉取、配置与服务

``` bash
# 只拉取模型，不启动服务
ovms --pull --source_model OpenVINO/Qwen3-4B-int4-ov --model_repository_path /models --task text_generation
# 为本地模型生成 graph.pbtxt，不启动服务
ovms --configure --model_path /models/my_llm --task text_generation --target_device GPU --max_num_seqs 128 --cache_size 8
```

  - `--task`
    取值：`text_generation`、`embeddings`、`rerank`、`image_generation`、`text2speech`、`speech2text`；不写则根据模型元数据自动判断。
  - 文本生成底层是 [GenAI](0940_Tools_OV_GenAI.md) 的 LLM 管线，用 continuous
    batching 并发处理多个请求；常用参数如 `--max_num_seqs`（并发序列数）、`--cache_size`（KV
    cache 大小，单位 GB）。
  - 2026.5 的新增：多 token 预测（MTP）、DFlash、DSpark 等投机解码支持前缀缓存和并发；VLM
    端点支持视频输入、音频输入；Qwen3-ASR 支持 continuous batching；有
    LLM 专用指标（TTFT、TPOT、输入输出 token 数、KV cache 使用量）。
  - 图片和视频等媒体输入要在服务器端显式放行：`--allowed_local_media_path`
    指定可读的本地目录，`--allowed_media_domains` 指定允许的 URL
    域名，不设则不支持本地文件或远程 URL。

## 监控、安全与部署

  - **指标**：`--metrics_enable` 后 `/metrics` 提供 Prometheus 格式的指标，默认包括
    `ovms_requests_success`、`ovms_requests_fail`、`ovms_current_requests`、`ovms_streams`
    和 `ovms_request_time_us` 直方图；可用于 Kubernetes 上按负载自动扩缩容。
  - **安全**：REST 和 gRPC 默认绑定所有网卡（`rest_bind_address`、`grpc_bind_address`
    可限制）；生成式端点用 API key；CORS 相关选项（`allowed_origins` 等）默认是
    `*`，生产环境要收紧；不要把服务直接暴露在公网。
  - **部署形态**：Docker、裸机（Linux / Windows）、Kubernetes。注意：专用的 OpenVINO
    Kubernetes / OpenShift operator 已弃用，推荐 KServe operator。
  - **已移除的能力**：TensorFlow Serving API 和有状态模型（stateful models，为 Kaldi
    音频模型设计）已在 OVMS 2026.3 移除；传统模型用 KServe API；DAG 调度器已被
    MediaPipe 调度的管线取代。
  - **MediaPipe 图**：用 MediaPipe 图把多个模型和 Python 节点串成管线，支持自定义 calculator
    和自定义指标。

## 什么时候用 OVMS，什么时候用库

| 需求                           | 建议                                                                                  |
| ---------------------------- | ----------------------------------------------------------------------------------- |
| 多个客户端、多种语言访问同一个模型，要隔离、扩缩容、监控 | OVMS                                                                                |
| 一个 Python 应用里直接跑，延迟最低，不想引入网络 | 直接用 OpenVINO API，见 [第一个推理程序](0932_Tools_OV_Quickstart.md)                           |
| 大模型本地对话、脚本                   | [OpenVINO GenAI](0940_Tools_OV_GenAI.md)                                            |
| 想先看性能                        | 用 [benchmark\_app](0934_Tools_OV_BenchmarkApp.md) 测模型本身，再用 OVMS 自带的 benchmark 应用测服务 |

表中：服务化多一层网络和序列化开销，但换来标准接口、多模型管理和横向扩展。

## Reference

  - [OpenVINO Model
    Server（GitHub）](https://github.com/openvinotoolkit/model_server)
  - [OVMS
    Quickstart（LLM）](https://docs.openvino.ai/2026/model-server/ovms_docs_llm_quickstart.html)
  - [OVMS
    Quickstart（视觉模型）](https://docs.openvino.ai/2026/model-server/ovms_docs_quick_start_guide.html)
  - [Model Server
    Parameters](https://github.com/openvinotoolkit/model_server/blob/main/docs/parameters.md)
  - [Classic Models
    仓库格式](https://github.com/openvinotoolkit/model_server/blob/main/docs/models_repository_classic.md)
  - [Model Version
    Policy](https://github.com/openvinotoolkit/model_server/blob/main/docs/model_version_policy.md)
  - [Metrics](https://github.com/openvinotoolkit/model_server/blob/main/docs/metrics.md)
  - [OVMS v2026.5.0
    Release](https://github.com/openvinotoolkit/model_server/releases/tag/v2026.5.0)
