-----

| Title     | OpenCV SIMD Verification                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:05:53Z`                                 |
| Updated @ | `2026-12-08T08:09:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1765) |

-----

# 多 ISA 一致性验证

同一份 UI 代码会被编译成多个 ISA 版本，任何一个版本出错都可能被“当前机器恰好不走这条路径”掩盖。OpenCV
的做法是：测试代码本身也按 ISA 分派编译，并在每种 ISA
上跑同一批测试；本地再用环境变量、模拟器去覆盖没有硬件的平台。

## 测试代码的分派编译

`modules/core/CMakeLists.txt` 里的测试分派（注意参数 `TEST` 与 `_force_all`）：

``` cmake
ocv_add_dispatched_file_force_all(test_intrin128 TEST SSE2 SSE3 SSSE3 SSE4_1 SSE4_2 AVX FP16 AVX2 AVX512_SKX)
ocv_add_dispatched_file_force_all(test_intrin256 TEST AVX2 AVX512_SKX LASX)
ocv_add_dispatched_file_force_all(test_intrin512 TEST AVX512_SKX)
```

  - `TEST`：生成到 `test/` 目录；
  - `_force_all`：无论 `CPU_DISPATCH_FINAL` 里有没有，都强制生成列出的所有 ISA 版本（见
    [分派篇](1762_OpenCV_SIMD_CPUDispatch.md)），保证每个指令集的测试代码都被编译。

`test_intrin128.simd.hpp` 在包含 UI 前定义 `CV__SIMD_FORCE_WIDTH 128`，强制只使用
128 位寄存器（`#if CV_SIMD && CV_SIMD_WIDTH != 16 #error`），256/512 位同理，这样即使在
AVX512 机器上也能分别测 128 位路径。

## 测试结构

`modules/core/test/test_intrin_utils.hpp` 里的 `TheTest<R>` 模板（`R` 是向量类型）：

  - `Data<R>` 封装一个向量对应的标量数组，方便构造输入与读取结果；
  - 每个 `test_xxx()` 方法测一类操作，返回 `*this`
    以便链式调用：`test_loadstore()`、`test_interleave()`、`test_expand()`、`test_addsub()`、`test_mul()`、`test_cmp()`、`test_dotprod_expand()`、`test_reduce()`、`test_mask()`、`test_pack<n>()`、`test_extract<n>()`、`test_rotate<n>()`
    ……
  - 每个 lane 都用标量计算期望值，再逐元素与向量结果比较：

<!-- end list -->

``` cpp
Data<R> resD = v_mul(a, b);
for (int i = 0; i < VTraits<R>::vlanes(); ++i)
    EXPECT_EQ(saturate_cast<LaneType>(dataA[i] * dataB[i]), resD[i]);
```

测试函数按元素类型分开（`test_hal_intrin_uint8`、`..._float32` 等），内部是链式调用。

## 按 ISA 实例化

`modules/core/test/test_intrin.cpp` 用宏为每个 ISA × 每种类型生成 gtest 用例：

``` cpp
#define DISPATCH_SIMD128(fn, cpu_opt) do { \
    CV_CPU_CALL_ ## cpu_opt ## _(fn, ()); \
    throw SkipTestException("SIMD128 (" #cpu_opt ") is not available or disabled"); \
} while(0)
#define DEFINE_SIMD_TESTS(simd_size, cpu_opt) \
TEST(hal_intrin ## simd_size, uint8x16_ ## cpu_opt) { DISPATCH_SIMD ## simd_size(test_hal_intrin_uint8, cpu_opt); } ...
DEFINE_SIMD_TESTS(128, CPP_EMULATOR)
DEFINE_SIMD_TESTS(128, BASELINE)
#if defined CV_CPU_DISPATCH_COMPILE_AVX2 || defined CV_CPU_BASELINE_COMPILE_AVX2
DEFINE_SIMD_TESTS(128, AVX2)
#endif
```

要点：

1.  `CV_CPU_CALL_<opt>_` 宏当 CPU 支持该 ISA 时直接 `return` 执行测试；否则落到后面的 `throw
    SkipTestException`，用例被标为**跳过**而非失败；
2.  有一个 **`CPP_EMULATOR`** 版本：使用 `intrin_cpp.hpp`
    的标量模拟（`hal_EMULATOR_CPP`），作为所有硬件版本的“标准答案”；
