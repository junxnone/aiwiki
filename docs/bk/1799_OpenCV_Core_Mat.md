-----

| Title     | OpenCV Core Mat                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:45:50Z`                                 |
| Updated @ | `2026-12-09T09:24:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1799) |

-----

# Mat 内存模型：头与数据分离、step、分配器与 TLS

`Mat` 是 OpenCV
里最基础的数据结构，几乎所有算子都建立在它的内存布局之上。写算子要懂它的布局才能写对指针运算、才能判断什么时候数据被共享、什么时候发生拷贝；做框架级优化要懂它的分配与回收路径。本文基于
4.15-dev
源码（`modules/core/include/opencv2/core/mat.hpp`、`src/matrix.cpp`、`src/alloc.cpp`），讲四件事：头与数据分离及引用计数、`step`
与 ROI 的内存布局、`MatAllocator` 与自定义分配器、`fastMalloc` 与线程局部存储。`Mat` 的使用入门见
[Mat](0473_OpenCV_IO_Mat.md) 与 [OpenCV 数据结构](0364_OpenCV_data.md)，路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## Mat 头与数据分离，引用计数与 UMatData

`Mat` 对象本身只是一个很小的「头」（header），描述怎么解释一块内存；真正的像素存在另一块堆内存里，由 `UMatData` 管理。

| 成员                                | 含义                                                                           |
| --------------------------------- | ---------------------------------------------------------------------------- |
| `flags`                           | 低位是 type（depth + 通道数），高位是魔数 `MAGIC_VAL` 与 `CONTINUOUS_FLAG`、`SUBMATRIX_FLAG` |
| `dims`                            | 维度数，2 表示普通图像，最大 `CV_MAX_DIM`（32）                                             |
| `rows`、`cols`                     | 2 维时的高与宽；`dims > 2` 时为 -1                                                    |
| `data`                            | 指向本 `Mat` 第一个元素的指针                                                           |
| `datastart`、`dataend`、`datalimit` | 底层整块数据的起点，当前视图覆盖的终点，整块数据的上限；用于 ROI 计算与越界检查                                   |
| `allocator`                       | 分配器指针，为空时用默认分配器                                                              |
| `u`                               | 指向 `UMatData`，里面有引用计数、原始指针、大小、标志                                             |
| `size`、`step`                     | 各维大小与字节步长                                                                    |

``` mermaid
flowchart LR
  A["Mat A（头）<br/>data, rows, cols, step"] --> U["UMatData<br/>refcount=2, origdata, size"]
  B["Mat B = A（头，共享）<br/>data, rows, cols, step"] --> U
  U --> M["像素内存块<br/>fastMalloc 分配"]
```

图中两个 `Mat` 头指向同一个 `UMatData` 与同一块像素内存，`refcount` 为 2。

行为规则（来自 `matrix.cpp`）：

  - **拷贝构造与赋值**（`Mat B = A;`）只复制头，并把 `u->refcount` 原子加 1：`Mat::addref()`
    里是 `CV_XADD(&u->refcount, 1)`。没有像素拷贝，所以是 O(1)。
  - **析构或 `release()`**：`CV_XADD(&u->refcount, -1) == 1`
    时（也就是最后一个持有者）才调用 `deallocate()`
    释放数据；然后头里的指针置空。
  - **`clone()` 与 `copyTo()`**：深拷贝，新建数据块。
  - **`create(rows, cols, type)`**：如果当前已经是同样的尺寸和类型，直接返回，不重新分配；否则先
    `release()`，再通过分配器分配。这条「已匹配就复用」的规则是 OpenCV 里输出矩阵复用内存的基础，算子的
    `OutputArray::create` 最终走到这里。
  - **`Mat(rows, cols, type, void* data)`** 这类外部数据构造：`USER_ALLOCATED`
    标志生效，`Mat` 不管理这块内存，数据由调用者保证生命周期。

实践含义：

  - 返回一个局部 `Mat` 是廉价的（只拷贝头）。
  - 修改 `B` 的像素同时会改变 `A`；需要独立副本时必须 `clone()`。
  - 多线程里同时拷贝 `Mat` 头是安全的（引用计数是原子的），但同时写同一块像素是数据竞争，见
    [体系结构：cache、对齐、伪共享与多线程可见性](1786_OpenCV_Prerequisite_Arch.md)。

