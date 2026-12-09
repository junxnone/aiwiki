-----

| Title     | Tools OV ARMPlugin                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:30Z`                                 |
| Updated @ | `2026-12-09T10:54:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1935) |

-----

# ARM CPU 插件

OpenVINO 的 ARM CPU 插件让模型能在 ARM 处理器（Linux ARM64、Apple Silicon）上运行，内核基于
Arm Compute Library（ACL）等实现。

## 与 x86 插件的区别

| 项   | x86 CPU 插件          | ARM CPU 插件              |
| --- | ------------------- | ----------------------- |
| 内核库 | oneDNN、自研 JIT       | Arm Compute Library 及其他 |
| 指令集 | SSE、AVX、AMX         | NEON、SVE 等              |
| 精度  | FP32、BF16、FP16、INT8 | FP32、FP16（支持时）、INT8     |
| 位置  | 官方主仓库               | 官方扩展，随主发行版提供（具体形式以版本为准） |

表说明：架构不同，可用的优化路径与覆盖的算子范围不同，不要假设 x86 上的结论在 ARM 上成立。

## 使用

安装方式见 [ARM 与 Apple 芯片](1885_Tools_OV_ARMApple.md)。设备名同样是 `CPU`：

``` python
compiled = core.compile_model("model.xml", "CPU")
```

## 注意

  - 部分算子在 ARM 上可能没有优化实现，会回退到参考实现，见
    [内核选择问题](1928_Tools_OV_KernelSelection.md)。
  - 线程调度参考 [CPU 线程调度](1932_Tools_OV_CPUThreading.md)，大小核的绑定策略与 x86 不同。
  - 精度和性能要在目标硬件上实测，方法见 [基准与对比方法](0938_Tools_OV_Benchmark.md)。
  - 从源码构建 ARM 版本见 [从源码编译](1848_Tools_OV_Build.md)。

## Reference

  - [OpenVINO ARM CPU
    Plugin](https://github.com/openvinotoolkit/openvino_contrib/tree/master/modules/arm_plugin)
