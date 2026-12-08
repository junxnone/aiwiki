-----

| Title     | OpenCV PerfTest Writing                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:08:24Z`                                 |
| Updated @ | `2026-12-08T08:11:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1783) |

-----

# 性能测试写法

OpenCV 的 perf 测试不仅测“多快”，还有一套统计策略保证结果**稳定可比**，并用 sanity
数据保证“优化没改结果”。本文讲写法、测量策略、参数与对比工具。框架见
[ts 框架](1781_OpenCV_Test_TSFramework.md)，总览见
[测试体系总览](1780_OpenCV_Test_Overview.md)。

## 一个典型的 perf 测试

`modules/imgproc/perf/perf_blur.cpp`（节选）：

``` cpp
namespace opencv_test {

typedef tuple<Size, MatType, int> Size_MatType_kSize_t;
typedef perf::TestBaseWithParam<Size_MatType_kSize_t> Size_MatType_kSize;

PERF_TEST_P(Size_MatType_kSize, medianBlur,
            testing::Combine(
                testing::Values(szODD, szQVGA, szVGA, sz720p),
                testing::Values(CV_8UC1, CV_8UC3, CV_8UC4, CV_16UC1, CV_16UC3, CV_16UC4, CV_16SC1, CV_16SC3, CV_16SC4, CV_32FC1),
                testing::Values(3, 5)))
{
    Size size = get<0>(GetParam()); int type = get<1>(GetParam()); int ksize = get<2>(GetParam());

    Mat src(size, type);
    Mat dst(size, type);

    declare.in(src, WARMUP_RNG).out(dst);              // 声明输入输出与预热方式

    if (CV_MAT_DEPTH(type) > CV_16S || CV_MAT_CN(type) > 1)
        declare.time(15);                              // 单个用例时间上限（秒）

    TEST_CYCLE() medianBlur(src, dst, ksize);          // 被测代码，被计时的循环

    SANITY_CHECK(dst);                                 // 记录/校验输出
}
}
```

组成：

| 元素                                    | 作用                                                                                                                     |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `perf::TestBaseWithParam<tuple<...>>` | 带参数的 perf 夹具；`PERF_TEST_P(fixture, name, params)` 定义用例                                                                 |
| `PERF_TEST(suite, name)`              | 无参数版本                                                                                                                  |
| `declare`                             | 声明输入输出、预热方式、迭代数与时间上限、策略                                                                                                |
| `TEST_CYCLE()`                        | 计时循环：`for(; next() && startTimer(); stopTimer())`——只有它里面的语句被计时，样本数由框架决定                                                |
| `SANITY_CHECK(array, eps)`            | 把输出数组记入/比对回归数据；一个 perf 用例**必须至少有一个** sanity 声明，否则框架报错（`The test has no sanity checks`），不想校验就写 `SANITY_CHECK_NOTHING()` |
| `CV_ENUM(Name, ...)`、`CV_FLAGS`       | 定义带名字的枚举参数，让测试名可读（如 `BorderType3x3::all()`）                                                                            |

## declare：输入、输出与预热

``` cpp
declare.in(src, WARMUP_RNG).out(dst);                 // src 用随机数填充；dst 写入预热
declare.in(a, b).out(c).time(0.5);                    // 多个输入；时间上限 0.5 秒
declare.in(src).out(dst).iterations(100);             // 固定迭代次数
declare.runs(10);                                      // 每个样本里运行 N 次（用于极快的算子）
declare.strategy(perf::PERF_STRATEGY_SIMPLE);          // 测量策略
```

  - `WarmUpType`：`WARMUP_RNG`（随机填充）、`WARMUP_READ`（读一遍，把数据预热到缓存/页表）、`WARMUP_WRITE`（写一遍，触发页分配）、`WARMUP_NONE`。`in()`
    默认 `WARMUP_READ`，`out()` 默认 `WARMUP_WRITE`；
  - **声明的意义**：框架会在第一次循环前对这些数组做预热，避免首次访问内存引起的页错误计入结果；同时 `in/out` 也用于
    sanity 与尺寸记录；
  - `time(sec)`：这个用例的时间上限，防止慢算子拖垮整个 perf
    套件；默认上限在选项里（`perf_time_limit`，默认 3
    秒，Android 构建为 6 秒）；
  - `iterations(n)`：固定采样次数，跳过自适应；`runs(n)`：每个样本内循环执行 n 次（用
    `TEST_CYCLE_MULTIRUN` 的话），适合每次只有几微秒的算子——把计时开销摊薄；
  - `tbb_threads(n)`：指定线程数。

