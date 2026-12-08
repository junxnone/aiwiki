-----

| Title     | OpenCV Test MultiBackend                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:08:33Z`                                 |
| Updated @ | `2026-12-08T08:12:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1784) |

-----

# 多后端测试

一个算子往往有多条实现路径：标量、SIMD 各 ISA
版本、HAL（IPP/Carotene/KleidiCV/RVV…）、OpenCL、CUDA、DNN
的不同后端。同一份精度/性能测试要在每条路径上运行，才能保证“换后端结果一致”。本文汇总 OpenCV
里各后端的测试写法与运行方式。前置：[测试体系总览](1780_OpenCV_Test_Overview.md)、[ts
框架](1781_OpenCV_Test_TSFramework.md)。

## 路径与开关

| 后端         | 如何选择/关闭                                                                | 测试头文件                           |
| ---------- | ---------------------------------------------------------------------- | ------------------------------- |
| SIMD 多 ISA | `OPENCV_CPU_DISABLE=AVX2,…` 逐级禁用；`setUseOptimized(false)`              | `ts.hpp`                        |
| IPP        | `OPENCV_IPP=disabled\|sse42\|avx2`；`ipp::setUseIPP(false)`             | —                               |
| HAL        | 编译期绑定，需要重新构建（见 [HAL](1770_OpenCV_HAL_Replacement.md)，CI 有 “no-HAL” 构建） | —                               |
| OpenCL     | `ocl::setUseOpenCL(false)`；输入输出用 `UMat`                                | `ocl_test.hpp`、`ocl_perf.hpp`   |
| CUDA       | `cuda::GpuMat`、`--cuda_device`                                         | `cuda_test.hpp`、`cuda_perf.hpp` |
| DNN 后端     | `setPreferableBackend/Target`                                          | dnn 模块的 `test_common.hpp`       |

## OpenCL 测试

### 精度：OCL\_TEST\_P 与 OCL\_OFF/OCL\_ON

`modules/ts/include/opencv2/ts/ocl_test.hpp` 提供：

``` cpp
#undef PARAM_TEST_CASE
#define PARAM_TEST_CASE(name, ...) struct name : public ::cvtest::ocl::TSTestWithParam< testing::tuple< __VA_ARGS__ > >
#define OCL_TEST_P TEST_P
#define OCL_TEST_F(name, ...) typedef name OCL_##name; TEST_F(OCL_##name, __VA_ARGS__)
#define OCL_TEST(name, ...) TEST(OCL_##name, __VA_ARGS__)
#define OCL_OFF(...) cv::ocl::setUseOpenCL(false); __VA_ARGS__ ;
#define OCL_ON(...)  cv::ocl::setUseOpenCL(true);  __VA_ARGS__ ;
#define OCL_ALL_DEPTHS   Values(CV_8U, CV_8S, CV_16U, CV_16S, CV_32S, CV_32F, CV_64F)
#define OCL_ALL_CHANNELS Values(1, 2, 3, 4)
#define OCL_INSTANTIATE_TEST_CASE_P(prefix, test_case_name, generator) ...
#define OCL_EXPECT_MATS_NEAR(name, eps), OCL_EXPECT_MATS_NEAR_RELATIVE(name, eps), OCL_EXPECT_MAT_N_DIFF(name, eps)
#define TEST_DECLARE_INPUT_PARAMETER(name) Mat name, name ## _roi; UMat u ## name, u ## name ## _roi
#define OCL_RNG_SEED 123456
```

范式（`imgproc/test/ocl/test_filters.cpp`，详见 [OpenCL
验证](1778_OpenCV_OpenCL_DebugVerify.md)）：

``` cpp
OCL_TEST_P(LaplacianTest, Accuracy)
{
    for (int j = 0; j < test_loop_times; j++) {
        random_roi();                                                          // 随机 ROI，含偏移
        OCL_OFF(cv::Laplacian(src_roi, dst_roi, -1, ksize, scale, 10, borderType));   // CPU，Mat
        OCL_ON(cv::Laplacian(usrc_roi, udst_roi, -1, ksize, scale, 10, borderType));  // OpenCL，UMat
        Near();                                                                // OCL_EXPECT_MATS_NEAR(...)
    }
}
```

