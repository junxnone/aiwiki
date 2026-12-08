-----

| Title     | OpenCV Test TSFramework                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:08:06Z`                                 |
| Updated @ | `2026-12-08T08:11:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1781) |

-----

# ts 测试框架

`modules/ts` 是 OpenCV 的测试基础设施模块（`opencv_ts`），在 GoogleTest 之上提供：统一的
`main`、测试数据查找、随机数据生成与比较工具、性能测试基类、标签与跳过机制。本文拆解它的结构与用法。总览见
[测试体系总览](1780_OpenCV_Test_Overview.md)。

## 目录结构

``` text
modules/ts/
  include/opencv2/ts.hpp            通用入口：CV_TEST_MAIN、cvtest::TS、随机/比较工具声明
  include/opencv2/ts/ts_perf.hpp    性能测试：perf::TestBase、PERF_TEST_P、SANITY_CHECK、declare
  include/opencv2/ts/ts_ext.hpp     对 GTest 的扩展（TEST 宏的包装、标签等）
  include/opencv2/ts/ts_gtest.h     内嵌的 GoogleTest
  include/opencv2/ts/ocl_test.hpp, ocl_perf.hpp, cuda_test.hpp, cuda_perf.hpp   各后端测试辅助
  src/ts.cpp, ts_func.cpp, ts_arrtest.cpp   TS 类、参考函数（cvtest::add、copy 等）、旧式数组测试基类
  src/ts_perf.cpp, ts_tags.cpp              性能测试实现、标签/跳过
  misc/                                     run.py、summary.py 等脚本
```

命名空间：框架辅助函数在 `cvtest`，OpenCV 测试代码本身在 `opencv_test`（`namespace
opencv_test { ... }`），性能测试在 `perf`。

## CV\_TEST\_MAIN：统一的 main

每个测试可执行文件的 `test_main.cpp` 只有一行：

``` cpp
#include "test_precomp.hpp"
CV_TEST_MAIN("cv")        // 参数是 testdata 下的子目录名
```

宏展开（`ts.hpp`）的要点：

``` cpp
int main(int argc, char **argv) {
    CV_TRACE_FUNCTION();
    { CV_TRACE_REGION("INIT");
      using namespace cvtest; using namespace opencv_test;
      TS* ts = TS::ptr();
      ts->init(resourcesubdir);                              // 设置测试数据子目录
      __CV_TEST_EXEC_ARGS(CV_TEST_INIT0_ ## INIT0)           // 模块自定义初始化（如 CUDA：解析设备参数、setUseOptimized(false)）
      ::testing::InitGoogleTest(&argc, argv);
      ::testing::UnitTest::GetInstance()->listeners().Append(new SystemInfoCollector);   // 在报告里记录 OpenCV 版本、构建类型、编译器、Algorithm hint、Custom HAL、并行框架等
      __CV_TEST_EXEC_ARGS(__VA_ARGS__)                       // 额外的用户初始化
      parseCustomOptions(argc, argv);                        // OpenCV 自己的命令行参数
    }
    return RUN_ALL_TESTS();
}
```

变体：`CV_TEST_MAIN_EX(resourcesubdir, INIT0, ...)` 带自定义初始化钩子；CUDA 测试的
`CV_TEST_INIT0_CUDA` 会解析设备参数、打印设备信息，并 `setUseOptimized(false)`。

## OpenCV 自定义命令行参数

`parseCustomOptions` 解析的选项（`ts.cpp`）：

| 参数                                                                    | 默认                             | 说明                            |
| --------------------------------------------------------------------- | ------------------------------ | ----------------------------- |
| `--test_seed`                                                         | 809564                         | 随机数种子                         |
| `--test_threads`                                                      | \-1                            | 并行线程数（对应 `cv::setNumThreads`） |
| `--test_bigdata`                                                      | false                          | 运行大数据测试（≥ 2 GB）               |
| `--test_debug`                                                        | 0                              | 调试信息级别（0 无，1 基本，\>1 更多）       |
| `--test_require_data`                                                 | 取决于 `OPENCV_TEST_REQUIRE_DATA` | 缺少非必需数据时失败而不是跳过               |
| `--test_tag`、`--test_tag_skip`、`--test_tag_enable`、`--test_tag_force` | 空                              | 标签过滤（见下）                      |

