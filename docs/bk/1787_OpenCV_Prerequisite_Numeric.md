-----

| Title     | OpenCV Prerequisite Numeric                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:44:22Z`                                 |
| Updated @ | `2026-12-08T10:44:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1787) |

-----

# 数值与精度：浮点、定点、饱和与 bit-exact

OpenCV 的图像算子同时面对 8 位整数、16 位整数、32
位浮点等多种数据类型，数值行为（舍入、溢出、误差）直接决定「优化后的结果和原来是否一致」。本文说明浮点误差与定点运算、`saturate_cast`
的语义、以及 bit-exact（位精确）的含义与代价。多 ISA 一致性验证见 [多 ISA
一致性验证](1765_OpenCV_SIMD_Verification.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## 浮点误差

IEEE 754 单精度 `float` 有 24 位有效位（约 7 位十进制），双精度 `double` 有 53 位。关键现象：

  - **舍入误差**：每次运算都有最多 0.5 ulp 的相对误差，运算次数多了会累积。
  - **结合律不成立**：$(a+b)+c \\ne a+(b+c)$。SIMD 向量化与多线程规约会改变求和顺序，所以并行
    `sum`、`mean`、`norm` 的结果可能与串行相差若干 ulp，不是 bug。
  - **融合乘加（FMA）**：`a*b+c` 一次舍入而不是两次，结果与分开的乘加不同。是否生成 FMA
    取决于编译器选项与指令集（AVX2 的 FMA3、NEON 的
    `vfma`），这是不同平台结果略有差别的常见原因，见 [进阶
    API：转换、重排、点积与查表](1761_OpenCV_SIMD_API_Advanced.md)。
  - **编译选项的影响**：`-ffast-math` 允许编译器重排浮点运算；OpenCV 的 CMake 对 Intel ICX
    这类默认开启 fast-math
    的编译器做了处理（`cmake/OpenCVCompilerOptions.cmake`
    里按用户是否给了 `-fp-model` 等选项决定用不用自己的选项）。

浮点比较测试用的是相对与绝对容差，而不是相等，见 [精度测试写法](1782_OpenCV_Test_Accuracy.md)。

## 定点运算

定点数用整数表示小数：把实数 $x$ 乘以 $2^{s}$ 取整后保存，$s$ 为小数位数。

$$ q = \\operatorname{round}(x \\cdot 2^{s}), \\qquad x \\approx q /
2^{s} $$

其中：$q$ 为存储的整数，$x$ 为真实值，$s$ 为小数位数。两个定点数相乘，结果的小数位数变成 $2s$，需要右移 $s$
位还原，并在移位前加上 $2^{s-1}$ 作为舍入偏置。

为什么 OpenCV 大量使用定点：

  - 8 位图像的滤波、缩放、颜色转换，用整数乘加在 SIMD 里吞吐高，且结果**确定可复现**，不受浮点评价顺序影响。
  - 典型例子：`cvtColor` 的 RGB 转灰度使用整数系数；`resize` 的线性插值在 `uchar` 上用定点权重（源码里的
    `ufixedpoint16` 等定点类型，见 `modules/imgproc/src/fixedpoint.inl.hpp` 与
    `resize.cpp`）；`GaussianBlur` 对 8 位输入用定点核。
  - 代价：系数量化引入的误差；中间结果要防溢出，所以需要选择合适的位宽（先做 16 位乘加，再扩宽到 32 位累加）。

## saturate\_cast 与饱和运算

`saturate_cast<T>(v)` 把值转换成目标类型，超出范围时**截断到边界**而不是回绕：

``` cpp
uchar a = saturate_cast<uchar>(-100);   // 0
uchar b = saturate_cast<uchar>(300);    // 255
short c = saturate_cast<short>(100000); // 32767
```

实现在 `core/saturate.hpp`，对整数是比较加截断，对 `float` / `double` 转整数还会先用 `cvRound`
做四舍五入。`cvRound` 在 x86 上用 `_mm_cvtsd_si32` / `_mm_cvtss_si32`
实现，它遵循当前的舍入模式，默认就是**银行家舍入（四舍六入五成双）**：0.5 变 0、1.5
变 2、2.5 变 2。在 ARM64 上用 `vcvtn`（同样是就近舍入，平局取偶）。因此 OpenCV 的整数舍入与
`std::round`（平局远离零）不完全一样，写测试和新算子时要注意。

SIMD 里对应的是饱和指令（x86 的 `_mm_adds_epu8`、`_mm_packus_epi16`，NEON 的
`vqadd`、`vqmovun`），Universal Intrinsics 中的 `v_add_wrap` 与
`v_add`（饱和）、`v_pack` / `v_pack_u` 对应它们，见 [基础
API：类型、加载存储、运算与规约](1760_OpenCV_SIMD_API_Basic.md)。

规则：标量路径和 SIMD 路径的饱和和舍入语义必须一致，否则尾部处理与向量主循环在同一幅图上会出现不一致的像素。

## 位精确（bit-exact）

**位精确**指同一算子在不同平台、不同优化路径（标量、SSE、AVX、NEON、不同线程数）下产生**逐位相同**的输出。OpenCV
里的体现：

  - `imgproc` 的 `resize`、`GaussianBlur`、`cvtColor`（Lab
    等转换）有专门的「bit-exact」实现路径（`resizeNN_bitexact`、`enableBitExactness`
    等），在 `modules/imgproc/src/resize.cpp`、`color_lab.cpp` 能直接搜到。
  - 注释里写明「`INTER_AREA` (fast) 等价于 bit-exact 的
    `INTER_LINEAR`」之类的关系，保证不同路径结果一致。

收益与代价：

| 方面     | 位精确                         | 非位精确                |
| ------ | --------------------------- | ------------------- |
| 可复现性   | 跨平台、跨线程数一致，测试可以用严格比较        | 允许 1 个灰度级的差异，测试需要容差 |
| 性能     | 必须用整数或定点，通道、位宽受限，往往比浮点实现慢一些 | 可用浮点与 FMA，吞吐更高      |
| 开发成本   | 需要为每种输入类型设计定点格式与舍入规则        | 实现简单                |
| 修改的兼容性 | 改了舍入就改了所有用户的结果，需要谨慎         | 影响较小                |

判断：已有位精确承诺的算子，**优化不能改变输出**；新增算子若没有历史包袱，在性能优先时可以用非位精确，但要在测试里写明允许的误差（例如
`1` 个灰度级）。

## 实践清单

1.  先确认被优化算子是否位精确：看实现里是否有 bitexact 路径与注释，再看测试里用的比较容差。
2.  改写成 SIMD 后，用 `cv::norm(a, b, NORM_INF)` 对比，位精确算子应为 0。
3.  浮点路径对比时，规约类算子（`sum`、`dot`）用相对误差，不要比相等。
4.  注意 `saturate_cast` 与 `cvRound` 的舍入规则，不要混用 `std::round`。

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core/saturate.hpp`、`fast_math.hpp`、`modules/imgproc/src/fixedpoint.inl.hpp`、`resize.cpp`、`color_lab.cpp`
  - IEEE 754-2019
  - David Goldberg, *What Every Computer Scientist Should Know About
    Floating-Point Arithmetic*
