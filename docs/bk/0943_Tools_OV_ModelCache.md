-----

| Title     | Tools OV ModelCache                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:50Z`                                |
| Updated @ | `2026-12-02T10:45:50Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/943) |

-----

# 模型缓存

`compile_model()` 要做设备相关的图优化和内核编译，对 GPU、NPU 这类设备可能要几秒到几十秒。\*\*模型缓存（Model
Caching）\*\*把编译结果自动导出到磁盘，下次用同一个模型、设备和配置编译时直接加载，跳过编译，显著缩短应用启动时间。只需要设置一个属性
`cache_dir`。缓存的底层是设备的导出 / 导入能力，手动导出 blob 的做法和这套能力的演进见
[Blob](0183_Tools_OV_CompileTool.md)。

## 开启缓存

``` python
import openvino as ov
import openvino.properties as props

core = ov.Core()
core.set_property({props.cache_dir: "./model_cache"})      # 开启缓存
compiled = core.compile_model(model="model.xml", device_name="GPU")
```

``` cpp
ov::Core core;
core.set_property(ov::cache_dir("./model_cache"));
auto compiled = core.compile_model("model.xml", "GPU");
```

其中：

  - `cache_dir` 是 `Core` 的属性，设置后后续所有 `compile_model` 都会走缓存逻辑；也可以只在某次
    `compile_model` 的配置里传 `{"CACHE_DIR": "./model_cache"}`。
  - 第一次编译会**略慢**，因为要把编译结果写成文件；之后同样的模型、设备、配置再次编译，直接从缓存加载。
  - 缓存文件：GPU 是 `.cl_cache`，CPU 等是 `.blob`，都放在 `cache_dir` 目录里。
  - 不是所有设备都支持导入 / 导出。不支持的设备**不会报错**，只是照常编译，拿不到加速。

<!-- end list -->

``` mermaid
flowchart LR
    A[compile_model] --> B{cache_dir 里有对应缓存吗}
    B -->|有| C[导入 blob 跳过编译]
    B -->|没有| D[正常编译]
    D --> E[导出到 cache_dir]
    C --> F[CompiledModel]
    E --> F
```

图中：命中缓存时走上面的路径，只做导入；没有命中就正常编译一次，再把结果写入缓存，下次就命中了。缓存的命中键由模型、设备、编译配置等共同决定，任何一项变化都会重新编译。

## 提前判断设备是否支持

``` python
import openvino.properties.device as device

supported = "EXPORT_IMPORT" in core.get_property("GPU", device.capabilities)
```

设备的 `capabilities` 里有 `EXPORT_IMPORT` 才说明它支持缓存。

## 让加载更快的两个小技巧

  - **一步编译**：直接 `core.compile_model(model="model.xml",
    device_name="GPU")`，省掉单独的 `read_model`；官方说明在没有显式预处理时这是更优的写法。
  - **缓存 + 一步编译**：两者叠加后，总加载时间最短，因为 `read_model` 这步在命中缓存时也被省掉了。

## 无权重缓存：`CACHE_MODE`

``` python
config = {"CACHE_MODE": "OPTIMIZE_SIZE"}
compiled = core.compile_model(model="model.xml", device_name="GPU", config=config)
```

  - `OPTIMIZE_SIZE`：缓存文件**不含权重**，加载时从原模型文件读取权重，缓存体积小很多，加载稍慢。
  - `OPTIMIZE_SPEED`（**默认值**）：缓存里包含完整权重，体积大，加载更快，且自包含。官方源码里还说明：这个默认行为可以被
    `ENABLE_WEIGHTLESS` 属性覆盖。
  - 官方文档当前写明：这个属性目前只有 **GPU 插件**支持，并且模型格式必须是 IR，路径要指向 `.xml` 文件而不是
    `.bin`。
  - 编译过程中被变换过的权重不适合无权重缓存，这部分仍会存进缓存；常见的变换会在加载时自动复现。

## 缓存加密

缓存里有模型结构和权重，模型需要保护时可以加密：

``` python
import base64

def encrypt(src: bytes):
    return base64.b64encode(src)       # 示例，生产里请换成真正的加密算法

def decrypt(src: bytes):
    return base64.b64decode(src)

config = {"CACHE_ENCRYPTION_CALLBACKS": [encrypt, decrypt]}
compiled = core.compile_model(model="model.xml", device_name="CPU", config=config)
```

其中：

  - `CACHE_ENCRYPTION_CALLBACKS` 是一对回调（加密、解密），写入缓存时调用加密，读取缓存时调用解密；目前只能在
    `compile_model` 的配置里传，不能设成 `Core` 的属性。
  - 目前只有 **CPU 和 GPU 插件**支持；其他插件上设置它既不会加密，也不影响性能。
  - GPU 上：`CACHE_MODE` 为 `OPTIMIZE_SIZE` 时只加密模型结构，权重不在缓存里；为
    `OPTIMIZE_SPEED` 时权重也会被加密，需要和权重等大的额外磁盘空间，并可能带来解密所需的内存开销。
  - 示例里的 base64 只是编码，不是加密；真实场景要用可靠的加密库和妥善的密钥管理。

## 什么时候有用，什么时候没用

| 场景               | 效果                                                                                             |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| 同一台机器上反复启动同一个模型  | 效果好：只有第一次编译，之后直接加载                                                                             |
| GPU / NPU（编译耗时长） | 收益最大；CPU 编译本来就快，收益相对小                                                                          |
| 模型每次都不一样，或配置经常变  | 没用：每次都未命中，还要多花写缓存的时间                                                                           |
| 应用没有磁盘写权限        | 不能用缓存，可考虑别的缩短首次推理的办法（见下）                                                                       |
| 编译环境和部署环境分离      | 手动 `export_model` / `import_model` 导出的 blob 可以脱离原模型文件搬走，见 [Blob](0183_Tools_OV_CompileTool.md) |

表中：缓存是「同机反复运行」的省心方案；跨机器部署用手动导出的 blob 更合适，blob 来源不可信时要像对待可执行文件一样校验。

其他降低首次推理延迟的办法（来自官方的延迟优化文档）：

  - 首次推理延迟包含模型加载和编译；CPU 的加载通常最快，其他加速器编译更慢但推理可能更快。
  - 默认用内存映射读取模型文件（`ov::enable_mmap`）：多数情况下更好，但模型在可移动或网络磁盘上时反而可能增加延迟，可以把它设为
    `False`。
  - 用 [AUTO](0578_Tools_OV_OPs_PluginScheduling.md) 设备：先在 CPU
    上开始推理，等加速器编译好再无缝切过去。

## 在 benchmark\_app 里试

``` bash
benchmark_app -m model.xml -d GPU -cdir cache    # 第一次：编译并写缓存
benchmark_app -m model.xml -d GPU -cdir cache    # 第二次：看 Compile model took 是否明显变短
```

两次对比 `Compile model took`，就能直观看到缓存的收益，见
[benchmark\_app](0934_Tools_OV_BenchmarkApp.md)。

## Reference

  - [Model Caching
    Overview](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/optimizing-latency/model-caching-overview.html)
  - [Optimizing for
    Latency](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/optimizing-latency.html)
  - [OpenVINO Release
    Notes 2026.4](https://github.com/openvinotoolkit/openvino/releases/tag/2026.4.0)