这些参数与 GTest 自己的 `--gtest_filter`、`--gtest_repeat`、`--gtest_shuffle` 并用。

## 写测试：TEST / TEST\_P / 参数化

OpenCV 直接使用 GTest 宏。`opencv_test` 命名空间里重新导出了 `Combine`、`Values`
等常用名字；`ts.hpp` 里 `using perf::MatDepth, MatType` 提供类型参数。

``` cpp
namespace opencv_test { namespace {

TEST(Core_Add, AddToColumnWhen3Rows)                // 固定用例
{
    Mat m1(3, 5, CV_32F, Scalar(1)), m2 = Mat::ones(3, 5, CV_32F);
    ...
    EXPECT_EQ(0, cvtest::norm(expected, actual, NORM_INF));
}

typedef tuple<Size, MatType, int> Params;           // 参数化
class Foo : public ::testing::TestWithParam<Params> {};
TEST_P(Foo, basic)
{
    Size sz = get<0>(GetParam()); int type = get<1>(GetParam()); int k = get<2>(GetParam());
    ...
}
INSTANTIATE_TEST_CASE_P(/**/, Foo, Combine(Values(Size(1,1), Size(640,480)),
                                             Values(CV_8UC1, CV_32FC3), Values(3, 5)));
}}
```

要点：

  - **命名**：测试套件名以模块名开头（`Core_`、`Imgproc_`、`Photo_`），便于 `--gtest_filter`；
  - `Combine` 做笛卡尔积，`Values` 列出取值，`ValuesIn(vector)`
    从容器取值，`testing::Bool()` 取 true/false；
  - 参数多时用 `tuple` + `get<N>(GetParam())`，或
    `CV_ENUM`/`CV_FLAGS`（`ts_perf.hpp`）定义带名字的枚举参数，使测试名更可读；
  - `SCOPED_TRACE` 在失败时给出上下文信息；失败信息用 `<<` 追加（尺寸、类型、索引），能显著缩短定位时间。

## 测试数据

  - 数据来自 `opencv_extra` 仓库的 `testdata/`。`TS::ts->init(resourcesubdir)`
    设置默认子目录（如 `cv`），之后用 `cvtest::findDataFile("cv/shared/lena.png")`
    查找文件；
  - 数据根目录由环境变量 `OPENCV_TEST_DATA_PATH` 指定，也可在 CMake 里
    `-DOPENCV_TEST_DATA_PATH=...`；安装版通过 `OPENCV_TEST_DATA_INSTALL_PATH`；
  - 找不到文件时：数据是**必需**的 → 测试失败；**可选** → 抛
    `SkipTestException`，用例被标记跳过（`--test_require_data`
    可把跳过变成失败）；
  - 原则：**能用代码生成的数据就不要加文件**，用
    `cvtest::randomMat`、`Mat::eye`、渐变图；必须的数据要尽量小，并提交到
    `opencv_extra`（与代码 PR 配套提交）。

## 标签（tag）与跳过

`ts.hpp` 定义了一组标签宏，测试里用 `applyTestTag(...)` 声明：

| 标签                                         | 含义（节选）         | 默认                               |
| ------------------------------------------ | -------------- | -------------------------------- |
| `CV_TEST_TAG_MEMORY_512MB`、`_1GB`、`_2GB`   | 占用内存档位         | 启用（2GB 在 32 位配置下禁用）              |
| `CV_TEST_TAG_MEMORY_6GB`、`_14GB`           | 更大内存           | **默认禁用**（`--test_bigdata` 才启用）   |
| `CV_TEST_TAG_LONG`                         | 桌面单线程 5 秒以上    | 启用                               |
| `CV_TEST_TAG_VERYLONG`                     | 20 秒以上         | **默认禁用**                         |
| `CV_TEST_TAG_DEBUG_LONG`、`_DEBUG_VERYLONG` | Debug 构建下更慢的情形 | `DEBUG_VERYLONG` 在 `_DEBUG` 下禁用  |
| `CV_TEST_TAG_SIZE_HD`、`_FULLHD`、`_4K`      | 分辨率档位          | 启用（valgrind/覆盖率运行建议关闭 FULLHD/4K） |

