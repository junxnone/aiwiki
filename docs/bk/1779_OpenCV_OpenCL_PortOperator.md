-----

| Title     | OpenCV OpenCL PortOperator                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:07:50Z`                                 |
| Updated @ | `2026-12-08T08:11:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1779) |

-----

# 把 CPU 算子改写成 OpenCL 算子

本文把前面几篇串成一个可操作的流程：给一个只有 CPU 实现的 OpenCV 算子增加
OpenCL（T-API）路径，并验证。以一个假想的逐像素算子
`foo(src, dst, alpha, beta)`（`dst = saturate(alpha*src + beta)`）为例，结构参照
`core/src/arithm.cpp`、`imgproc/src/box_filter.dispatch.cpp`
里的真实写法。前置：[分派](1774_OpenCV_OpenCL_Dispatch.md)、[kernel
构建](1775_OpenCV_OpenCL_KernelBuild.md)、[kernel
解析](1776_OpenCV_OpenCL_KernelWalkthrough.md)。

## 流程总览

``` mermaid
flowchart TD
    A[先有正确的 CPU 实现 + 精度测试] --> B["写 .cl: modules/<m>/src/opencl/foo.cl"]
    B --> C["写主机函数 ocl_foo(): 构造 -D 选项, 创建 Kernel, 设置参数, run"]
    C --> D["在公共 API 里加 CV_OCL_RUN(条件, ocl_foo(...))"]
    D --> E["写 OpenCL 精度测试 (OCL_OFF/OCL_ON) 与 OpenCL perf 测试"]
    E --> F["多设备验证 + 性能对比"]
    F --> G["PR: 附性能数据与测试"]
```

图中：先保证 CPU 参考实现与测试，再加 kernel、主机封装、分派，最后补测试与性能数据。

## 第 1 步：理解 CPU 实现并抽出语义

  - 确认输入/输出类型、通道数、饱和与舍入规则、ROI 与边界语义、哪些参数组合要支持；
  - CPU 路径以 `Mat src = _src.getMat(); ... _dst.create(...)` 开头——OpenCL
    路径要在这之前插入，因为 `getMat()` 对 UMat 会触发数据下载；
  - 决定 OpenCL 路径支持的**子集**：不支持的情形 `return false`，自然回退 CPU（比如不支持 64
    位、`dims > 2`）。先支持最常见的组合。

## 第 2 步：写 .cl

放在 `modules/core/src/opencl/foo.cl`（或所在模块的 `src/opencl/`）。**不需要改
CMake**：`ocv_glob_module_sources` 用通配符收集 `src/opencl/*.cl`，重新运行
CMake（让通配符重新展开）后，会自动生成 `opencl_kernels_<module>.hpp`，其中有
`foo_oclsrc` 对象（`cl2cpp` 以文件名作为变量名前缀，见 [kernel
构建](1775_OpenCV_OpenCL_KernelBuild.md)）。

``` c
// foo.cl
#ifdef DOUBLE_SUPPORT
#ifdef cl_amd_fp64
#pragma OPENCL EXTENSION cl_amd_fp64:enable
#elif defined cl_khr_fp64
#pragma OPENCL EXTENSION cl_khr_fp64:enable
#endif
#endif

__kernel void foo(__global const uchar * srcptr, int src_step, int src_offset,
                  __global uchar * dstptr, int dst_step, int dst_offset, int dst_rows, int dst_cols,
                  workT alpha, workT beta)
{
    int x = get_global_id(0);
    int y = get_global_id(1);
    if (x < dst_cols && y < dst_rows)                       // 边界检查：global size 被向上取整
    {
        int src_index = mad24(y, src_step, mad24(x, (int)sizeof(srcT), src_offset));
        int dst_index = mad24(y, dst_step, mad24(x, (int)sizeof(dstT), dst_offset));
        srcT s = *(__global const srcT *)(srcptr + src_index);
        *(__global dstT *)(dstptr + dst_index) = convertToDT(convertToWT(s) * alpha + beta);
    }
}
```

规范：

  - 参数是 `(ptr, step, offset)` 三元组 + `rows, cols`；
  - 类型、转换、向量宽度用 `-D` 宏，不要写死；
  - 开头做边界检查；
  - 双精度相关代码放在 `DOUBLE_SUPPORT` 下；
  - 先写**标量版本**（`kercn = 1`）保证正确，再优化为向量化（见
    [调优](1777_OpenCV_OpenCL_KernelTuning.md)）。

## 第 3 步：主机函数 `ocl_foo`

