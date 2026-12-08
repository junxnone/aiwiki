-----

| Title     | OpenCV Test Quality                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:08:41Z`                                 |
| Updated @ | `2026-12-08T08:12:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1785) |

-----

# 质量保障：Sanitizer、覆盖率、fuzz 与 CI

测试能发现“逻辑错误”，但内存越界、数据竞争、未定义行为这类问题需要专门的工具；覆盖率告诉你测试盖到了哪里；fuzz
针对解析类代码（图像/视频/模型）找崩溃；CI 保证所有平台持续通过。本文说明在 OpenCV
里如何使用它们。前置：[测试体系总览](1780_OpenCV_Test_Overview.md)。

## Sanitizer

OpenCV 本身没有 `-DENABLE_ASAN` 这类开关，用的是**编译器标志 + 一个辅助选项**：

``` bash
cmake -S opencv -B build-asan -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer" \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer" \
  -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=address,undefined" \
  -DCMAKE_SHARED_LINKER_FLAGS="-fsanitize=address,undefined" \
  -DOPENCV_ENABLE_MEMORY_SANITIZER=ON \
  -DWITH_IPP=OFF -DWITH_OPENCL=OFF
```

要点：

  - `OPENCV_ENABLE_MEMORY_SANITIZER`（`CMakeLists.txt`，默认 OFF，描述为“Better
    support for memory/address sanitizers”）：打开后定义
    `OPENCV_ENABLE_MEMORY_SANITIZER=1`，让 OpenCV 内部的内存分配/缓存配合
    sanitizer（例如避免自定义池掩盖错误）；
  - 常用的
    sanitizer：AddressSanitizer（越界、释放后使用）、UndefinedBehaviorSanitizer（溢出、对齐、空指针）、ThreadSanitizer（数据竞争，**不能与
    ASan 同时使用**，另开一个构建目录：`-fsanitize=thread`）、MemorySanitizer（未初始化读，需要
    clang 且全部依赖都用 MSan 编译，配置成本高）；
  - 第三方二进制库（ippicv）没有被插桩，会有漏报；调试 sanitizer 问题时建议 `-DWITH_IPP=OFF`；
  - 运行：`ASAN_OPTIONS=detect_leaks=1:abort_on_error=1
    ./bin/opencv_test_core`；SIMD 代码（`v_load` 越界读）是 ASan 最容易发现的问题来源——UI
    向量加载读越界是典型 bug（见 [SIMD 实战](1764_OpenCV_SIMD_Practice.md) 的尾部处理）；
  - ThreadSanitizer 配合并行：`TSAN_OPTIONS=halt_on_error=1
    ./bin/opencv_test_imgproc --test_threads=4`，用来排查
    [并行实践](1768_OpenCV_ParallelFor_Practice.md) 里说的数据竞争；
  - 已知误报：OpenCV 内置线程池（`parallel_impl.cpp`）里有针对 TSAN
    的属性标注（`no_sanitize("thread")`）和注释，说明某些读写是有意为之（注释引用了
    issue \#19463）。

## Valgrind

适合没有 sanitizer 或需要查泄漏的环境。`run.py` 内置支持：

``` bash
python3 modules/ts/misc/run.py -a -t core --valgrind \
    --valgrind_supp platforms/scripts/valgrind.supp \
    --valgrind_opt=--leak-check=full
```

  - 仓库提供抑制文件
    `platforms/scripts/valgrind.supp`、`valgrind_3rdparty.supp`，屏蔽已知的第三方库告警；
  - Valgrind
    很慢（数十倍），要缩小范围：`--gtest_filter`，并用标签关闭大图用例：`--test_tag_skip=size_fullhd,size_4k,mem_2gb,long`（见
    [ts 框架](1781_OpenCV_Test_TSFramework.md) 的标签说明；`ts.hpp` 注释就写明
    FULLHD/4K 用例在 valgrind/覆盖率运行时应禁用）；
  - 不支持 AVX512 的指令集模拟：Valgrind 对新指令集支持滞后时，用 `OPENCV_CPU_DISABLE` 让
    OpenCV 避开它们。

## 覆盖率

CMake 选项 `ENABLE_COVERAGE`（`CMakeLists.txt`，仅 GCC 可用，默认 OFF，描述“Enable
coverage collection with GCov”）：

``` bash
cmake ... -DCMAKE_BUILD_TYPE=Debug -DENABLE_COVERAGE=ON    # 编译与链接加 --coverage
cmake --build . -j && ctest -R Accuracy
gcovr -r ../opencv --html-details cov.html build/            # 或 lcov + genhtml
```

读覆盖率的方法：

1.  区分**行覆盖**与**分支覆盖**；对 SIMD 代码，某个 ISA 的 `.simd.hpp` 只有在**该 ISA
    版本被运行**时才有覆盖，所以应在多种 ISA 下合并覆盖率（用 `OPENCV_CPU_DISABLE`
    多次运行，再合并 `.gcda`）；
2.  `#ifdef HAVE_OPENCL`、`#if CV_AVX512` 保护的代码，在没有对应硬件/构建的机器上永远是
    0——不要把它当成“测试缺失”，除非你能在对应配置下跑；
3.  看**没有被覆盖的错误处理分支**：参数校验、异常路径，这些正是精度测试容易漏掉的（补 `EXPECT_THROW` 用例）；
4.  覆盖率是**必要不充分**指标：100% 行覆盖不代表数值正确；
5.  覆盖率运行要关大尺寸、长耗时用例，Debug 构建下尤其慢。

## fuzz 与输入安全

