-----

| Title     | Tools OV BenchmarkApp                                 |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:42Z`                                |
| Updated @ | `2026-12-02T10:45:42Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/937) |

-----

# benchmark\_app

`benchmark_app` 是 OpenVINO
自带的基准测试命令行工具：给它一个模型和一个设备，它用随机数据（或你给的图片）反复推理一段时间，最后报告**延迟**和**吞吐量**。`pip
install openvino` 之后就有 Python 版；C++ 版要自己编译，两者参数基本一致。官方示例（如
`hello_classification`）自己也说：只是 API 演示，**测性能请用这个工具**。测量方法和对比时的注意事项见
[基准与对比方法](0935_Tools_OV_Benchmark.md)。

## 最小用法

``` bash
benchmark_app -m model.xml                       # 默认：CPU，吞吐量优先，约 60 秒
benchmark_app -m model.xml -d GPU -hint latency  # 在 GPU 上测延迟
benchmark_app -m model.onnx -d AUTO              # ONNX 也能直接测，AUTO 自动选设备
```

  - `-m` 支持 IR（`.xml`）、ONNX（`.onnx`），也可以是导出的编译后模型（`.blob`，见
    [Blob](0183_Tools_OV_CompileTool.md)）。C++ 版还支持
    TensorFlow、TFLite、PaddlePaddle、PyTorch 格式。
  - 没有 `-i` 时自动生成随机输入；`-i` 可以是图片、文件夹或二进制 / npy 文件，也可以按输入名分别指定。
  - 默认在 CPU 上运行一段预设时长；用 `-niter`（迭代次数）或 `-t`（秒）改；两个都给，则两个条件都满足后才停。
  - 运行的 11 个步骤会逐步打印：读模型、编译、查询最优运行参数、创建请求、测量、输出统计。

## 输出怎么看

``` text
[Step 7/11] Loading the model to the device
[ INFO ] Compile model took 974.64 ms
[Step 8/11] Querying optimal runtime parameters
[ INFO ]   NUM_STREAMS: 2
[ INFO ]   OPTIMAL_NUMBER_OF_INFER_REQUESTS: 2
[ INFO ]   PERFORMANCE_HINT: PerformanceMode.LATENCY
[Step 10/11] Measuring performance (Start inference asynchronously, 2 inference requests, limits: 60000 ms duration)
[ INFO ] First inference took 38.41 ms
[ INFO ] Count:        5380 iterations
[ INFO ] Duration:     60036.78 ms
[ INFO ] Latency:
[ INFO ]    Median:     22.04 ms
[ INFO ]    Average:    22.09 ms
[ INFO ]    Min:        20.78 ms
[ INFO ]    Max:        33.51 ms
[ INFO ] Throughput:   89.61 FPS
```

（取自官方文档的示例输出。）

其中：

  - `Compile model took`：编译到设备花的时间，包含图优化，是模型加载的冷启动成本，换成 `-cdir`
    缓存后会明显缩短，见 [模型缓存](0938_Tools_OV_ModelCache.md)。
  - `NUM_STREAMS`、`OPTIMAL_NUMBER_OF_INFER_REQUESTS`：性能提示（hint）为这个模型和设备选出的并行流数和推荐请求数。
  - `First inference took`：第一次推理耗时，通常比稳态慢（初始化、内存分配），所以它**不计入**后面的统计。
  - `Count` / `Duration`：实际完成的迭代数和总时长；`Throughput` ≈ 迭代数 × 批大小 ÷ 时长，单位
    FPS。
  - `Latency`：中位数（Median）、平均、最小、最大。注意这里是并行请求下单个请求的耗时，不等于只发一个请求时的延迟。
  - 平均延迟低于 1 ms 时，控制台改用微秒显示；CSV / JSON 报告仍用毫秒。

## 常用参数

| 参数                                            | 作用                    | 说明                                                                  |
| --------------------------------------------- | --------------------- | ------------------------------------------------------------------- |
| `-d <设备>`                                     | 指定设备                  | `CPU`（默认）、`GPU`、`NPU`、`AUTO`、`HETERO:GPU,CPU` 等                     |
| `-hint`                                       | 性能提示                  | `throughput`（工具默认）、`latency`、`cumulative_throughput`、`none`         |
| `-api sync/async`                             | 同步或异步                 | 提示为 throughput 时默认异步，为 latency 时默认同步                                |
| `-nireq`                                      | 并行推理请求数               | 越大吞吐越高、延迟越高，默认由设备自动决定                                               |
| `-nstreams` / `-nthreads`                     | 手动设置流数 / 线程数          | 要先 `-hint none`，否则会被提示覆盖                                            |
| `-b`                                          | 批大小                   | 默认取模型自身的批大小                                                         |
| `-shape` / `-data_shape`                      | 改输入形状 / 动态形状时给出实际形状序列 | 动态维度用 `?`、`-1` 或 `下界..上界`                                           |
| `-infer_precision`                            | 推理精度                  | 如 `bf16`、`f16`、`f32`；可按设备写 `CPU:bf16,GPU:f32`                       |
| `-cdir`                                       | 开启模型缓存目录              | 对比有缓存和没缓存的编译时间                                                      |
| `-niter` / `-t` / `-max_irate`                | 迭代次数 / 时长 / 最大推理帧率    | 限制帧率可以更准确地测功耗                                                       |
| `-pc`、`-pcsort`                               | 打印逐层性能计数器             | 找热点算子，见 [性能分析工具](0580_Tools_OV_Profiling.md)                        |
| `-report_type`、`-report_folder`、`-json_stats` | 输出统计报告                | `no_counters`、`average_counters`、`detailed_counters`；默认 CSV，可改 JSON |
| `-exec_graph_path`                            | 导出编译后的执行图             | 看融合、重排之后真正执行的图，见 [算子融合](0563_Tools_OV_MO_Fusion.md)                 |
| `-latency_percentile`                         | 延迟报告的百分位              | 范围 1 到 100，默认 50（中位数）                                               |
| `-dump_config` / `-load_config`               | 保存 / 载入 JSON 配置       | 方便复现一次测试，命令行参数优先级更高                                                 |
| `-extensions`                                 | 加载含自定义算子的库            | 见 [自定义算子](0941_Tools_OV_CustomOp.md)                                |

