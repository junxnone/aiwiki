-----

| Title     | OpenCV ParallelFor Framework                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:06:01Z`                                 |
| Updated @ | `2026-12-08T08:09:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1766) |

-----

# parallel\_for\_ 的实现

OpenCV
里几乎所有的多线程加速都通过一个入口：`cv::parallel_for_`。入口之下是可替换的并行后端（TBB、OpenMP、GCD、Windows
Concurrency、内置 pthreads 线程池），以及一层把循环切成“条带（stripe）”的包装。本文基于
`modules/core/src/parallel.cpp`、`parallel_impl.cpp` 和 `parallel/`
目录（4.15-dev / 5.2-dev）。使用上的入门见
[parallel\_for\_](0437_OpenCV_ParallelFor.md)、[CPU
Optimizations](0438_OpenCV_CPUOpt.md)。

## 接口

``` cpp
class CV_EXPORTS ParallelLoopBody {
public:
    virtual ~ParallelLoopBody();
    virtual void operator() (const Range& range) const = 0;   // 处理 [range.start, range.end)
};
void parallel_for_(const Range& range, const ParallelLoopBody& body, double nstripes = -1.);
void parallel_for_(const Range& range, std::function<void(const Range&)> functor, double nstripes = -1.); // lambda 版
```

  - 循环体只收到一个子区间 `Range`，由它自己遍历；这样每次调用处理一批元素，比“每元素一次回调”开销低得多。
  - 典型用法：把图像的行范围 `Range(0, rows)` 切给各线程：`parallel_for_(Range(0,
    src.rows), [&](const Range& r){ for(int y=r.start;y<r.end;y++) ...
    });`

## nstripes 的含义

`nstripes` 是“期望切成多少段”。包装类 `ParallelLoopBodyWrapperContext` 的计算：

``` cpp
double len = wholeRange.end - wholeRange.start;
nstripes = cvRound(_nstripes <= 0 ? len : MIN(MAX(_nstripes, 1.), len));
```

  - `nstripes <= 0`（默认 -1）：条带数 = 区间长度，即每个元素一个条带；
  - 否则限制在 `[1, len]`；
  - 若最终只有 1 个条带，直接在调用线程里执行 `body(range)`，不进入线程池。

条带到子区间的映射（四舍五入）：条带 `[sr.start, sr.end)` 对应 `r.start = start +
sr.start·len / nstripes`，`r.end` 同理。所以 **nstripes
决定任务粒度**：太大则调度开销占比高，太小则负载不均衡。经验：取线程数的
2–4 倍；行数很多时用图像高度/若干行的粒度；算子按计算量估计时把 `nstripes` 设为 `总工作量 / 最小有意义的块`。

## 入口流程

`parallel_for_` 的逻辑（节选）：

``` cpp
CV_INSTRUMENT_REGION_MT_FORK();
if (range.empty()) return;
static std::atomic<bool> flagNestedParallelFor(false);
bool isNotNestedRegion = !flagNestedParallelFor.load();
if (isNotNestedRegion) isNotNestedRegion = !flagNestedParallelFor.exchange(true);
if (isNotNestedRegion) { try { parallel_for_impl(range, body, nstripes); flagNestedParallelFor = false; }
                         catch (...) { flagNestedParallelFor = false; throw; } }
else { CV_UNUSED(nstripes); body(range); }   // 嵌套调用：不并行，直接串行执行
```

两个重要事实：

1.  **嵌套的 `parallel_for_` 不并行**：用一个**全局** `static std::atomic<bool>`
    标志。已经在某个并行区域里时，内层调用直接在当前线程串行执行；
2.  因为标志是全局的，**多个用户线程同时调用 OpenCV
    并行函数时，只有第一个进入的是并行的，其余在同一时刻自动退化为串行**。多线程应用里要用
    `cv::setNumThreads(1)` 加自己的线程池，或者让一个线程独占并行区域，见
    [并行配置](1767_OpenCV_ParallelFor_Config.md)。

`parallel_for_impl` 再决定实际执行方式：

``` cpp
if ((numThreads < 0 || numThreads > 1) && range.end - range.start > 1) {
    ParallelLoopBodyWrapperContext ctx(body, range, nstripes);
    ProxyLoopBody pbody(ctx);
    ...
    if (api) { api->parallel_for(stripeRange.end, parallel_for_cb, &pbody); ctx.finalize(); return; } // 插件/注册的后端
#if defined HAVE_TBB ... #elif HAVE_OPENMP ... #elif HAVE_GCD ... #elif HAVE_PTHREADS_PF ...
}
body(range);   // numThreads == 1 或区间只有一个元素：串行
```

