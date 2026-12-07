-----

| Title     | Tools Mobile NPU                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:48:34Z`                                 |
| Updated @ | `2026-12-07T15:02:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1753) |

-----

# 手机 NPU 与端侧算子支持

手机 SoC 内置 NPU（神经网络处理器）用于低功耗、高能效的 AI 推理，如拍照增强、人脸识别、语音、端侧大模型。但 NPU
的算子支持有限，模型直接部署常遇到“不支持”或“回退 CPU”。理解这一点是端侧部署成败的关键。OpenVINO
中 NPU 的处理方式见 [NPU Impl](0575_Tools_OV_OPs_NPUImpl.md)。

## 主要平台与软件栈

| 厂商 / 平台        | NPU              | 推理框架 / SDK                                                           |
| -------------- | ---------------- | -------------------------------------------------------------------- |
| 高通骁龙           | Hexagon NPU（HTP） | QNN（AI Engine Direct）、SNPE、TFLite 的 QNN delegate、ONNX Runtime QNN EP |
| 联发科天玑          | APU              | NeuroPilot、TFLite NeuroPilot delegate                                |
| 华为麒麟           | 达芬奇 NPU          | HiAI / MindSpore Lite                                                |
| 苹果 A/M 系列      | Neural Engine    | Core ML（自动调度 ANE/GPU/CPU）                                            |
| 三星 Exynos      | NPU              | Exynos NN SDK（ENN）                                                   |
| Google Tensor  | TPU              | TFLite / NNAPI（Android 15 起 NNAPI 已弃用，转向厂商 delegate）                 |
| Intel 酷睿 Ultra | NPU              | OpenVINO，见 [OpenVINO 总览](0185_Tools_OV.md)                           |

表中是主要的厂商生态，没有统一标准，因此跨平台部署需要为每个 NPU 做适配。通用抽象层：Android NNAPI（逐渐被淘汰）、TFLite
delegates、ONNX Runtime Execution Providers、ExecuTorch。

## 算子支持的限制

NPU 为固定功能加速器，以卷积、矩阵乘、逐元素、池化等为主，常见限制：

| 限制类型    | 例子                                                                             | 后果                                |
| ------- | ------------------------------------------------------------------------------ | --------------------------------- |
| 不支持的算子  | 某些激活（GELU、SiLU 变体）、`TopK`、`NonMaxSuppression`、`Einsum`、`GridSample`、动态切片、自定义算子 | 该算子回退 CPU，图被切成多段，NPU 与 CPU 之间频繁拷贝 |
| 数据类型    | 仅支持 INT8 / FP16，不支持 FP32；无 INT64                                               | 需量化或转换类型                          |
| 动态形状    | 要求固定形状（静态图）                                                                    | 动态分辨率/batch 需改为固定或多个固定形状          |
| 张量维度/大小 | 最大维度数（如 4D）、单维大小、核大小、步长限制                                                      | 需拆分或改写                            |
| 内存      | 片上 SRAM 有限，大张量需要频繁换入换出                                                         | 速度下降                              |

表中是部署中常见的受限点，其中“回退导致图碎片化”最影响性能：每次 NPU↔CPU 切换都有同步与拷贝开销，往往比算子本身慢。

## 部署流程

``` mermaid
flowchart LR
    A[训练模型] --> B["导出 ONNX/TFLite (固定输入形状)"]
    B --> C["量化 INT8 (PTQ/QAT)"]
    C --> D["厂商工具转换: 检查算子支持"]
    D --> E{"全部算子在 NPU 上?"}
    E -- 否 --> F["改写模型 / 替换算子 / 拆分后处理到 CPU"]
    F --> D
    E -- 是 --> G["在真机上测延迟、功耗、精度"]
```

图中：导出固定形状模型并量化，用厂商工具检查算子兼容性，不兼容则改写模型直到整图可在 NPU 上运行，最后必须在真机上验证。

## 让模型“友好”的做法

1.  **选结构**：优先使用 NPU
    友好的结构——卷积、ReLU/ReLU6/Hardswish、深度可分离卷积、简单残差；避免复杂的动态控制流、注意力中的大矩阵
    softmax（或使用厂商优化的 Transformer 实现）；
2.  **替换算子**：SiLU → Hardswish / ReLU；GELU → 近似或 ReLU；`Resize`
    用最近邻/双线性（避免 `align_corners` 变体）；
3.  **后处理拆出**：NMS、TopK、排序放到 CPU，模型只输出原始张量（与 [NMS
    融合](1749_MO_Postprocess_NMS.md) 相反：端侧 NPU 通常不支持，应拆出）；
4.  **固定形状**：固定输入分辨率与 batch=1；需要多种尺寸时导出多个模型；
5.  **量化友好**：激活用 ReLU6 限制范围，减少离群值；QAT 比 PTQ 更稳，见
    [端侧量化](1754_MO_Quantization_Edge.md)；
6.  **减少激活内存**：降低分辨率与通道数，使特征图尽量在片上 SRAM 内；
7.  **用厂商模型库**：优先参考厂商已优化的模型（如 Qualcomm AI Hub 提供针对骁龙调优的模型与云端真机测试）。

## 验证与调试

  - 查看转换日志中的“回退”算子列表和子图数量，目标是单一子图；
  - 逐层对比 NPU 输出与 CPU FP32 的误差（余弦相似度、SQNR），找出精度崩溃的层；
  - 在真机上测：首次推理（编译/加载）延迟、稳态延迟、功耗和温度（见
    [边缘功耗约束](1752_Hardware_Edge_PowerBudget.md)）；
  - 注意不同 SoC 型号、驱动版本结果可能不同，需覆盖目标机型清单；
  - 端侧大模型（LLM）：权重量化（INT4）、KV Cache 优化，高通/苹果/联发科均提供专用工具链。

## 选型建议

| 场景              | 建议                                                       |
| --------------- | -------------------------------------------------------- |
| 只做一两个机型         | 直接使用厂商 SDK，性能最好                                          |
| 需要覆盖多品牌 Android | TFLite + 多 delegate 或 ONNX Runtime，多 EP 尝试并保留 CPU/GPU 回退 |
| iOS             | Core ML                                                  |
| 快速验证            | 先在 GPU delegate（OpenCL/Vulkan/Metal）上跑通，再考虑 NPU          |

## Reference

  - [Qualcomm AI Hub](https://aihub.qualcomm.com/)
  - [TensorFlow Lite
    Delegates](https://www.tensorflow.org/lite/performance/delegates)
  - [Core ML Tools](https://apple.github.io/coremltools/)
  - [ONNX Runtime Execution
    Providers](https://onnxruntime.ai/docs/execution-providers/)