``` cpp
#ifdef HAVE_OPENCL
static bool ocl_foo(InputArray _src, OutputArray _dst, double alpha, double beta)
{
    const ocl::Device & dev = ocl::Device::getDefault();
    int type = _src.type(), depth = CV_MAT_DEPTH(type), cn = CV_MAT_CN(type);
    bool doubleSupport = dev.doubleFPConfig() > 0;
    if (depth == CV_64F && !doubleSupport) return false;       // 能力检测，不支持则回退

    int wdepth = std::max(depth, CV_32F);
    char cvt[2][50];
    ocl::Kernel k("foo", ocl::core::foo_oclsrc,
        format("-D srcT=%s -D dstT=%s -D workT=%s -D convertToWT=%s -D convertToDT=%s%s",
               ocl::typeToStr(type), ocl::typeToStr(type), ocl::typeToStr(CV_MAKETYPE(wdepth, cn)),
               ocl::convertTypeStr(depth, wdepth, cn, cvt[0], sizeof(cvt[0])),
               ocl::convertTypeStr(wdepth, depth, cn, cvt[1], sizeof(cvt[1])),
               doubleSupport ? " -D DOUBLE_SUPPORT" : ""));
    if (k.empty()) return false;                                // 编译失败回退

    UMat src = _src.getUMat();
    _dst.create(src.size(), type);
    UMat dst = _dst.getUMat();

    k.args(ocl::KernelArg::ReadOnlyNoSize(src), ocl::KernelArg::WriteOnly(dst),
           (float)alpha, (float)beta);                           // 注意标量类型要与 kernel 参数类型一致
    size_t globalsize[2] = { (size_t)src.cols, (size_t)src.rows };
    return k.run(2, globalsize, NULL, false);
}
#endif
```

要点：

  - **能力检测 + 回退**：无 double、编译失败、不支持的参数都 `return false`；
  - `KernelArg::WriteOnly(dst)` 会同时传 `rows, cols`，`ReadOnlyNoSize(src)`
    只传 `(ptr, step, offset)`，参数顺序必须与 kernel 一致；
  - 标量参数的类型要与 kernel 中声明一致（`float` vs `double`）；
  - 返回值是 `k.run(...)` 的结果：`sync=false` 不等待，是异步入队，返回 true 只表示入队成功；
  - 用 `ocl::typeToStr`、`convertTypeStr` 生成类型与转换宏，避免手写。

## 第 4 步：接入公共 API

``` cpp
void foo(InputArray _src, OutputArray _dst, double alpha, double beta)
{
    CV_INSTRUMENT_REGION();
    CV_Assert(!_src.empty());
    CV_OCL_RUN(_dst.isUMat() && _src.dims() <= 2 && OCL_PERFORMANCE_CHECK(_dst.isUMat()),
               ocl_foo(_src, _dst, alpha, beta))
    Mat src = _src.getMat();                      // 以下是原来的 CPU 路径
    ...
}
```

注意：

  - `CV_OCL_RUN` 要放在**第一次 `getMat()` 之前**；
  - 条件里写清楚适用范围，`dims <= 2` 常见；
  - 如果算子在小图上 OpenCL 反而慢，把规模判断放进 `OCL_PERFORMANCE_CHECK`（见
    [分派](1774_OpenCV_OpenCL_Dispatch.md)）；
  - HAL 与 SIMD 路径在 OpenCL 之后，不需要改。

## 第 5 步：精度测试（OCL\_OFF / OCL\_ON 范式）

在 `modules/<m>/test/ocl/test_foo.cpp`（参照
`imgproc/test/ocl/test_filters.cpp`；下面是示意，宏与辅助函数的确切名字以 `ocl_test.hpp`
为准）：

``` cpp
PARAM_TEST_CASE(Foo, MatDepth, Channels, bool /*use_roi*/)
{
    int depth, cn; bool use_roi;
    TEST_DECLARE_INPUT_PARAMETER(src);
    TEST_DECLARE_OUTPUT_PARAMETER(dst);
    virtual void SetUp() { depth = GET_PARAM(0); cn = GET_PARAM(1); use_roi = GET_PARAM(2); }
    void generateTestData() {
        Size roiSize = randomSize(1, MAX_VALUE);
        Border srcBorder = randomBorder(0, use_roi ? MAX_VALUE : 0);
        randomSubMat(src, src_roi, roiSize, srcBorder, CV_MAKE_TYPE(depth, cn), -MAX_VALUE, MAX_VALUE);
        Border dstBorder = randomBorder(0, use_roi ? MAX_VALUE : 0);
        randomSubMat(dst, dst_roi, roiSize, dstBorder, CV_MAKE_TYPE(depth, cn), 5, 16);
        UMAT_UPLOAD_INPUT_PARAMETER(src); UMAT_UPLOAD_OUTPUT_PARAMETER(dst);
    }
};
OCL_TEST_P(Foo, Mat)
{
    for (int j = 0; j < test_loop_times; j++) {
        generateTestData();
        OCL_OFF(cv::foo(src_roi, dst_roi, 1.5, 2.0));
        OCL_ON(cv::foo(usrc_roi, udst_roi, 1.5, 2.0));
        OCL_EXPECT_MATS_NEAR(dst, depth <= CV_32S ? 1 : 1e-5);
    }
}
OCL_INSTANTIATE_TEST_CASE_P(Core, Foo, Combine(OCL_ALL_DEPTHS, OCL_ALL_CHANNELS, Bool()));
```