用法：

``` cpp
TEST(Imgproc_Resize, huge)
{
    applyTestTag(CV_TEST_TAG_MEMORY_6GB, CV_TEST_TAG_VERYLONG);   // 声明：占 6GB 内存、很慢
    ...
}
```

命令行控制：`--test_tag_skip=<tags>`（额外跳过）、`--test_tag_enable=<tags>`（启用默认禁用的）、`--test_tag_force=<tags>`、`--test_tag=<tags>`（只运行有这些标签的）。被跳过的用例会在结束时汇总统计（`ts_tags.cpp`
记录每个标签的跳过计数）。

好处：开发机上快速跑（跳过大内存/超慢），CI/夜间任务再用 `--test_bigdata` 与 `--test_tag_enable`
跑全套。

## 随机测试与种子复现

  - 随机数据：`cvtest::randomMat(rng, size, type, minVal, maxVal,
    useRoi)`、`randomSize`、`randomType`；
  - RNG 种子固定（`ARITHM_RNG_SEED` 或 `--test_seed`，默认
    809564），所以**默认是确定性的**，同一次构建重复运行结果一致；
  - 复现随机失败：失败信息里打印 `testCase #N` 与关键参数，再用同样的种子重跑；要扩大覆盖时改 `--test_seed`
    多次运行（CI 常用不同种子）；
  - 随机测试里要把**所有影响结果的随机量**都打印出来（尺寸、类型、掩码是否存在），否则失败不可复现；
  - `--gtest_repeat=N --gtest_shuffle` 配合不同种子做 soak 测试。

## ts 里的参考函数

`cvtest::`
命名空间有一套**朴素、易读的参考实现**（`ts_func.cpp`）：`cvtest::add`、`copy`、`convert`、`transpose`、`norm`、`minMaxLoc`、`filter2D`
等。它们不追求速度，只追求显然正确，是 accuracy 测试里的“标准答案”。写新测试时优先复用，不要拿被测函数自己当参考，见
[精度测试写法](1782_OpenCV_Test_Accuracy.md)。

## 报告与环境信息

`SystemInfoCollector` 监听器在测试开头输出并记录：OpenCV 版本、VCS 版本、构建类型、编译器、Algorithm
hint、Custom HAL、并行框架、CPU 特性等；这些会写进 XML 属性，供 `summary.py` 等工具与 CI
使用。性能测试里 `perf_instrument`、`perf_collect_impl`
可以额外记录实际用到的实现（见
[性能测试](1783_OpenCV_PerfTest_Writing.md)）。

## 常见问题

| 现象                     | 原因                                                                 |
| ---------------------- | ------------------------------------------------------------------ |
| 测试大量 skipped           | 没设置 `OPENCV_TEST_DATA_PATH`；或被标签默认跳过（大内存/超慢）                       |
| 找不到 `test_precomp.hpp` | 没有重新运行 CMake；或缺少该模块的测试目录                                           |
| 同一测试每次结果不同             | 使用了 `time()` 或未固定种子的 RNG                                           |
| 结果在不同机器上不同             | 依赖未定义行为或 SIMD/浮点差异；对比阈值设置不当，见 [精度测试](1782_OpenCV_Test_Accuracy.md) |
| 并行下测试崩溃                | 全局状态、线程不安全；用 `--test_threads=1` 对照                                 |

## Reference

  - `modules/ts/include/opencv2/ts.hpp`、`ts_perf.hpp`、`modules/ts/src/ts.cpp`、`ts_tags.cpp`
  - [GoogleTest Primer](https://google.github.io/googletest/primer.html)
