-----

| Title     | OpenCV SIMD API Basic                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:05:11Z`                                 |
| Updated @ | `2026-12-08T08:09:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1760) |

-----

# 基础 API：类型、加载存储、运算与规约

本文是 [Universal Intrinsics 设计](1759_OpenCV_SIMD_Overview.md) 的 API
篇上半部分：类型、加载存储、基本运算、规约与掩码、尾部处理。API 规格以 `intrin_cpp.hpp`
的文档为准。

## 命名与类型

  - 向量类型：`v_uint8/v_int8/v_uint16/v_int16/v_uint32/v_int32/v_uint64/v_int64/v_float32/v_float64`（“最宽”类型）和对应的定长类型（`v_uint8x16`
    等）。
  - 4.x 起推荐使用**函数式**写法：`v_add(a, b)`、`v_mul(a, b)`、`v_and(a,
    b)`，取代早期的运算符重载 `a + b`；`intrin_legacy_ops.h`
    保留了旧写法的兼容。
  - 元素个数：编译期常量 `v_float32::nlanes`，或通用写法
    `VTraits<v_float32>::vlanes()`（VLA 平台只能用后者，见
    [设计篇](1759_OpenCV_SIMD_Overview.md)）。
  - 函数名后缀表示类型：`vx_setall_u8`、`vx_setzero_f32`、`v_reinterpret_as_s8`。

## 加载与存储

| 操作                                                     | 说明                                                                        |
| ------------------------------------------------------ | ------------------------------------------------------------------------- |
| `vx_load(ptr)` / `v_load(ptr)`                         | 从任意地址加载，不要求对齐                                                             |
| `vx_load_aligned(ptr)`                                 | 要求按向量宽度对齐，否则可能崩溃（SSE 的 `movaps`）；指针一般取自 `fastMalloc` / `AutoBuffer` 等对齐内存 |
| `vx_load_low(ptr)`、`vx_load_halves(p0, p1)`            | 只加载低半，或两个半宽拼接                                                             |
| `vx_load_expand(ptr)`、`vx_load_expand_q(ptr)`          | 加载同时扩宽（如 uchar → ushort / uint）                                           |
| `v_store(ptr, v)`、`v_store_aligned`、`v_store_low/high` | 存储                                                                        |
| `v_load_deinterleave`、`v_store_interleave`             | 2/3/4 通道的解交织与交织（RGB 分离/合并）                                                |
| `vx_setall_*`、`vx_setzero_*`                           | 广播标量 / 清零                                                                 |

对齐：OpenCV 自己分配的缓冲区按 `CV_MALLOC_ALIGN` = 64
字节对齐（`core/include/opencv2/core/private.hpp` 中定义，`fastMalloc`
实现见 `core/src/alloc.cpp`），足够所有后端使用。但图像的**行**起点不一定对齐（`Mat::step`
可能是任意值，ROI 的起点更是任意），所以图像处理里通常用非对齐加载。

## 算术、逻辑与比较

``` cpp
v_float32 a = vx_load(p), b = vx_load(q);
v_float32 c = v_add(v_mul(a, vx_setall_f32(2.f)), b);   // 2a + b
v_store(r, c);
```

  - 算术：`v_add`、`v_sub`、`v_mul`、`v_div`；8 位与 16 位整型的 `v_add`、`v_sub`
    默认**饱和**；需要回绕（如 uchar 模 256）时用
    `v_add_wrap`、`v_sub_wrap`、`v_mul_wrap`。
  - 位运算：`v_and`、`v_or`、`v_xor`、`v_not`；移位 `v_shl`、`v_shr`（`v_shr<N>`
    模板参数形式的立即数移位）。
  - 比较：`v_eq`、`v_ne`、`v_lt`、`v_le`、`v_gt`、`v_ge`，结果是**掩码向量**（元素全 1 或全
    0），可以与 `v_and`、`v_select` 配合：

<!-- end list -->

``` cpp
v_uint8 m = v_gt(x, vx_setall_u8(128));
v_uint8 y = v_select(m, vx_setall_u8(255), vx_setzero_u8());   // 二值化
```

  - 其他：`v_min`、`v_max`、`v_abs`、`v_absdiff`（无符号结果）、`v_sqrt`、`v_invsqrt`、`v_magnitude`。
  - 并非每个操作支持每种类型：`intrin_cpp.hpp` 文档中有按类型的适用矩阵（例如移位不支持 8 位，`v_mul` 对
    `int64` 不支持）。

## 规约与掩码

| 函数                                           | 作用                           |
| -------------------------------------------- | ---------------------------- |
| `v_reduce_sum`、`v_reduce_min`、`v_reduce_max` | 向量内所有元素归约成一个标量               |
| `v_signmask(v)`                              | 每个元素的符号位拼成整数位掩码              |
| `v_check_any(v)`、`v_check_all(v)`            | 是否有（所有）元素的最高位为 1，常用于“比较结果”判定 |
| `v_popcount`                                 | 每元素的置位数                      |
| `v_select(mask, a, b)`                       | 按掩码选择                        |

一个来自源码的例子（`modules/core/src/has_non_zero.simd.hpp`，判断 uchar 数组是否全零）：

``` cpp
const v_uint8 v_zero = vx_setzero_u8();
v_uint8 v0 = vx_load(src); src += VTraits<v_uint8>::vlanes();
v_uint8 v1 = vx_load(src); src += VTraits<v_uint8>::vlanes();
res = v_check_any(v_ne(v_or(v0, v1), v_zero));   // 非零即停止
```

## 尾部处理与收尾

向量循环每次处理 `vlanes()` 个元素，剩余不足一个向量的部分需要单独处理，常见三种做法：

1.  **标量收尾**（最常用）：向量循环之后接一个标量 `for`，处理余下元素。`has_non_zero` 就是 `return res
    || hasNonZero_(src, srcEnd-src);`；
2.  **向后回退重叠处理**：最后一次让指针回退到 `len -
    vlanes()`，重复处理部分元素（仅适用于幂等操作，如拷贝、`min`、`max`，不适用于累加）；
3.  **按步长对齐长度**：`len0 = len & -step` 求出整倍数部分，`step` 为 2 的幂时是常用技巧。

`v_cleanup()` 在循环结束后调用：在 AVX 后端里它会执行 `_mm256_zeroall()`（等价于 `vzeroupper`
一类的效果，避免 AVX–SSE 切换惩罚，详见 [ISA 差异](1763_OpenCV_SIMD_ISA.md)），其他后端为空操作。UI
代码中保持“向量循环后 `v_cleanup()`”的习惯。

## 常用写法清单

  - 区间长度用 `VTraits<T>::vlanes()` 计算步长，不要写死 `16`/`32`。
  - 同一循环中的各向量类型宽度需一致：宽度由元素类型决定，混用不同位宽的类型时需要借助 `v_expand`/`v_pack`（见
    [转换与重排](1761_OpenCV_SIMD_API_Advanced.md)）。
  - 编写时用 `#if (CV_SIMD || CV_SIMD_SCALABLE)` 包住向量路径，`#endif`
    之后保留标量路径，两者都要能工作。

## Reference

  - `modules/core/include/opencv2/core/hal/intrin_cpp.hpp`（接口文档与适用类型矩阵）
  - `modules/core/src/has_non_zero.simd.hpp`