`OCL_EXPECT_MATS_NEAR` 同时检查 ROI 内与 ROI
外的缓冲区（掩码比较），保证没有越界写。目录：`modules/<m>/test/ocl/*.cpp`；用
`#ifdef HAVE_OPENCL` 包住，没有 OpenCL 的构建里整个文件为空。

### 性能：OCL\_PERF\_TEST\_P 与 safeFinish

`ocl_perf.hpp`：

``` cpp
#define OCL_PERF_TEST(fixture, name)  SIMPLE_PERF_TEST(fixture, name)
#define OCL_PERF_TEST_P(fixture, name, params) SIMPLE_PERF_TEST_P(fixture, name, params)
#define OCL_TEST_CYCLE() \
    for (cvtest::ocl::perf::safeFinish(); next() && startTimer(); cvtest::ocl::perf::safeFinish(), stopTimer())
#define OCL_PERF_ENUM ::testing::Values
#define OCL_TEST_SIZES ::testing::Values(OCL_SIZE_1, OCL_SIZE_2, OCL_SIZE_3, OCL_SIZE_4)
#define OCL_TEST_TYPES ::testing::Values(CV_8UC1, CV_32FC1, CV_8UC4, CV_32FC4)
```

`safeFinish()` 在每次计时前后 `finish` 队列，保证测到的是 kernel
的**完成**时间而不是入队时间。`checkDeviceMaxMemoryAllocSize(size,
type)` 用于在设备显存不足时跳过大用例。目录：`modules/<m>/perf/opencl/*.cpp`；示例见
`imgproc/perf/opencl/perf_filters.cpp`：`UMat src(srcSize, type),
dst(...); declare.in(src, WARMUP_RNG).out(dst); OCL_TEST_CYCLE()
cv::blur(src, dst, ...); SANITY_CHECK(dst, eps);`。

新增算子的完整流程见 [把 CPU 算子改写成 OpenCL 算子](1779_OpenCV_OpenCL_PortOperator.md)。

## CUDA 测试

`cuda_test.hpp`：

  - `CUDA_TEST_P(test_case, name)`：与 `TEST_P` 类似，但**外包一层异常处理**——测试体里抛出的
    `SkipTestException` 打印 `[ SKIP ]` 并
    `cv::cuda::resetDevice()`；其他异常也会先重置设备再抛出，避免一个失败污染后续用例的
    CUDA 上下文；
  - `ALL_DEVICES`：`testing::ValuesIn(DeviceManager::instance().values())`，把“每个可用的
    CUDA 设备”作为参数，用例在每块 GPU 上各跑一次；
  - `--cuda_device=N`：只用设备 N，默认 `-1` 表示所有设备；
  - 尺寸参数宏：`DIFFERENT_SIZES`（128×128、113×113）、`DIFFERENT_SIZES_EXTRA`（再加
    13×1、1×13，覆盖极端形状）；
  - 比较辅助：`ASSERT_MAT_NEAR`、`EXPECT_MAT_NEAR`（`checkSimilarity` 等）；
  - `CV_TEST_INIT0_CUDA`：初始化时解析设备选项、打印设备信息，并
    `cv::setUseOptimized(false)`——CUDA 测试默认**关掉 CPU 优化**，让参考结果取自朴素标量实现；
  - perf：`cuda_perf.hpp` 里的 `DEF_PARAM_TEST(name,
    ...)`、`DEF_PARAM_TEST_1`，以及 `CUDA_TEST_CYCLE`，参数同样含设备。

CUDA 测试对没有 GPU 的机器：整个 cuda 模块不会构建（`HAVE_CUDA`），`opencv_test_cudaXXX`
不存在。

## DNN 测试

dnn 模块的测试用“后端 × 目标”参数化：公共辅助在
`modules/dnn/test/test_common.hpp`，`dnnBackendsAndTargets(withInferenceEngine,
withHalide, withCpuOCV, withVkCom, withCUDA, withNgraph, withWebnn,
withCann)` 按开关生成 (Backend, Target) 组合（默认含 OpenCV
自身后端、Vulkan、CUDA、OpenVINO/nGraph、WebNN、CANN
等，只有当前构建可用的组合会进入参数表），再
`INSTANTIATE_TEST_CASE_P(/**/, Test_xxx,
dnnBackendsAndTargets())`。每个用例对比各后端输出与参考输出（来自
`opencv_extra/testdata/dnn`），用 `normAssert(ref, out, comment, l1,
lInf)`（`test_common.hpp`）按 L1/L∞ 阈值判定，**不同后端的阈值可以不同**（FP16
更宽松）；某后端不支持的算子用
`applyTestTag`/`SkipTestException` 跳过。OpenVINO VPU 类设备有专门环境变量
`OPENCV_TEST_DNN_IE_VPU_TYPE`。其余细节以 `modules/dnn/test/` 源码为准。

