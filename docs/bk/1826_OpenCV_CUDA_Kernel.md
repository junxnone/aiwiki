-----

| Title     | OpenCV CUDA Kernel                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:49:14Z`                                 |
| Updated @ | `2026-12-09T09:27:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1826) |

-----

# CUDA 算子：实现解析、多流与统一内存、优化与 PyTorch 互操作

上一篇 [CUDA 模块：cv::cuda 组成、GpuMat Stream Event 与
cudev](1825_OpenCV_CUDA_Module.md)
讲了模块与基础设施。本文进入「怎样写、怎样快、怎样和别的框架配合」：拆解一个具体算子（`cuda::add`）从公共
API 到 kernel 的全部环节；多流、异步与统一内存；访存合并与共享内存的优化；与 PyTorch 的零拷贝互操作。基于 4.15-dev
主仓库与 opencv\_contrib 的 `cudev`、`cudaarithm`，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## 一个 CUDA 算子的实现解析：cuda::add

### 从 API 到 kernel 的路径

1.  **公共
    API**（`cudaarithm/src/element_operations.cpp`）：`cv::cuda::add(InputArray
    src1, InputArray src2, OutputArray dst, InputArray mask, int dtype,
    Stream& stream)`。没有 CUDA 的构建里，同文件的前半部分是一组 `throw_no_cuda()` 空实现，有
    CUDA 时是真实实现；
2.  **参数整理**（`arithm_op`）：判断两个输入是 `GpuMat` 还是标量（`kind()`，见
    [接口抽象：InputArray、类型系统与
    MatExpr](1800_OpenCV_Core_InputArray.md)）；推导输出深度
    `dtype`；`dst.create(size, type)`；取出 `GpuMat`
    视图；然后按「矩阵与矩阵」或「矩阵与标量」选择函数指针
    `mat_mat_func_t`、`mat_scalar_func_t`（两个函数指针类型在源码里 `typedef` 出来）；
3.  **类型分派**（`cudaarithm/src/cuda/add_mat.cu`）：`addMat(src1, src2, dst,
    mask, scale, stream, op)` 里按 `(src1.depth, dst.depth)` 查一张二维函数表，指向
    `addMat_v1<T, D>` 模板实例（`add_mat.cu` 里对部分类型组合还有利用 `vadd2` 一类
    SIMD-in-a-word 指令的版本 `AddOp2`，一个 32 位字里同时加 2 个 16 位整数）；
4.  **算子主体**：设备函数对象 `AddOp1<T, D>`，`operator()(T a, T b)` 返回
    `saturate_cast<D>(a + b)`；
5.  **调度**：`gridTransformBinary(globPtr<T>(src1), globPtr<T>(src2),
    globPtr<D>(dst), AddOp1<T, D>(), [mask,] stream)`，即 `cudev`
    的网格级二元变换；有掩码时多传一个 `globPtr<uchar>(mask)`；
6.  **内核启动**（`cudev/grid/detail/transform.hpp`）：根据对齐情况选
    `transformSimple` 或 `transformSmart`（见下文）。

### 两个 kernel：transformSimple 与 transformSmart

`DefaultTransformPolicy` 规定：`block_size_x = 32`、`block_size_y = 8`（每个
block 256 个线程）、`shift = 4`（每线程处理 4 个相邻元素）。

  - **`transformSimple`**：最朴素的二维映射，每个线程处理一个元素：`dst(y, x) = op(src(y,
    x))`，`x = blockIdx.x * blockDim.x + threadIdx.x`，`y` 同理，越界线程不工作。一个
    warp（32 个线程）的 `x` 连续，所以访存**天然合并**；
  - **`transformSmart<SHIFT>`**：**向量化**版本：每个线程一次读 `SHIFT` 个元素（用
    `MakeVec<T, SHIFT>::type`，如 `uchar4`、`float4`，一条 128 位或 32
    位的向量加载指令），用 `OpUnroller<SHIFT>` 展开 `SHIFT`
    次运算，一次写回。网格在 $x$ 方向缩小到 `divUp(cols, block.x *
    shift)`；每行末尾不足 `shift` 个元素的部分由单独的标量循环处理（kernel 里 `else` 分支）。