必须覆盖：**所有深度与通道**（`OCL_ALL_DEPTHS`、`OCL_ALL_CHANNELS`）、**ROI 与非
ROI**、**随机尺寸**（含 1 和奇数）。`OCL_EXPECT_MATS_NEAR` 会同时检查 ROI 外无越界写。细节见
[验证](1778_OpenCV_OpenCL_DebugVerify.md) 与
[测试框架](1784_OpenCV_Test_MultiBackend.md)。

## 第 6 步：性能测试

在 `modules/<m>/perf/opencl/perf_foo.cpp`：

``` cpp
typedef tuple<Size, MatType> FooParams;
typedef TestBaseWithParam<FooParams> FooFixture;

OCL_PERF_TEST_P(FooFixture, Foo, ::testing::Combine(OCL_TEST_SIZES, OCL_TEST_TYPES))
{
    const Size srcSize = get<0>(GetParam()); const int type = get<1>(GetParam());
    checkDeviceMaxMemoryAllocSize(srcSize, type);         // 避免超出设备限制
    UMat src(srcSize, type), dst(srcSize, type);
    declare.in(src, WARMUP_RNG).out(dst);
    OCL_TEST_CYCLE() cv::foo(src, dst, 1.5, 2.0);          // 内部含 safeFinish，保证测到完整执行
    SANITY_CHECK(dst, 1);                                   // 回归校验
}
```

同时对比 CPU 版本（同一参数的 `perf_foo.cpp` 中的 `Mat`
版）。性能报告至少给出：不同尺寸（小图/大图）、不同类型、核显与独显（如有）上的耗时，以及与
CPU 的加速比。如果在小图上更慢，要在 `OCL_PERFORMANCE_CHECK` 里加阈值。详见
[性能测试](1783_OpenCV_PerfTest_Writing.md)。

## 第 7 步：多设备验证与清理

  - 清缓存（`OPENCV_OPENCL_CACHE_DIR` 换新目录）后跑测试，排除旧二进制；
  - 在至少一款 Intel 核显、一款独显（NVIDIA 或 AMD）上测试；
  - 用 `OPENCV_OPENCL_ABORT_ON_BUILD_ERROR=1` 确认没有编译警告变成错误；
  - 定义 `CV_OPENCL_RUN_ASSERT` 重新编译，确认条件满足时 OpenCL 路径没有被静默回退；
  - 确认在没有 OpenCL 的机器上（`OPENCV_OPENCL_RUNTIME=disabled`）CPU 路径行为不变；
  - 文档与示例：在 `.hpp` 注释中说明 UMat 支持，必要时更新 T-API 文档。

## 检查清单

  - [ ] CPU 路径的行为没有改变
  - [ ] `CV_OCL_RUN` 在 `getMat()` 之前，条件写清楚
  - [ ] kernel 有边界检查；类型/向量宽度用 `-D`
  - [ ] 无 double 或编译失败时回退
  - [ ] 精度测试覆盖全部深度、通道、ROI、随机尺寸，并检查 ROI 外无写入
  - [ ] perf 测试覆盖小/大尺寸，并与 CPU 对比
  - [ ] 在多个厂商设备验证
  - [ ] 与已有的 HAL、IPP、SIMD 路径不冲突

## Reference

  - `modules/core/src/arithm.cpp`（`ocl_arithm_op`）、`modules/imgproc/src/box_filter.dispatch.cpp`（`CV_OCL_RUN`）
  - `modules/imgproc/test/ocl/test_filters.cpp`、`modules/imgproc/perf/opencl/perf_filters.cpp`
  - `modules/ts/include/opencv2/ts/ocl_test.hpp`、`ocl_perf.hpp`