## SIMD 与 HAL 的一致性

  - **SIMD**：用 `OPENCV_CPU_DISABLE` 逐级禁用 ISA 各跑一次测试（见 [多 ISA
    验证](1765_OpenCV_SIMD_Verification.md)）；内部指令测试 `hal_intrin*` 已按
    ISA 分派；
  - **IPP**：`OPENCV_IPP=disabled`
    与默认各跑一次；整数算子逐位比较，浮点算子允许容差；`perf_ipp_check`（仅
    HAVE\_IPP 构建）检查 IPP 调用是否失败；
  - **HAL**：构建时启用/禁用该 HAL 各一次；CI 里有 “Linux-no-HAL”
    任务（`.github/workflows/PR-4.x.yaml`）专门验证无 HAL 时的行为；
  - **并行**：`--test_threads=1` 与默认线程数各一次；`OPENCV_PARALLEL_BACKEND` 切换后端（见
    [并行配置](1767_OpenCV_ParallelFor_Config.md)）；
  - 一个脚本化的一致性矩阵示例：

<!-- end list -->

``` bash
for cfg in "" "OPENCV_CPU_DISABLE=AVX512_SKX" "OPENCV_CPU_DISABLE=AVX512_SKX,AVX2" "OPENCV_IPP=disabled" ; do
  env $cfg ./bin/opencv_test_imgproc --gtest_filter='*Filter*:*Resize*' --gtest_output=xml:out_$(echo $cfg | tr -c 'A-Za-z0-9' _).xml
done
```

比较各次结果只看 pass/fail，**同一随机种子**下都应通过；若只有某一配置失败，就定位到该后端。

## Python 与 Java 绑定测试

  - **Python**：测试放在 `modules/python/test/`（`test_*.py`，`unittest` 风格，基类
    `NewOpenCVTests` 在 `tests_common.py`，使用 `opencv_extra` 数据）；用
    `modules/ts/misc/run.py -t python3`（`run_suite.py` 里模块名可取
    `java`、`python2`、`python3`）运行；
  - **Java**：测试位于各模块的 `misc/java/test/`（如
    `modules/core/misc/java/test/CoreTest.java`），由 `run.py -t java` 通过
    ant 构建并运行（`run_suite.py` 中有 `-Dopencv.test.exclude` 之类的 java 测试选项）；
  - 绑定测试关注：参数/返回值类型转换、`Mat`/`numpy` 互转、异常类型映射（`cv::Exception` → Python
    `cv2.error` / Java `CvException`）、默认参数；它们**不重复**算法精度测试，只验证接口层；
  - 新增 API 时，在 C++ accuracy 测试之外，补一个最小的 Python 测试验证绑定可调用，见 OpenCV
    RoadMap 的“语言绑定与文档”一章。

## 矩阵与分工建议

| 变更类型              | 至少运行                                  |
| ----------------- | ------------------------------------- |
| 改了标量/SIMD 算子      | accuracy（默认 + 逐级禁用 ISA）、perf + sanity |
| 增/改 OpenCL kernel | accuracy 的 `OCL_` 用例（多设备）、`OCL_PERF`  |
| 增/改 CUDA 算子       | `opencv_test_cuda*` 在所有设备             |
| 增/改 HAL           | 有/无该 HAL 两种构建的 accuracy               |
| 改并行               | 线程数 1 与默认的 accuracy，TSAN              |
| 改 DNN 层           | `opencv_test_dnn` 的所有可用后端组合           |
| 增 API             | C++ 测试 + 绑定最小测试 + 文档/示例构建             |

## Reference

  - `modules/ts/include/opencv2/ts/ocl_test.hpp`、`ocl_perf.hpp`、`cuda_test.hpp`、`cuda_perf.hpp`
  - `modules/imgproc/test/ocl/test_filters.cpp`、`modules/imgproc/perf/opencl/perf_filters.cpp`
  - `modules/ts/misc/run.py`
