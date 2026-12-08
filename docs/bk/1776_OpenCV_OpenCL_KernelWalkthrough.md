-----

| Title     | OpenCV OpenCL KernelWalkthrough                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:07:24Z`                                 |
| Updated @ | `2026-12-08T08:11:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1776) |

-----

# kernel 解析

读懂几类典型 kernel 是写新 kernel 的捷径。本文按“逐元素、滤波、几何变换、规约、矩阵乘”顺序，讲解 OpenCV 源码里的真实
kernel 的结构与手法。构建与参数传递见 [Kernel
构建](1775_OpenCV_OpenCL_KernelBuild.md)，调优见 [Kernel
调优](1777_OpenCV_OpenCL_KernelTuning.md)。源码位于各模块的 `src/opencl/*.cl`。

## 公共约定

  - **每个 UMat 参数展开为 `(ptr, step, offset)`
    三元组**（`KernelArg::ReadOnlyNoSize`
    只传这三个；`ReadOnly`/`WriteOnly`/`ReadWrite` 会再传 `rows,
    cols`）。`step` 以字节为单位，`offset` 是 UMat 在底层缓冲区里的字节偏移（ROI 或子矩阵的起点）。所以
    kernel 里都用 `uchar*` 指针配合手动计算地址：

<!-- end list -->

``` c
int src_index = mad24(y, src_step, mad24(x, (int)sizeof(srcT_C1) * cn, src_offset));
```

`mad24(a, b, c)` = `a*b+c`，24 位整数乘加（在 GPU 上比 32 位乘更快；`a`、`b` 必须在 24
位范围内）。

  - **工作项映射**：`get_global_id(0)` 当列、`get_global_id(1)` 当行；`Kernel::run`
    在 `localsize == NULL` 时会把全局大小**向上取整**到默认局部大小的倍数（1 维 64、2 维 256×8、3
    维 8×8×…，见 `Kernel::run`），所以 kernel 开头必须有边界检查 `if (x < cols)`；
  - 编译期宏 `-D` 提供类型和操作（见 [Kernel 构建](1775_OpenCV_OpenCL_KernelBuild.md)）。

## 逐元素：arithm.cl

`core/src/opencl/arithm.cl` 里一个 kernel 名叫 `KF`，用宏选择“二元/一元/带掩码”形态。二元形态：

``` c
#if defined BINARY_OP
__kernel void KF(__global const uchar * srcptr1, int srcstep1, int srcoffset1,
                 __global const uchar * srcptr2, int srcstep2, int srcoffset2,
                 __global uchar * dstptr, int dststep, int dstoffset,
                 int rows, int cols EXTRA_PARAMS )
{
    int x = get_global_id(0);
    int y0 = get_global_id(1) * rowsPerWI;
    if (x < cols)
    {
        int src1_index = mad24(y0, srcstep1, mad24(x, (int)sizeof(srcT1_C1) * cn, srcoffset1));
        ...
        for (int y = y0, y1 = min(rows, y0 + rowsPerWI); y < y1; ++y, src1_index += srcstep1, dst_index += dststep)
        {
            PROCESS_ELEM;                // 由 -D OP_ADD 等选择的宏，如 storedst(convertToDT(srcelem1 + srcelem2))
            src2_index += srcstep2; ...
        }
    }
}
```

要点：

  - **`rowsPerWI`**：一个工作项处理多行（Intel 设备设为 4，其他为 1，`ocl_arithm_op` 里
    `rowsPerWI = d.isIntel() ? 4 : 1`），减少工作项数、摊薄地址计算；
  - **向量化**：`srcT1` 是 `uchar4` 之类向量类型，`kercn` 由
    `predictOptimalVectorWidth` 决定，一个工作项一次读写多个元素，所以全局宽度是 `cols * cn /
    kercn`；3 通道比较特殊，用 `vload3/vstore3`（`#define storedst(val)
    vstore3(...)`）；
  - **类型提升与饱和**：`convertToWT1/WT2` 先把输入转到工作类型（如 `int4`），运算后
    `convertToDT`（如 `convert_uchar4_sat`）饱和转回，与 CPU 路径的 `saturate_cast`
    语义一致；
  - **所有 `cv::add/subtract/multiply/absdiff/bitwise_*/compare` 共享这一个
    `.cl`**，操作选择在预处理期完成，运行时没有分支。

## 滤波：boxFilter.cl 与可分离滤波

`imgproc/src/opencl/boxFilter.cl`：