**选择条件**（`TransformDispatcher<true, Policy>::call` 里的 `isAligned`
检查）：`src.data`、`src.step`、`dst.data`、`dst.step` 都要按 `shift *
sizeof(T)` **对齐**才用 `transformSmart`，否则退回 `transformSimple`。这就是为什么
`cudaMallocPitch` 的行对齐（见 K1）与 ROI 的偏移会影响性能：一个从奇数列开始的 ROI 会让指针不再对齐，变成慢路径。

**同步语义**：`call` 里在 `<<<grid, block, 0, stream>>>` 之后检查
`cudaGetLastError()`，若 `stream == 0`（默认流）则
`cudaDeviceSynchronize()`，所以默认流下函数返回时结果已就绪；传自定义流则立即返回。

### 写新算子的步骤

1.  在 contrib 对应模块（或自己的模块）写 `.cu`，用仿函数加 `gridTransform*`（逐元素）或手写
    kernel（有依赖的算子）；
2.  在 `.cpp` 里写公共 API：参数校验（`CV_Assert`、`CV_Check*`）、`create`
    输出、按类型选函数表、传 `Stream`；
3.  没有 CUDA 的分支写 `throw_no_cuda()`；
4.  在 `cudaarithm/test` 一类目录里写精度测试，用 `CUDA_TEST_P` 参数化设备与类型，并与 CPU
    实现对比，见 [多后端测试](1784_OpenCV_Test_MultiBackend.md)；perf
    测试里同时测 CUDA 与 CPU（`CV_PERF_TEST_MAIN_WITH_IMPLS` 里 `"cuda"` 与
    `"plain"` 两种 impl，见 `photo/perf/perf_main.cpp` 的写法）；
5.  打包进 `ocv_define_module`，依赖 `opencv_cudev`。

## 多流 异步 与 统一内存

**多流**：同一个流内的操作按序执行，不同流之间可以并行，也能让**拷贝与计算重叠**。典型的流水线（处理视频帧）：

``` cpp
cv::cuda::Stream s[2];
cv::cuda::HostMem h_src[2], h_dst[2];     // 页锁定
cv::cuda::GpuMat d_src[2], d_dst[2];
for (int i = 0; i < N; ++i) {
    int k = i & 1;
    s[k].waitForCompletion();              // 等该缓冲上一轮用完
    // ...把第 i 帧填进 h_src[k]（CPU）...
    d_src[k].upload(h_src[k], s[k]);       // 异步上传
    cv::cuda::cvtColor(d_src[k], d_dst[k], cv::COLOR_BGR2GRAY, 0, s[k]);
    d_dst[k].download(h_dst[k], s[k]);     // 异步下载
}
```

使用要点：

  - 异步传输只有在主机端内存是**页锁定**时才真正异步（`HostMem` 默认 `PAGE_LOCKED`），否则拷贝在驱动里被同步化；
  - 每个流用独立的输入输出缓冲，避免流之间的数据竞争；
  - 用 `Event` 做依赖：`event.record(streamA)`，`streamB.waitEvent(event)`，让 B
    等 A 的某个阶段完成；
  - **默认流的隐式同步**：旧式默认流（legacy default stream）与所有其他阻塞流同步。OpenCV 的
    `Stream` 构造时可以传非阻塞标志（`cv::cuda::Stream(cudaStreamNonBlocking)` 在
    Python 里是 `cv.cuda_Stream(1)`），使它与默认流并发；
  - **临时缓冲**：算子内部需要的中间 `GpuMat` 用 `BufferPool`（栈式分配，按流记账），避免每次调用
    `cudaMalloc`（它会隐式同步整个设备），见 [CUDA 模块：cv::cuda 组成、GpuMat Stream Event
    与 cudev](1825_OpenCV_CUDA_Module.md)；
  - 计时用 `Event::elapsedTime`，不要用 CPU 计时器对异步调用计时，也不要忘记同步，见
    [性能分析方法](1805_OpenCV_Profile_Method.md)。

**统一内存与零拷贝**：

  - **零拷贝映射内存**：`HostMem::SHARED`（`cudaHostAllocMapped`），GPU
    直接访问主机内存，`HostMem::createGpuMatHeader()` 取得一个
    `GpuMat` 头指向同一块内存，适合集成显卡（共享物理内存）或小量数据，在独立显卡上每次访问都走 PCIe，带宽差；
  - **统一内存（`cudaMallocManaged`）**：OpenCV 默认的 `GpuMat` 分配器用
    `cudaMalloc`/`cudaMallocPitch`，**没有**使用托管内存；需要的话可以实现自己的
    `GpuMat::Allocator`（`allocate`、`free` 两个方法）并
    `GpuMat::setDefaultAllocator` 换成 `cudaMallocManaged`，注意 `step`
    的填写与同步语义（托管内存在 CPU 与 GPU 同时访问时需要同步），并用
    `cudaMemPrefetchAsync` 做预取以获得性能；
  - 超大数据集、显存不够时才值得考虑统一内存（按需换页），否则显式管理的性能更可预测。

