-----

| Title     | Tools OV Benchmark                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:44Z`                                |
| Updated @ | `2026-12-02T10:47:00Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/938) |

-----

# 基准与对比方法

性能数字只有在「测的是同一件事、条件相同、统计可靠」时才能比较。本文整理用 OpenVINO
做基准测试和对比时的方法：该测什么指标、怎么排除干扰、怎么公平地比较设备
/ 精度 / 版本 / 框架，以及结果怎么报告。工具用法见
[benchmark\_app](0937_Tools_OV_BenchmarkApp.md)，找热点见
[性能分析工具](0580_Tools_OV_Profiling.md)。

## 先定义要测什么

| 指标                              | 含义                 | 什么场景关心                                          |
| ------------------------------- | ------------------ | ----------------------------------------------- |
| 延迟（latency）                     | 一个请求从提交到拿到结果的时间    | 交互式、实时控制，一次只处理一个输入                              |
| 吞吐量（throughput）                 | 单位时间处理的样本数，常用 FPS  | 多路视频、批处理、服务端                                    |
| 首次推理延迟（first-inference latency） | 含模型加载、编译在内的第一次推理耗时 | 模型只用一次，或每次用完就卸载                                 |
| 编译 / 加载时间                       | `compile_model` 耗时 | 应用启动、模型切换，见 [模型缓存](0943_Tools_OV_ModelCache.md) |
| 内存占用                            | 编译和运行时的峰值内存        | 边缘设备、同时跑多个模型                                    |
| 功耗 / 能效                         | 每次推理的能耗            | 移动、嵌入式；用 `-max_irate` 限帧率更利于测量                  |

表中：前两项是最常用的，且**通常此消彼长**：官方文档指出，并行请求数会影响推理性能，同时执行的推理任务越多，延迟越高（多路 CPU 的
NUMA 节点、多 tile GPU 这类带子设备的硬件可以在保持延迟的同时提高吞吐，是例外）。所以对比前必须先说清楚「测的是延迟还是吞吐」。

两者的关系可以用排队论里的 Little 定律粗略估算：

$$ L=\\lambda,W $$

其中：

  - $L$：系统里同时在途的请求数，对应 `benchmark_app` 里的 `-nireq`（并行推理请求数）
  - $\\lambda$：吞吐量，单位为请求数每秒
  - $W$：平均延迟，单位为秒

由此：吞吐量 $\\lambda=L/W$。并行请求数 $L$ 增加，吞吐量会增加，直到设备饱和；饱和后 $\\lambda$
不再增加，再加请求只会让 $W$ 变大。选 `-hint throughput`
就是让运行时去找这个刚好饱和的 $L$。

## 公平对比的清单

``` mermaid
flowchart LR
    A[定义指标] --> B[固定变量]
    B --> C[预热]
    C --> D[多次测量]
    D --> E[统计]
    E --> F[完整报告条件]
```

图中：从左到右是一次可信基准测试的步骤；任何一步缺失，结果就可能不可复现或不可比。

### 固定变量

对比两个东西时，**只允许变一个因素**，其余全部固定：

  - **模型和输入**：同一个模型、同一组输入形状；动态形状要用同一个 `-data_shape` 序列；输入用真实数据还是随机数据要一致。
  - **精度**：FP32、FP16、BF16、INT8 的速度不同，也影响精度；用 `-infer_precision`
    显式指定，不要依赖默认值。对比量化前后时，同时报告精度，见
    [NNCF](0451_Tools_OV_NNCF.md)、[INT8 模型](0182_Tools_OV_INT8Model.md)。
  - **设备和配置**：显式写 `-d`；性能提示显式写 `-hint`（库里默认是延迟优先，`benchmark_app`
    默认是吞吐量优先，两者不一样）；批大小、流数、线程数都要记录。
  - **同步还是异步**：`-api sync` 和 `-api async` 的结果含义不同，不能混比。
  - **环境**：同一台机器、同一份驱动和 OpenVINO 版本；关闭省电模式；避免热降频和后台负载；测 GPU / NPU
    时电源模式要一致。

