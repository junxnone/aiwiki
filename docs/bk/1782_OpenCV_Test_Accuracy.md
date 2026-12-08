-----

| Title     | OpenCV Test Accuracy                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:08:15Z`                                 |
| Updated @ | `2026-12-08T08:11:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1782) |

-----

# 精度测试写法

accuracy 测试回答一个问题：**这个函数的结果对不对**。好的精度测试有三个要素：可信的参考结果、合适的误差判定、足够的输入覆盖。本文用
OpenCV 自己的 `core/test/test_arithm.cpp` 作范例，讲写法与取舍。框架见 [ts
框架](1781_OpenCV_Test_TSFramework.md)。

## 三种“参考”

| 参考类型              | 例子                                                                      | 适用                  |
| ----------------- | ----------------------------------------------------------------------- | ------------------- |
| 朴素参考实现（reference） | `cvtest::add`、`cvtest::copy`、`cvtest::norm`（`ts_func.cpp`，代码简单直白、不追求速度） | 绝大多数逐元素/变换类算子       |
| 数学恒等式/性质          | `A * inv(A) ≈ I`、变换再反变换回到原图、`sum(a)+sum(b)==sum(a+b)`                   | 没有现成参考时             |
| 记录的“金标准”输出        | `opencv_extra` 里的参考图/数据，或测试里硬编码的小期望值                                    | 算法复杂（检测、标定）且结果稳定的场景 |

**不要拿被测函数自己（的另一条路径）当唯一参考**；唯一例外是跨后端一致性测试（CPU vs OpenCL、SIMD vs
标量），那是在比较“两个实现”，见
[多后端测试](1784_OpenCV_Test_MultiBackend.md)。

## 范例：ElemWiseTest 的结构

`test_arithm.cpp` 用一个基类描述“一个逐元素算子的测试”：

``` cpp
struct BaseElemWiseOp
{
    virtual void op(const vector<Mat>&, Mat&, const Mat&) {}        // 被测函数（cv::add 等）
    virtual void refop(const vector<Mat>&, Mat&, const Mat&) {}     // 参考实现（cvtest::add 等）
    virtual void getValueRange(int depth, double& minval, double& maxval) {...}   // 该类型下的随机取值范围
    virtual void getRandomSize(RNG& rng, vector<int>& size) {...}   // 随机尺寸
    virtual int  getRandomType(RNG& rng) {...}                      // 随机类型（深度×通道）
    virtual double getMaxErr(int depth) { return depth < CV_32F ? 1 : depth == CV_32F ? 1e-5 : 1e-12; }   // 容差
    virtual void generateScalars(int depth, RNG& rng) {...}         // 随机标量参数
    int ninputs, flags; ...                                         // 输入个数、是否支持 mask 等
};
struct AddOp : public BaseAddOp {
    AddOp() : BaseAddOp(2, FIX_ALPHA+FIX_BETA+FIX_GAMMA+SUPPORT_MASK, 1, 1, Scalar::all(0)) {}
    void op(const vector<Mat>& src, Mat& dst, const Mat& mask) { cv::add(src[0], src[1], dst, mask, dtype); }
    // refop 在基类里：cvtest::add(...)
};
```

并由一个参数化测试驱动：

``` cpp
class ElemWiseTest : public ::testing::TestWithParam<ElemWiseOpPtr> {};
TEST_P(ElemWiseTest, accuracy)
{
    ElemWiseOpPtr op = GetParam();
    RNG rng((uint64)ARITHM_RNG_SEED);
    for (int testIdx = 0; testIdx < ARITHM_NTESTS; testIdx++)
    {
        vector<int> size; op->getRandomSize(rng, size);
        int type = op->getRandomType(rng); int depth = CV_MAT_DEPTH(type);
        ...
        for (i = 0; i < ninputs; i++)
            src[i] = cvtest::randomMat(rng, size, type, minval, maxval, true);     // useRoi=true：输入是 ROI（带边框的子矩阵）
        if (haveMask) mask = cvtest::randomMat(rng, size, masktype, 0, 2, true);
        op->generateScalars(depth, rng);
        op->refop(src, dst0, mask);                                                // 参考结果
        op->op(src, dst, mask);                                                    // 被测结果
        ASSERT_PRED_FORMAT2(cvtest::MatComparator(maxErr, op->context), dst0, dst)
            << "\nsrc[0] ~ " << cvtest::MatInfo(src[0]) << "\ntestCase #" << testIdx << "\n";
    }
}
INSTANTIATE_TEST_CASE_P(Core_Add, ElemWiseTest, ::testing::Values(ElemWiseOpPtr(new AddOp)));
INSTANTIATE_TEST_CASE_P(Core_Sub, ElemWiseTest, ::testing::Values(ElemWiseOpPtr(new SubOp)));
```

