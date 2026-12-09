-----

| Title     | Tools OV HFModels                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:59Z`                                 |
| Updated @ | `2026-12-09T09:41:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1852) |

-----

# HuggingFace 上的 OpenVINO 模型库

Hugging Face Hub 上有 `OpenVINO` 组织发布的预转换模型，格式已经是 OpenVINO IR，通常也已做过 INT8
或 INT4 权重压缩。直接下载就能跑，省去转换与量化步骤，特别适合大语言模型。

## 在哪里找

  - 组织页：`huggingface.co/OpenVINO`，里面是官方整理的转换模型。
  - 在 Hub 搜索时用 `library: openvino` 之类的筛选，或看模型卡片里是否标明 OpenVINO。
  - 模型名里常带精度后缀，如 `int8`、`int4`、`fp16`，对应不同的压缩方式。

## 下载与使用

``` bash
pip install huggingface_hub
huggingface-cli download OpenVINO/<模型名> --local-dir ./model
```

在 Python 里用 GenAI 直接加载（以 LLM 为例）：

``` python
import openvino_genai as ov_genai

pipe = ov_genai.LLMPipeline("./model", "CPU")
print(pipe.generate("What is OpenVINO?", max_new_tokens=100))
```

其中：

  - `./model` 是下载下来的 IR 目录，里面除了 `.xml` 与 `.bin`，还包含分词器文件。
  - 设备名可换成 `GPU` 或 `NPU`，NPU 对模型有额外限制，见 NPU 驱动配置。
  - 更多用法见 [GenAI](0946_Tools_OV_GenAI.md)。

普通模型（视觉、语音）也可以用 `core.read_model("model.xml")` 直接读取，见
[第一个推理程序](0935_Tools_OV_Quickstart.md)。

## 与自行转换的取舍

| 方式                 | 优点           | 缺点                                                                                  |
| ------------------ | ------------ | ----------------------------------------------------------------------------------- |
| 直接下载               | 省时，压缩参数由官方调好 | 只有官方转换过的模型，精度与参数不可控                                                                 |
| 用 Optimum Intel 导出 | 模型选择多，可选压缩配置 | 需要自行转换，耗时与内存开销大                                                                     |
| 用 ovc / NNCF 自转    | 完全可控         | 流程最长，见 [ovc 与 convert\_model](0940_Tools_OV_OVC.md) 与 [NNCF](0451_Tools_OV_NNCF.md) |

表格说明三种来源的权衡：先找有没有现成的，没有再自己转。

## 注意事项

  - 看模型卡的许可证，部分基础模型有使用限制。
  - 模型转换版本与运行时版本要匹配，旧版本导出的 IR 通常能被新运行时读取。
  - 下载后建议用同一份数据抽检输出，确认压缩没有明显掉点。

## Reference

  - [Hugging Face OpenVINO 组织](https://huggingface.co/OpenVINO)
  - [Optimum Intel 文档](https://huggingface.co/docs/optimum/intel/index)
