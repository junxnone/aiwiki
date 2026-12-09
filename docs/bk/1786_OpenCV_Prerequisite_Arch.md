-----

| Title     | OpenCV Prerequisite Arch                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:44:14Z`                                 |
| Updated @ | `2026-12-09T09:22:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1786) |

-----

# 体系结构：cache、对齐、伪共享与多线程可见性

写 OpenCV 的高性能算子，绕不开内存系统。图像算子大多是「每像素算术量很小」的流式计算，瓶颈往往在访存而不在算术。本文把进入 OpenCV
优化源码前需要的体系结构知识压缩成两块：cache 层次、对齐与伪共享；内存模型与多线程可见性。判断算子是计算受限还是访存受限，见
[Roofline
模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)；SIMD
基础见 [SIMD 原理](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)。路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## cache 层次

典型 x86 桌面核心的量级（不同型号差别很大，需要用 `lscpu`、`lstopo` 或厂商手册确认）：

| 层级  | 大致容量            | 大致延迟          | 说明            |
| --- | --------------- | ------------- | ------------- |
| L1d | 32 到 48 KB / 核  | 约 4 到 5 个周期   | 每核私有，64 字节缓存行 |
| L2  | 0.25 到 2 MB / 核 | 约 12 到 15 个周期 | 多数核私有         |
| L3  | 数 MB 到数十 MB     | 约 40 个周期以上    | 核间共享          |
| 内存  | GB 级            | 数百个周期         | 带宽是共享资源       |

表中数字只用来建立量级概念：每往下一级，延迟增加一个数量级。对图像算子的含义：

  - **缓存行 64 字节**是搬运单位。一次读 1 字节和读 64 字节的代价接近，所以按行连续访问、一次用满整行才划算。
  - 一幅 1920×1080 的 8 位灰度图约 2 MB，三通道约 6 MB，会溢出 L2，甚至占满一部分
    L3。多个算子串联时每个算子都从内存读写整图，就是「访存受限」的来源。
  - 解决思路是**分块（tiling）与算子融合**：让一块数据在 L1 或 L2 里被多个步骤用完再丢，见
    [访存优化：对齐、分块、滑动窗口与定点](1771_OpenCV_CPUOpt_Memory.md)。
  - 硬件预取器擅长顺序访问和固定步长访问；列方向遍历（步长为 `step` 字节）跨缓存行，容易让预取失效，还会引发缓存关联度冲突：当
    `step` 恰好是 4096 的倍数时，相邻行映射到同一组缓存行。这就是 OpenCV 里某些算子要给行缓冲加 padding
    的原因。

## 对齐

  - **数据对齐**：SIMD 的对齐加载（如 `v_load_aligned`）要求地址是向量宽度的整数倍；非对齐加载在现代 x86
    上通常几乎无额外代价，但跨缓存行或跨 4 KB 页的非对齐访问会变慢。
  - OpenCV 里 `fastMalloc` 默认按 `CV_MALLOC_ALIGN`（64 字节）对齐，正好是一个缓存行，也满足
    AVX-512 的要求；`Mat` 的第一行起点因此是对齐的。
  - 但**每行起点不一定对齐**：`Mat` 的 `step` 取决于列数与元素大小，不会自动补齐到 64 字节（除非自己指定）。子矩阵
    ROI 更是任意偏移。所以算子里的向量循环通常用非对齐加载，或在循环首部先处理到对齐边界。
  - 结构体或缓冲区内部也要显式对齐：`CV_DECL_ALIGNED(N)` 宏，或 `alignPtr` / `alignSize`
    帮助函数。

## 伪共享

当两个线程频繁写**同一个缓存行里的不同变量**时，虽然逻辑上互不相关，硬件一致性协议（MESI
一类）仍会让该缓存行在两个核之间来回失效，吞吐骤降，这就是**伪共享（false
sharing）**。

OpenCV 里的典型危险场景与规避：

  - `parallel_for_` 的各个 stripe
    向同一个结果数组写累加值：给每个线程准备独立的局部累加器，最后在主线程合并，而不是并发写
    `result[threadIdx]`。
  - 为了避免伪共享，把每线程的数据对齐并填充到 64 字节，或用线程局部存储（`TLSData`，见
    `core/utils/tls.hpp`）。
  - 相邻 stripe 的行边界不要落在同一个缓存行内：按行切分时，每个 stripe
    写的是不同行，通常没有问题；但按列或按像素交错切分就会触发。

## 内存模型与多线程可见性

多线程代码里，一个线程写的数据另一个线程何时能看见，由语言的**内存模型**规定。C++11 起 `std::atomic` 与
`std::memory_order` 给出了规则。要点：

  - 普通变量的并发读写若没有同步，属于数据竞争，行为未定义；编译器和 CPU 都可能重排指令。
  - `std::atomic<T>` 提供原子读改写；`memory_order_relaxed`
    只保证原子性，不保证与其他变量的顺序；`acquire` /
    `release` 配对建立「写之前的一切对读之后可见」的关系；`seq_cst` 最强也最贵。
  - x86 的硬件内存序较强（TSO），许多错误同步在 x86 上「碰巧能跑」，换到 ARM 或 RISC-V 才暴露。OpenCV
    同时支持这些平台，所以必须按语言规则写，而不是按 x86 的行为推断。

OpenCV 里的体现：

  - `Mat` 的引用计数用原子加减（`CV_XADD`），线程之间可以安全地拷贝 `Mat` 头；但同时写同一块像素数据不安全。
  - `parallel_for_` 在调用结束处有同步点，主线程在 `parallel_for_` 返回之后读到的是所有 stripe
    写完的结果，详见 [parallel\_for\_
    的实现](1766_OpenCV_ParallelFor_Framework.md)。
  - 全局状态（如 `setUseOptimized`、`setNumThreads`）是进程级的，在并发场景下修改要自己同步。

## 与 OpenCV 实践的衔接

1.  用 `perf stat` 看 cache-misses、LLC-load-misses 判断访存压力，见
    [性能分析工具](1804_OpenCV_Profile_Tools.md)。
2.  先用 Roofline 判断瓶颈类型，再决定是加 SIMD、做分块还是减少遍历次数，见
    [性能分析方法](1805_OpenCV_Profile_Method.md)。
3.  多线程算子用独立的局部缓冲加规约，避免伪共享。

## Reference

  - Intel 64 and IA-32 Architectures Optimization Reference Manual
  - Ulrich Drepper, *What Every Programmer Should Know About Memory*
  - C++ 标准 `<atomic>` 与内存模型（cppreference: std::memory\_order）
  - OpenCV
    源码：`modules/core/include/opencv2/core/private.hpp`（`CV_MALLOC_ALIGN`）、`core/utils/tls.hpp`
