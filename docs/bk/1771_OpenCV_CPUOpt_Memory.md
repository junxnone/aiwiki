-----

| Title     | OpenCV CPUOpt Memory                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:06:43Z`                                 |
| Updated @ | `2026-12-08T08:10:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1771) |

-----

# 访存优化：对齐、分块、滑动窗口与定点

图像处理算子大多是**访存受限**的：每个像素只做几次运算，却要读写内存。CPU
的算力远超内存带宽，所以优化的重心常常是“少搬数据、搬得连续、搬了就多用几次”。本文用
OpenCV 源码里的真实写法说明这些技巧，Roofline 的判断方法见 [Roofline
模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)。

## 内存对齐

  - OpenCV 自己分配的缓冲区按 `CV_MALLOC_ALIGN = 64`
    字节对齐（`core/include/opencv2/core/private.hpp`），既满足 AVX512 的
    64 字节要求，也对齐缓存行。`fastMalloc`（`core/src/alloc.cpp`）在支持的平台上用
    `posix_memalign`/`memalign`/`_aligned_malloc`，否则手动分配“多申请一点再
    `alignPtr`”；环境变量 `OPENCV_ENABLE_MEMALIGN` 可控制是否使用系统的对齐分配函数；
  - `Mat::data` 的**首地址**对齐，但每一行不一定：`step` 是任意值，ROI
    起点是任意的。所以图像算子里向量加载通常用**非对齐加载**；现代
    CPU 上非对齐加载在不跨缓存行时与对齐加载速度相当，跨缓存行（64 字节）或跨页（4 KB）时才有明显惩罚；
  - 算子内部临时缓冲区（滤波的行缓存等）用 `AutoBuffer` 或 `alignPtr(ptr, VEC_ALIGN)` 对齐：例如
    `FilterEngine__proceed` 里 `uchar* ringBuf =
    alignPtr(&this_.ringBuf[0], VEC_ALIGN);`；
  - 对齐加载（`v_load_aligned`）只在能确定对齐时使用，不确定就用 `v_load`。

## 访存瓶颈的判断

| 现象                   | 说明              |
| -------------------- | --------------- |
| 单线程已接近内存带宽，增加线程数收益递减 | 访存受限，应优化数据流而非算术 |
| 向量化后几乎没有提速           | 瓶颈不在计算          |
| 小图（放得进 L2）很快，大图明显变慢  | 超过缓存容量后受带宽限制    |
| 提速随线程数线性增长           | 计算受限，增加并行有效     |

粗略估算：一个把 8 位图转为 32 位浮点的算子，读 1 字节写 4 字节，每像素搬 5 字节，在 20 GB/s 带宽上最多约 4 G
像素/秒——无论 SIMD 多宽都无法超越。

## 一遍扫描与融合

减少访存的头号办法是**少遍历几次数据**：

  - 多个逐元素操作融合成一次遍历（先加载、算完再存储），而不是每个操作各写一次中间结果；
  - OpenCV 里的例子：`createBoxFilter` 的 `RowColumnSum`
    融合路径（`box_filter.simd.hpp`），对 3×3、5×5
    的盒式滤波一次完成行求和与列求和，不经过中间缓冲；其启用条件写在
    `FilterEngine__proceed` 里（`width > 32`、`roi.height
    > 2`、核为居中的方形、输入输出不重叠等），不满足就退回通用行缓冲路径；
  - 运算顺序：先做数据量小的步骤（如先降采样再滤波），也能减少后续访存。

## 行缓冲与环形缓冲（ring buffer）

二维滤波的难点：输出一行需要输入的 `kheight` 行。逐行读输入的同时，要保存最近 `kheight`
行的行滤波结果。`FilterEngine`
的做法（`imgproc/src/filter.simd.hpp`）：

``` cpp
uchar* ringBuf = alignPtr(&this_.ringBuf[0], VEC_ALIGN);
for (; dcount-- > 0; src += srcstep) {
    int bi = (this_.startY - startY0 + this_.rowCount) % bufRows;   // 环形下标
    uchar* brow = ringBuf + bi*bufStep;
    incrementRowCount(this_, bufRows);
    fillRowData(srcRow, src, width1, _dx1, _dx2, esz, makeBorder, btab, btab_esz); // 处理左右边界
    (*this_.rowFilter)(srcRow, brow, width, CV_MAT_CN(this_.srcType));              // 行滤波写入环形缓冲
}
fillBrows(this_, brows, i, ..., bufRows, dy, kheight);                              // 收集 kheight 行指针（并处理上下边界）
(*this_.columnFilter)((const uchar**)brows, dst, dststep, i, this_.roi.width*cn);   // 列滤波，输出 i 行
```

要点：

  - 缓冲区只有 `bufRows`（约 `kheight` + 一批）行，大小与图像高度无关，所以能留在缓存里；
  - 行滤波把输入变成中间类型（如 `uchar` → `int`），列滤波再转回输出类型，中间量精度高；
  - 边界通过**预先计算的边界表** `borderTab` 和行副本 `srcRow` 处理，避免在内层循环里判断越界；
  - 判断输入输出是否**重叠**（`overlap`）以决定能否用融合路径：融合路径在读完输入前就会写输出，原地调用必须走带缓冲的路径。

## 滑动窗口

