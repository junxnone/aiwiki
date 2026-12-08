-----

| Title     | OpenCV SIMD Practice                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:05:44Z`                                 |
| Updated @ | `2026-12-08T08:09:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1764) |

-----

# 从标量到 SIMD 的算子改写

本文用一个真实算子 `hasNonZero`（判断数组是否全零）和一个自拟的小例子，走一遍“标量 → UI → 验证”的流程，再讨论如何把已有的
SSE 手写代码迁移到 UI，以及什么时候该让编译器自动向量化。前置：[基础
API](1760_OpenCV_SIMD_API_Basic.md)、[CPU
特性分派](1762_OpenCV_SIMD_CPUDispatch.md)。

## 真实例子：hasNonZero8u

`modules/core/src/has_non_zero.simd.hpp` 中的 8 位版本（节选并加注释）：

``` cpp
static bool hasNonZero8u( const uchar* src, size_t len )
{
    bool res = false;
    const uchar* srcEnd = src+len;
#if (CV_SIMD || CV_SIMD_SCALABLE)
    typedef v_uint8 v_type;
    const v_type v_zero = vx_setzero_u8();
    constexpr const int unrollCount = 2;                         // 一次迭代处理 2 个向量
    int step = VTraits<v_type>::vlanes() * unrollCount;           // 每次迭代消耗的元素数
    int len0 = len & -step;                                       // 向量部分的长度（step 为 2 的幂时的取整技巧）
    const uchar* srcSimdEnd = src+len0;

    int countSIMD = static_cast<int>((srcSimdEnd-src)/step);
    while(!res && countSIMD--)                                    // 找到非零就提前退出
    {
        v_type v0 = vx_load(src);  src += VTraits<v_type>::vlanes();
        v_type v1 = vx_load(src);  src += VTraits<v_type>::vlanes();
        res = v_check_any((v_ne(v_or(v0, v1), v_zero)));          // 或起来再与 0 比较
    }
    v_cleanup();                                                  // 结束向量循环
#endif
    return res || hasNonZero_(src, srcEnd-src);                   // 标量收尾（也是无 SIMD 时的唯一路径）
}
```

值得学习的设计点：

1.  **标量路径始终存在**：向量路径用 `#if (CV_SIMD || CV_SIMD_SCALABLE)` 包起来，函数末尾的标量
    `hasNonZero_` 既处理尾部，也是没有 SIMD 时的完整实现。
2.  **展开**：每次迭代加载两个向量，用 `v_or` 合并后只做一次比较，减少分支；`16u` 版本展开 4 个。
3.  **提前退出**：这是“可短路”的算子，找到答案立刻停止。
4.  **宽度无关**：步长来自 `VTraits<v_type>::vlanes()`，同一份代码在 SSE（16 字节）、AVX2（32
    字节）、AVX512（64 字节）上都对。
5.  在 `has_non_zero.dispatch.cpp` 里通过 `CV_CPU_DISPATCH` 选择 ISA 版本（见
    [分派篇](1762_OpenCV_SIMD_CPUDispatch.md)）。

## 自拟例子：y = a·x + b（float）

``` cpp
void axpy(const float* x, float* y, int n, float a, float b)
{
    int i = 0;
#if (CV_SIMD || CV_SIMD_SCALABLE)
    const int vl = VTraits<v_float32>::vlanes();
    const v_float32 va = vx_setall_f32(a), vb = vx_setall_f32(b);
    for (; i <= n - vl; i += vl)                       // 注意是 n - vl，防止越界
        v_store(y + i, v_fma(vx_load(x + i), va, vb)); // 乘加融合
    v_cleanup();
#endif
    for (; i < n; i++)                                 // 标量收尾，复用同一个 i
        y[i] = a * x[i] + b;
}
```

写 UI 算子的步骤：

1.  **先写正确的标量版本**，并写测试（见 [测试](1782_OpenCV_Test_Accuracy.md)），作为基准；
2.  确定数据类型和**宽度关系**（输入输出元素宽度是否相同；要不要扩宽）；
3.  用 `VTraits<T>::vlanes()` 写循环，循环条件 `i <= n - vl`；
4.  向量循环后 `v_cleanup()`，再接标量尾部；
5.  注意**别名与对齐**：输入输出可能原地（`x == y`）；加载用非对齐版本；
6.  放到 `.simd.hpp` 里并用 `ocv_add_dispatched_file` 注册，使其获得多 ISA 版本；
7.  各 ISA 下验证，再测性能。