3.  即使 CPU 不支持某 ISA（如没有 AVX512），代码也会被编译，保证至少编译与链接没问题。

## 在没有硬件的平台上验证

| 办法                   | 说明                                                                                                                                                        |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OPENCV_CPU_DISABLE` | 环境变量，禁用 AVX2/AVX512 等，让同一台机器走低一档的路径；注意只对**分派**特性有效，对基线特性几乎无效                                                                                              |
| Intel SDE            | 软件模拟器，可以模拟尚不存在于本机的 x86 指令集（如 AVX512 变体），在没有 AVX512 硬件的机器上跑 `opencv_test_core --gtest_filter=hal_intrin*`                                                  |
| QEMU user mode       | 模拟 ARM64（含 SVE/NEON\_DOTPROD）、RISC-V（RVV）；`modules/ts/misc/run.py` 提供 `--qemu` 参数，指定 qemu 可执行文件和参数后包装执行测试                                                 |
| 交叉编译                 | 结合 CMake toolchain 文件（`platforms/linux/` 下有 ARM、RISC-V 等 toolchain），在 x86 主机上构建目标平台的测试                                                                    |
| CI 矩阵                | OpenCV 的 PR 工作流（`.github/workflows/PR-4.x.yaml`）包含 Linux x64、ARM64、Windows、macOS ARM64/x86\_64、RISC-V、Android 等任务，见 [测试质量保障](1785_OpenCV_Test_Quality.md) |

运行示例：

``` bash
./bin/opencv_test_core --gtest_filter='hal_intrin*'
OPENCV_CPU_DISABLE=AVX2 ./bin/opencv_test_core --gtest_filter='hal_intrin*'
python3 modules/ts/misc/run.py -a -t core --gtest_filter='hal_intrin*'   # 通过 run.py
```

注意：在用 `OPENCV_CPU_DISABLE` 禁用 AVX2 后，`hal_intrin256` 里的 AVX2 用例应该显示
**skipped** 而不是 passed；看输出中的 skip 数量能确认路径确实被切换了。

## 测试**算子**的多 ISA 一致性

UI 本身通过了不代表算子正确。对算子本身：

1.  精度测试（`opencv_test_*`）在默认 ISA 上跑一次；
2.  再用 `OPENCV_CPU_DISABLE` 逐级禁用 ISA 各跑一次（脚本化：`for f in AVX512_SKX AVX2
    SSE4_2 SSE4_1; do OPENCV_CPU_DISABLE=$f ...;
    done`，注意禁用某个高级特性时，会落到下一个可用版本）；
3.  允许的差异：整数/位精确算子必须逐位一致；浮点算子在 FMA 与非 FMA 版本间可有 1–2 ulp 的差异，测试里用带阈值的比较（见
    [精度测试](1782_OpenCV_Test_Accuracy.md)）；
4.  在 `perf` 里同样可以指定实现对比，见 [性能测试](1783_OpenCV_PerfTest_Writing.md)。

## 常见故障与定位

| 现象              | 可能原因                                                                                |
| --------------- | ----------------------------------------------------------------------------------- |
| 仅在 AVX2 机器上结果错  | 跨 lane 洗牌/打包顺序没处理（见 [ISA 差异](1763_OpenCV_SIMD_ISA.md)）；`v_extract<n>` 在 256 位下的语义差异 |
| 仅在 AVX512 机器上崩溃 | 对齐加载了不对齐地址（64 字节对齐要求）；掩码类型（int vs int64）使用错误                                        |
| 仅在 ARM 上结果不同    | 浮点舍入差异、`v_dotprod_fast` 的求和次序、`v_round` 的实现差异                                       |
| 仅尾部元素错          | 标量收尾逻辑错误；`n - vl` 越界                                                                |
| 测试全被跳过          | CPU 不支持或被 `OPENCV_CPU_DISABLE` 禁用；或者编译时 `CPU_DISPATCH` 未包含该 ISA                     |

## Reference

  - `modules/core/test/test_intrin.cpp`、`test_intrin_utils.hpp`、`test_intrin128.simd.hpp`
  - `modules/core/CMakeLists.txt`、`modules/ts/misc/run.py`
