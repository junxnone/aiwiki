-----

| Title     | Tools OV MultiGPU                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:32Z`                                 |
| Updated @ | `2026-12-09T11:09:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1884) |

-----

# 多 GPU 使用

机器上有多块 GPU（例如集成显卡加独立显卡）时，OpenVINO 把它们枚举为
`GPU.0`、`GPU.1`……，可以单选一块，也可以组合使用。

## 枚举与选择

``` python
print(core.available_devices)        # ['CPU', 'GPU.0', 'GPU.1']
for d in core.available_devices:
    print(d, core.get_property(d, "FULL_DEVICE_NAME"))

compiled = core.compile_model("model.xml", "GPU.1")
```

其中：先按完整设备名确认序号对应哪块卡，再编译到目标 GPU。

## 组合多块 GPU

  - `AUTO:GPU.0,GPU.1`：自动在列表中选择设备，见 [AUTO / HETERO /
    MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。
  - `MULTI:GPU.0,GPU.1`：同时向多块卡分发请求，提升吞吐（该方式的使用以官方文档为准，部分场景推荐用 AUTO
    配合吞吐提示）。
  - `HETERO:GPU.0,GPU.1`：把一个模型的不同子图放到不同设备上，需要 GPU 间互传数据，通常效果有限。

## 注意

  - 吞吐要靠足够多的并行请求喂满每块卡，请求数参考 `OPTIMAL_NUMBER_OF_INFER_REQUESTS`，见
    [属性查询与设置](1877_Tools_OV_Properties.md)。
  - 集成显卡与独立显卡性能差异大，均分负载未必最优。
  - 多卡的内存管理与多 tile 见 [多 tile 与多卡](1940_Tools_OV_MultiTile.md)。

## Reference

  - [GPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/gpu-device.html)