`UMatData`（`mat.hpp`）里还有 `urefcount`（`UMat` 的引用计数）、`flags`（如
`COPY_ON_MAP`、`HOST_COPY_OBSOLETE`、`DEVICE_COPY_OBSOLETE`、`USER_ALLOCATED`），`Mat`
与 `UMat` 共用这一结构，所以 `Mat` 与 `UMat` 互相转换时能共享设备与主机两份拷贝的状态，见 [UMat
内存模型](1773_OpenCV_OpenCL_UMat.md)。

## step、连续性与子矩阵 ROI

**step** 是「走到下一行（下一维）需要跨过的字节数」，不是元素个数。二维时 `step[0]` 是行步长，`step[1]`
等于一个元素的字节数 `elemSize()`。像素地址：

$$ \\text{addr}(i, j) = \\text{data} + i \\cdot \\text{step}\[0\] + j
\\cdot \\text{step}\[1\] $$

其中：$i$ 为行号，$j$ 为列号，$\\text{data}$ 是 `Mat::data`，$\\text{step}\[0\]$
为行步长字节数，$\\text{step}\[1\]$ 为一个元素的字节数。

**新创建的 `Mat` 是紧凑的**：`StdMatAllocator::allocate` 里按「元素字节数 × 每维大小」依次累乘得到各维
`step`，不加行尾填充。所以 `create` 出来的 `Mat` 满足 `step[0] == cols *
elemSize()`。需要对齐的行起点时，要自己分配带填充的缓冲，再用 `Mat(rows, cols, type,
data, step)` 包装。

**连续性**：`updateContinuityFlag` 检查各维的 `step` 是否正好等于下一维大小乘
`step`（没有间隙）。连续的 `Mat` 可以当成一维数组一次性遍历，这是很多算子的快速路径：

``` cpp
if (src.isContinuous() && dst.isContinuous()) {
    cols *= rows;  rows = 1;   // 整幅图当作一行处理
}
```

**子矩阵（ROI）**：`A(Rect(x, y, w, h))`、`rowRange`、`colRange`
返回的新头与原图共享数据，`data` 指向 ROI 左上角，`step`
保持原图的行步长，所以一般**不连续**，并且 `SUBMATRIX_FLAG`
被置位。`Mat::locateROI(wholeSize, ofs)` 用 `data - datastart` 反推该
ROI 在整幅图里的偏移与整图大小，`adjustROI` 则在整图范围内扩张或收缩 ROI。这两个函数是算子处理边界像素（滤波核超出 ROI
但仍在整图内时可以直接读取邻域）的基础，见 [滤波引擎 FilterEngine
与行列分离实现](1806_OpenCV_ImgProc_Filter.md)。

写算子时的规则：

1.  逐行访问时用 `src.ptr<T>(i)`，不要假设 `step[0] == cols * elemSize`；
2.  连续时合并行，减少外层循环开销；
3.  输出矩阵先 `create`，必要时它会重新分配，所以要在 `create` 之后再取 `data` 指针；
4.  输入输出可能是同一块内存（`src` 与 `dst` 同一个 `Mat`，即原地操作），除非算子声明不支持，要保证读写顺序正确。

## MatAllocator 与自定义内存分配器

`MatAllocator` 是一个抽象类（`mat.hpp`），把「怎么得到一块内存」抽成接口：

| 方法                                                           | 作用                                      |
| ------------------------------------------------------------ | --------------------------------------- |
| `allocate(dims, sizes, type, data, step, flags, usageFlags)` | 新分配（或包装已有内存），返回 `UMatData*`，同时填好 `step` |
| `allocate(UMatData*, accessFlags, usageFlags)`               | 为已有 `UMatData` 补分配（如 `UMat` 在设备上建缓冲）    |
| `deallocate(UMatData*)`                                      | 释放                                      |
| `map` / `unmap`                                              | 映射到主机地址空间                               |
| `upload` / `download` / `copy`                               | 主机与设备之间或设备内部的拷贝                         |
| `getBufferPoolController(id)`                                | 缓冲区池控制器，默认返回一个什么都不做的实现                  |