### 预热和稳态

  - 第一次推理包含初始化和内存分配，明显偏慢。`benchmark_app` 会单独报告 `First
    inference`，并且不把它计入延迟统计。
  - 自己写测试程序时，先跑若干次预热再开始计时；预热次数以延迟稳定为准。
  - 编译时间和稳态推理分开报告：CPU 的模型加载通常最快，GPU / NPU 编译更慢但推理可能更快；首次推理很重要的场景可以用 AUTO
    先在 CPU 上起步，见 [AUTO / HETERO /
    MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。

### 多次测量与统计

  - 单次测量没有意义，至少重复多次（不同进程各跑一遍），记录中位数和分布。
  - 延迟用**中位数**和**高百分位**（如
    p95、p99，`-latency_percentile`）描述，不要只看平均；平均值会被偶发的慢请求拉高。
  - 衡量稳定性用变异系数：

$$ \\mathrm{CV}=\\frac{\\sigma}{\\mu} $$

其中：

  - $\\mu$：多次测量结果的均值

  - $\\sigma$：这些结果的标准差

  - $\\mathrm{CV}$ 越小越稳定，经验上超过百分之几就应该先检查环境干扰，再下结论

  - 加速比用基线耗时除以新耗时：

$$ S=\\frac{T\_{base}}{T\_{new}} $$

其中：

  - $T\_{base}$：基线的延迟（或单位样本耗时）
  - $T\_{new}$：对比对象的延迟
  - $S\>1$ 表示更快。比较吞吐量时反过来：$S=\\lambda\_{new}/\\lambda\_{base}$。差异落在
    $\\mathrm{CV}$ 范围之内时，不要说有加速。

## 测量的边界：只测模型，还是端到端

| 边界    | 包含                                                            | 用途                                                                                |
| ----- | ------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 仅模型推理 | 只有 `infer()`（`benchmark_app` 的默认视角，`-inference_only` 下输入只填一次） | 比较设备、精度、模型结构、OpenVINO 版本                                                          |
| 含预处理  | 加上缩放、颜色转换、归一化                                                 | 评估 `PrePostProcessor` 把预处理放进模型的收益，见 [OpenVINO 优化](0509_Tools_OV_Optimizations.md) |
| 端到端   | 读取输入、预处理、推理、后处理、结果输出                                          | 评估真实应用，瓶颈常常不在模型                                                                   |

表中：和别的框架对比时，两边的边界必须一致；只拿 OpenVINO 的「仅模型」数字去比另一个框架的「端到端」数字，是最常见的不公平对比。

## 对比什么，怎么对比

  - **设备之间**：同模型、同精度、同提示，分别用 `-d CPU`、`-d GPU`、`-d NPU`。同时报告吞吐和延迟，因为 GPU
    往往吞吐高、NPU 往往能效高。
  - **精度之间**：`-infer_precision f32` 对 `f16`、`bf16`；INT8 要用 NNCF
    量化后的模型，并附上精度指标（准确率、mAP 等）。
  - **OpenVINO 版本之间**：用 `-dump_config`
    保存每次的参数，保证两个版本跑的是同一份配置；注意新版本里默认值可能变化。
  - **优化前后**：一次只改一项（比如先开 `-hint throughput`，再加批，再量化），每一项记录收益；见 [OpenVINO
    优化](0509_Tools_OV_Optimizations.md)。
  - **动态与静态形状**：动态形状常有额外开销，对比时给动态维度加上界，见 [静态 Shape vs 动态
    Shape](0581_Tools_OV_InputShape.md)。

## 报告里要写什么

一份可复现的结果至少包含：

1.  硬件：CPU / GPU / NPU 型号、内存、驱动版本、操作系统。
2.  软件：OpenVINO 版本（`openvino.__version__`）、`benchmark_app` 的完整命令行。
3.  模型：来源、输入形状、精度、是否量化。
4.  配置：设备、提示、同步 / 异步、请求数、流数、线程数、批大小、是否开缓存。
5.  结果：指标种类、重复次数、中位数、百分位、波动（CV）。
6.  异常：测量过程中的降频、其他负载、错误。

用 `-report_type` 加 `-report_folder` 导出 CSV / JSON，用 `-dump_config`
保存配置，可以把大部分信息自动留档。

## 常见误区

  - 只看平均延迟，忽略长尾。
  - 把「编译时间」混进或漏出推理时间。
  - 用默认提示去比：不同版本、不同工具的默认提示不同。
  - GPU 上第一次推理含 kernel 编译，没有预热就得出「GPU 更慢」的结论。
  - 吞吐量模式下的「延迟」是并行请求下的单请求耗时，不等于单发请求的延迟。
  - 官方的
    [性能基准](https://docs.openvino.ai/2026/about-openvino/performance-benchmarks.html)
    是在固定配置下测得，不能直接外推到自己的机器和模型。

## Reference

  - [High-level Performance
    Hints](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/high-level-performance-hints.html)
  - [Optimizing for
    Latency](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/optimizing-latency.html)
  - [Optimizing for
    Throughput](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/optimizing-throughput.html)
  - [Benchmark
    Tool](https://docs.openvino.ai/2026/get-started/learn-openvino/openvino-samples/benchmark-tool.html)
  - [Performance
    Benchmarks](https://docs.openvino.ai/2026/about-openvino/performance-benchmarks.html)
