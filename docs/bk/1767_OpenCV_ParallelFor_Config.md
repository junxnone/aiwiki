-----

| Title     | OpenCV ParallelFor Config                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:06:10Z`                                 |
| Updated @ | `2026-12-08T08:10:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1767) |

-----

# 并行后端与线程数配置

线上问题里“OpenCV 占满 CPU”“多路视频互相抢线程”“容器里线程数不对”，大多与并行配置有关。本文列出所有可配置项及其行为。实现原理见
[parallel\_for\_ 的实现](1766_OpenCV_ParallelFor_Framework.md)。

## 选择并行后端

查看当前后端：`cv::getBuildInformation()` 的 `Parallel framework:` 一行；代码里可调用
`cv::getNumThreads()`。

运行期切换（`opencv2/core/parallel/parallel_backend.hpp`）：

| 方式                                                                     | 说明                                       |
| ---------------------------------------------------------------------- | ---------------------------------------- |
| `OPENCV_PARALLEL_BACKEND=OPENMP`                                       | 环境变量，按名字（大写）请求某个后端                       |
| `cv::parallel::setParallelForBackend("TBB", propagateNumThreads=true)` | 代码中按名字切换，返回是否成功                          |
| `cv::parallel::setParallelForBackend(std::shared_ptr<ParallelForAPI>)` | 传入自己实现的后端                                |
| `OPENCV_PARALLEL_PRIORITY_<名字>=9999`                                   | 调整某个后端优先级                                |
| `OPENCV_PARALLEL_PRIORITY_<名字>=0`                                      | 禁用某个后端                                   |
| `OPENCV_PARALLEL_PRIORITY_LIST=TBB,OPENMP`                             | 指定高优先级后端列表（优先级 \> 100000），未知名字会被当作新的插件注册 |

后端来源：编译进去的（`HAVE_TBB` / `HAVE_OPENMP` →
`DECLARE_STATIC_BACKEND`），或编译成动态插件（`PARALLEL_ENABLE_PLUGINS`
时 `DECLARE_DYNAMIC_BACKEND("ONETBB")`、`"TBB"`、`"OPENMP"`）。源码注释提示：专用的
oneTBB 插件接口版本 ≥ 12000，与 TBB 2017–2020 二进制不兼容，所以分为 `ONETBB` 与通用 `TBB`
两个插件名。

应用端也可以不改库，直接用头文件自带的示例实现（`parallel_for.tbb.hpp`、`parallel_for.openmp.hpp`）在应用里注册一个后端，编译链接选项由应用自己负责。

## 控制线程数

| 方式                         | 作用                                                                                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cv::setNumThreads(n)`     | 设置后续并行区域的线程数。`n == 1` 关闭并行（`parallel_for_` 直接串行）；`n < 0` 恢复默认；**不是线程安全的**，不能在并行区域内或并发线程中调用                                                              |
| `OPENCV_FOR_THREADS_NUM=n` | 环境变量，改变**默认线程数**（`defaultNumberOfThreads()`），读取一次；n 小于 1 按 1 处理                                                                                         |
| `cv::getNumThreads()`      | 返回当前线程数，含义因后端而异（TBB：期望线程数；OpenMP：新建团队的线程数上限；GCD：当前代码返回 `cv::getNumberOfCPUs()`（头文件文档写的是线程池上限 512，二者以代码为准）；内置 pthreads：线程池的线程数，由 `setNumThreads` 与默认值决定） |

默认线程数的来源：`defaultNumberOfThreads()` = `cv::getNumberOfCPUs()`，**Android
上固定为 2**（避免发热，源码注释）；有 `OPENCV_FOR_THREADS_NUM` 时用它。

### 容器与 cgroup

`cv::getNumberOfCPUs()` 在 Linux
上综合了多个来源并取最小值（`parallel.cpp`）：`/sys/fs/cgroup/cpuset/cpuset.cpus`、cgroup
v1 的 CFS 配额（`cpu.cfs_quota_us` / `cpu.cfs_period_us`）、cgroup v2 的
`/sys/fs/cgroup/cpu.max`、`/sys/devices/system/cpu/online`，以及
`sched_getaffinity` 返回的进程亲和性（Android 除外），逐项用“取最小非零值”合并。因此在 Docker 里限制
`--cpus=2` 后，OpenCV 默认线程数也会是 2，而不是宿主机的 64 核。若运行时仍然开出过多线程，先检查是否使用了
TBB/OpenMP（它们有自己的线程数策略），再检查 `OMP_NUM_THREADS`、`TBB` 的 `global_control`
等。

## 多线程应用的最佳实践

1.  **应用自己有线程池**（每路视频一个线程）：对 OpenCV 调用
    `cv::setNumThreads(1)`，让并行度由应用控制，避免“N
    个线程各自启动 N 个并行区域”的过订阅；
2.  回忆
    [实现篇](1766_OpenCV_ParallelFor_Framework.md)：全局嵌套标志意味着多用户线程同时进入时只有一个是并行的，其余自动串行——这既是保护，也意味着吞吐可能不如预期；
3.  对延迟敏感的单路处理，才允许 OpenCV 用满所有核；
4.  在 Python 绑定中，调用 OpenCV 函数时通常会释放 GIL（以绑定实现为准），可与 Python
    线程并用，但同样要避免过订阅。

## 线程亲和性与 NUMA

OpenCV 没有提供 API 设置线程亲和性，也没有 NUMA 感知的调度。需要时用系统工具：

  - Linux：`taskset -c 0-7 ./app` 或 `numactl --cpunodebind=0 --membind=0
    ./app`；`cv::getNumberOfCPUs()` 会读取亲和性，所以 `taskset` 后线程数相应减少；
  - 多路服务器：把进程绑到单个 NUMA 节点，避免跨节点访存；OpenCV 的 `Mat`
    数据在**首次触碰**的线程所在节点分配（first-touch），所以让同一个线程创建和主要处理一张图，通常比跨节点处理更快；
  - 内置线程池的自旋等待（`OPENCV_THREAD_POOL_ACTIVE_WAIT_*`）会占 CPU：在 CPU
    争用激烈的场景，减小这些值，或设置
    `OPENCV_THREAD_POOL_ACTIVE_WAIT_THREADS_LIMIT`（默认 0，表示限制为真实核数）；
  - 测性能时务必固定 CPU 频率与亲和性，避免噪声，见 [OpenCV 性能测试](0431_OpenCV_PerfTest.md)。

## 常见问题

| 现象                         | 排查                                                                                                                                          |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `setNumThreads(1)` 后仍然有多线程 | 其他库（IPP、MKL、BLAS、OpenVINO）有自己的线程池；OpenCV 的设置只管 `parallel_for_`                                                                              |
| 切换后端无效                     | 检查拼写（大写）、该后端是否被编译/有插件、`OPENCV_PARALLEL_PRIORITY_<名字>` 是否被设为 0；设置日志 `OPENCV_LOG_LEVEL=INFO` 会输出 `core(parallel): requested backend name` 等信息 |
| 线程数明显多于期望                  | 容器没限制 cgroup；或应用同时使用 OpenMP 的另一个运行时                                                                                                         |
| 多个线程同时调用，吞吐没提升             | 全局嵌套标志导致后到的退化为串行；改为 `setNumThreads(1)` + 自己的并行                                                                                              |

## Reference

  - `modules/core/include/opencv2/core/parallel/parallel_backend.hpp`
  - `modules/core/src/parallel.cpp`、`parallel/registry_parallel.impl.hpp`、`parallel_impl.cpp`