包装上下文还做了几件容易被忽略的事：

  - **传播主线程状态**：把主线程的 `cv::theRNG()`、浮点非规格数（denormals）模式、trace
    上下文复制给工作线程；
  - **异常传递**：工作线程里抛出的异常被捕获，`ctx.finalize()` 在主线程用
    `std::rethrow_exception` 重新抛出；
  - **RNG 收尾**：若循环体用了 `theRNG()`，结束后恢复主线程 RNG
    状态并推进一次（与单线程行为并不完全一致，文档注释明确说明）。

## 后端选择

编译期宏决定内置后端的优先顺序（`parallel.cpp` 头部注释与宏）：

| 宏                            | 框架             | 备注                   |
| ---------------------------- | -------------- | -------------------- |
| `HAVE_TBB`                   | tbb            | 需显式启用                |
| `HAVE_HPX`                   | hpx            | 需显式启用                |
| `HAVE_OPENMP`                | openmp         | 编译器内置，需显式启用          |
| `HAVE_GCD`                   | gcd            | Apple 平台自动使用         |
| `WINRT` / `HAVE_CONCURRENCY` | ms-concurrency | Windows 自动使用         |
| `HAVE_PTHREADS_PF`           | pthreads       | 默认可用时使用 OpenCV 内置线程池 |

此外还有**运行期可替换的后端**：`cv::parallel::ParallelForAPI`（`opencv2/core/parallel/parallel_backend.hpp`）：

``` cpp
class CV_EXPORTS ParallelForAPI {
  virtual void parallel_for(int tasks, FN_parallel_for_body_cb_t body_callback, void* callback_data) = 0;
  virtual int getThreadNum() const = 0;  virtual int getNumThreads() const = 0;
  virtual int setNumThreads(int nThreads) = 0;  virtual const char* getName() const = 0;
};
```

后端可以静态链入（`DECLARE_STATIC_BACKEND("TBB",
createParallelBackendTBB)`），也可以作为动态插件（`DECLARE_DYNAMIC_BACKEND("ONETBB")`，见
`parallel/registry_parallel.impl.hpp`）。若存在这种后端（`getCurrentParallelForAPI()`
非空），优先走它；否则才走上面的编译期框架。切换方式见 [并行配置](1767_OpenCV_ParallelFor_Config.md)。

## 内置 pthreads 线程池

没有 TBB/OpenMP 的构建，使用 `parallel_impl.cpp` 里的线程池：

  - 全局单例 `ThreadPool`，持有一组 `WorkerThread` 与当前的 `ParallelJob`；
  - 任务（job）封装了区间、循环体和条带数；各线程通过**原子计数器** `current_task`
    竞争领取任务，没有为每个条带建队列；
  - **引导式（guided）切块**：

<!-- end list -->

``` cpp
const int remaining_multiplier = std::min(nstripes,
    std::max(std::min(100u, num_threads * 4), num_threads * 2));   // 经验值
for (;;) {
    int chunk_size = std::max(1, (task_count - current_task) / remaining_multiplier);
    int id = current_task.fetch_add(chunk_size, std::memory_order_seq_cst);
    if (id >= task_count) break;
    body(Range(range.start + id, range.start + min(task_count, id + chunk_size)));
}
```

剩余任务越多，块越大；快结束时块变小，既减少原子操作开销，又能负载均衡；

  - 计数器之间插入 `int64 dummy[8]`
    填充，**避免伪共享**（`current_task`、`active_thread_count`、`completed_thread_count`
    各占独立缓存行）；
  - 工作线程先**主动等待**（自旋 +
    `CV_PAUSE`/`CV_YIELD`）再进入条件变量睡眠，降低“频繁小任务”场景下唤醒延迟；自旋次数由环境变量控制：`OPENCV_THREAD_POOL_ACTIVE_WAIT_WORKER`（默认
    2000 次）、`..._MAIN`（默认 10000）、`..._PAUSE_LIMIT`（默认
    16）、`..._THREADS_LIMIT`（默认 0，表示按真实核数）；
  - 主线程自己也参与执行（`execute(false)`），不是只做调度。

## 小结

``` mermaid
flowchart TD
    A["parallel_for_(range, body, nstripes)"] --> B{"嵌套? numThreads==1? 区间=1?"}
    B -- 是 --> C["串行 body(range)"]
    B -- 否 --> D["切成 nstripes 个条带 (Context/ProxyLoopBody)"]
    D --> E{"有注册的 ParallelForAPI 后端?"}
    E -- 是 --> F["TBB/OpenMP 插件 或 自定义后端"]
    E -- 否 --> G["编译期框架: TBB / OpenMP / GCD / Concurrency / pthreads 线程池"]
```

图中：入口先判断是否需要并行；需要时先切条带，再交给运行期后端或编译期框架。

## Reference

  - `modules/core/src/parallel.cpp`、`parallel_impl.cpp`、`parallel/registry_parallel.impl.hpp`
  - `modules/core/include/opencv2/core/utility.hpp`、`opencv2/core/parallel/parallel_backend.hpp`
