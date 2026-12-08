-----

| Title     | OpenCV OpenCL KernelTuning                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:07:33Z`                                 |
| Updated @ | `2026-12-08T08:11:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1777) |

-----

# kernel 调优

kernel 写对只是第一步。GPU 上性能差异常达数倍，取决于工作组划分、访存模式、局部内存使用与设备特性。本文结合 OpenCV
的做法梳理调优手段。先读 [Kernel
解析](1776_OpenCV_OpenCL_KernelWalkthrough.md)。

## 先测量

  - `ocl::Kernel::runProfiling(dims, global,
    local)`：同步运行并返回执行时间（纳秒），内部基于
    OpenCL 事件；`ocl::Timer` 也可用；
  - 整体计时前后调用 `cv::ocl::finish()`（OpenCV 的 OCL 测试宏就是这样做的，见
    [多后端测试](1784_OpenCV_Test_MultiBackend.md)）；
  - 厂商工具：Intel GPA/VTune GPU Profiling、NVIDIA Nsight、AMD Radeon GPU
    Profiler；
  - 对照 Roofline：先判断 kernel 是带宽受限还是计算受限（见
    [Roofline](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)），多数图像
    kernel 是带宽受限。

## work-group 大小与 occupancy

  - **工作组大小**（`localsize`）影响并行度与资源占用。OpenCV 的做法是：多数逐元素 kernel 传 `NULL`，由
    `Kernel::run` 用默认值（2 维 256×8，1 维 64）并向上取整全局大小；需要局部内存或同步的
    kernel（gemm、规约、boxFilter）显式指定 `localsize`；
  - 规约的 `WGS` 来自 `dev.maxWorkGroupSize()`，并取不超过它的 2 的幂
    `WGS2_ALIGNED`；gemm 则根据最大工作组大小选 `block_size`（32/16/8/1）；
  - 选择原则：大小为设备 SIMD 宽度（warp/wavefront/子组：NVIDIA 32、AMD 32 或 64、Intel
    8/16/32）的整数倍；太小浪费硬件，太大使每个线程可用寄存器/局部内存变少，**occupancy（同时驻留的线程数）下降**；
  - 可用
    `kernel.workGroupSize()`、`kernel.preferedWorkGroupSizeMultiple()`（API
    名字里确实少一个 r）、`compileWorkGroupSize()`、`localMemSize()` 查询 kernel
    在该设备上的属性（对应
    `clGetKernelWorkGroupInfo`）；`OPENCV_OPENCL_DEVICE_MAX_WORK_GROUP_SIZE`
    可强制限制；
  - 工作项总数要足够多以隐藏延迟：数千以上；图像很小时，kernel 启动开销（几十微秒）会盖过计算，这也是
    `OCL_PERFORMANCE_CHECK` 存在的原因，见
    [分派](1774_OpenCV_OpenCL_Dispatch.md)。

## 向量化加载与访存合并

GPU 的内存事务以 32/64/128 字节为单位，同一波（warp）里相邻线程访问**相邻地址**才能合并成少量事务。

  - **向量类型**：一个工作项一次处理 `kercn` 个相邻元素（`uchar4`、`float2` 等），`kercn` 来自
    `ocl::predictOptimalVectorWidth(...)`：

<!-- end list -->

``` cpp
int vectorWidths[] = { d.preferredVectorWidthChar(), d.preferredVectorWidthChar(),
    d.preferredVectorWidthShort(), d.preferredVectorWidthShort(),
    d.preferredVectorWidthInt(), d.preferredVectorWidthFloat(),
    d.preferredVectorWidthDouble(), d.preferredVectorWidthHalf() };
if (vectorWidths[0] == 1) {              // 设备声称不用向量
    vectorWidths[CV_8U] = vectorWidths[CV_8S] = 4;   // 启发式
    vectorWidths[CV_16U] = ... = 2; vectorWidths[CV_32S] = ... = 1;
}
```