## 采样与稳定性策略

`TestBase` 重复运行 `TEST_CYCLE` 内的代码，收集样本（每个样本一次计时），直到满足统计条件：

  - 样本数在 `perf_min_samples`（默认 10）与 `perf_force_samples`（默认 100）之间；
  - 超过 `perf_time_limit` 就停；
  - 去掉离群值，允许比例 `perf_max_outliers`（默认 8%）；
  - 稳定性判断由策略决定：`default` / `base`（基于相对偏差，`perf_max_deviation`）与
    `simple`（宽松限制）。

输出的度量（`performance_metrics`）包括
`bytesIn`/`bytesOut`（声明的输入输出字节数）、`samples`（样本数）、`outliers`、`gmean`（几何平均）、`gstddev`（对数时间的标准差）、`mean`、`stddev`、`median`、`min`、`frequency`（时钟频率）、`terminationReason`（按迭代数、时间、中断、异常或跳过结束）。**比较时通常用
`gmean` 或 `median`，不用 `min`**（`summary.py` 默认指标是 `gmean`）。

策略选择：

  - 默认：适合大多数算子；
  - `PERF_STRATEGY_SIMPLE`：算子本身抖动大、拿不到稳定统计时使用；
  - 极快的算子：用 `TEST_CYCLE_MULTIRUN(n)` 或 `declare.runs(n)`
    放大每个样本的时间到毫秒级，避免计时器分辨率误差。

## 命令行参数

`--perf_*`（`ts_perf.cpp` 里定义）：

| 参数                                  | 默认                 | 含义                                                                          |
| ----------------------------------- | ------------------ | --------------------------------------------------------------------------- |
| `--perf_min_samples`                | 10                 | 最少样本数                                                                       |
| `--perf_force_samples`              | 100                | 强制最大样本数（对所有用例）                                                              |
| `--perf_max_outliers`               | 8                  | 允许离群值百分比                                                                    |
| `--perf_max_deviation`              | 1.0                | 稳定性判断中的相对偏差                                                                 |
| `--perf_time_limit`                 | 3.0（Android 为 6.0） | 单个用例时间上限（秒）                                                                 |
| `--perf_seed`                       | 809564             | 随机数种子                                                                       |
| `--perf_threads`                    | \-1                | 工作线程数（并行时）                                                                  |
| `--perf_affinity_mask`              | 0                  | 主线程亲和性掩码（仅 Android 构建提供此选项）                                                 |
| `--perf_strategy`                   | default            | 测量策略：default、base、simple                                                    |
| `--perf_impl` / `--perf_list_impls` | 第一个可用实现            | 选择/列出实现变体（默认只有 `plain`，模块的 perf main 用 `CV_PERF_TEST_MAIN_WITH_IMPLS` 声明更多） |
| `--perf_write_sanity`               | false              | 生成新的 sanity 记录                                                              |
| `--perf_verify_sanity`              | false              | 没有回归数据的用例判失败                                                                |
| `--perf_collect_impl`               | false              | 收集每个用例实际执行的实现（IPP/OpenCL/plain）；仅在构建定义了 `CV_COLLECT_IMPL_DATA` 时可用          |
| `--perf_instrument`                 | 0                  | 插桩收集实现调用轨迹（同上，依赖实现数据收集的构建）                                                  |
| `--perf_ipp_check`                  | false              | 检查 IPP 是否正常工作（仅 `HAVE_IPP` 构建）                                              |