默认实现是 `StdMatAllocator`（`matrix.cpp`）：用 `fastMalloc` 分配，`deallocate`
时断言引用计数为 0 再 `fastFree`；`USER_ALLOCATED` 的数据不释放。`Mat::create`
里的流程：取 `allocator`（为空就用 `getDefaultAllocator()`），调用
`allocate`；如果自定义分配器抛了异常，则**回退到默认分配器**。

自定义分配器的用途与做法：

  - **用途**：用共享内存、映射内存、页锁定内存或内存池来分配像素，减少拷贝与分配开销；OpenCL 的
    `OpenCLAllocator` 就是一个实现，见 [UMat 内存模型](1773_OpenCV_OpenCL_UMat.md)。
  - **做法**：继承 `MatAllocator`，实现 `allocate` 与 `deallocate`；对单个 `Mat` 设置
    `mat.allocator = &myAllocator;`，在 `create` 前设置；全局替换默认分配器用
    `Mat::setDefaultAllocator(&myAllocator)`。
  - **约束**：`allocate` 必须正确填写 `step`，返回的 `UMatData` 的 `data` 与 `size`
    要有效；释放时 `refcount` 与 `urefcount` 必须为 0；分配器对象的生命周期要覆盖所有使用它的
    `Mat`。

## fastMalloc 对齐与线程局部存储

**fastMalloc / fastFree**（`alloc.cpp`）：

  - 对齐为 `CV_MALLOC_ALIGN`，值为 64 字节（`private.hpp`），正好一个缓存行，也满足 AVX-512
    对齐加载。
  - 有两种实现：平台提供的对齐分配（`posix_memalign`、`memalign`、Windows 的
    `_aligned_malloc`）与手动对齐（多分配一些字节，把指针对齐，并在指针前一个位置存原始指针，释放时取出）。开关由
    `isAlignedAllocationEnabled()` 决定：默认值在「glibc + Linux + 非内存 sanitizer
    + 非 oss-fuzz」的配置下为 `false`（参见源码里关联的 issue 15526 注释），其他情况为
    `true`；环境变量 `OPENCV_ENABLE_MEMALIGN` 可以覆盖，见
    [运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)。无论哪种，返回的地址都是
    64 字节对齐的。
  - 分配失败时抛 `StsNoMem` 的异常（`OutOfMemoryError`）。
  - 为了配合内存检查工具，`OPENCV_ENABLE_MEMORY_SANITIZER` 构建选项会改变一部分内部缓冲的行为，见
    [工程工具：CMake、Git 与调试入门](1788_OpenCV_Prerequisite_Tools.md)。

**线程局部存储**（`core/utils/tls.hpp`、`system.cpp`）：

  - `TLSData<T>`：每个线程各有一份 `T`，`get()` 取当前线程的实例，首次访问时调用
    `createDataInstance` 创建，线程退出时自动销毁。底层使用平台 TLS：POSIX 的
    `pthread_key_create`（带析构回调），Windows 的 `TlsAlloc`。
  - `TLSDataAccumulator<T>`：在 TLS 基础上允许跨线程汇总每个线程的数据，用于并行规约。
  - 用途：每线程的临时缓冲、随机数生成器（`RNG`）、`cv::ocl` 的每线程队列，避免加锁；在 `parallel_for_`
    里是消除伪共享、避免互相覆盖的标准办法，见
    [体系结构：cache、对齐、伪共享与多线程可见性](1786_OpenCV_Prerequisite_Arch.md)
    与 [parallel\_for\_ 的实现](1766_OpenCV_ParallelFor_Framework.md)。
  - 注意：TLS 对象的生命周期跟线程绑定，线程池线程结束前不会销毁，所以不要在里面放占用巨大的缓冲而不释放。

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core/mat.hpp`（`Mat`、`UMatData`、`MatAllocator`）、`modules/core/src/matrix.cpp`（`create`、`addref`、`release`、`locateROI`、`StdMatAllocator`）、`modules/core/src/alloc.cpp`、`modules/core/include/opencv2/core/utils/tls.hpp`
  - OpenCV 文档：Mat - The Basic Image Container
