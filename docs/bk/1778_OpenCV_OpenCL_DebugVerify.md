-----

| Title     | OpenCV OpenCL DebugVerify                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:07:41Z`                                 |
| Updated @ | `2026-12-08T08:11:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1778) |

-----

# 性能剖析、调试与精度对齐

OpenCL 路径出问题时往往“静默回退”或“结果略有不同”，需要一套专门的排查办法。本文覆盖三件事：怎么测 kernel 耗时、怎么调试
kernel、怎么验证与 CPU 结果一致。前置：[分派](1774_OpenCV_OpenCL_Dispatch.md)、[kernel
构建](1775_OpenCV_OpenCL_KernelBuild.md)。

## 性能剖析

### 在代码里测

``` cpp
cv::ocl::Kernel k("KF", cv::ocl::core::arithm_oclsrc, opts);
...
int64 ns = k.runProfiling(2, globalsize, NULL);        // 同步执行并返回 kernel 耗时（纳秒）
```

`Kernel::runProfiling` 使用带 profiling 的队列事件，得到的是**纯 kernel
执行时间**，不含主机调度；整体流水线耗时用
`cv::ocl::Timer`（`start()` / `stop()` / `durationNS()`）或在主机侧用
`cv::TickMeter`，**前后必须调用 `cv::ocl::finish()`**，否则测到的只是入队时间：

``` cpp
cv::ocl::finish();
cv::TickMeter tm; tm.start();
for (int i = 0; i < 100; i++) cv::GaussianBlur(usrc, udst, cv::Size(5,5), 0);
cv::ocl::finish();           // 等所有 kernel 完成
tm.stop();
```

### 常见误区

| 误区              | 说明                                                                               |
| --------------- | -------------------------------------------------------------------------------- |
| 把第一次调用算进来       | 第一次包含在线编译 kernel（见 [kernel 构建](1775_OpenCV_OpenCL_KernelBuild.md)）与设备预热，要先预热几次再测 |
| 忘记 `finish`     | kernel 异步执行，计时偏小得多                                                               |
| 把上传/下载算进 kernel | `getMat()`、`copyTo(Mat)` 的开销要单独统计；独显上往往大于 kernel 本身                              |
| 小图结论外推到大图       | 小图受 launch 开销限制，大图才受带宽限制，两者结论不同                                                  |
| 忽略频率与功耗状态       | 笔记本核显/独显在省电状态下频率低；固定性能模式后测                                                       |

### 看清 OpenCV 内部做了什么

  - 日志级别：`OPENCV_LOG_LEVEL=INFO`（或 `DEBUG`、`VERBOSE`）会输出 OpenCL
    初始化、设备选择（`OpenCL: reuse context@... for
    configuration`）、program 编译与缓存命中等信息；
  - 编译时打开 `CV_OPENCL_SHOW_BUILD_OPTIONS`（源码里 `CV_LOG_INFO "OpenCL
    program 'module/name' options:..."`）可看每个 kernel 的完整 `-D` 选项；
  - `CV_OPENCL_RUN_VERBOSE`：每次调用打印走的是 OpenCL 还是 plain（见
    [分派](1774_OpenCV_OpenCL_Dispatch.md)）；
  - `OPENCV_OPENCL_RAISE_ERROR=1`：OpenCL API 出错时抛异常而不是静默；
  - 厂商工具抓 trace：Intel GPA、NVIDIA Nsight Systems、AMD RGP，可以看到每个 kernel
    的耗时、占用率、内存吞吐，并确认有没有多余的上传/下载；
  - `opencv_perf_*` 中以 `OCL_PERF_TEST_P` 写的测试已包含 `finish` 与预热，见
    [性能测试](1783_OpenCV_PerfTest_Writing.md)。

## 调试 kernel

OpenCL 调试比 CPU 困难得多。OpenCV 开发里常用的手段：

1.  **先让它编译过**：编译失败时 `ocl::Kernel::empty()` 为真，算子静默回退；设置
    `OPENCV_OPENCL_ABORT_ON_BUILD_ERROR=1`
    让进程中止，并把驱动给出的编译日志打印出来（`OPENCV_LOG_LEVEL`
    至少 `INFO`）；编译日志里的行号对应 **`cl2cpp` 处理后的源码**（注释和空行已去掉），对照时要注意；
2.  **改变编译选项**：用 `OPENCV_OPENCL_BUILD_EXTRA_OPTIONS` 追加选项，如
    `-cl-opt-disable`（关闭优化，更容易定位问题）、`-g`（部分驱动生成调试信息）；
3.  **printf**：OpenCL 1.2 的 `printf` 可在 kernel 里用，输出到主机 stdout；用 `if
    (get_global_id(0) == 0 && get_global_id(1) == 0)` 限制只有一个线程打印；
4.  **缩小范围**：写一个最小的 `UMat` 输入（如 8×8 渐变图），逐步检查输出；用 `Mat` 的 CPU
    结果做对照，逐像素找第一个不一致的位置，通常能暴露越界、边界处理或偏移的错误；
5.  **覆盖 ROI 与偏移**：很多 bug 只在 UMat 是子矩阵（`offset != 0`、`step !=
    cols*elemSize`）时出现。OpenCV 测试用 `randomSubMat` 随机生成带边框的
    ROI（见下一节）专门覆盖这类错误；
6.  **模拟器**：Oclgrind 之类的 OpenCL 设备模拟器（独立开源工具，通过 ICD 作为一个 OpenCL
    平台加载），可以检测越界访问、数据竞争、未初始化读取，适合排查“只在某些设备上出错”的
    bug。用法：安装后设置 `OPENCV_OPENCL_DEVICE=` 指向该平台名（注意默认只选
    GPU，需要显式指定设备类型，见
    [架构篇](1772_OpenCV_OpenCL_Architecture.md)）；