常用组合：

``` bash
# 快速检查（CI 的 sanity）：每个用例只跑 1 次，并验证结果
./bin/opencv_perf_imgproc --perf_min_samples=1 --perf_force_samples=1 --perf_verify_sanity
# 正式测速：筛选用例，多采样
./bin/opencv_perf_imgproc --gtest_filter='*medianBlur*' --perf_min_samples=20 --perf_force_samples=50 --gtest_output=xml:base.xml
# 控制线程数
./bin/opencv_perf_imgproc --perf_threads=1 --gtest_filter='*GaussianBlur*'
```

## sanity：防止“优化改了结果”

`SANITY_CHECK(dst, eps)` 的行为取决于运行模式：

  - 默认模式：用已有的回归数据**比对**输出，不一致则失败；
  - `--perf_write_sanity`：把当前输出**写入**回归数据（首次提交 perf 测试时用）；
  - `--perf_verify_sanity`：没有回归数据则失败（CI 的 Sanity 任务使用）。

回归数据是 XML 文件，位置：`$OPENCV_TEST_DATA_PATH/perf/<模块>.xml`（`ts_perf.cpp` 里
`storageInPath = path_base + testSuitName + ext`，其中 `path_base` 为
`<OPENCV_TEST_DATA_PATH>/perf/`），属于 `opencv_extra` 仓库。**新增 perf 测试需要同时给
`opencv_extra` 提交对应的 sanity 数据**。

`eps`：数值容差（`SANITY_CHECK(dst, 1)` 整数允许差 1；浮点用 `1e-5`
之类）；不同后端/平台的结果允许有小偏差，因此 sanity
的容差要能容纳合理差异，但又要能发现真错误。

## 对比两次运行：summary.py

先分别运行得到 XML：

``` bash
./bin/opencv_perf_imgproc --gtest_filter='*Blur*' --gtest_output=xml:before.xml
# 改代码、重新构建
./bin/opencv_perf_imgproc --gtest_filter='*Blur*' --gtest_output=xml:after.xml
python3 modules/ts/misc/summary.py before.xml after.xml -f 'Blur' -o markdown
```

`summary.py` 主要选项：

| 选项                     | 作用                                         |
| ---------------------- | ------------------------------------------ |
| `-o FMT`、`--output`    | 输出格式：`txt`、`html`、`markdown`、`tabs`、`auto` |
| `-m NAME`、`--metric`   | 指标，默认 `gmean`；也可用 `median`、`mean`、`min`    |
| `-u UNITS`、`--units`   | 单位：`s`、`ms`（默认）、`us`、`ns`、`ticks`          |
| `-f REGEX`、`--filter`  | 用例过滤                                       |
| `--module NAME`        | 给用例名加模块前缀                                  |
| `--no-relatives`       | 不输出相对值                                     |
| `--regressions-only X` | 只显示性能下降超过 X 倍的用例                           |
| `--show-all`           | 也显示空行与未运行的用例                               |
| `--intersect-logs`     | 只显示所有日志里都有的用例                              |

输出是一张表：每行一个用例，每列一个 XML，并给出相对第一列的加速比。**看“倍数”而不是绝对值**；机器噪声大时重复多次。另有
`run.py`（统一运行与采集）、`chart.py`（出图）、`report.py`、`xls-report.py`、`perf_tests_timing.py`（各用例耗时）等脚本。

## 稳定地测