``` c
__kernel void boxFilter(__global const uchar * srcptr, int src_step, int srcOffsetX, int srcOffsetY, int srcEndX, int srcEndY,
                        __global uchar * dstptr, int dst_step, int dst_offset, int rows, int cols, float alpha)
{
    int x = get_local_id(0) + (LOCAL_SIZE_X - (KERNEL_SIZE_X - 1)) * get_group_id(0) - ANCHOR_X;
    int y = get_global_id(1) * BLOCK_SIZE_Y;
    int local_id = get_local_id(0);
    __local WT sumOfCols[LOCAL_SIZE_X];                   // 局部内存存列和
    ... 先把当前列的 KERNEL_SIZE_Y 个像素累加成 tmp_sum
    sumOfCols[local_id] = tmp_sum;
    barrier(CLK_LOCAL_MEM_FENCE);                          // 同组线程同步
    if (local_id >= ANCHOR_X && local_id < LOCAL_SIZE_X - (KERNEL_SIZE_X - 1 - ANCHOR_X) ...)
        for (sx = 0; sx < KERNEL_SIZE_X; sx++) total_sum += sumOfCols[local_id + sx - ANCHOR_X];   // 再横向累加
}
```

思路：先**沿列方向**在每个工作项里累加 `KERNEL_SIZE_Y`
个像素，结果存入局部内存数组，同步后每个工作项再**沿行方向**累加相邻
`KERNEL_SIZE_X` 个列和——这样每个像素只从全局内存读一次，横向的重复读取由局部内存承担。工作组的有效输出宽度是
`LOCAL_SIZE_X - (KERNEL_SIZE_X-1)`（两侧是 halo，只参与计算不输出），所以 `x` 的计算里减去了
`ANCHOR_X`。

边界处理在 kernel
里用预处理宏实现：`BORDER_CONSTANT`、`BORDER_REPLICATE`、`BORDER_REFLECT`、`BORDER_REFLECT_101`、`BORDER_WRAP`，各自定义取像素时的坐标映射；`BORDER_ISOLATED`
决定是否读取 ROI 之外的像素（见 UMat ROI 与 `srcEndX/Y`）。

可分离滤波（`filterSepRow.cl`、`filterSepCol.cl`、`filterSep_singlePass.cl`）：行滤波与列滤波分成两个
kernel，通过中间 UMat 传递；`filterSep_singlePass.cl` 则一次完成，全程在局部内存中。小核有专门
kernel（`gaussianBlur3x3.cl`、`gaussianBlur5x5.cl`、`sepFilter3x3.cl`、`laplacian3.cl`、`morph3x3.cl`、`boxFilter3x3.cl`），避免通用路径的开销。

## 几何变换：resize.cl

`imgproc/src/opencl/resize.cl` 按插值方式给出不同
kernel：`resizeNN`、`resizeLN`（线性）、`resizeAREA`、`resizeAREA_FAST`、`resizeSampler`（使用
`image2d_t` 的纹理采样器）。线性插值核心：

``` c
int dx = get_global_id(0), dy = get_global_id(1);
if (dx < dst_cols && dy < dst_rows) {
    __global const int * xofs = (__global const int *)(buffer), * yofs = xofs + dst_cols;       // 预计算的整数坐标表
    __global const short * ialpha = (__global const short *)(yofs + dst_rows);                  // 预计算的定点权重
    int sx0 = xofs[dx], sy0 = clamp(yofs[dy], 0, src_rows - 1), sy1 = clamp(yofs[dy] + 1, 0, src_rows - 1);
    short a0 = ialpha[0], a1 = ialpha[1], b0 = ibeta[0], b1 = ibeta[1];
    WT val = ( (((data0 * a0 + data1 * a1) >> 4) * b0) >> 16) + ( (((data2 * a0 + data3 * a1) >> 4) * b1) >> 16);
    storepix(CONVERT_TO_DT((val + 2) >> 2), dstptr + mad24(dy, dst_step, mad24(dx, TSIZE, dst_offset)));
}
```

特点：**坐标表与权重（定点 `short`）由主机预计算**后以 `buffer` 参数传入，kernel
里没有浮点除法，只有整数乘移位，这与 CPU
版的定点实现保持一致（便于结果对齐，见
[验证](1778_OpenCV_OpenCL_DebugVerify.md)）；`clamp`
做边界；`TSIZE`、`WT`、`CONVERT_TO_DT` 由 `-D` 提供。

`warp_affine.cl`、`warp_perspective.cl`、`remap.cl`
同样是每个输出像素一个工作项，反向映射到源图并插值；`warp_transform.cl`
的变换矩阵作为 kernel 参数传入。

## 颜色转换与规约

  - 颜色转换（`color_rgb.cl`、`color_hsv.cl`、`color_lab.cl`、`color_yuv.cl`）：每个工作项处理一个或几个像素，`RGB2Gray`
    等 kernel 名与 `cvtColor` 的转换码一一对应；通道顺序、位深用 `-D` 宏；
  - **规约**（`core/src/opencl/reduce.cl`）：求和、最大最小、非零计数等。典型模式：

<!-- end list -->