对均值/盒式滤波，不需要每个输出重新求和 `ksize` 个元素，而是**窗口滑动时加入新元素、减去旧元素**，复杂度与核大小无关：

  - 行方向（`RowSum`）：对 3、5 的小核直接展开，更大的核用 `rowSlideScalarCn1/Cn3` 之类的滑动实现；
  - 列方向（`ColumnSum`，`box_filter.simd.hpp`）：维护一行累加和 `SUM[]`，处理下一输出行时 `SUM
    += 新行 - 旧行`，用 SIMD 同时处理一行里的多个像素：

<!-- end list -->

``` cpp
template<class W> inline int columnAccumulateLoop(int* SUM, const int* Sp, int i, int width) {
    const int vl = VTraits<typename W::vi>::vlanes();
    for (; i <= width - vl; i += vl) v_store(SUM + i, v_add(W::ld(SUM + i), W::ld(Sp + i)));
    return i;
}
```

  - 代价：滑动求和对浮点会累积误差，所以 32F/64F 的 `blockSum` 路径用 `double` 累加（源码里有注释说明）。

## 分块（cache blocking）

当一遍扫描放不进缓存，或者算法需要多次访问同一块数据（矩阵乘、转置、大核卷积、直方图类），把数据切成**能放进 L1/L2
缓存的小块**，每块处理完再处理下一块：

  - 矩阵乘 `gemm`（`core/src/matmul.simd.hpp`）是典型的分块实现：源码里有 `block_lin_size
    = 128` 的块边长和 `GEMMBlockMul_32f/64f/32fc` 等块乘函数，并有针对
    SSE4\_1/AVX2/AVX512\_SKX/NEON\_DOTPROD 的分派版本；
  - 转置这类“读行写列”的算子天然需要分块，使读写都落在同一批缓存行内（OpenCL 版见
    `core/src/opencl/transpose.cl`）；
  - 条带化：`parallel_for_` 把图像按行分给线程（见 [并行
    Framework](1766_OpenCV_ParallelFor_Framework.md)），每个线程处理连续的若干行，天然具有空间局部性；
  - 选块大小：使“输入块 + 输出块 + 临时缓冲”之和小于 L1（32–48 KB）或 L2（256 KB–2
    MB）的一半，留余量；块边缘要处理（滤波核的 halo）。

## 减少分配与复用中间结果

  - **避免在热路径反复 `create`/`new`**：`Mat::create` 如果尺寸类型相同会复用已有数据；OpenCV 的
    API 都接受“输出参数复用”（`dst` 已分配则不再分配），调用方复用同一个 `dst` 能避免每帧分配；
  - 临时缓冲用 `AutoBuffer<T, N>`（栈上小缓冲 + 溢出到堆）；
  - 在 `FilterEngine`/`Decimate`
    类里，缓冲区在对象构造时一次分配，处理多块图像时复用，所以**创建滤波器对象一次、多次
    `apply`** 可以省掉每次的缓冲区分配与表构造（收益需要用性能测试确认）；
  - UMat 与 OpenCL 路径有缓冲池（`OPENCV_OPENCL_BUFFERPOOL_LIMIT`），见 [OpenCL
    UMat 内存](1773_OpenCV_OpenCL_UMat.md)。

## 定点与位精确

  - 图像算子常用**整数定点**代替浮点：速度快、可位精确。`imgproc/src/fixedpoint.inl.hpp` 定义了
    `ufixedpoint16/32/64`、`fixedpoint32/64` 等小型定点类，`resize.cpp`
    里按元素类型选择定点累加类型（如 `uint16_t` 输入用 `ufixedpoint32`）；
  - 位精确的价值：不同 ISA（SSE、AVX2、NEON）、不同线程数得到**逐位相同**的结果，便于测试与回归；代价是系数要量化（如
    11 位小数），精度略低于浮点，且容易溢出需要设计位宽；
  - 写定点算子的要点：先确定输入范围，推导累加器需要的位数；用“+0.5 再右移”实现四舍五入；`v_rshr_pack` 在 UI
    中就是“右移取整饱和收窄”的单指令表达（见 [进阶
    API](1761_OpenCV_SIMD_API_Advanced.md)）。

## LUT 查表

  - 对 8 位输入的任意逐点变换（Gamma、阈值、颜色映射），预先算好 256 项表，运行时 `dst =
    lut[src]`，比实时计算快得多（`cv::LUT`，`core/src/lut.*`）；
  - SIMD 实现：`lut.simd.hpp` 用 `v_lut`；该文件的注释说明各平台策略不同：非 x86（NEON 等）受益于
    `v_lut`，x86 上则针对 8 位表使用字节洗牌（AVX512 VBMI 平台用
    `vpermb`），并为多通道表（`lut0/lut1/lut2`）分别查表；
  - 适用条件：输入取值范围小（8/16 位）、表能放进 L1；对 16 位输入，65536 项表已较大，可能不划算；
  - 精度：查表本身精确，表的构造精度决定结果，所以 LUT 常用于“位精确”要求的变换。

## 检查清单

  - [ ] 用 Roofline/带宽估算判断算子是计算还是访存受限
  - [ ] 是否可以融合遍历、减少中间结果
  - [ ] 大核滤波是否用了滑动窗口或分离
  - [ ] 临时缓冲能否放进 L1/L2，边界是否在内层循环外处理
  - [ ] 热路径是否有重复分配
  - [ ] 定点实现的位宽是否推导过，位精确是否有测试
  - [ ] 在多个图像尺寸（缓存内/缓存外）上都做过性能测试

## Reference

  - `modules/imgproc/src/filter.simd.hpp`、`box_filter.simd.hpp`、`fixedpoint.inl.hpp`、`resize.cpp`
  - `modules/core/src/lut.simd.hpp`、`alloc.cpp`、`matmul.simd.hpp`