| 要点             | 做法                                                      |
| -------------- | ------------------------------------------------------- |
| 固定 CPU 频率与功耗模式 | 关闭 turbo/省电；性能模式                                        |
| 绑核/减少干扰        | `taskset`、关闭后台任务；`--perf_affinity_mask`                 |
| 线程数            | 分别测单线程（`--perf_threads=1` 或 `cv::setNumThreads(1)`）与多线程 |
| 数据规模           | 覆盖缓存内（小图）与缓存外（大图）；不要只测一个尺寸                              |
| 预热             | `declare.in(..., WARMUP_*)`；必要时先 `OCL_TEST_CYCLE` 预热编译  |
| 重复             | 多次运行取中位；统计样本数要足够（`perf_force_samples`）                  |
| 同一台机器、同一构建配置   | 对比前后用相同编译选项（`CPU_BASELINE`、IPP/OpenCL/HAL 开关）           |

## 为新算子写一个完整 perf 测试

``` cpp
// modules/core/perf/perf_foo.cpp
#include "perf_precomp.hpp"
namespace opencv_test {
using namespace perf;

typedef tuple<Size, MatType> Size_Type_t;
typedef TestBaseWithParam<Size_Type_t> Size_Type;

PERF_TEST_P(Size_Type, foo,
            testing::Combine(testing::Values(szQVGA, szVGA, sz720p, sz1080p),
                             testing::Values(CV_8UC1, CV_8UC3, CV_32FC1)))
{
    Size sz = get<0>(GetParam()); int type = get<1>(GetParam());
    Mat src(sz, type), dst(sz, type);
    declare.in(src, WARMUP_RNG).out(dst);

    TEST_CYCLE() cv::foo(src, dst, 1.5, 2.0);

    SANITY_CHECK(dst, 1);                 // 或 SANITY_CHECK_NOTHING()
}
}
```

步骤：

1.  选**有代表性**的尺寸（QVGA/VGA/720p/1080p，`szODD` 测奇数）与类型；
2.  用 `Combine` 生成参数矩阵，但**别过多**（几十到上百个用例，每个用例几秒，整套要在合理时间内完成）；
3.  `declare.in/out` 声明所有数组，注意把输出也声明（预热页）；
4.  被测代码只放进 `TEST_CYCLE()`，**初始化放循环外**；
5.  `SANITY_CHECK(dst, eps)`；运行 `--perf_write_sanity` 生成回归数据，提交到
    `opencv_extra`；
6.  同时跑 `--perf_verify_sanity --perf_min_samples=1
    --perf_force_samples=1` 确认 CI 能过；
7.  与优化前对比，用 `summary.py` 生成报告放进 PR。

多线程相关：需要对比线程数时，可以在不同用例里 `declare.tbb_threads(n)`，或运行时传 `--perf_threads`。

## 常见问题

| 问题                              | 原因/解决                                                                                          |
| ------------------------------- | ---------------------------------------------------------------------------------------------- |
| “The test has no sanity checks” | 没有 `SANITY_CHECK`；不想校验用 `SANITY_CHECK_NOTHING()`                                               |
| “No regression data for ...”    | 没有 sanity 数据；`--perf_write_sanity` 生成，并提交到 `opencv_extra`                                      |
| 结果抖动很大                          | 频率波动、后台负载、样本不足；用 `--perf_force_samples`、固定频率；改 `PERF_STRATEGY_SIMPLE` 或 `TEST_CYCLE_MULTIRUN`  |
| 用例超时被截断                         | `declare.time(...)` 调大，或减小尺寸                                                                   |
| 测到的是首次分配的时间                     | 输出没有 `declare.out`；或在循环里 `create`                                                              |
| OpenCL 测出来快得离谱                  | 没 `finish`：用 `OCL_PERF_TEST_P` + `OCL_TEST_CYCLE`（见 [多后端测试](1784_OpenCV_Test_MultiBackend.md)） |

## Reference

  - `modules/ts/include/opencv2/ts/ts_perf.hpp`、`modules/ts/src/ts_perf.cpp`
  - `modules/imgproc/perf/perf_blur.cpp`、`modules/ts/misc/summary.py`、`run.py`
  - [OpenCV Wiki:
    HowToUsePerfTests](https://github.com/opencv/opencv/wiki/HowToUsePerfTests)