`checkOptimalVectorWidth` 还要求**所有参与的 UMat
的列数、偏移、步长**都能被该宽度整除（否则退到较小的宽度），因为向量加载要求对齐到向量大小；

  - 3 通道图像向量宽度是 3 的情形不对齐，用 `vload3/vstore3`（专门的宏），或者把 `kercn` 取为 1；
  - 全局内存访问用 `uchar*` + 手算偏移后再强转，要保证指针对齐到访问的向量大小，否则某些设备（ARM Mali
    等）会产生未对齐访问错误；
  - 内存布局：行主序下，让 `get_global_id(0)` 对应列（连续方向），这样同一波的相邻线程访问相邻地址；如果映射反了（0
    号维对应行），访问会变成步幅访问，带宽急剧下降；
  - 一个工作项处理多行（`rowsPerWI`）可以复用已读取的数据与地址计算。

## 局部内存与 bank conflict

局部内存（`__local`）是工作组内共享的片上存储，速度接近寄存器，适合：

  - **复用**：窗口类算子（滤波：`boxFilter.cl` 的
    `sumOfCols[LOCAL_SIZE_X]`）、分块矩阵乘（`gemm.cl` 的
    `a_local`、`b_local`）；
  - **规约**（`reduce.cl` 的 `localmem[WGS2_ALIGNED]` 树形规约）；
  - **重排**：转置时先写到局部内存再按列读出（`transpose.cl`）。

使用要点：

1.  搬入局部内存用合并访问，之后 `barrier(CLK_LOCAL_MEM_FENCE)` 再读；`barrier`
    必须被**所有工作项**执行（不能放在只有部分线程进入的分支里，否则死锁或未定义）；
2.  **bank conflict**：局部内存分成若干 bank（通常 32 个，每个 4 字节宽），同一波里多个线程访问同一 bank
    的不同地址会串行。典型例子是按列访问二维数组：行跨度恰好是 bank 数倍数时所有线程落入同一 bank。解决办法是**把行跨度加
    1（padding）**。`gemm.cl` 里的 `LOCAL_SIZE_ODD` 就是这个目的（名字表明跨度为奇数）；
3.  容量有限（常见 16–64 KB/组）：用得多会降低 occupancy；用 `kernel.localMemSize()` 查看；
4.  规约中 `WGS2_ALIGNED` 取 2 的幂，使树形规约的每一步线程恰好减半。

## 分支发散与循环展开

  - 同一波的线程若走不同分支，两个分支会**串行执行**（发散）。写法上：用
    `select()`、三目运算与饱和函数（`clamp`、`min`、`max`）代替
    `if`；边界处理把“多数线程走快路径”，少数线程走边界路径；
  - OpenCV 的做法：把可预知的分支变成**编译期宏**（`#ifdef BORDER_REPLICATE`、`#if defined
    INTER_LINEAR`），让每个 `-D` 组合里没有运行期分支；
  - `if (x < cols)` 这样的越界检查是不可避免的，但发散只发生在最后一个工作组；
  - **循环展开**：对编译期已知的小循环（核大小、`rowsPerWI`），用 `#pragma unroll` 或把核大小作为 `-D
    KERNEL_SIZE_X=`，让编译器完全展开，减少地址计算和分支；
  - 提前计算（预计算坐标表、权重表）把整数运算从内循环移走，见 `resizeLN`；
  - **浮点**：`mad()`（融合乘加）、`native_*` 快速函数在精度可接受时更快；注意它们会改变结果，见
    [验证](1778_OpenCV_OpenCL_DebugVerify.md)。

## 设备差异

OpenCV 通过 `Device` 的属性与 `-D` 宏对设备做适配：

