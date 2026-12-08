-----

| Title     | OpenCV SIMD API Advanced                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:05:20Z`                                 |
| Updated @ | `2026-12-08T08:09:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1761) |

-----

# 进阶 API：转换、重排、点积与查表

承接 [基础
API](1760_OpenCV_SIMD_API_Basic.md)：本文覆盖实际算子里频繁出现、也最容易写错的部分——类型扩宽与打包、重排、点积、取整与转换、查表。规格以
`intrin_cpp.hpp` 文档为准。

## 扩宽与打包

图像处理常把 8/16 位像素扩宽到 16/32 位做运算，再收窄回去。

| 函数                                            | 作用                                                                      |
| --------------------------------------------- | ----------------------------------------------------------------------- |
| `v_expand(a, b0, b1)`                         | 把一个向量扩宽成两个，元素宽度翻倍（如 `v_uint8` → 两个 `v_uint16`）；`v_expand_low/high` 只取一半 |
| `v_load_expand(ptr)` / `v_load_expand_q(ptr)` | 加载时直接扩宽 2 倍 / 4 倍                                                       |
| `v_mul_expand(a, b, c, d)`                    | 乘法并扩宽，避免溢出                                                              |
| `v_pack(a, b)`                                | 两个向量收窄拼成一个，**饱和**                                                       |
| `v_pack_u(a, b)`                              | 有符号收窄到无符号并饱和（如 `v_int16` → `v_uint8`）                                   |
| `v_rshr_pack<n>(a, b)`                        | 先右移 n 位并四舍五入再饱和收窄，定点运算常用                                                |
| `v_pack_store(ptr, a)`、`v_pack_u_store`       | 收窄并直接存储                                                                 |
| `v_pack_b`                                    | 把比较结果掩码向量压缩到更窄的类型                                                       |

`box_filter.simd.hpp` 里有一个具体的收窄存储例子：把两个 int32 向量打包成 `uchar`
输出——`v_pack_store(D, v_pack(v_reinterpret_as_u32(a),
v_reinterpret_as_u32(b)))`，先 32→16 再 16→8。

典型的 8 位像素处理模板：

``` cpp
v_uint8 s = vx_load(src);
v_uint16 lo, hi; v_expand(s, lo, hi);          // 扩到 16 位
lo = v_add(v_mul(lo, k), b); hi = v_add(v_mul(hi, k), b);   // 在 16 位上运算
v_store(dst, v_pack(lo, hi));                    // 饱和收窄回 8 位
```

## 重排与交织

| 函数                                                          | 作用                                           |
| ----------------------------------------------------------- | -------------------------------------------- |
| `v_load_deinterleave` / `v_store_interleave`                | 2/3/4 通道在内存中交织与向量中分离之间转换                     |
| `v_zip(a, b, c, d)`、`v_combine_low/high`、`v_recombine`      | 两个向量元素的交错与拼接                                 |
| `v_reverse(a)`                                              | 元素逆序                                         |
| `v_extract<n>(a, b)`                                        | 把 a、b 拼接后从第 n 个元素开始取一个向量，滑动窗口类算法（滤波的邻域读取）的核心 |
| `v_rotate_left/right<n>`                                    | 整体左/右移 n 个元素                                 |
| `v_interleave_pairs`、`v_interleave_quads`、`v_pack_triplets` | 元素对 / 四元组重排、丢弃每 4 个中的最后 1 个                  |
| `v_transpose4x4`                                            | 4×4 转置（`float`、`int` 32 位）                   |
| `v_broadcast_element<i>`                                    | 把第 i 个元素广播到所有位置                              |

`v_extract` 的价值：一维滤波中，要得到“左移一个元素的向量”，不用再次非对齐加载，而是用已加载的相邻两个向量拼接得到，减少访存。

## 点积与融合乘加

``` cpp
// v_dotprod：相邻两个乘积求和，结果元素宽度加倍，数量减半
//   {A1 A2 ...} 16 位  x  {B1 B2 ...} 16 位  ->  {A1B1+A2B2 ...} 32 位
v_int32 s = v_dotprod(a16, b16);
v_int32 s2 = v_dotprod(a16, b16, c32);   // 再加累加器 c
```

  - `v_dotprod_fast`：允许平台改变相邻对的求和顺序，可能比 `v_dotprod`
    更快，但各平台结果的元素顺序不同——只适合最后会做**全部规约**的场景（如求总和、点积），不能用于需要按位置读出结果的场景。
  - `v_dotprod_expand` / `_fast`：用于 8 位输入，一步得到 32 位累加（INT8 量化推理里很常见）。
  - `v_fma(a, b, c)` = a·b + c，仅对**浮点和有符号 32 位整数**；`v_muladd` 同义。无硬件 FMA
    的平台上是“乘后加”，数值上与硬件 FMA 略有差别（FMA 只舍入一次）。
  - `v_matmul`：向量与 4×4 矩阵相乘。

## 取整与类型转换

| 函数                                                           | 说明                                                                                |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| `v_round`、`v_floor`、`v_ceil`、`v_trunc`                       | 浮点向量取整，返回**整型向量**（如 `v_float32` → `v_int32`）；各后端的舍入方式需对照 `intrin_cpp.hpp` 与后端实现确认 |
| `v_cvt_f32(v_int32)`、`v_cvt_f32(v_float64, ...)`、`v_cvt_f64` | 整数↔浮点、单精↔双精转换；转 `double` 时元素数减半                                                   |
| `v_reinterpret_as_u8` 等                                      | 按位重新解释，不改变数据                                                                      |

要点：从 `double` 转 `float` 会把两个 `v_float64` 合成一个 `v_float32`；反之一个
`v_float32` 要拆成 low/high 两个
`v_float64`——这些“数量变化”与扩宽/收窄一样，决定了循环里一次处理多少元素。

## 查表

  - `v_lut(tab, idx)`：用向量下标查表，对 `uchar`、`int`、`float` 表都有重载；x86 上是
    gather 指令或标量模拟，不同平台速度差异较大。
  - `lut.simd.hpp` 的注释提到：非 x86（NEON 等）受益于 `v_lut`，而 x86 上有其他更优路径（对 8
    位表，使用字节洗牌，AVX512 VBMI 平台用 `vpermb`）。源码里可以看到针对不同 ISA
    做不同实现的取舍。

## 数学函数

`intrin_math.hpp` 提供 `v_exp`、`v_log`、`v_erf`、`v_sin`、`v_cos` 等，在 UI
之上用多项式逼近实现，对 `float32`/`float64` 适用；`v_sqrt`、`v_invsqrt`
是对应硬件指令（`invsqrt` 可能是近似指令加修正）。

## 常见错误

1.  忘记 `v_add` 对 8/16 位整数是饱和的，需要回绕时用 `v_add_wrap`。
2.  `v_pack` 之前没有保证输入范围，饱和值与预期不同；
3.  用 `v_dotprod_fast` 却按位置读取结果；
4.  `v_extract<n>` 的 n 必须是编译期常量，且不超过 `vlanes()`；VLA 平台上 `vlanes()`
    不是常量，相关函数的使用方式需要查对应后端；
5.  混用了不同宽度的类型（如 `v_uint8` 与 `v_uint16`）却默认它们有相同元素数。

## Reference

  - `modules/core/include/opencv2/core/hal/intrin_cpp.hpp`
  - `modules/imgproc/src/box_filter.simd.hpp`、`modules/core/src/lut.simd.hpp`
