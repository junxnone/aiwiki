-----

| Title     | Tools OV Samples                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:57Z`                                 |
| Updated @ | `2026-12-09T09:41:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1851) |

-----

# 官方示例总览

OpenVINO 仓库的 `samples/` 目录提供 C++、C、Python
三套示例，覆盖分类、检测、异步推理、设备查询等基础场景，是学习
API 写法最直接的材料。更大型的教程见 [OpenVINO Notebooks](0936_Tools_OV_Notebooks.md)。

## 获取

示例随仓库发布：

``` bash
git clone https://github.com/openvinotoolkit/openvino.git
ls openvino/samples/python openvino/samples/cpp
```

归档包安装的运行时也自带 `samples` 目录。

## 示例分类

| 类别  | 代表示例                                          | 学什么                                                       |
| --- | --------------------------------------------- | --------------------------------------------------------- |
| 入门  | `hello_classification`、`hello_reshape_ssd`    | 读取、编译、推理的最小流程                                             |
| 设备  | `hello_query_device`                          | 枚举设备与属性                                                   |
| 异步  | `classification_sample_async`、`benchmark_app` | 异步请求、吞吐量测量，见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md)       |
| 性能  | `benchmark_app`                               | 延迟与吞吐基准，见 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md) |
| 高级  | `hello_nv12_input_classification`             | 预处理与 NV12 输入                                              |
| 生成式 | `genai` 仓库中的示例                                | LLM、文生图，见 [GenAI](0946_Tools_OV_GenAI.md)                 |

表中示例名随版本调整，目录里的实际名称以仓库为准。

## 怎么学

``` mermaid
flowchart LR
    A[hello_classification] --> B[hello_query_device]
    B --> C[异步分类示例]
    C --> D[benchmark_app]
    D --> E[Notebooks 实战]
```

从左到右难度递增：先看懂读取到推理的最短路径，再学会查设备、做异步，最后用基准工具评估性能。

## 使用方式

多数示例的命令行形式类似：

``` bash
python hello_classification.py model.xml image.jpg CPU
```

其中：

  - 第一个参数是 IR 的 `.xml`，转换方法见 [ovc 与
    convert\_model](0940_Tools_OV_OVC.md)。
  - 最后的设备名可改为 `GPU`、`NPU`、`AUTO`。

读示例时关注三点：模型如何读取与编译，输入张量如何准备，输出如何解析；自己的项目往往只是替换预处理和后处理。

## Reference

  - [OpenVINO
    Samples](https://github.com/openvinotoolkit/openvino/tree/master/samples)
  - [官方示例文档](https://docs.openvino.ai/2025/learn-openvino/openvino-samples.html)