## 把 SSE 手写算子迁移到 UI

迁移基本是逐行替换：

| SSE intrinsics                       | UI                                                 |
| ------------------------------------ | -------------------------------------------------- |
| `_mm_loadu_ps(p)` / `_mm_load_ps(p)` | `v_load(p)` / `v_load_aligned(p)`（或 `vx_` 版本）      |
| `_mm_storeu_ps(p, v)`                | `v_store(p, v)`                                    |
| `_mm_add_ps`、`_mm_mul_ps`            | `v_add`、`v_mul`                                    |
| `_mm_adds_epu8`（饱和加）                 | `v_add`（8 位饱和）                                     |
| `_mm_add_epi8`（回绕加）                  | `v_add_wrap`                                       |
| `_mm_packus_epi16`                   | `v_pack_u`（输入 `v_int16`）或 `v_pack`（输入 `v_uint16`）  |
| `_mm_unpacklo/hi_epi8` + 零向量         | `v_expand`                                         |
| `_mm_movemask_epi8`                  | `v_signmask`                                       |
| `_mm_cmpgt_epi8`                     | `v_gt`                                             |
| `_mm_blendv_epi8` / and-or 组合        | `v_select`                                         |
| `_mm_shuffle_epi8`                   | 无直接对应：用 `v_lut`（字节表）或平台专用代码，必要时放在 `#if CV_SSSE3` 里 |

迁移的陷阱：

  - **宽度写死**：原代码按 16 字节一块，迁移后要改为 `vlanes()`；
  - **语义差异**：`v_pack` 家族的饱和语义、`v_dotprod` 的成对相加、`v_extract` 与
    `_mm_alignr_epi8` 的参数顺序不同，需要对照文档；
  - **寄存器中间数组**：原代码把向量放到局部数组再按元素读，在 VLA 平台上数组大小未知，要改写；
  - **单元测试**：迁移前后用同样的随机输入比较输出（见
    [验证篇](1765_OpenCV_SIMD_Verification.md)）。

## 什么时候用自动向量化

| 情形                         | 建议                                                            |
| -------------------------- | ------------------------------------------------------------- |
| 简单逐元素循环，无依赖，类型统一           | 让编译器向量化即可：`-O2/-O3`，加 `restrict`/`#pragma omp simd` 提示；节省维护成本 |
| 需要饱和、打包、重排、定点、查表           | 编译器很难自动生成，用 UI                                                |
| 需要多 ISA 多版本、`CPU_DISPATCH` | 无论手写还是自动向量化，都要放进 `.simd.hpp` 才能得到多个版本                         |
| 性能关键的热点                    | 手写 UI 并实测对比编译器版本                                              |

检查编译器是否真的向量化了：

  - GCC：`-fopt-info-vec-optimized`（成功）、`-fopt-info-vec-missed`（失败原因）；
  - Clang：`-Rpass=loop-vectorize`、`-Rpass-missed=loop-vectorize`；
  - 反汇编：`objdump -d --no-show-raw-insn libopencv_core.so | grep -A30
    "axpy"`，查找 `vmulps`、`vfmadd`、`ymm` 等；
  - 注意 OpenCV 里有 `CV_ENABLE_UNROLLED` 开关：CMake 在未禁用优化且不是 ICC 时置 1（见
    `OpenCVCompilerOptimizations.cmake` 末尾），`hasNonZero_` 里的手动 4
    路展开就受它控制，是给标量路径的帮助。

经验原则：**先测量再手写**。在 [OpenCV 性能测试](0431_OpenCV_PerfTest.md) 里对比“标量 +
编译器优化”与“UI”两个版本，如果提升小于 10–20%，通常不值得增加维护成本。

## Reference

  - `modules/core/src/has_non_zero.simd.hpp`、`has_non_zero.dispatch.cpp`
  - [GCC
    Auto-vectorization](https://gcc.gnu.org/projects/tree-ssa/vectorization.html)
