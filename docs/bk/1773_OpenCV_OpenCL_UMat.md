-----

| Title     | OpenCV OpenCL UMat                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:07:00Z`                                 |
| Updated @ | `2026-12-08T08:10:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1773) |

-----

# UMat 内存模型

`UMat` 是 OpenCV 的“可能在设备上”的矩阵：数据可以放在 OpenCL
设备内存里，只在需要时才同步到主机。理解它的内存模型，才能避免“用了
UMat
反而更慢”的常见陷阱。源码：`modules/core/src/ocl.cpp`（`OpenCLAllocator`）、`umatrix.cpp`、`include/opencv2/core/mat.hpp`（`UMatData`）。架构见
[OpenCL 架构](1772_OpenCV_OpenCL_Architecture.md)。

## 结构

``` mermaid
flowchart LR
    U["UMat (头: rows/cols/step/offset)"] --> D["UMatData (共享的数据块)"]
    D --> H["host 指针 data (可能为空)"]
    D --> C["handle: cl_mem / SVM 指针"]
    D --> F["flags: COPY_ON_MAP / HOST_COPY_OBSOLETE / DEVICE_COPY_OBSOLETE / ..."]
    D --> A["allocator: OpenCLAllocator"]
```

图中：和 `Mat` 一样，`UMat` 只是“头”，数据块 `UMatData` 被多个 UMat 共享（引用计数）；`handle`
是设备缓冲区；`data` 是主机副本（懒创建）；`flags` 记录哪一侧的数据是最新的。

`UMatData::MemoryFlag`（`mat.hpp`）：

| 标志                               | 含义                                        |
| -------------------------------- | ----------------------------------------- |
| `COPY_ON_MAP`                    | 设备不能直接映射（独显）：需要访问主机视图时拷贝；否则（核显/统一内存）映射零拷贝 |
| `HOST_COPY_OBSOLETE`             | 主机数据已过时（设备上更新过）                           |
| `DEVICE_COPY_OBSOLETE`           | 设备数据已过时（主机上更新过）                           |
| `TEMP_UMAT` / `TEMP_COPIED_UMAT` | 临时 UMat，由用户内存包装而来                         |
| `USER_ALLOCATED`                 | 数据由用户分配                                   |
| `DEVICE_MEM_MAPPED`              | 设备内存当前被映射到主机                              |
| `ASYNC_CLEANUP`                  | 异步清理                                      |

创建时：`OpenCLAllocator::allocate` 把新 `UMatData` 标为
`markHostCopyObsolete(true)`——即“设备有数据，主机还没有”。

## Mat 与 UMat 互转

``` cpp
cv::Mat m = ...;
cv::UMat u = m.getUMat(cv::ACCESS_READ);       // Mat → UMat：包装/上传
cv::UMat u2; m.copyTo(u2);                     // 拷贝上传
cv::Mat back = u.getMat(cv::ACCESS_READ);      // UMat → Mat：映射或下载
u.copyTo(back);                                // 拷贝下载
```

`getMat()` 触发 `map`：

  - 如果 `COPY_ON_MAP`（独显）：把设备数据拷贝到主机副本（`clEnqueueReadBuffer[Rect]`），之后
    `unmap` 若以写方式访问则拷贝回去；
  - 如果不是（核显/统一内存）：`clEnqueueMapBuffer` 直接映射，无拷贝，`unmap` 时解除映射。

**最重要的性能原则：UMat 之间的运算链不要夹杂 `getMat()`**。一个流水线 `UMat → blur → resize →
cvtColor → UMat` 全程留在设备上；中间一旦 `getMat()` 就是一次同步和（独显上的）整图传输。

## 是映射还是拷贝：getBestFlags

分配时，`getBestFlags` 决定：

``` cpp
if (usageFlags & USAGE_ALLOCATE_HOST_MEMORY) createFlags |= CL_MEM_ALLOC_HOST_PTR;
if (!isOpenCLCopyingForced() &&
    (isOpenCLMapForced() || (dev.hostUnifiedMemory() || dev.isIntel())))   // Apple 上不对 Intel 特判
    flags0 = 0;                    // 映射：零拷贝
else
    flags0 = UMatData::COPY_ON_MAP; // 拷贝
```

即：设备声明主机统一内存（`CL_DEVICE_HOST_UNIFIED_MEMORY`）或是 Intel
设备时，采用映射；独显采用拷贝。环境变量可以强制：`OPENCV_OPENCL_BUFFER_FORCE_MAPPING`（强制映射）、`OPENCV_OPENCL_BUFFER_FORCE_COPYING`（强制拷贝）。UMat
构造时可用
`UMatUsageFlags`：`USAGE_DEFAULT`、`USAGE_ALLOCATE_HOST_MEMORY`、`USAGE_ALLOCATE_DEVICE_MEMORY`、`USAGE_ALLOCATE_SHARED_MEMORY`。

## 缓冲区池

