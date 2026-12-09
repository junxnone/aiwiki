-----

| Title     | Tools OV GPUCustomKernel                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:56:17Z`                                 |
| Updated @ | `2026-12-09T10:56:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1953) |

-----

# GPU 自定义内核

要让自定义算子在 GPU 上执行，需要提供一个 OpenCL 内核，并用 XML 配置文件描述它与算子的对应关系。

## 构成

| 文件                 | 作用                  |
| ------------------ | ------------------- |
| `my_kernel.cl`     | OpenCL C 源码，实现计算    |
| `custom_layer.xml` | 声明算子名、输入输出、参数与工作组配置 |

表说明：配置文件把 OpenVINO 的算子映射到内核及其参数。

## 内核示例

``` c
__kernel void scale(__global const float* in, __global float* out, float factor, int n) {
    int i = get_global_id(0);
    if (i < n) out[i] = in[i] * factor;
}
```

其中：每个工作项处理一个元素，`factor` 与 `n` 由配置传入。

## 使用

``` python
core.set_property("GPU", {"CONFIG_FILE": "custom_layer.xml"})
compiled = core.compile_model("model.xml", "GPU")
```

其中：`CONFIG_FILE` 让 GPU 插件加载自定义内核的配置。属性名与配置格式见官方“GPU custom kernel”说明。

## 注意

  - 内核正确性、对齐与性能由开发者负责。
  - 动态形状下，内核参数的传递方式有限制，见 [GPU 动态形状](1938_Tools_OV_GPUDynamic.md)。
  - 配套的算子定义见 [自定义算子](0948_Tools_OV_CustomOp.md)，插件内部内核见 [GPU
    Impl](0531_Tools_OV_OPs_GPUImpl.md)。

## Reference

  - [Custom GPU
    Operations](https://docs.openvino.ai/2025/documentation/openvino-extensibility/custom-gpu-operations.html)
