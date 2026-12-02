-----

| Title     | Tools OV Notebooks                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:40Z`                                |
| Updated @ | `2026-12-02T10:45:40Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/936) |

-----

# OpenVINO Notebooks

OpenVINO Notebooks 是官方维护的一批可以直接运行的 Jupyter
笔记本，覆盖从「第一个推理程序」到「大模型聊天机器人、文生图、视频生成」的各类场景。想学某个功能时，先找对应的笔记本跑一遍，比读文档更快。仓库是
[openvinotoolkit/openvino\_notebooks](https://github.com/openvinotoolkit/openvino_notebooks)，交互式导航页是
[openvinotoolkit.github.io/openvino\_notebooks](https://openvinotoolkit.github.io/openvino_notebooks/)。

## 怎么用

``` bash
git clone https://github.com/openvinotoolkit/openvino_notebooks.git
cd openvino_notebooks
python -m venv openvino_env
# Windows:     openvino_env\Scripts\activate
# Linux/macOS: source openvino_env/bin/activate
python -m pip install --upgrade pip wheel setuptools
pip install -r requirements.txt
jupyter lab notebooks/README.md
```

其中：

  - 最后一行用 `notebooks/README.md` 作为入口，打开后可以在目录里跳转到各个笔记本；只想跑一个，写成 `jupyter
    lab notebooks/vision-monodepth/vision-monodepth.ipynb`。
  - 仓库的 `main` 分支跟随最新的 OpenVINO 版本，升级用 `pip install --upgrade -r
    requirements.txt`；不确定环境是否装好，运行仓库里的 `python check_install.py`。
  - 带 Binder 或 Colab 图标的笔记本可以不装任何东西，直接在线运行（用 Colab 时要自己准备模型下载和网络）。
  - Python 版本要求以仓库 README 的系统要求表为准，当前是 3.11 到 3.14。
  - 运行结束后 `Ctrl-C` 关闭 Jupyter，`deactivate` 退出虚拟环境；不再需要时可以删除
    `openvino_env` 目录，并用 `jupyter kernelspec remove openvino_env` 去掉内核。

## 笔记本分类

仓库里有两百多个笔记本，索引页按下面几类组织：

| 分类           | 内容                               | 从哪几个开始                                                                                                                                                                     |
| ------------ | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| First Steps  | 最基础的几个：读模型、推理、看结果                | `hello-world`（图像分类）、`hello-detection`、`hello-segmentation`、`hello-npu`                                                                                                     |
| API Overview | OpenVINO API 的各个主题               | `openvino-api`（API 总览）、`async-api`（异步推理）、`auto-device`（AUTO 设备）、`gpu-device`、`optimize-preprocessing`                                                                      |
| Convert      | 把各框架的模型转成 OpenVINO               | `convert-to-openvino`、`pytorch-to-openvino`、`tensorflow-classification-to-openvino`、`paddle-to-openvino`、`tflite-to-openvino`                                              |
| Optimize     | 量化和压缩                            | `pytorch-post-training-quantization-nncf`、`image-classification-quantization`、`yolov11-optimization`、`yolov11-quantization-with-accuracy-control`、`language-quantize-bert` |
| Model Demos  | 具体模型的完整演示：检测、分割、OCR、语音、文生图、文生视频等 | `vision-monodepth`、`rf-detr-object-detection`、`sam2-image-segmentation`、`stable-diffusion-xl`、`whisper-asr-genai`                                                          |
| AI Trends    | 大模型和新模型：聊天、RAG、Agent、VLM、多模态     | `llm-chatbot`、`llm-rag-langchain`、`llm-agent-mcp`、`vlm-chatbot`、`speculative-sampling`                                                                                     |
| Live Demos   | 接摄像头的实时演示                        | `object-detection-webcam`、`pose-estimation-webcam`、`person-tracking-webcam`                                                                                                |

表中：「从哪几个开始」列出的是笔记本的目录名，都在仓库的 `notebooks/` 下；第一次接触 OpenVINO，建议顺序是 First
Steps → API Overview → Convert → Optimize。

## 和本 wiki 的对应关系

| 想了解         | 先读本 wiki                                                                                              | 再跑笔记本                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| 装环境、跑通第一个例子 | [安装与环境配置](0931_Tools_OV_Install.md)、[第一个推理程序](0932_Tools_OV_Quickstart.md)                            | `hello-world`                                           |
| 模型转换        | [ovc 与 convert\_model](0936_Tools_OV_OVC.md)                                                          | `convert-to-openvino`、`pytorch-to-openvino`             |
| 异步与多设备      | [异步推理与多流](0937_Tools_OV_AsyncInfer.md)、[AUTO / HETERO / MULTI](0578_Tools_OV_OPs_PluginScheduling.md) | `async-api`、`auto-device`                               |
| 预处理         | [OpenVINO 优化](0509_Tools_OV_Optimizations.md)                                                         | `optimize-preprocessing`                                |
| 量化          | [NNCF](0451_Tools_OV_NNCF.md)、[训练后量化](0561_Tools_OV_NNCF_PTQ.md)、[权重压缩](0560_Tools_OV_NNCF_WC.md)     | `pytorch-post-training-quantization-nncf`、`llm-chatbot` |
| 大模型         | [OpenVINO GenAI](0940_Tools_OV_GenAI.md)                                                              | `llm-chatbot`、`text-to-image-genai`、`whisper-asr-genai` |

表中：左列是想解决的问题，中间是本 wiki 里的原理文章，右列是官方笔记本里的可运行示例，两者配合着看。

## 使用时的注意

  - 笔记本更新很快，个别示例依赖的模型下载地址或第三方库版本可能变化；报错时先看仓库的
    [Discussions](https://github.com/openvinotoolkit/openvino_notebooks/discussions)
    和 Issues。
  - 大模型相关笔记本需要较大的磁盘和内存，转换和量化也很耗时，建议先在 First Steps 里确认环境没问题。
  - 笔记本里的性能数字只能说明用法，不要当作基准；测性能请用
    [benchmark\_app](0934_Tools_OV_BenchmarkApp.md)，方法见
    [基准与对比方法](0935_Tools_OV_Benchmark.md)。
  - 笔记本里有 `collect_telemetry()`
    调用，默认会发送「某个单元被执行了」的匿名统计（不含个人信息）；不想发送，可以注释掉这一行，或把环境变量
    `SCARF_NO_ANALYTICS` / `DO_NOT_TRACK` 设为 `1`。

## Reference

  - [openvino\_notebooks（GitHub）](https://github.com/openvinotoolkit/openvino_notebooks)
  - [Notebooks
    交互式导航页](https://openvinotoolkit.github.io/openvino_notebooks/)
  - [Notebooks
    索引](https://github.com/openvinotoolkit/openvino_notebooks/blob/latest/notebooks/README.md)
  - [OpenVINO Python
    Tutorials](https://docs.openvino.ai/2026/get-started/learn-openvino/interactive-tutorials-python.html)
