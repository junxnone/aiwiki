-----

| Title     | ML Tasks TimeSeries Engineering ONNXTensorRT           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:30:33Z`                                 |
| Updated @ | `2026-12-05T05:30:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1611) |

-----

# ONNX Runtime 与 TensorRT

训练框架（PyTorch）里的模型直接部署，往往**延迟高、体积大、依赖重**。**推理优化**把模型导出为**中间表示**并用**专用运行时**执行：**ONNX**
是通用的模型交换格式，**ONNX Runtime（ORT）**跨平台运行；**TensorRT** 针对 NVIDIA GPU
做**图优化、层融合、低精度（FP16/INT8）**，通常带来最大的 GPU 加速。基础见 [PyTorch
模型导出](0600_Tools_Pytorch_Export.md)、[量化总览](0312_MO_Quantization.md)。

## 流水线

``` mermaid
flowchart LR
    P["PyTorch 模型"] --> O["导出 ONNX torch.onnx.export"]
    O --> V["验证 数值对齐"]
    V --> R1["ONNX Runtime CPU GPU"]
    V --> T["TensorRT 引擎 FP16 INT8"]
    V --> OV["OpenVINO Intel CPU GPU"]
```

图中：PyTorch 模型先导出为 ONNX 并做数值对齐验证，再按目标硬件选择运行时——通用 CPU/GPU 用 ONNX
Runtime，NVIDIA GPU 用 TensorRT，Intel 平台用 OpenVINO。结论：ONNX 是各后端的公共入口。

## 对比

| 运行时                           | 硬件                    | 优化                   | 特点                                                                    |
| ----------------------------- | --------------------- | -------------------- | --------------------------------------------------------------------- |
| ONNX Runtime                  | CPU/GPU/多后端（执行提供器 EP） | 图优化、算子融合、量化          | 跨平台，易集成                                                               |
| TensorRT                      | NVIDIA GPU            | 层融合、自动调优内核、FP16/INT8 | GPU 上延迟最低                                                             |
| OpenVINO                      | Intel CPU/iGPU/NPU    | 图优化 + INT8           | 见 [OpenVINO 部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md) |
| TorchScript / `torch.compile` | PyTorch 生态            | 编译优化                 | 免导出，兼容性好，见 [torch.compile](1039_MO_Compile_TorchCompile.md)           |

## 导出时序模型的注意点

1.  **动态形状**：回看窗口、变量数、批大小可能可变，导出时声明 `dynamic_axes`；固定形状通常更快。
2.  **算子支持**：FFT、复数运算、自定义扫描（如
    [Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)
    的选择性扫描）、注意力的特殊实现可能**不被支持或精度不一致**，需改写或做自定义算子。
3.  **归一化放在模型内还是外**：RevIN 等可导出进图以避免训练-服务偏差，见
    [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。
4.  **数值验证**：对比 PyTorch 与导出模型输出，相对误差应在容忍内：

$$ \\epsilon\_{\\text{rel}}=\\frac{|\\hat y\_{\\text{ONNX}}-\\hat
y\_{\\text{PT}}|*2}{|\\hat y*{\\text{PT}}|*2},\\qquad \\text{FP32 目标
}\\epsilon*{\\text{rel}}\\lesssim10^{-5},\\ \\ \\text{FP16/INT8
需用业务指标验收} $$

其中：

  - $\\hat y\_{\\text{PT}},\\hat y\_{\\text{ONNX}}$：原模型与导出模型对同一批输入的输出
  - FP16/INT8 引入的差异应通过**回测精度**（MASE、分位数损失）验收，而不仅是数值距离

## 低精度

| 精度        | 加速         | 风险                                                                           |
| --------- | ---------- | ---------------------------------------------------------------------------- |
| FP16      | 约 2 倍（GPU） | 梯度/数值范围问题，一般安全                                                               |
| INT8（PTQ） | 更大加速、体积小   | 需**校准数据**；时序里**尖峰与动态范围大**的数据量化误差大，见 [训练后量化 PTQ](0702_MO_Quantization_PTQ.md) |
| 混合精度      | 敏感层保留高精度   | 折中                                                                           |

## 实践

1.  **先测瓶颈**：很多时序服务的瓶颈在数据管道而非推理，见 [预测服务 API
    设计](1610_ML_Tasks_TimeSeries_Engineering_ServingAPI.md)。
2.  对**小模型**（线性、浅层 MLP），CPU 上的 ORT 往往已足够，GPU 与 TensorRT 反而增加复杂度。
3.  基准测试要报告**批大小、序列长度、预热次数、P50/P99 延迟**。
4.  资源受限设备见 [TinyML 与 MCU
    部署](1612_ML_Tasks_TimeSeries_Engineering_TinyML.md)。

## Reference

  - ONNX 官方文档：<https://onnx.ai/>
  - ONNX Runtime 官方文档：<https://onnxruntime.ai/docs/>
  - NVIDIA TensorRT
    官方文档：<https://docs.nvidia.com/deeplearning/tensorrt/>