这个设计的好处：

  - **一套驱动，N 个算子**：新增算子只写一个 `Op` 子类（`op` + `refop`），拿到全套随机测试；
  - **随机尺寸 × 随机类型 × 随机掩码 × 随机标量**：覆盖面远大于手写几组用例；
  - **`useRoi=true`**：`randomMat` 返回的是更大矩阵里的一个子区域，`step` 不等于
    `cols*elemSize`、`data` 不对齐，专门暴露“只对连续数据正确”的 bug；
  - **失败信息完整**：打印输入的 `MatInfo`（尺寸、类型、范围）与 `testIdx`，配合固定种子可复现。

## 误差度量

| 度量          | API                                                                                           | 用在               |
| ----------- | --------------------------------------------------------------------------------------------- | ---------------- |
| 精确相等（位精确）   | `EXPECT_EQ(0, cvtest::norm(a, b, NORM_INF))`                                                  | 整数算子、定点实现、拷贝类    |
| 绝对误差上界      | `cvtest::norm(a, b, NORM_INF) <= eps`（范例：`EXPECT_LE(cvtest::norm(c, d1, CV_C), DBL_EPSILON)`） | 值域固定的浮点算子        |
| 相对误差        | `norm(a-b)/norm(a)`（OpenCL 测试里的 `OCL_EXPECT_MATS_NEAR_RELATIVE`）                              | 值域跨度大的浮点算子       |
| 逐元素比较并报告最大差 | `cvtest::cmpEps(data, refdata, &max_diff, success_err_level, &idx, ...)`、`cmpEps2`            | 老式 `BaseTest` 风格 |
| 自定义比较器      | `cvtest::MatComparator(maxErr, context)`（与 `ASSERT_PRED_FORMAT2` 配合）                          | 逐元素测试，失败时输出差异位置  |

### 取容差的原则

  - 整数类型一般允许 `1`（四舍五入差一级），或者要求位精确；SIMD/定点实现通常要求位精确——这能保证各 ISA 一致；
  - `CV_32F` 常用 `1e-5`（相对约 100 ULP 以内），`CV_64F` 常用 `1e-12`；范例里的
    `getMaxErr(depth)` 就是这三档；
  - **不要为了让测试通过而放宽容差**：差异出现时，先看**差异的分布**——只在边界？只在某些类型？集中在某个值域？这决定是舍入差异还是逻辑错误；
  - ULP（最后一位单位）判断：对数值敏感的算法，用“相对 ULP 数”比绝对误差合理；OpenCV 的 `cmpEps` 没有 ULP
    接口，需要自己写比较器；
  - 不能逐位相同的原因：FMA、求和顺序（并行/SIMD）、`float` 与 `double` 中间精度、IPP 的近似实现（见 [IPP
    集成](1769_OpenCV_IPP_Integration.md)）；
  - 对 NaN/Inf：明确测试它们的行为（保持/饱和），不要让随机数据偶然产生它们。

## 覆盖：该测哪些输入

| 维度      | 取值                                                                                |
| ------- | --------------------------------------------------------------------------------- |
| 深度      | `CV_8U`、`8S`、`16U`、`16S`、`32S`、`32F`、`64F`，以及 `16F`/`16BF`（如适用）                   |
| 通道      | 1、2、3、4，必要时更多                                                                     |
| 尺寸      | 1×1、1×N、N×1、很小的奇数（3×5）、不是向量宽度整数倍、大图                                               |
| 内存布局    | 连续、ROI（非连续，`step` 大于一行）、非对齐起点                                                     |
| 就地操作    | `dst == src`、输入输出重叠                                                               |
| 参数边界    | 核大小 1/最大、锚点边界、0/负值、`NaN`                                                          |
| 边界模式    | `BORDER_CONSTANT/REPLICATE/REFLECT/REFLECT_101/WRAP/ISOLATED`                     |
| 掩码与可选参数 | 有/无 mask，`noArray()`                                                              |
| 多维      | 0 维、1 维、3 维 `Mat`（如适用）                                                            |
| 异常输入    | 空矩阵、类型不匹配、尺寸不匹配 → 期望 `cv::Exception`：`EXPECT_THROW(cv::foo(a, b), cv::Exception)` |

异常测试示例：

``` cpp
TEST(Core_Foo, badArgs)
{
    Mat a(3, 3, CV_8U), b(4, 4, CV_8U), dst;
    EXPECT_THROW(cv::foo(a, b, dst), cv::Exception);
    EXPECT_THROW(cv::foo(Mat(), dst), cv::Exception);
}
```

也可用 `CV_Assert` 对应的错误码 `cv::Error::StsUnmatchedSizes` 精确匹配：`try { ... }
catch (const cv::Exception& e) { EXPECT_EQ(cv::Error::StsUnmatchedSizes,
e.code); }`。

