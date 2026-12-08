-----

| Title     | OpenCV SIMD ISA                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:05:36Z`                                 |
| Updated @ | `2026-12-08T08:09:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1763) |

-----

# 各指令集的特性与坑

UI 把差异抹平了大部分，但写高性能算子或排查“只在某个平台结果不同/变慢”的问题时，必须知道各后端的底层行为。本文按平台梳理，素材来自
`intrin_avx.hpp`、`intrin_avx512.hpp`、`intrin_neon.hpp` 与 CMake 配置。上篇见
[设计与文件组织](1759_OpenCV_SIMD_Overview.md)。

## x86：SSE → AVX2 → AVX512

| 世代                   | UI 类型            | 位宽  | 说明                                                |
| -------------------- | ---------------- | --- | ------------------------------------------------- |
| SSE2 / SSE3 / SSE4.x | `v_float32x4` 等  | 128 | x86-64 的基线（SSE2 必有，OpenCV 默认基线为 SSE3）             |
| AVX / AVX2           | `v_float32x8` 等  | 256 | AVX 只有浮点；整数 256 位运算要 AVX2；FMA3 与 FP16（F16C）是单独特性位 |
| AVX512               | `v_float32x16` 等 | 512 | 子集众多，见下                                           |

CMake 里把 AVX512 的组合拆成“特性组”（`cmake/OpenCVCompilerOptimizations.cmake`
文件头的注释）：`AVX512_COMMON`（F+CD）、`AVX512_SKX`（F/CD/BW/DQ/VL，Skylake-X
以后）、`AVX512_CNL`、`AVX512_CLX`（加 VNNI）、`AVX512_ICL`（再加
VBMI/VBMI2/BITALG/VPOPCNTDQ 等）。OpenCV 的 UI 后端 `intrin_avx512.hpp` 以
`CV_AVX512_SKX` 为前提；个别算子（如 `stat`、`count_non_zero`）另外针对 `AVX512_ICL`
分派一个版本。

### 跨 lane 洗牌

AVX2 的 256 位寄存器在很多指令上实际由**两个独立的 128 位 lane**组成，指令只在 lane
内操作。典型后果：`_mm256_packs_epi16` 等打包指令的结果元素顺序是两个 lane
交错的，需要再做一次跨 lane 重排才能得到“自然顺序”。`intrin_avx.hpp` 里的 `v_pack`
都带这个修正：

``` cpp
inline v_int8x32 v_pack(const v_int16x16& a, const v_int16x16& b)
{ return v_int8x32(_v256_shuffle_odd_64(_mm256_packs_epi16(a.val, b.val))); }
```

`_v256_shuffle_odd_64` 内部是 `_mm256_permute4x64_epi64(v,
_MM_SHUFFLE(3, 1, 2, 0))`。UI 替你做了；但自己手写 AVX2 intrinsics 时，凡是
`pack`、`unpack`、`alignr`、`shuffle_epi8` 都要想“lane 边界”。跨 lane
指令（`permute4x64`、`permute2x128`）延迟更高，是 AVX2 向量化的性能热点。

### AVX 与 SSE 混用的惩罚

在部分 Intel 微架构上，**YMM 寄存器上半部分有脏数据**时执行传统（非 VEX 编码）的 SSE
指令，会产生状态切换惩罚（或错误的依赖）。避免办法是在离开 AVX
代码之前执行 `vzeroupper`/`vzeroall`。UI 的约定：

``` cpp
inline void v256_cleanup() { _mm256_zeroall(); }   // intrin_avx.hpp
inline void v512_cleanup() { _mm256_zeroall(); }   // intrin_avx512.hpp
```

因此向量循环结束后调用 `v_cleanup()`（见 [基础
API](1760_OpenCV_SIMD_API_Basic.md)）；编译器在函数边界通常也会自动插入
`vzeroupper`，但跨函数、带内联汇编或库调用的场景仍需注意。

另一个现实问题是**降频**：在一些较旧的 Intel 处理器上，执行重度 AVX2/AVX512
指令会使核心降到更低的频率，可能抵消部分向量化收益；这也是
AVX512 在 CMake 里被作为单独的可选分派项、而不是基线的原因之一。所以 AVX512 版本是否真的更快，必须在目标硬件上实测（见
[OpenCV 性能测试](0431_OpenCV_PerfTest.md)）。

### AVX512 的掩码寄存器

AVX512 引入专用的**掩码寄存器**（`k0–k7`，C 里是 `__mmask16/32/64`）。比较指令直接产生掩码，而不是全
1/全 0 的向量。`intrin_avx512.hpp` 里 `v_signmask` 的实现就是例子：