7.  **换设备交叉验证**：同一份 kernel 在 Intel、NVIDIA、AMD
    上跑，结果不一致通常说明有未定义行为（未同步的局部内存、依赖
    warp 大小、越界读）；
8.  **强制回退对照**：`cv::ocl::setUseOpenCL(false)` 得到 CPU 结果，与 OpenCL
    结果比较（下一节的测试范式）。

## 与 CPU 结果对齐

OpenCV 的 OpenCL 测试范式（`modules/imgproc/test/ocl/test_filters.cpp`）：

``` cpp
OCL_TEST_P(LaplacianTest, Accuracy)
{
    for (int j = 0; j < test_loop_times; j++)
    {
        random_roi();                                    // 随机尺寸 + 随机边框的 ROI（含 offset != 0 的情形）
        OCL_OFF(cv::Laplacian(src_roi, dst_roi, -1, ksize, scale, 10, borderType));   // Mat + 关 OpenCL
        OCL_ON(cv::Laplacian(usrc_roi, udst_roi, -1, ksize, scale, 10, borderType));  // UMat + 开 OpenCL
        Near();                                          // 比较
    }
}
```

关键设计：

  - `OCL_OFF(...)` 展开为 `cv::ocl::setUseOpenCL(false); ...`，`OCL_ON(...)`
    对应打开；同一个函数分别在 CPU（Mat）与 OpenCL（UMat）上运行；
  - `TEST_DECLARE_INPUT_PARAMETER(src)` 声明
    `src`、`src_roi`、`usrc`、`usrc_roi` 四个量：完整矩阵与 ROI，Mat 与 UMat
    各一份；
  - `OCL_EXPECT_MATS_NEAR(dst, eps)`：不仅比较 ROI 内部（`checkNorm2(dst_roi,
    udst_roi) <= eps`），还用掩码比较 **ROI 外的整个缓冲区**——验证 kernel **没有越界写**到 ROI
    之外；
  - 阈值：整数类型允许误差 1（`Near(1, false)`），浮点用相对误差
    `1e-6`（`OCL_EXPECT_MATS_NEAR_RELATIVE`）。

### 为什么结果不会逐位相同

| 来源     | 说明                                                                                                                       |
| ------ | ------------------------------------------------------------------------------------------------------------------------ |
| 浮点融合乘加 | OpenCL 的 `mad()` 或编译器 `-cl-mad-enable` 可能用 FMA，CPU 路径未必；FMA 只舍入一次                                                        |
| 求和顺序   | 并行规约的顺序与 CPU 串行不同，浮点结果有 ulp 级差异；整数无差异                                                                                    |
| 取整模式   | `convert_uchar_sat_rte` 与 `cvRound` 在 0.5 边界上的取整规则；OpenCV 的 kernel 用 `convert_*_sat` 并在定点实现里与 CPU 对齐（如 `resizeLN` 的整数权重） |
| 超越函数   | `native_sin`、`sqrt` 的精度因设备而异                                                                                             |
| 双精度    | 设备无 `cl_khr_fp64` 时，算子 `return false` 回退，不会降精度偷偷运行；但 `wdepth` 会降到 `CV_32F` 的情形（见 `ocl_arithm_op`）要留意                     |

### 对齐步骤

1.  首选**整数/定点实现**与 CPU 完全一致（如 resize 的定点权重由主机预计算后传入 kernel）；
2.  浮点算子设定合理的容差：绝对误差用于范围固定的数据，相对误差用于动态范围大的数据；
3.  用多种尺寸（1、奇数、不是向量宽度整数倍、很大）和 ROI 偏移测试，覆盖向量化与边界；
4.  在 Intel、NVIDIA、AMD 以及（若涉及）移动 GPU 上各跑一次；
5.  容差写进测试，不要放宽到掩盖真正的 bug：先检查差异的**分布**（只在边缘？只在某类型？）判断是舍入还是逻辑错误。

## half / fp16

  - OpenCV 有 `CV_16F` 类型和转换 kernel `core/src/opencl/halfconvert.cl`；设备支持
    `cl_khr_fp16` 才能在 kernel 里直接用 `half`，否则用 `vload_half`/`vstore_half`
    做存储格式转换、计算仍在 `float`；
  - 测试里有 `OCL_ALL_DEPTHS_16F`（含 `CV_16F`）的深度集合，用于覆盖半精度路径；
  - 半精度结果与 CPU 比较要使用更大的容差（10 位尾数，约 1e-3 相对误差），并注意中间累加最好用 `float`。

## 排查清单

  - [ ] 确认 OpenCL 真的在跑（日志/`VERBOSE` 宏）
  - [ ] 在 `OPENCV_OPENCL_CACHE_ENABLE=0` 或新缓存目录下复现（排除旧缓存二进制）
  - [ ] `OPENCV_OPENCL_ABORT_ON_BUILD_ERROR=1` 看编译错误
  - [ ] 最小输入 + 逐像素对比 CPU 结果
  - [ ] 覆盖 ROI/偏移/奇数尺寸
  - [ ] 多设备交叉验证
  - [ ] 检查是否有越界写（测试中的 ROI 外比较）

## Reference

  - `modules/ts/include/opencv2/ts/ocl_test.hpp`、`modules/imgproc/test/ocl/test_filters.cpp`
  - `modules/core/src/ocl.cpp`（`Kernel::runProfiling`、`Timer`）
  - [Oclgrind](https://github.com/jrprice/Oclgrind)