OpenCV 有大量**解析不可信输入**的代码：`imgcodecs`（JPEG/PNG/TIFF/WebP/EXR
解码）、`videoio`、`FileStorage`（XML/YAML/JSON）、`dnn`
的模型导入（ONNX、TensorFlow、Caffe）。这类代码最适合
**fuzz（模糊测试）**：用随机/变异输入反复调用，找崩溃、越界、无限循环、超大内存分配。

实践：

  - OpenCV 参与 Google 的 OSS-Fuzz 持续模糊测试服务（具体 fuzz
    目标以其项目配置为准），发现的崩溃按安全问题修复；
  - 自己做一个 libFuzzer 目标：

<!-- end list -->

``` cpp
extern "C" int LLVMFuzzerTestOneInput(const uint8_t* data, size_t size)
{
    try {
        cv::Mat img = cv::imdecode(cv::Mat(1, (int)size, CV_8U, (void*)data), cv::IMREAD_UNCHANGED);
    } catch (const cv::Exception&) {}      // 可预期的异常不是 bug；崩溃、sanitizer 报错才是
    return 0;
}
```

编译：`clang++ -fsanitize=fuzzer,address fuzz.cpp -I... -lopencv_imgcodecs
-lopencv_core`，并准备种子语料（几个小的合法文件）加快覆盖；

  - 编写解析代码时的防御原则：**所有尺寸与计数先校验再分配**（防止超大分配）、算术溢出检查（`size_t`
    乘法）、对嵌套深度/循环次数设上限、使用 `CV_Assert` 把失败转成异常；
  - 修 fuzz 发现的崩溃时：为它加一个**回归测试**（最小输入文件放进
    `opencv_extra`，或在测试里用字节数组构造），确保不会复发。

## 持续集成

OpenCV 的 PR 工作流（`.github/workflows/PR-4.x.yaml`；5.x 有对应文件）调用外部仓库
`opencv/ci-gha-workflow` 的可复用工作流。当前文件里的任务（节选）：

| 任务                                           | 说明                                                                         |
| -------------------------------------------- | -------------------------------------------------------------------------- |
| Linux、Linux-no-HAL、Linux-Alpine              | x86-64 Linux 常规构建与测试；**no-HAL** 验证关闭所有 HAL 后行为；Alpine（musl libc）检查 libc 兼容 |
| Windows                                      | MSVC 构建与测试                                                                 |
| Ubuntu2404-ARM64、ARM64-Debug                 | AArch64 原生（NEON 路径）；Debug 构建会暴露更多断言                                        |
| Ubuntu2004-x64-OpenVINO                      | OpenVINO 后端的 DNN 测试                                                        |
| Ubuntu2004-x64-CUDA                          | 仅在 PR 带 `category: dnn`（含 onnx）标签时运行                                       |
| macOS-ARM64、macOS-x86\_64、macOS-ARM64-Vulkan | Apple 平台                                                                   |
| iOS、Android-SDK                              | 移动平台构建                                                                     |
| TIM-VX 后端测试                                  | DNN 的 NPU 后端                                                               |
| RISCV                                        | RISC-V（RVV）交叉构建/模拟运行                                                       |
| docs                                         | 文档构建（Doxygen）                                                              |

另有定时工作流（`4.x.yml`：每天一次的 CodeQL 静态分析，`workflow_dispatch` 可手动触发）。PR
模板（`.github/PULL_REQUEST_TEMPLATE.md`）要求勾选：许可、**目标分支正确**（新功能进
5.x，4.x 只接收 bug 修复与小改动）、引用 bug、**有精度测试、性能测试与 opencv\_extra
里的测试数据（同名分支）**、文档与示例可构建。

### CI 失败排查

1.  先看是哪个平台/配置失败：只有 ARM64 → NEON 路径或浮点差异；只有 Windows →
    MSVC/路径/`size_t`；只有 Debug →
    断言（`CV_DbgAssert`）、未初始化、迭代器检查；只有
    no-HAL → 你的改动在无 HAL 路径下回归；
2.  下载失败日志与 XML，找第一个失败的用例，本地用同样的 `--gtest_filter` 和 `--test_seed` 复现；
3.  与主干对比：失败是否在没有你的改动时也出现（flaky 或已知失败）；
4.  flaky 测试：看是否依赖时间、线程调度、未固定种子；不要靠重跑掩盖，修复或标记 tag；
5.  性能测试失败（sanity）：比对 `opencv_extra` 里的 sanity
    数据——如果算子结果合理变化（改进了舍入），需要同步更新数据并在
    PR 里说明；
6.  缺数据：`opencv_extra` 的同名分支没有合并 → 数据缺失的测试被 skip 或失败（见 [ts
    框架](1781_OpenCV_Test_TSFramework.md)）。

## 本地“预提交”清单

  - [ ] 受影响模块的 accuracy 全绿（默认配置 + `OPENCV_CPU_DISABLE` 一两种）
  - [ ] 有 perf 的算子：`--perf_min_samples=1 --perf_force_samples=1
    --perf_verify_sanity` 通过
  - [ ] ASan+UBSan 构建跑受影响模块的测试，无报告
  - [ ] 并行相关改动：TSAN 跑一遍
  - [ ] 无 HAL/无 IPP/无 OpenCL 配置各编译一次（至少编译）
  - [ ] 新增解析输入的代码：fuzz 一轮
  - [ ] 覆盖率检查新代码的未覆盖分支

## Reference

  - `.github/workflows/PR-4.x.yaml`、`.github/PULL_REQUEST_TEMPLATE.md`
  - `CMakeLists.txt`（`OPENCV_ENABLE_MEMORY_SANITIZER`、`ENABLE_COVERAGE`）、`cmake/OpenCVCompilerOptions.cmake`
  - `modules/ts/misc/run.py`、`platforms/scripts/valgrind.supp`
  - [OSS-Fuzz](https://google.github.io/oss-fuzz/)
