-----

| Title     | Tools OV ARMDeploy                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:47Z`                                 |
| Updated @ | `2026-12-09T11:06:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2027) |

-----

# ARM 设备部署

在树莓派、Jetson 的 CPU 侧、各类 ARM 开发板上部署 OpenVINO，使用 ARM CPU 插件，见 [ARM CPU
插件](1935_Tools_OV_ARMPlugin.md)。

## 安装

``` bash
python3 -m venv ov && source ov/bin/activate
pip install openvino
python -c "import openvino as ov; print(ov.Core().available_devices)"
```

其中：官方提供 ARM64 的 Python 包；如果没有对应平台的包，需要从源码编译，见
[从源码编译](1848_Tools_OV_Build.md)。32 位系统通常不受支持，应使用 64 位系统。

## 资源受限的建议

| 问题   | 建议                                                       |
| ---- | -------------------------------------------------------- |
| 内存小  | 选择小模型，INT8 量化，见 [图像分类量化](1912_Tools_OV_QuantClassify.md) |
| 算力有限 | 降低输入分辨率、帧率                                               |
| 发热降频 | 限制线程数，加散热                                                |
| 存储小  | 只带需要的前端与插件，见 [条件编译裁剪](1896_Tools_OV_SelectiveBuild.md)   |

表说明：先量化与缩小模型，再考虑底层调优。

## 性能验证

``` bash
benchmark_app -m model.xml -d CPU -hint latency -t 20
```

其中：先在目标板子上跑基准，数据比桌面机估算更可靠，见
[benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。

## 注意

  - ARM 上部分算子没有优化实现，可能退化为参考实现，见
    [内核选择问题](1928_Tools_OV_KernelSelection.md)。
  - 精度验证在目标设备上做一次，见 [精度问题排查](1925_Tools_OV_AccuracyDebug.md)。
  - 平台安装概览见 [ARM 与 Apple 芯片](1885_Tools_OV_ARMApple.md)。

## Reference

  - [OpenVINO on
    ARM](https://docs.openvino.ai/2025/get-started/install-openvino.html)
