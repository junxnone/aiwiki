-----

| Title     | Tools OV SampleQueryDevice                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:33Z`                                 |
| Updated @ | `2026-12-09T11:04:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2010) |

-----

# 查询设备示例

`hello_query_device` 示例枚举可用设备，并打印每个设备的所有属性，是排查“设备为什么没出现”的第一步。

## 运行

``` bash
python hello_query_device.py
```

输出类似：

    [ INFO ] Available devices:
    [ INFO ] CPU :
    [ INFO ]    SUPPORTED_PROPERTIES:
    [ INFO ]        AVAILABLE_DEVICES: ...
    [ INFO ]        FULL_DEVICE_NAME: ...
    [ INFO ] GPU : ...

其中：每个设备下列出支持的属性及当前值，如完整设备名、支持的精度、缓存大小等。

## 核心代码

``` python
import openvino as ov
core = ov.Core()
for device in core.available_devices:
    print(device)
    for prop in core.get_property(device, "SUPPORTED_PROPERTIES"):
        try:
            print("   ", prop, core.get_property(device, prop))
        except Exception:
            pass
```

其中：先取设备列表，再用 `SUPPORTED_PROPERTIES` 获取属性名，逐个读取。部分属性只在特定状态下可读，需要捕获异常。

## 用途

| 目的       | 看什么                                                            |
| -------- | -------------------------------------------------------------- |
| 确认设备出现   | `available_devices`，见 [常见安装报错](1850_Tools_OV_InstallErrors.md) |
| 确认设备型号   | `FULL_DEVICE_NAME`                                             |
| 了解支持的精度  | `OPTIMIZATION_CAPABILITIES`                                    |
| 选择可设置的属性 | 见 [属性查询与设置](1877_Tools_OV_Properties.md)                       |

表说明：该示例相当于设备的“体检报告”。

## Reference

  - [Hello Query Device
    Sample](https://docs.openvino.ai/2025/get-started/learn-openvino/openvino-samples/hello-query-device.html)
