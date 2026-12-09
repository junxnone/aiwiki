-----

| Title     | Tools OV AMXBF16                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:28Z`                                 |
| Updated @ | `2026-12-09T10:54:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1934) |

-----

# AMX 与 BF16

AMX（Advanced Matrix Extensions）是 Intel 服务器 CPU（Sapphire Rapids
及之后）上的矩阵加速指令，直接对小矩阵块做乘加，支持 BF16 与 INT8。

## 为什么快

AMX 用“瓦片（tile）寄存器”存放 $16 \\times 64$ 字节的小矩阵，一条指令完成瓦片乘加：

$$C \\leftarrow C + A \\times B$$

其中 $A$、$B$ 是输入瓦片，$C$ 是累加瓦片。一条指令完成的乘加数远超 AVX-512，因此在大矩阵乘法与卷积上吞吐显著更高。

## BF16

BF16 与 FP32 指数位相同（8 位）但尾数仅 7 位：范围与 FP32 一致，精度低，训练与推理都常用。相比 FP16 它不易溢出。

## 使用

``` python
import openvino as ov
import openvino.properties.hint as hints
compiled = core.compile_model("model.xml", "CPU",
    {hints.inference_precision: ov.Type.bf16})
```

其中：在支持 AMX 或 AVX-512 BF16 的 CPU 上，将推理精度设为 BF16，权重和计算用 BF16
路径；通常在此类硬件上默认已选用。

## 注意

| 项    | 说明                                                          |
| ---- | ----------------------------------------------------------- |
| 硬件要求 | 需要支持 AMX 的 CPU，并且操作系统与容器允许使用 AMX                            |
| 精度   | BF16 精度低于 FP16，需要评估                                         |
| INT8 | AMX 也加速 INT8，见 [INT8 Model](0182_Tools_OV_INT8Model.md)     |
| 验证   | 在 [内核选择问题](1928_Tools_OV_KernelSelection.md) 中查看执行类型是否为 AMX |

表说明：确认内核实际选用了 AMX 路径，而不是只看硬件型号。

## 相关

  - 精度控制见 [精度提示](1883_Tools_OV_PrecisionHint.md)。
  - 指令集选择机制见 [指令集分发](1933_Tools_OV_ISADispatch.md)。

## Reference

  - [Intel
    AMX](https://www.intel.com/content/www/us/en/products/docs/accelerator-engines/advanced-matrix-extensions/overview.html)
