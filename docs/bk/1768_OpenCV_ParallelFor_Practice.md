-----

| Title     | OpenCV ParallelFor Practice                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:06:18Z`                                 |
| Updated @ | `2026-12-08T08:10:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1768) |

-----

# 为串行算子加并行

把一个串行算子变成并行，本身只是把循环套进 `parallel_for_`；难的是粒度、数据竞争、嵌套与与 SIMD
的配合。本文给出流程与检查清单。机制见
[实现篇](1766_OpenCV_ParallelFor_Framework.md)、[配置篇](1767_OpenCV_ParallelFor_Config.md)。

## 流程

1.  **确认值得并行**：区域耗时远大于线程调度开销（大致 ≥ 几十微秒）。极小图像上并行反而更慢；
2.  **找可独立的维度**：图像最常见是**按行**；逐像素独立的算子都可以；有行间依赖的（如递归滤波、积分图、连通域）需要换算法或分块；
3.  **写循环体**：处理 `Range(r.start, r.end)` 内的行；
4.  **选 `nstripes`**：见下；
5.  **去掉共享可变状态**：每个条带用自己的局部变量或 `AutoBuffer`，最后合并；
6.  **与 SIMD 配合**：并行在**外层**（行），向量化在**内层**（列），见 [基础
    API](1760_OpenCV_SIMD_API_Basic.md)；
7.  **测试**：单线程（`setNumThreads(1)`）与多线程结果一致；多次运行、不同线程数、TSAN。

## 骨架

``` cpp
class AxpyInvoker : public cv::ParallelLoopBody {
public:
    AxpyInvoker(const cv::Mat& src, cv::Mat& dst, float a, float b) : src_(src), dst_(dst), a_(a), b_(b) {}
    void operator()(const cv::Range& r) const CV_OVERRIDE {
        for (int y = r.start; y < r.end; ++y) {          // 每个线程处理一段行
            const float* s = src_.ptr<float>(y);
            float* d = dst_.ptr<float>(y);
            axpy(s, d, src_.cols * src_.channels(), a_, b_);   // 内层: SIMD
        }
    }
private:
    const cv::Mat& src_; cv::Mat& dst_; float a_, b_;
};
// 调用方：
double nstripes = (double)(src.total() * src.elemSize()) / (1 << 16);   // 约每 64 KB 一个条带
cv::parallel_for_(cv::Range(0, src.rows), AxpyInvoker(src, dst, a, b), nstripes);
```

OpenCV 源码里的常用写法是同样的模式：定义一个继承 `ParallelLoopBody` 的结构，保存引用，`operator()`
里处理行范围，调用时把 `nstripes` 估计为总工作量除以最小块。

## 选 nstripes

  - 默认（-1）按每行一个条带，行数大（几千）时调度器会按引导式切块（见
    [实现篇](1766_OpenCV_ParallelFor_Framework.md)），一般没问题；
  - 每行很短（几十像素）或每行计算很轻：显式传大一点的粒度，如 `nstripes = rows / 4` 或按字节数估算；
  - 每行开销很大（大核卷积）：默认即可，条带多利于负载均衡；
  - 工作量不均匀（如按内容变化的算法）：条带数设为线程数的 4 倍以上。

## 数据竞争

| 情形                    | 问题                          | 解决                                                                            |
| --------------------- | --------------------------- | ----------------------------------------------------------------------------- |
| 多个线程写同一个累加变量          | 数据竞争                        | 每条带局部累加，结束后在 `operator()` 外或用互斥/原子合并；或者先把每条带的结果写入数组再归约                        |
| 输出相邻行有重叠（滤波的核跨行）      | 读到别的线程尚未写完的行（原地处理时）         | 区分输入与输出缓冲；原地操作时先复制边界行                                                         |
| 共享的临时缓冲               | 互相覆盖                        | 每个条带分配 `AutoBuffer`，或按条带号索引预分配数组                                              |
| 使用 `theRNG()`         | 各线程的随机数序列不确定                | 为每个条带创建独立的 `RNG`，用条带号做种子；注意 OpenCV 对 `theRNG()` 的恢复策略（主线程会 `next()`），行为与单线程不同 |
| 写 `std::vector<bool>` | 位压缩导致相邻元素写共享一个字节            | 改用 `std::vector<uchar>`                                                       |
| 伪共享                   | 多个线程写同一缓存行（如每线程一个计数器放在相邻位置） | 对齐到 64 字节/填充（OpenCV 的线程池计数器就用 `int64 dummy[8]` 隔开）                            |

排查工具：ThreadSanitizer（`-fsanitize=thread`，见
[质量保障](1785_OpenCV_Test_Quality.md)）；固定 `setNumThreads(1)`
对比结果；用不同线程数（2、3、7）跑，奇数线程数更容易暴露切分边界 bug。

## 嵌套并行

OpenCV 的 `parallel_for_` **嵌套时内层串行**（全局原子标志），所以：

  - 在 `parallel_for_` 的循环体里再调用 `cv::GaussianBlur` 等，内层函数里的
    `parallel_for_` 会直接串行执行——这是**安全的**，但内层得不到并行加速；
  - 不要在循环体里自己再创建线程池去调用 OpenCV；
  - 想要两层并行时，设计成**外层并行（任务级），内层 OpenCV 串行**：外层用自己的线程池，调用
    `cv::setNumThreads(1)`；
  - 用户自定义的 TBB/OpenMP 后端，嵌套行为由对应框架决定，但 OpenCV 入口处的全局标志仍然先于后端生效。

另一个坑：**多线程同时调用同一个 OpenCV 函数**（例如在你的线程池里并发 `cv::resize`），OpenCV
的入口标志保证只有一个并行；这些调用本身是线程安全的（各自操作自己的 `Mat`），但不要多线程写同一个
`Mat`。

## 异常

循环体里抛出的异常会被捕获并在主线程的 `parallel_for_` 返回前重新抛出，所以调用者可以用 `try/catch` 包住
`parallel_for_`；但**多个条带同时抛异常时只会传播一个**，其余被吞掉，需要在循环体里自己记录日志。

## 并行与 SIMD 的配合

  - 内层向量循环的步长与对齐不应依赖条带边界；每个条带的起点通常不是对齐的，使用非对齐加载；
  - 每个条带都要有自己的**标量收尾**，不要依赖“最后一个条带处理尾部”；
  - 注意 `v_cleanup()` 要在每个线程各自调用（在循环体内）；
  - 不要为了并行把 SIMD 宽度写死，应继续用 `VTraits<T>::vlanes()`。

## 验收清单

  - [ ] 串行与并行（线程数 1/2/N）逐位或在容差内一致
  - [ ] 小图像（比如 8×8）不崩溃，且没有明显变慢（必要时增加最小工作量阈值）
  - [ ] TSAN 无报告
  - [ ] 性能测试覆盖线程数 1 与默认线程数，对比并行效率，见
    [性能测试](1783_OpenCV_PerfTest_Writing.md)
  - [ ] 与 `cv::setNumThreads(1)` 和嵌套调用下行为正确

## Reference

  - `modules/core/src/parallel.cpp`
  - `modules/core/include/opencv2/core/utility.hpp`（`ParallelLoopBody`）
