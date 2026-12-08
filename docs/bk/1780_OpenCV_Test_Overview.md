-----

| Title     | OpenCV Test Overview                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:07:58Z`                                 |
| Updated @ | `2026-12-08T08:11:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1780) |

-----

# 测试体系总览

OpenCV
的质量保障靠三类测试：**accuracy（精度/正确性）**、**perf（性能）**、**sanity（性能测试输出的回归校验）**。它们共用一个测试框架模块
`ts`（基于 GoogleTest），每个功能模块各有一个测试目录。本文从全局讲清结构与运行方法，后面几篇分别深入。源码版本 4.15-dev
/ 5.2-dev。

## 三类测试

| 类别       | 目的                                                  | 可执行文件                                    | 目录                        |
| -------- | --------------------------------------------------- | ---------------------------------------- | ------------------------- |
| accuracy | 功能正确：与参考实现对比、边界与异常、回归用例                             | `opencv_test_<模块>`（如 `opencv_test_core`） | `modules/<m>/test/`       |
| perf     | 测性能：给定输入尺寸/类型的耗时统计                                  | `opencv_perf_<模块>`                       | `modules/<m>/perf/`       |
| sanity   | perf 测试的“结果正确性”快速校验：每个 perf 用例输出与记录好的结果比对，保证优化没改变结果 | 同上（带参数运行）                                | 同 perf；数据在 `opencv_extra` |

CMake 在 `ocv_add_accuracy_tests()` 与 `ocv_add_perf_tests()`
中自动登记这三类（`cmake/OpenCVModule.cmake`）：

``` cmake
ocv_add_test_from_target("${the_target}" "Performance" "${the_target}")
ocv_add_test_from_target("opencv_sanity_${name}" "Sanity" "${the_target}"
                         "--perf_min_samples=1" "--perf_force_samples=1" "--perf_verify_sanity")
ocv_add_test_from_target("${the_target}" "Accuracy" "${the_target}")
```

即：sanity 其实就是**同一个 perf 可执行文件**，用最少的采样次数（1 次）运行，并开启
`--perf_verify_sanity`（没有回归数据就失败）。因此 perf 用例既要测速度，也要用
`SANITY_CHECK(...)` 声明输出以便校验。

## 构建开关

| CMake 选项                                                                 | 默认                                                      | 说明                                          |
| ------------------------------------------------------------------------ | ------------------------------------------------------- | ------------------------------------------- |
| `BUILD_TESTS`                                                            | 开（打包发行 `INSTALL_CREATE_DISTRIB` 时关；Apple framework 不适用） | 构建 accuracy 测试                              |
| `BUILD_PERF_TESTS`                                                       | 同上                                                      | 构建 perf 测试                                  |
| `OPENCV_BUILD_TEST_MODULES_LIST` / `OPENCV_BUILD_PERF_TEST_MODULES_LIST` | 空（即全部）                                                  | 只为指定模块构建测试（`all` 或分号分隔列表），编译时间长时很有用         |
| `OPENCV_TEST_DATA_PATH`                                                  | 无                                                       | 指向 `opencv_extra/testdata`，让测试找到图像、视频、模型等数据 |
| `INSTALL_TESTS`                                                          | 关                                                       | 安装测试可执行文件与数据                                |

构建目标：`opencv_tests`（所有 accuracy 测试）、`opencv_perf_tests`（所有 perf
测试），也可以单独构建某个模块：`cmake --build . --target
opencv_test_imgproc -j`。

加速编译：只为自己改动的模块建测试，如 `-DBUILD_LIST=core,imgproc,ts
-DOPENCV_BUILD_TEST_MODULES_LIST=core,imgproc`（模块依赖见 OpenCV RoadMap
的“构建系统”一章）。`world` 模式（`BUILD_opencv_world`）下会关闭预编译头相关处理。

## 模块里的目录约定

``` text
modules/imgproc/
  src/            实现
  include/        公共头文件
  test/           accuracy 测试：test_*.cpp，test_precomp.hpp，test_main.cpp
  test/ocl/       OpenCL（T-API）精度测试
  perf/           perf 测试：perf_*.cpp，perf_precomp.hpp，perf_main.cpp
  perf/opencl/    OpenCL perf 测试
  misc/           语言绑定相关（java、python、js 测试与配置）
```

