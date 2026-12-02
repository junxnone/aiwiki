-----

| Title     | Tools OV Debug                                        |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-01-29T01:47:14Z`                                |
| Updated @ | `2026-12-02T10:48:17Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/527) |

-----

# OpenVINO Debug

排查 OpenVINO
的精度、性能和图优化问题，有两类手段：**不用重新编译**的（读执行图、逐层性能计数器、取中间层输出、日志回调、Profiler），和**需要带调试能力编译**的（用环境变量打印、转储中间张量、序列化图）。先用前一类，不够再用后一类。性能热点怎么找见
[性能分析工具](0580_Tools_OV_Profiling.md)，基准测试见
[benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。

## 先选手段

| 想知道什么          | 不用重新编译的办法                                            | 需要调试编译（`ENABLE_DEBUG_CAPS`）                                |
| -------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| 哪个算子慢          | `benchmark_app -pc`，逐层计数器                            | `OV_CPU_SUMMARY_PERF`、`OV_CPU_AVERAGE_COUNTERS`（CPU）       |
| 编译后图长什么样、融合了什么 | `benchmark_app -exec_graph_path`                     | `OV_CPU_EXEC_GRAPH_PATH`、`OV_GPU_DUMP_GRAPHS_PATH`         |
| 结果为什么不对        | `model.add_outputs()` 取中间层输出，对比 CPU 和 GPU            | 转储每层输入输出张量（`OV_CPU_BLOB_DUMP_*`、`OV_GPU_DUMP_TENSORS_*`）   |
| 执行流程、选了哪个内核    | 看 `INFERENCE_PRECISION_HINT`、`EXECUTION_DEVICES` 等属性 | `OV_CPU_VERBOSE`、`OV_VERBOSE`（GPU）                         |
| 哪一步图变换改坏了      | 无                                                    | `OV_CPU_DUMP_IR`、`OV_CPU_DISABLE`（CPU）                     |
| 精度问题出在哪个精度     | 编译时改 `INFERENCE_PRECISION_HINT` 对比                   | `OV_CPU_INFER_PRC_POS_PATTERN`、`OV_GPU_FORCE_FP32_LAYER_*` |

表中：左边的办法在任何发布版里都能用；右边的环境变量只在**用 `-DENABLE_DEBUG_CAPS=ON`
编译**的版本里有效，发布版默认关闭。

## 不用重新编译的办法

### add\_outputs()：取中间层的值

``` python
import openvino as ov

core = ov.Core()
model = core.read_model(model_path)

nodes = model.get_ordered_ops()
model.add_outputs([node.output(0) for node in nodes[-10:]])     # 例如：把最后 10 个算子的输出也变成模型输出

cpu = core.compile_model(model, "CPU")
gpu = core.compile_model(model, "GPU")
r_cpu, r_gpu = cpu(inputs), gpu(inputs)                          # 逐层对比两个设备的结果
```

其中：

  - `get_ordered_ops()` 按拓扑序列出所有算子；`add_outputs` 把指定的输出端口追加成模型的输出。
  - 设备间逐层对比，先找出**第一个**出现差异的层，再看它的类型和精度，比从最终输出倒推高效得多。
  - 加了输出之后，编译器不能再把这些层融合掉，所以此时的性能和融合情况与原模型不同，只用于定位精度，不要用来测性能。

### benchmark\_app：计数器和执行图

``` bash
benchmark_app -m model.xml -d CPU -hint latency -pc -pcsort sort -exec_graph_path exec.xml
```

  - `-pc` 打印每个算子的执行时间，`-pcsort sort` 按耗时排序。
  - `exec.xml` 是编译后的图，能看到融合结果和插入的重排（Reorder）节点，对照
    [算子融合](0563_Tools_OV_MO_Fusion.md)、[布局重排](0565_Tools_OV_MO_Layout.md)。

### 日志和 Profiler

  - 可以设置日志回调接收 OpenVINO 的日志：C++ 里有 `ov::util::set_log_callback`，官方示例
    `hello_classification` 就用它把日志接到自己的输出里。
  - **ITT / VTune**：OpenVINO 支持 Intel Instrumentation and Tracing
    Technology，把 CPU、GPU、NPU 的执行放进同一个 VTune Profiler 时间线（2026.4 起 NPU
    也支持）。
  - CPU 的 oneDNN 日志可以用 `ONEDNN_VERBOSE=1` 打开，GPU 的驱动问题见官方的 GPU 驱动排错文档。

## 带调试能力编译

按官方文档编译，加上 `-DENABLE_DEBUG_CAPS=ON`。例如构建 Python wheel：

``` bash
mkdir build && cd build
cmake -DENABLE_PYTHON=ON -DENABLE_WHEEL=ON -DENABLE_DEBUG_CAPS=ON -G "Visual Studio 17 2022" ..
cmake --build . --config Release --verbose -j14
```

其中：`ENABLE_DEBUG_CAPS` 打开插件里的调试功能，Release 配置也可以带它；`ENABLE_WHEEL` 生成可以
`pip install` 的包。调试功能由环境变量控制，运行应用（或 `benchmark_app`）前设置即可。

### CPU 插件

| 环境变量                                                                                                                                     | 作用                                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `OV_CPU_VERBOSE=<级别>`                                                                                                                    | 跟踪节点执行，打印实现者（cpu、dnnl、参考实现）、节点类型和算法、输入输出的精度布局形状、融合的节点、耗时。级别 1 只有可执行节点，2 加上输入输出节点，3 再加编译阶段执行的常量路径节点；数字写两遍（如 `11`）得到彩色输出 |
| `OV_CPU_SUMMARY_PERF=1`                                                                                                                  | 模型销毁时打印每个节点的耗时汇总                                                                                                       |
| `OV_CPU_AVERAGE_COUNTERS=<文件>`                                                                                                           | 多次推理的平均计数器，可看到执行过的节点和原语类型                                                                                              |
| `OV_CPU_BLOB_DUMP_DIR`、`OV_CPU_BLOB_DUMP_FORMAT`、`OV_CPU_BLOB_DUMP_NODE_NAME`、`OV_CPU_BLOB_DUMP_NODE_TYPE`、`OV_CPU_BLOB_DUMP_NODE_PORTS` | 转储节点的输入输出张量；`NODE_NAME` 可以用正则（如 `.+layer2.+`），`NODE_PORTS` 选输入、输出或全部，`FORMAT` 可选 `TEXT`。张量很大，注意磁盘                      |
| `OV_CPU_EXEC_GRAPH_PATH=<文件>`                                                                                                            | 序列化执行图，看完整的结构和节点的生产者、消费者                                                                                               |
| `OV_CPU_DUMP_IR="transformations dir=路径 formats=svg,xml,dot"`                                                                            | 在每个变换阶段序列化 IR，看哪一步改变了图                                                                                                 |
| `OV_CPU_DISABLE="transformations=common,preLpt,lpt,postLpt,snippets,specific"`                                                           | 关闭指定组的图变换，用来隔离是哪一类变换造成崩溃或错误结果                                                                                          |
| `OV_CPU_DEBUG_LOG`                                                                                                                       | 打开带源码位置的 `[ DEBUG ]` 日志，可过滤，也可作为断点                                                                                     |
| `OV_CPU_INFER_PRC_POS_PATTERN`                                                                                                           | 对匹配的节点覆盖推理精度，用于定位精度问题                                                                                                  |
| `OV_CPU_MAX_ISA`、`ONEDNN_MAX_CPU_ISA`                                                                                                    | 在高指令集的机器上限制 ISA 分发（如 `AVX2`），重现低指令集上的行为；前者管 OpenVINO 自己的内核，后者管 oneDNN，要都设才能全部生效                                        |
| `OV_CPU_MEMORY_STATISTICS_PATH=<文件>.csv`                                                                                                 | 导出每个编译后模型的内存使用统计                                                                                                       |

``` bat
set OV_CPU_VERBOSE=11
set OV_CPU_BLOB_DUMP_DIR=dump_cpu_blob/
set OV_CPU_BLOB_DUMP_FORMAT=TEXT
set OV_CPU_BLOB_DUMP_NODE_PORTS=ALL
set OV_CPU_BLOB_DUMP_NODE_NAME=.+layer2.+
```

表中：想知道「这一层到底用了哪个内核、选了什么布局」用 `OV_CPU_VERBOSE`；想「对比数值」用 blob
转储；想「找出是哪一步变换惹的祸」用 `OV_CPU_DISABLE` 或
`OV_CPU_DUMP_IR`。算子实现层面的背景见 [OPs CPU
Impl](0534_Tools_OV_OPs_CPUImpl.md)、[Snippets](0576_Tools_OV_OPs_CPUImpl_Snippets.md)。

### GPU 插件

GPU 的调试参数名是 `OV_` 加上对应属性的名字；也可以写成 JSON 配置文件，用 `OV_DEBUG_CONFIG=路径`
指定（环境变量的优先级更高）。`OV_HELP=1` 会打印全部选项。

| 环境变量                                                                                                  | 作用                                                     |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| `OV_VERBOSE=<0到4>`                                                                                    | 日志级别，0 关闭，4 最详细；`OV_GPU_LOG_TO_FILE` 把日志写到文件           |
| `OV_GPU_LIST_LAYERS=1`                                                                                | 打印执行的原语列表（是 `OV_VERBOSE` 日志的子集）                        |
| `OV_GPU_DUMP_TENSORS_PATH=<目录/>`                                                                      | 转储每个原语的输入输出张量，是转储模式的总开关                                |
| `OV_GPU_DUMP_TENSORS`、`OV_GPU_DUMP_LAYER_NAMES`、`OV_GPU_DUMP_ITERATIONS`、`OV_GPU_DUMP_TENSORS_FORMAT` | 选择转储输入、输出或全部，按层名、迭代次数筛选，格式有 `binary`、`text`、`text_raw` |
| `OV_GPU_DUMP_GRAPHS_PATH=<目录>`                                                                        | 保存编译过程中的中间图，排查融合、布局选择等问题                               |
| `OV_GPU_DUMP_SOURCES_PATH=<目录>`                                                                       | 保存每个内核生成的 OpenCL 源码                                    |
| `OV_GPU_FORCE_FP32_LAYER_TYPES`、`OV_GPU_FORCE_FP32_LAYER_NAMES`                                       | 把指定类型 / 名字的层从 FP16 升为 FP32，用来判断精度问题是不是 FP16 造成的        |
| `OV_GPU_VALIDATE_OUTPUT_BUFFER`                                                                       | 检查 FP16 层输出里有没有 inf 和 nan                              |
| `OV_GPU_PRINT_INPUT_DATA_SHAPES`                                                                      | 打印输入张量形状，排查动态形状问题                                      |

``` bat
set OV_VERBOSE=1
set OV_GPU_DUMP_TENSORS_PATH=dump_gpu_tensors/
set OV_GPU_DUMP_LAYER_NAMES=.+layer2.+
```

表中：精度问题先试 `OV_GPU_FORCE_FP32_LAYER_*`；转储的张量可以和 CPU 的结果对比。GPU 里重排节点的来龙去脉见
[GPU Impl Reorder](0529_Tools_OV_OPs_GPUImpl_Reorder.md)。

### NPU 插件

NPU 用日志级别环境变量：

``` bat
set OV_NPU_LOG_LEVEL=LOG_TRACE
```

可选级别从低到高：`LOG_NONE`、`LOG_ERROR`、`LOG_WARNING`、`LOG_INFO`、`LOG_DEBUG`、`LOG_TRACE`。NPU
的编译和驱动行为见 [OPs NPU Impl](0575_Tools_OV_OPs_NPUImpl.md)。

## 一个典型排查流程：GPU 结果和 CPU 不一致

1.  用同一份输入分别在 CPU 和 GPU 上跑，确认输出差异的量级（FP16 本身有误差，先判断是不是超出正常范围）。
2.  用 `add_outputs()` 取中间层，逐层对比，找到第一个出现明显差异的层。
3.  用 `OV_GPU_FORCE_FP32_LAYER_TYPES` / `NAMES` 把可疑层升到
    FP32，看差异是否消失；消失说明是 FP16 精度问题。
4.  用 `OV_GPU_DUMP_GRAPHS_PATH` 看这一层前后做了什么融合和重排；再用
    `OV_GPU_DUMP_TENSORS_PATH` 转储它的输入输出，与 CPU 的 `OV_CPU_BLOB_DUMP_*` 对比。
5.  定位后把最小复现（模型、输入、设备、版本）提到 OpenVINO 的 GitHub issue。

## Reference

  - [CPU
    插件调试能力（源码文档）](https://github.com/openvinotoolkit/openvino/tree/master/src/plugins/intel_cpu/docs/debug_capabilities)
  - [GPU 插件 Debug
    Utils（源码文档）](https://github.com/openvinotoolkit/openvino/blob/master/src/plugins/intel_gpu/docs/gpu_debug_utils.md)
  - [GPU
    驱动排错](https://github.com/openvinotoolkit/openvino/blob/master/src/plugins/intel_gpu/docs/gpu_plugin_driver_troubleshooting.md)
  - [OpenVINO
    构建说明](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build.md)
  - [Benchmark
    Tool](https://docs.openvino.ai/2026/get-started/learn-openvino/openvino-samples/benchmark-tool.html)