表中：日常用得最多的是前五行；`-hint` 与 `-nstreams` 互斥使用，要先关掉提示再手动调。

## 延迟模式与吞吐量模式

``` bash
benchmark_app -m model.xml -d CPU -hint latency
benchmark_app -m model.xml -d CPU -hint throughput
benchmark_app -m model.xml -d CPU -hint none -nstreams 1   # 模拟没有提示的旧行为
```

  - **latency**：减少并行流数，让一个请求用尽可能多的资源，追求单次最快；适合自动驾驶、交互式应用。
  - **throughput**：把设备喂满，尽可能多的流和请求并行，追求每秒处理量；适合多路视频、批处理。GPU 上还会自动选批大小。
  - 注意：库里的默认值和工具的默认值**不同**。`compile_model` 不带提示时默认是延迟优先，而
    `benchmark_app` 不写 `-hint` 时用吞吐量优先；做对比时务必显式写出 `-hint`。
  - 原理和更多参数见 [异步推理与多流](0937_Tools_OV_AsyncInfer.md)。

## 逐层性能与执行图

``` bash
benchmark_app -m model.xml -d CPU -hint latency -pc -report_type average_counters -report_folder out -exec_graph_path exec.xml
```

  - `-pc`：在控制台打印每个算子的执行时间；`-pcsort sort` 按耗时排序，便于找热点。
  - `-report_type average_counters`：把平均逐层耗时写进
    `out/benchmark_average_counters_report.csv`。
  - `-exec_graph_path`：导出的是**编译之后**的图，里面能看到哪些算子被融合了、插入了哪些重排节点，和
    [布局重排](0565_Tools_OV_MO_Layout.md)、[GPU
    Reorder](0529_Tools_OV_OPs_GPUImpl_Reorder.md) 互相印证。

## 动态形状与预处理

``` bash
benchmark_app -m model.xml -shape "[?,3,224,224]" -data_shape "[1,3,224,224][4,3,224,224]"
benchmark_app -m model.xml -i test.jpg --mean_values [123.7,116.3,103.5] --scale_values [58.4,57.1,57.4]
```

  - 模型有动态维度、又没给图片时，必须用 `-data_shape`
    给出一组实际形状，工具会轮流使用；动态模型默认把填充输入的时间也算进测量循环（`-inference_only`
    默认关闭），静态模型默认只填充一次。
  - 官方示例默认按 BGR 通道顺序读图；训练时是 RGB 的模型要自己处理通道顺序，见 [OpenVINO
    优化](0509_Tools_OV_Optimizations.md) 的预处理部分。
  - `--mean_values` / `--scale_values` 会额外加预处理步骤，影响性能，也可能引入类型转换。

## 常见问题

  - **结果波动大**：关闭省电模式、避免热降频、测量时不要同时跑别的负载；多跑几次取中位数。
  - **GPU / NPU 不在列表里**：多半是驱动没装好，见 [安装与环境配置](0931_Tools_OV_Install.md)。
  - **MULTI 设备**：官方说明里 MULTI 现在只是 AUTO 的一个映射，要用多设备并行吞吐请用 `AUTO` 配合
    `cumulative_throughput`。
  - **只想看编译时间**：加 `-cdir cache` 跑两次，第二次的 `Compile model took` 会明显变短。

## Reference

  - [Benchmark
    Tool（官方文档）](https://docs.openvino.ai/2026/get-started/learn-openvino/openvino-samples/benchmark-tool.html)
  - [Benchmark Python Tool（源码
    README）](https://github.com/openvinotoolkit/openvino/tree/master/tools/benchmark_tool)
  - [High-level Performance
    Hints](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/high-level-performance-hints.html)
  - [Performance
    Benchmarks（官方基准数据）](https://docs.openvino.ai/2026/about-openvino/performance-benchmarks.html)