## 为新算子写一个完整的精度测试

以逐元素算子 `foo(src, dst, alpha, beta)` 为例：

``` cpp
namespace opencv_test { namespace {

// 参考实现：显然正确的朴素代码
static void ref_foo(const Mat& src, Mat& dst, double alpha, double beta)
{
    dst.create(src.size(), src.type());
    for (int y = 0; y < src.rows; y++)
        for (int x = 0; x < src.cols * src.channels(); x++) {
            double v = alpha * (src.depth()==CV_8U ? src.ptr<uchar>(y)[x] : src.ptr<float>(y)[x]) + beta;
            if (src.depth() == CV_8U) dst.ptr<uchar>(y)[x] = saturate_cast<uchar>(v);
            else dst.ptr<float>(y)[x] = (float)v;
        }
}

typedef tuple<MatDepth, int, bool> FooParams;           // 深度、通道、是否 ROI
class Core_Foo : public ::testing::TestWithParam<FooParams> {};

TEST_P(Core_Foo, accuracy)
{
    int depth = get<0>(GetParam()), cn = get<1>(GetParam()); bool roi = get<2>(GetParam());
    RNG& rng = TS::ptr()->get_rng();
    for (int i = 0; i < 100; i++) {
        Size sz(rng.uniform(1, 200), rng.uniform(1, 200));
        int type = CV_MAKETYPE(depth, cn);
        Mat src = cvtest::randomMat(rng, sz, type, -100, 100, roi), dst, ref;
        double alpha = rng.uniform(-3., 3.), beta = rng.uniform(-50., 50.);
        ref_foo(src, ref, alpha, beta);
        cv::foo(src, dst, alpha, beta);
        double eps = depth == CV_8U ? 1 : 1e-5;
        EXPECT_LE(cvtest::norm(ref, dst, NORM_INF), eps)
            << "size=" << sz << " type=" << type << " roi=" << roi << " iter=" << i;
    }
}
INSTANTIATE_TEST_CASE_P(/**/, Core_Foo, Combine(Values(CV_8U, CV_32F), Values(1, 2, 3, 4), Bool()));

TEST(Core_Foo, inplace) { /* dst==src 的情形 */ }
TEST(Core_Foo, emptyThrows) { EXPECT_THROW(cv::foo(Mat(), noArray(), 1, 0), cv::Exception); }
}}
```

（示意代码：具体 API 名称如 `TS::ptr()->get_rng()`（其实返回 `cv::theRNG()`）、`Bool()` 以
`ts.hpp` 为准；`MatDepth` 取自 `perf::MatDepth`。）

清单：

1.  参考实现要“显然正确”，宁慢勿巧；
2.  随机种子固定，失败信息带全部随机参数；
3.  覆盖深度 × 通道 × ROI/非 ROI × 尺寸；
4.  单独的用例覆盖就地、空输入、非法参数；
5.  误差阈值按类型分档，说明理由；
6.  若算子有 SIMD/OpenCL/HAL
    分支，**在每个后端各跑一遍**（`OPENCV_CPU_DISABLE`、`OCL_OFF/OCL_ON`，见
    [多后端测试](1784_OpenCV_Test_MultiBackend.md)）；
7.  运行时间要短（大多 \< 数秒）；耗时用例加标签（`CV_TEST_TAG_LONG`）。

## 旧式测试：BaseTest / ArrayTest

模块里还保留早期的 `cvtest::BaseTest`、`ArrayTest`（`ts_arrtest.cpp`）风格——继承基类、重写
`run_func`、`prepare_test_case`、`get_success_error_level` 等钩子，由
`TEST(Module_Name, regression) { MyTest test; test.safe_run(); }`
触发。**新测试请用现代的 GTest 参数化写法**，旧式只在维护已有测试时遇到。

## 常见错误

| 错误             | 说明                                |
| -------------- | --------------------------------- |
| 参考与被测共用同一个辅助函数 | 两边同错，测试仍通过                        |
| 只测连续、对齐、典型尺寸   | 错过 ROI、奇数尺寸、小图                    |
| 阈值过松           | 掩盖回归；最好 `EXPECT_EQ` 能过就用位精确       |
| 随机测试失败后无法复现    | 没打印随机参数/种子                        |
| 把性能测试当精度测试     | perf 里的 `SANITY_CHECK` 只防回归，不证明正确 |

## Reference

  - `modules/core/test/test_arithm.cpp`（`BaseElemWiseOp`、`ElemWiseTest`）
  - `modules/ts/include/opencv2/ts.hpp`（`randomMat`、`norm`、`cmpEps`）、`modules/ts/src/ts_func.cpp`