## CUDA 算子的优化 访存合并 与 共享内存

GPU 上的图像算子，性能首先取决于**访存**，其次才是算术。优化清单：

| 手段                      | 说明                                                                                             | 在 cudev 里的体现                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **访存合并**（coalescing）    | 一个 warp 的 32 个线程访问连续对齐的地址，会合并成少量内存事务；$x$ 方向连续是关键                                               | `blockDim.x = 32` 对应一个 warp，$x$ 方向连续访问                          |
| **向量化加载**               | 用 `float4`、`uchar4` 一次读 128 位或 32 位，减少指令与事务数                                                   | `transformSmart` 的 `shift = 4`                                  |
| **对齐**                  | 向量化与合并都要求对齐；`cudaMallocPitch` 给每行补齐                                                            | 对齐检查决定走快慢路径                                                     |
| **共享内存**（shared memory） | 一个 block 内线程共享的片上存储，用于数据复用（滤波的邻域、转置的 tile、规约、直方图）                                              | `block/`、`warp/` 原语；`cudaarithm/src/cuda/transpose.cu` 是相关的算子文件 |
| **避免 bank 冲突**          | 共享内存分 32 个 bank，同一 warp 内多个线程访问同 bank 的不同地址会串行化；常见做法是 tile 加 1 列填充                             | 转置的 tile 一般用 `[32][33]`                                         |
| **warp 级原语**            | 用 `__shfl_*` 做 warp 内规约与前缀和，不经过共享内存                                                            | `warp_reduce.hpp`、`warp_shuffle.hpp`                            |
| **占用率（occupancy）**      | 每个 SM 上驻留足够多的 warp 隐藏访存延迟；受寄存器与共享内存用量限制                                                        | 用 `cudaOccupancyMaxPotentialBlockSize` 调                        |
| **融合**                  | 把多个逐元素步骤合到一个 kernel，少一次读写显存                                                                    | `cudev` 的表达式模板（`expr/`）与仿函数组合                                   |
| **减少传输**                | 上传下载是瓶颈，尽量让数据留在 GPU 上，把流水线连成一串 `cv::cuda` 调用                                                   | 见多流一节                                                           |
| **边界处理**                | `cudev` 的 `ptr2d/extrapolation.hpp` 提供 `BrdReplicate`、`BrdReflect101` 等边界适配器，边界判断放在取值层，内核主体不分叉 | `cuda::GaussianFilter` 等                                        |

**分析工具**：`nvprof` 已被取代，用 **Nsight Systems**（时间线，看流重叠与传输）与 **Nsight
Compute**（单个 kernel 的指标：访存吞吐占峰值比例、占用率、warp 停顿原因）；`compute-sanitizer`
检查越界与竞争。判断瓶颈类型的方法同 CPU：先算算术强度，见
[性能分析方法](1805_OpenCV_Profile_Method.md)。

**转置算子的典型优化**：朴素转置的读合并但写不合并（或反之），用 tile：整块读进共享内存（合并读），转置后再合并写；`[32][33]`
的填充消除 bank 冲突。这是共享内存优化的教科书例子（`cudev` 里的 `gridTranspose` 是对应的网格级接口，具体实现请读
`grid/transpose.hpp`）。

## cv::cuda 与 PyTorch 互操作

两个框架都在同一个 CUDA 上下文里（同进程、同设备）时，可以**共享显存指针与流**，不经过主机。

**C++（libtorch）**：

``` cpp
// GpuMat -> Tensor（共享显存；要求 GpuMat 的 step == cols * elemSize 才能当作紧凑张量，
// 否则用 as_strided 或 torch::from_blob 的 strides 参数）
at::Tensor t = torch::from_blob(gmat.data, {gmat.rows, gmat.cols, gmat.channels()},
                {(int64_t)gmat.step, gmat.elemSize(), gmat.elemSize1()},   // 以元素或字节为单位要统一
                torch::TensorOptions().dtype(torch::kUInt8).device(torch::kCUDA));

// Tensor -> GpuMat（共享显存，连续的 HWC）
cv::cuda::GpuMat g(h, w, CV_8UC3, tensor.data_ptr(), w * 3);

// 流同步：让 OpenCV 用 PyTorch 当前的流
cv::cuda::Stream s = cv::cuda::StreamAccessor::wrapStream(at::cuda::getCurrentCUDAStream());
```