``` c
__kernel void reduce(__global const uchar * srcptr, int src_step, int src_offset, int cols, int total, int groupnum, __global uchar * dstptr, ...)
{
    int lid = get_local_id(0), gid = get_group_id(0);
    ...
    for (int grain = groupnum * WGS * kercn; id < total; id += grain)   // 每个工作项跨步累加
        accumulator = accumulator + convertToDT(...);
    ...
    __local dstT localmem[WGS2_ALIGNED];
    localmem[lid] = accumulator;                      // 写局部内存
    barrier(CLK_LOCAL_MEM_FENCE);
    for (int lsize = WGS2_ALIGNED >> 1; lsize > 0; lsize >>= 1) {   // 树形规约，每轮减半
        if (lid < lsize) localmem[lid] += localmem[lid + lsize];
        barrier(CLK_LOCAL_MEM_FENCE);
    }
    if (lid == 0) dst[gid] = localmem[0];             // 每组一个部分结果，主机再合并
}
```

`WGS`（工作组大小）、`WGS2_ALIGNED`（不超过它的最大 2 的幂）由主机通过 `-D` 传入，见
`ocl_hasNonZero` 的构造：`-D WGS=%d -D kercn=%d -D
WGS2_ALIGNED=%d`；线程个数取设备的计算单元数
`maxComputeUnits()`，每个线程组处理很多数据，最后在主机上把各组部分结果合并（`sum(db.getMat(...))`）。这是
GPU 规约的标准“两阶段”写法。

## 矩阵乘：gemm.cl

`core/src/opencl/gemm.cl` 是一个**局部内存分块**的通用版本：

``` c
__local T  a_local[LOCAL_SIZE_ODD*LOCAL_SIZE];
__local WT b_local[LOCAL_SIZE_ODD*LOCAL_SIZE];
for (int p = 0; p < reps; ++p) {                  // 沿 K 维按块前进
    a_local[...] = A[...];  b_local[...] = B[...]; // 工作组合作把两个子块搬进局部内存
    barrier(CLK_LOCAL_MEM_FENCE);
    for (int i = 0; i < LOCAL_SIZE; ++i)           // 每个工作项算自己的一个（向量）输出
        MUL(a_local[mad24(lidy, LOCAL_SIZE_ODD, i)], b_local[mad24(i, LOCAL_SIZE_ODD, lidx)]);
    barrier(CLK_LOCAL_MEM_FENCE);
}
D[0] = mad(alpha, sum, D[0]*beta);                  // 带 C 时：alpha*A*B + beta*C
```

主机侧 `ocl_gemm`（`core/src/matmul.dispatch.cpp`）的选择逻辑：

1.  类型限定 `32FC1/64FC1/32FC2/64FC2`，设备无 double 时拒绝 64 位；
2.  若设备支持 `intelSubgroupsSupport()` 且是 `32FC1`：优先用 **Intel 子组专用
    kernel**（`intel_gemm.cl`，使用 `intel_sub_group_shuffle` 等扩展，分
    NN/NT/TN/TT 版本），失败再回退通用实现；
3.  小矩阵（`sizeD.width < 8 || sizeD.height < 8`）直接返回 false，走 CPU；
4.  块大小 `block_size` 取决于最大工作组大小（32、16、8 或 1），`-D
    LOCAL_SIZE=block_size`；`localsize = {block_size, block_size}`，为 1
    时传 NULL 让驱动选择；
5.  `A`、`B` 转置先用 `transpose()` 处理，C 先拷贝/转置进 D。

`LOCAL_SIZE_ODD` 这个名字暗示局部数组的行跨度被设成奇数以避免 bank conflict（见
[调优](1777_OpenCV_OpenCL_KernelTuning.md)）。CPU
路径对照：`CALL_HAL(gemm32f, ...)` 后接 SIMD 分派（见
[HAL](1770_OpenCV_HAL_Replacement.md)）。

## 读 kernel 的方法

1.  先看主机侧 `ocl_xxx`：`-D` 选项、`KernelArg` 的种类、`globalsize/localsize`；
2.  再读 `.cl`：先找 `get_global_id` 确定工作项映射，再看边界与地址计算；
3.  搜 `__local` 与 `barrier`：判断是否有局部内存和协作；
4.  对应 CPU 实现对照算法，确认两者用的同一套定点/舍入；
5.  用 [性能测试](1783_OpenCV_PerfTest_Writing.md) 与 GPU profiler 验证你理解的瓶颈。

## Reference

  - `modules/core/src/opencl/arithm.cl`、`reduce.cl`、`gemm.cl`、`intel_gemm.cl`
  - `modules/imgproc/src/opencl/boxFilter.cl`、`resize.cl`、`color_rgb.cl`
  - `modules/core/src/arithm.cpp`、`matmul.dispatch.cpp`、`has_non_zero.dispatch.cpp`