约定：

  - `CMake` 用 `file(GLOB_RECURSE test_srcs "${test_path}/*.cpp")`
    自动收集测试源文件，**新增 `test_*.cpp` 重新运行 CMake 即可生效**；
  - 每个测试可执行文件有各自的
    `test_main.cpp`/`perf_main.cpp`，只有一行：`CV_TEST_MAIN("cv")`
    或 `CV_PERF_TEST_MAIN(imgproc)`（见 [ts
    框架](1781_OpenCV_Test_TSFramework.md)）；
  - 预编译头：`test_precomp.hpp` / `perf_precomp.hpp`，集中 include 被测模块与
    `opencv2/ts.hpp`；
  - 带 SIMD 分派的测试文件：`ocv_add_dispatched_file(<name> TEST <ISA>...)` 生成各
    ISA 版本，见 [多 ISA 验证](1765_OpenCV_SIMD_Verification.md)；
  - 测试依赖 `opencv_ts`、被测模块、`opencv_imgcodecs`（以及 accuracy 里的
    `opencv_videoio`），所以需要先构建这些模块。

## 运行

直接运行（GoogleTest 参数通用）：

``` bash
./bin/opencv_test_core --gtest_list_tests
./bin/opencv_test_core --gtest_filter='Core_Add*:*CopyTo*'
./bin/opencv_perf_imgproc --gtest_filter='*medianBlur*' --perf_min_samples=5 --perf_force_samples=20
```

通过 ctest：`ctest -R Accuracy -j8`、`ctest -L
opencv_imgproc`（按模块标签，标签是模块名，另有
`AccuracyTest`/`PerfTest`）、`ctest -R Sanity`（对应上面的 sanity 目标）。

通过 OpenCV 自带的包装脚本 `modules/ts/misc/run.py`（适合 CI，处理环境变量、XML
输出、qemu/valgrind 包装）：

``` bash
python3 modules/ts/misc/run.py -a -t core --gtest_filter='*CopyTo*'     # -a: accuracy；默认是 perf
python3 modules/ts/misc/run.py -t imgproc --check                       # perf 的快速检查：min_samples=1, force_samples=1
```

`run.py` 的主要选项：`-t MODULES` 指定模块，`-b` 黑名单，`-a/--accuracy`，`--check`（等价于
`--perf_min_samples=1 --perf_force_samples=1`），`-w`
工作目录，`--valgrind`、`--qemu`、`--trace` 等；它会把输出写成
`<模块>_<时间戳>.xml`，供报告工具使用。

## 环境变量与数据

| 变量                                | 作用                                                                 |
| --------------------------------- | ------------------------------------------------------------------ |
| `OPENCV_TEST_DATA_PATH`           | 测试数据根目录（来自 `opencv_extra/testdata`）；perf 的 sanity 数据在其 `perf/` 子目录 |
| `OPENCV_TEST_REQUIRE_DATA`        | 为真时，缺少数据**失败**而不是跳过                                                |
| `OPENCV_TEST_DEBUG`               | 调试级别                                                               |
| `OPENCV_TEST_CHECK_OPTIONAL_DATA` | 检查可选数据是否存在                                                         |
| `OPENCV_PERF_VALIDATION_DIR`      | perf 验证结果目录                                                        |

没有设置 `OPENCV_TEST_DATA_PATH`
时，依赖外部数据的测试会被跳过（`SkipTestException`），所以**跑完看到
passed 很多、skipped 也很多**是常见现象——要看 skip 的原因。

## 三类测试的分工建议

  - 新功能/新算子：必有 accuracy 测试（与参考实现对比），热点算子再加 perf 测试；
  - 修 bug：写一个**能复现 bug 的回归测试**，先看它失败再修；
  - 性能优化：改前后用同一个 perf 测试对比，并保证 sanity/accuracy 全绿（结果没变）；
  - 多后端（SIMD、OpenCL、CUDA、HAL）：在各后端都跑 accuracy，见
    [多后端测试](1784_OpenCV_Test_MultiBackend.md)。

## 阅读与上手顺序

1.  读 `modules/core/test/test_arithm.cpp`（参考实现与随机测试的典范）；
2.  读 `modules/ts/include/opencv2/ts.hpp`、`ts_perf.hpp`；
3.  在本机构建 `core`、`imgproc` 的测试，跑一遍；
4.  为自己的小改动写一个测试，观察失败与通过；
5.  阅读
    [精度测试写法](1782_OpenCV_Test_Accuracy.md)、[性能测试写法](1783_OpenCV_PerfTest_Writing.md)。

## Reference

  - `cmake/OpenCVModule.cmake`（`ocv_add_accuracy_tests`、`ocv_add_perf_tests`）、`CMakeLists.txt`（`BUILD_TESTS`）
  - `modules/ts/misc/run.py`
  - [OpenCV Wiki:
    HowToUsePerfTests](https://github.com/opencv/opencv/wiki/HowToUsePerfTests)
