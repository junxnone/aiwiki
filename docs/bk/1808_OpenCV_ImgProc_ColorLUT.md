-----

| Title     | OpenCV ImgProc ColorLUT                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:46:56Z`                                 |
| Updated @ | `2026-12-09T09:25:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1808) |

-----

# 颜色与点运算：cvtColor、LUT 与 convertScaleAbs

颜色空间转换与逐像素的点运算（查表、缩放、取绝对值）是图像流水线里最先、最频繁调用的一类算子：它们计算量小、几乎完全受内存带宽限制，所以实现的重点是**批量向量化**、**定点系数**与**避免多余遍历**。本文基于
4.15-dev
源码（`modules/imgproc/src/color*.cpp`、`color_rgb.dispatch.cpp`、`color_rgb.simd.hpp`、`color.simd_helpers.hpp`、`modules/core/src/lut.cpp`、`lut.simd.hpp`、`convert_scale.simd.hpp`），讲
`cvtColor` 的实现与 SIMD 优化，以及 `LUT` 与 `convertScaleAbs` 的优化。相关用法见
[二值化](0330_OpenCV_IP_misc_BIN.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## cvtColor 的实现与 SIMD 优化

**入口**（`color.cpp`）：`cvtColor(src, dst, code, dcn, hint)`：先在
`CV_OCL_RUN` 里尝试 OpenCL（输出为 `UMat` 的二维图像），否则根据 `code` 的 `switch`
分到各个具体函数，如 `cvtColorBGR2BGR`（含 BGRA 增删 alpha 与 RGB↔BGR
通道交换）、`cvtColorBGR2Gray`、`cvtColorGray2BGR`、`cvtColorBGR25x5`（BGR565、BGR555）、`cvtColorBGR2YUV`、HSV、Lab、Bayer
去马赛克等。每个函数检查通道数与深度，创建输出，调用相应的 `hal::cvt*`。

**每个 `hal::cvt*` 的统一模式**（以 `color_rgb.dispatch.cpp` 为例）：

``` cpp
void cvtBGRtoGray(const uchar* src_data, size_t src_step, uchar* dst_data, size_t dst_step,
                  int width, int height, int depth, int scn, bool swapBlue)
{
    CV_INSTRUMENT_REGION();
    CALL_HAL(cvtBGRtoGray, cv_hal_cvtBGRtoGray, src_data, src_step, dst_data, dst_step, width, height, depth, scn, swapBlue);
    CV_CPU_DISPATCH(cvtBGRtoGray, (...), CV_CPU_DISPATCH_MODES_ALL);
}
```

也就是先问 HAL（外部库可接管，见 [HAL 函数级替换接口](1770_OpenCV_HAL_Replacement.md)），再用
`CV_CPU_DISPATCH` 在多个 ISA 版本里选一个（`color_rgb.simd.hpp` 被按 AVX2 等编译多份），见
[CPU 特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)。

**定点系数**：RGB 转灰度的权重来自 ITU-R BT.601：$Y = 0.299 R + 0.587 G + 0.114
B$。源码（`color.simd_helpers.hpp`）里给出浮点系数 `R2YF = 0.299f`、`G2YF
= 0.587f`、`B2YF = 0.114f`，以及两套整数系数：

| 常量                   | 含义                    | 值               |
| -------------------- | --------------------- | --------------- |
| `R2Y`、`G2Y`、`B2Y`    | 系数乘 $2^{14}$          | 4899、9617、1868  |
| `RY15`、`GY15`、`BY15` | 系数乘 $2^{15}$ 加 0.5 取整 | 9798、19235、3735 |
| `gray_shift`         | 右移位数                  | 15              |

8 位图的转换用 15 位定点：

$$ Y = \\left( R \\cdot RY15 + G \\cdot GY15 + B \\cdot BY15 + 2^{14}
\\right) \\gg 15 $$

其中：$R$、$G$、$B$ 为 8 位通道值，$RY15$、$GY15$、$BY15$ 为 15 位定点系数，加 $2^{14}$
是四舍五入的偏置（即半个单位），$\\gg 15$ 为右移还原。整数结果可复现，所以 8 位的 `cvtColor`
是位精确的，见 [数值与精度：浮点、定点、饱和与
bit-exact](1787_OpenCV_Prerequisite_Numeric.md)；`float` 图像用浮点系数。

**SIMD 优化手法**：

  - **解交织加载**：BGR 是交织存储（`BGRBGR...`），`v_load_deinterleave`
    一次读出三个通道各一个向量，算完用 `v_store_interleave`
    或直接 `v_store`（灰度）写回，见 [进阶
    API：转换、重排、点积与查表](1761_OpenCV_SIMD_API_Advanced.md)；
  - **8 位乘加扩宽到 16 或 32 位**：用 `v_expand` 扩宽，再用乘加（`v_dotprod` 或 `v_mul` 与
    `v_add`）累加，最后右移并 `v_pack` 回 8 位，见 [基础
    API：类型、加载存储、运算与规约](1760_OpenCV_SIMD_API_Basic.md)；
  - **尾部处理**：每行末尾不足一个向量的像素用标量循环；
  - **并行**：`CvtColorLoop_Invoker` 按行切分，`parallel_for_(Range(0, height),
    invoker, (width * height) / (double)(1 << 16))`，每个条带约 6.5
    万像素，避免任务过细（`color.simd_helpers.hpp`），见
    [为串行算子加并行](1768_OpenCV_ParallelFor_Practice.md)；
  - **减少遍历**：`cvtColor`
    内部一次读一次写，所以在流水线里要尽量把颜色转换与其他逐像素操作合在一个循环里（自己写算子时）或用
    G-API 融合，见 [G-API 图执行框架](1828_OpenCV_GAPI_Graph.md)。

**AlgorithmHint**：`cvtColor` 比较新的签名多了一个 `hint` 参数，取值
`ALGO_HINT_DEFAULT`、`ALGO_HINT_ACCURATE`（通用、可移植的实现）、`ALGO_HINT_APPROX`（允许使用近似实现以换取速度，结果依平台而定）。在
YUV 等转换里（`color_yuv.dispatch.cpp`），`hint == ALGO_HINT_APPROX` 时会先尝试 HAL
的近似版本 `cv_hal_cvtBGRtoYUVApprox`。`getDefaultAlgorithmHint()`
返回构建时决定的默认值。使用近似模式前要接受「不同平台结果有微小差异」的后果。

阅读建议：想自己加一个颜色转换，照着 `color_rgb.dispatch.cpp` 的模式写（HAL 钩子 +
`CV_CPU_DISPATCH`），在 `*.simd.hpp` 里写内核，并给 `color.cpp` 的 `switch` 加
`case`；同时补精度测试（和参考实现逐像素对比）与 perf 测试。

## LUT 与 convertScaleAbs 的优化

**LUT**（`core/src/lut.cpp`、`lut.simd.hpp`）：`cv::LUT(src, lut, dst)`
对每个元素用它的值作为下标去表里取值。

  - 路径：OpenCL（`lut_size == 256` 且输出是 `UMat`）→ `CALL_HAL(LUT, cv_hal_lut,
    ...)`（8 位）与 `CALL_HAL(LUT16, cv_hal_lut16, ...)`（16 位）→
    通用实现；通用实现用函数指针按类型选：`CV_8U` 对应
    `LUT8u_dispatch`，另有 16 位版本；
  - 并行：`LUTParallelBody`，`parallel_for_(all, body, max(1, dst.total()
    >> 16))`，同样每约 6.5 万元素一个条带；
  - **SIMD 查表**：`LUT8u_`（`lut.simd.hpp`）在 `CV_SIMD` 下用 `v_lut(lut, idx)`
    做向量化 gather：`v_uint8 idx = vx_load(src + i); v_uint8 result =
    v_lut(lut, idx);`。对 3 通道的查表（每通道一张表）用 `v_load_deinterleave`
    先拆通道再各自查。注意 8 位索引的向量 gather 在多数 ISA
    上没有原生指令，是用标量加载拼装的，所以收益来自减少循环开销与批量存储，不是真正并行的查表；
  - 表的组织：单通道 `lutcn == 1` 时所有通道共用一张表；`lutcn == cn` 时每通道一张表（交织排列）；
  - 使用 LUT 替代复杂的逐像素函数（伽马校正、对比度曲线、二值化阈值映射）是经典的优化：把 $O(\\text{像素数})$
    次昂贵函数调用变成 256 次预计算加 $O(\\text{像素数})$ 次查表，见
    [CLAHE](0341_OpenCV_CLAHE.md) 里的映射表用法。

**convertScaleAbs**（`core/src/convert_scale.simd.hpp`）：计算 $dst =
\\operatorname{saturate}(|\\alpha \\cdot src + \\beta|)$，其中：$\\alpha$
为缩放系数，$\\beta$ 为偏移，$\\operatorname{saturate}$ 为饱和转换到目标类型（通常是 8
位）。它常用在 `Sobel` 之后，把有符号的 `CV_16S`、`CV_32F` 梯度图转成可显示的
`CV_8U`。实现要点：

  - 按输入深度建函数表
    `cvtScaleAbsTab[]`（`cvtScaleAbs8u`、`cvtScaleAbs8s8u`、`cvtScaleAbs16u8u`
    等）；
  - 内核里的主循环：SIMD 版本把输入转成浮点，乘加后 `v_abs`，再用 `v_store_pair_as` 或
    `v_store_as` 饱和转换后存储；尾部用标量 `saturate_cast<_Td>(std::abs(src[j]*a +
    b))`；
  - 一次遍历完成「缩放 + 平移 + 绝对值 + 转类型」四件事，比分别调用 `convertTo`、`abs` 少三次内存遍历；
  - 相关算子：`convertTo`（不取绝对值）、`normalize`、`addWeighted`，它们同属 `convert*`
    家族，共用同一套数据类型转换的 SIMD 内核。

**这类点运算的共同优化清单**：

1.  把多个逐像素步骤合并到一个循环（融合）；
2.  8 位数据用饱和指令，避免显式比较；
3.  用 LUT 取代复杂函数；
4.  保证连续内存时把多行当一行处理，减少外层循环，见 [Mat 内存模型：头与数据分离、step、分配器与
    TLS](1799_OpenCV_Core_Mat.md)；
5.  并行的任务粒度不低于 $2^{16}$ 个元素；
6.  位精确的路径不能随便换成近似实现，见 [多 ISA 一致性验证](1765_OpenCV_SIMD_Verification.md)。

## Reference

  - OpenCV
    源码：`modules/imgproc/src/color.cpp`、`color_rgb.dispatch.cpp`、`color_rgb.simd.hpp`、`color_yuv.dispatch.cpp`、`color.simd_helpers.hpp`、`modules/core/src/lut.cpp`、`lut.simd.hpp`、`convert_scale.simd.hpp`、`modules/core/include/opencv2/core/utility.hpp`（`AlgorithmHint`）
  - ITU-R BT.601