频繁分配/释放 `cl_mem` 开销大（驱动调用、可能触发同步）。OpenCLAllocator
维护**缓冲池**：释放的缓冲区先留在池里，下次同尺寸范围的分配直接复用。

  - 普通缓冲池 `OPENCV_OPENCL_BUFFERPOOL_LIMIT`、主机指针缓冲池
    `OPENCV_OPENCL_HOST_PTR_BUFFERPOOL_LIMIT`、SVM 缓冲池
    `OPENCV_OPENCL_SVM_BUFFERPOOL_LIMIT`——限制池中保留的总字节数；
  - **默认值**（`ocl.cpp`）：Intel 设备上默认 `1 << 27`（128 MB），其他设备默认
    **0（不缓存）**——即非 Intel 设备默认每次释放都真正释放。如果你的 GPU
    程序在循环里频繁创建同尺寸 `UMat`，设置较大的池上限可以显著减少分配开销；
  - 池里的内存仍占设备显存，注意总量。

代码里可以通过
`cv::ocl::getOpenCLAllocator()->getBufferPoolController()`（`MatAllocator::getBufferPoolController(id)`）查询与修改，或者读取
`getOpenCLAllocatorStatistics()` 查看分配统计。

## 主机内存 USE\_HOST\_PTR

把已有主机内存包装为 UMat（`Mat::getUMat` 对用户内存）时，可能用 `CL_MEM_USE_HOST_PTR`，由
`OPENCV_OPENCL_ENABLE_MEM_USE_HOST_PTR` 与对齐要求
`OPENCV_OPENCL_ALIGNMENT_MEM_USE_HOST_PTR`
控制；不满足对齐要求时回退为拷贝。核显上这样可以实现真正的零拷贝，但要求主机缓冲区按设备要求对齐（OpenCV
自己分配的 64 字节对齐缓冲通常满足）。

## SVM

共享虚拟内存（Shared Virtual Memory，OpenCL 2.0）允许主机与设备共享同一指针。OpenCV 在
`HAVE_OPENCL_SVM` 下支持：

  - 能力查询 `svm::getSVMCapabilitites(ctx)`：`coarse-grain
    buffer`、`fine-grain buffer`、`fine-grain system`；
  - 开关：默认尝试使用；`OPENCV_OPENCL_SVM_DISABLE`（全局禁用）、`OPENCV_OPENCL_SVM_DISABLE_UMAT_USAGE`、`OPENCV_OPENCL_SVM_FORCE_UMAT_USAGE`、`OPENCV_OPENCL_SVM_CAPABILITIES_MASK`（屏蔽某些能力）；
  - 分配逻辑：若 `ctx.useSVM() && svm::useSVM(usageFlags)` 且设备支持，从 **SVM
    缓冲池**分配；若支持 *fine-grain
    system*，甚至可以直接把用户指针（`u->origdata`）当作设备可见内存，不拷贝；
  - 不同能力下主机访问规则不同（coarse-grain 需要显式 map/unmap，fine-grain 不需要），OpenCV 封装在
    `map/unmap` 中。

## 访问与同步

  - OpenCL 队列默认是顺序的，但 kernel 入队是**异步**的：`k.run(..., sync=false)`
    立即返回；`UMat::getMat`、`copyTo(Mat)` 等读取主机数据的操作会等待队列完成；
  - 需要显式等待：`cv::ocl::finish()`（等待默认队列），性能测量时必须在计时前后调用（测试框架的
    `OCL_TEST_CYCLE` 内部就是 `safeFinish()`，见
    [多后端测试](1784_OpenCV_Test_MultiBackend.md)）；
  - 线程安全：`UMatData` 的访问由 `UMatDataAutoLock` 保护；同一 `UMat`
    同时被多个线程写入仍然是未定义行为。

## 常见陷阱

| 问题          | 原因与对策                                                                                 |
| ----------- | ------------------------------------------------------------------------------------- |
| 用了 UMat 反而慢 | 循环里反复 `getMat` / `imshow`；每个操作之间同步；对小图而言 kernel 启动开销大于收益                              |
| 第一次调用很慢     | 编译 kernel（源码在线编译，毫秒到秒级），见 [kernel 构建](1775_OpenCV_OpenCL_KernelBuild.md)；预热一次         |
| 显存占用持续增长    | 缓冲池保留；调小 `OPENCV_OPENCL_BUFFERPOOL_LIMIT`，或及时释放 UMat                                  |
| 结果在主机上读到旧数据 | 直接访问 `UMat` 的主机指针（不通过 `getMat`）；或自己的 kernel 没有 `finish`                               |
| 互操作         | 与应用自己的 `cl_mem` 之间用 `ocl::convertFromBuffer`、`ocl::convertFromImage`、`UMat::handle()` |

## Reference

  - `modules/core/src/ocl.cpp`（`OpenCLAllocator`、`getBestFlags`、`OpenCLBufferPoolImpl`）
  - `modules/core/include/opencv2/core/mat.hpp`（`UMatData`）、`opencv2/core/opencl/opencl_svm.hpp`