（`from_blob` 的 strides 以**元素个数**为单位，上面是示意，实际要把 `step`
除以元素字节数；`GpuMat(rows, cols, type, void* data, size_t
step)` 是外部指针构造函数，见 `cuda.hpp`。）

要点：

1.  **流**：`StreamAccessor::wrapStream(cudaStream_t)` 把 PyTorch 的流包成
    `cv::cuda::Stream`，两边在同一流里按序执行，不需要额外同步；若用不同的流，必须用 `Event` 或
    `cudaStreamSynchronize` 建立依赖，否则会读到未完成的数据；
2.  **所有权**：`GpuMat` 由外部指针构造时**不拥有**内存，张量要比 `GpuMat` 活得长；
3.  **布局**：OpenCV 是 HWC、交织通道，PyTorch 是 NCHW；`GpuMat` 的行有
    pitch（`step`）；要给模型用就需要 `cv::cuda::split` 到 CHW 平面再拼，或在 GPU
    上写一个 permute kernel（`torch` 的 `permute` 是视图，随后 `.contiguous()`
    会发生一次设备内拷贝）；
4.  **类型与归一化**：`convertTo` 到 `CV_32F`、乘 `1/255`，都可以用 `cv::cuda` 在 GPU
    上完成，再交给张量，避免 CPU 往返。

**Python**：

  - 取指针：`gpu_mat.cudaPtr()`、`stream.cudaPtr()`；
  - 由指针创建 `GpuMat`：`cv2.cuda.createGpuMatFromCudaMemory(rows, cols,
    type, ptr, step)` 或 `(size, type, ptr,
    step)`（`modules/python/test/test_cuda.py` 里的 `test_cuda_interop`
    展示了用法）；
  - 包装外部流：`cv2.cuda.wrapStream(ptr)`；创建非阻塞流 `cv2.cuda_Stream(1)`；
  - **DLPack**：`cuda_GpuMat` 提供
    `__dlpack__`，`cv2.cuda_GpuMat.from_dlpack(tensor)`，要求是 CUDA 设备上的 3
    维张量（形状 HWC），二维或多维用 `cuda_GpuMatND`（源码里对不满足条件的情况给出明确的错误信息，如「expects a
    tensor on CUDA device」）。这样 `torch.from_dlpack(gpumat)` 与
    `cv2.cuda_GpuMat.from_dlpack(tensor)` 能在 Python 里零拷贝互转，见 [与
    PyTorch、Eigen 的零拷贝互操作](1803_OpenCV_Core_Interop.md)。

**常见陷阱**：

| 问题                     | 原因与办法                                                                           |
| ---------------------- | ------------------------------------------------------------------------------- |
| 结果偶尔是旧数据               | 两个框架用了不同的流且没同步；统一流或加事件                                                          |
| 显存泄漏                   | 把外部指针包成 `GpuMat` 后又让 OpenCV 释放（它不会）；或相反，循环里反复 `cudaMalloc` 临时缓冲而不用 `BufferPool` |
| 通道顺序不对                 | OpenCV 默认 BGR，模型期望 RGB，在 GPU 上 `cvtColor` 或在张量上翻转通道                             |
| 带 ROI 的 `GpuMat` 当张量崩溃 | ROI 的 `step` 大于行宽，要用 strides 构造张量，或先 `clone()` 成紧凑内存                            |
| 多 GPU                  | 两边都要先 `setDevice`/`torch.cuda.set_device` 到同一个设备                                |

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core/cuda.hpp`、opencv\_contrib
    的
    `modules/cudev/include/opencv2/cudev/grid/transform.hpp`、`grid/detail/transform.hpp`、`modules/cudaarithm/src/element_operations.cpp`、`src/cuda/add_mat.cu`、`modules/python/test/test_cuda.py`、`modules/core/misc/python/pyopencv_cuda.hpp`
  - NVIDIA：CUDA C++ Best Practices
    Guide；PyTorch：`torch::from_blob`、`torch.utils.dlpack`