| 设备                                   | OpenCV 的处理                                                                                                                                                                                                                               |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Intel GPU（核显）                        | 编译选项自动加 `-D INTEL_DEVICE`；`rowsPerWI = 4`；默认启用缓冲池（128 MB）；设备被视为主机统一内存，UMat 默认映射而非拷贝；**Intel 子组扩展**（`cl_intel_subgroups`）用于 `intel_gemm.cl`，`ocl_gemm` 里用 `dev.intelSubgroupsSupport()` 检测（该接口已标记为 deprecated，推荐用 `isExtensionSupported`） |
| AMD                                  | 自动加 `-D AMD_DEVICE`；浮点 64 位扩展是 `cl_amd_fp64`（`arithm.cl` 里 `#ifdef cl_amd_fp64`）；有 `clBLAS`/`clFFT` 的运行时封装（`opencl_clblas.cpp`、`opencl_clfft.cpp`），见 `ocl_gemm_amdblas`                                                                  |
| NVIDIA                               | 使用 `cl_khr_fp64`；独显，UMat 默认走拷贝（`COPY_ON_MAP`），所以要避免主机/设备往返                                                                                                                                                                               |
| ARM Mali、移动 GPU                      | 许多设备的 `preferredVectorWidth` 报告为 1，OpenCV 用启发式（8 位取 4、16 位取 2）；注意不对齐访问、局部内存很小/慢（某些移动 GPU 把局部内存映射到全局内存，用它反而更慢）；`OPENCV_OPENCL_DEVICE_MAX_WORK_GROUP_SIZE` 可用于规避驱动问题                                                                       |
| CPU 型 OpenCL（PoCL、Intel CPU runtime） | 向量宽度与 SIMD 对应；GPU 优化手段（局部内存）未必有利；默认不被选中，见 [架构篇](1772_OpenCV_OpenCL_Architecture.md)                                                                                                                                                      |

设备相关的代码分支原则：优先用
**能力检测**（`isExtensionSupported`、`doubleFPConfig()`）而不是厂商判断；厂商判断（`isIntel()`）用于参数与策略（如
`rowsPerWI`），不用于正确性。

## 调优流程

``` mermaid
flowchart TD
    A[测量基线: runProfiling + 带宽估算] --> B{"带宽受限?"}
    B -- 是 --> C["向量化 kercn / 合并访存 / 一个工作项多行 / 减少重复读(局部内存)"]
    B -- 否 --> D["减少分支 / 循环展开 / mad / 预计算"]
    C --> E[复测]
    D --> E
    E --> F{"提升足够?"}
    F -- 否 --> G["换 work-group 大小 / 检查 occupancy / bank conflict"]
    G --> E
    F -- 是 --> H["多设备验证 + 精度验证"]
```

图中：每轮只改一个因素并复测；带宽受限与计算受限的优化手段不同；最后一定在多个设备（不同厂商、核显与独显）上验证，并核对精度。

## 常见错误

| 错误                      | 后果                                                                                    |
| ----------------------- | ------------------------------------------------------------------------------------- |
| `barrier` 放在条件分支里       | 死锁或结果错误                                                                               |
| 假设 warp 大小为 32 并省略同步    | 在 AMD/Intel 上出错                                                                       |
| 局部内存数组大小用运行期变量          | 不合法；用 `-D` 常量                                                                         |
| 越界检查遗漏                  | 向上取整的 global size 导致越界写，尤其是 ROI 子矩阵（测试里要覆盖，见 [验证](1778_OpenCV_OpenCL_DebugVerify.md)） |
| 在一个 kernel 里写入多种类型的指针别名 | 对齐/严格别名问题                                                                             |

## Reference

  - `modules/core/src/ocl.cpp`（`predictOptimalVectorWidth`、`checkOptimalVectorWidth`、`Kernel::run`）
  - `modules/core/src/opencl/reduce.cl`、`gemm.cl`、`modules/imgproc/src/opencl/boxFilter.cl`
  - [OpenCL Programming Guide](https://www.khronos.org/opencl/)