``` cpp
inline int v_signmask(const v_int32x16& a)
{ return (int)_mm512_cmp_epi32_mask(a.val, _mm512_setzero_si512(), _MM_CMPINT_LT); }
inline int64 v_signmask(const v_int8x64& a)
{ return (int64)_mm512_movepi8_mask(a.val); }
```

后果：512 位的 `v_signmask` 对 8 位元素要返回 **64 位**掩码（`int64`），所以
`intrin_cpp.hpp` 文档里 `v_signmask` 的返回类型随类型变化——写通用代码时不要假设它是
`int`。另外，AVX512 还支持“带掩码的操作”和 `permutex2var`（`intrin_avx512.hpp`
里 interleave 用它实现），这些是 UI 之外的优化空间。

## ARM：NEON、SVE

  - NEON（128 位）：`intrin_neon.hpp`。32 位 ARM 的 `v_float64x2` 不可用，**需要
    AArch64**（`CV_SIMD128_64F`）；检查宏后再用。
  - NEON 可选特性：`NEON_DOTPROD`（`SDOT/UDOT` 指令，对应 `v_dotprod_expand` 的 8
    位加速）、`NEON_FP16`、`NEON_BF16`、`SVE`，在 CMake 的
    `CPU_ALL_OPTIMIZATIONS` 里与 x86 的列表并列；其中 `matmul` 有 `NEON_DOTPROD`
    分派版本（见 `modules/core/CMakeLists.txt`）。
  - 运行时检测依赖 `getauxval`/`/proc/self/auxv` 的 `HWCAP`（见 [CPU
    特性分派](1762_OpenCV_SIMD_CPUDispatch.md)）。
  - SVE 的特殊性：它是向量长度无关的，OpenCV 并没有为它写一个 `intrin_sve.hpp`，而是通过 [HAL 外部库
    KleidiCV](1770_OpenCV_HAL_Replacement.md) 提供加速（UI 文档注明依靠 Arm
    KleidiCV 集成，OpenCV 4.11+）。

## RISC-V

  - `intrin_rvv071.hpp`：RVV 0.7.1，**定长**实现（用于 T-Head 的 GCC 10.4 工具链）；
  - `intrin_rvv_scalable.hpp`：RVV 1.0，**向量长度无关**实现，对应
    `CV_SIMD_SCALABLE`；
  - 另有独立的 [RVV HAL](1770_OpenCV_HAL_Replacement.md)（`hal/riscv-rvv/`），在
    HAL 层为整个函数提供实现。

写 VLA 兼容的算子时要用 `VTraits<T>::vlanes()` 与 `#if (CV_SIMD ||
CV_SIMD_SCALABLE)`（见
[设计篇](1759_OpenCV_SIMD_Overview.md)）；一部分只能在固定宽度下工作的函数在
VLA 后端不可用。

## 其他后端

  - PowerPC VSX（`intrin_vsx.hpp`）、MIPS MSA、LoongArch LSX/LASX、WASM
    SIMD（`intrin_wasm.hpp`，无 64 位浮点）。
  - 这些后端同样在 `intrin.hpp` 里按宏选择；LASX 是 256 位，与 AVX2 一样是“可共存的宽后端”。

## 编译 AVX 代码

从构建角度看 AVX 的几个要点：

  - 带 AVX2 intrinsics 的文件必须以 `-mavx2`（GCC/Clang）或
    `/arch:AVX2`（MSVC）编译，这正是分派文件 `*.avx2.cpp` 单独编译的原因；
  - 只在**基线**里使用 AVX2 会使整个库在没有 AVX2 的机器上崩溃（非法指令）；
  - MSVC 的选项粒度较粗，AVX2 之上的特性组（如 `AVX512_SKX`）依赖编译器版本；更多编译细节见 [AVX
    编译](https://junxnone.github.io/xwiki/#/0150_Hardware_SIMD_AVX_CodeCompile)。

## 小结：写算子时的 ISA 清单

1.  默认走 `vx_` 与 `VTraits`，不要写死宽度；
2.  需要特殊指令时，先看有没有已有的 UI 函数；真没有再用 `#if CV_AVX2` 局部使用原生
    intrinsics，并放在对应分派文件里；
3.  向量循环后 `v_cleanup()`；
4.  在 SSE、AVX2、AVX512 和 NEON 上都验证结果一致（见 [多 ISA
    验证](1765_OpenCV_SIMD_Verification.md)）；
5.  用实测数据决定是否为某个算子增加 AVX512 分派版本。

## Reference

  - `modules/core/include/opencv2/core/hal/intrin_avx.hpp`、`intrin_avx512.hpp`、`intrin_neon.hpp`、`intrin_rvv_scalable.hpp`
  - `cmake/OpenCVCompilerOptimizations.cmake`
  - [Intel Intrinsics
    Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
