---
Title | OpenCV Profile Method
-- | --
Created @ | `2026-12-08T10:46:34Z`
Updated @| `2026-12-09T09:24:49Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1805)

---
# 性能分析方法：Roofline、微基准与收益验证

有了工具（见 [性能分析工具](1804_OpenCV_Profile_Tools.md)），还需要方法：怎样判断一个算子的瓶颈类型、怎样测得可信的数字、怎样证明优化真的有效并且没有引入回归。本文给出一套可以直接套用的流程。路线见 [OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## 用 Roofline 判断计算受限还是访存受限

Roofline 模型（详见 [Roofline 模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)）把性能上限写成：

$$ P = \min\left(P_{\text{peak}},\; I \cdot B\right), \qquad I = \frac{W}{Q} $$

其中：$P$ 为可达到的性能（FLOP/s 或 op/s），$P_{\text{peak}}$ 为计算峰值，$B$ 为内存带宽，$I$ 为**算术强度**（每字节内存流量对应的运算次数），$W$ 为总运算量，$Q$ 为总内存流量字节数。

对一个图像算子估算 $I$：

| 算子 | 每像素运算 | 每像素访存（8 位灰度） | 强度 | 典型瓶颈 |
|---|---|---|---|---|
| `add`（两图相加） | 1 次加 | 读 2 字节写 1 字节 | 约 0.33 op/B | 访存 |
| `GaussianBlur` 5×5（可分离） | 约 10 次乘加 | 读 1 写 1（理想，缓存命中邻域） | 约 5 op/B | 偏计算，也可能访存 |
| `resize` 双线性 | 约 8 次运算 | 读约 1 写 1 | 约 4 op/B | 视实现 |
| `cvtColor` BGR→Gray | 约 3 次乘加 | 读 3 写 1 | 约 0.75 op/B | 访存 |

表中数字是估算量级，用来建立直觉，不是测量值。判断步骤：

1. 估算 $W$ 与 $Q$：$Q$ 取「理想情况」（每个输入像素读一次，每个输出像素写一次）；
2. 用微基准测出机器的**可达**内存带宽（`STREAM` 或自己写一个大数组拷贝）与 SIMD 峰值；
3. 实测算子耗时 $t$，得到**实际带宽** $Q/t$ 与**实际性能** $W/t$；
4. 对比：实际带宽已接近机器带宽 → 访存受限，计算优化无益，应做融合、分块、减少遍历；实际性能接近计算峰值 → 计算受限，向量化、FMA、减少指令是关键；两者都远低于上限 → 存在实现层面的低效（未向量化、依赖链、分支、缓存冲突、线程过少）。

OpenCV 中的体现：`add`、`cvtColor`、`convertTo` 这类算子在多线程之后很快就撞到内存带宽，所以并行加速比常常达不到核数；需要**算子融合**（如 G-API 的 Fluid 后端把相邻算子按 tile 融合），见 [G-API 图执行框架](1828_OpenCV_GAPI_Graph.md)。

## 微基准与噪声控制

微基准的目标是测出**算子本身**的耗时。可信数据的要求：

| 干扰源 | 影响 | 控制办法 |
|---|---|---|
| CPU 动态调频与睿频 | 同一代码前后耗时差 20% 以上 | Linux 用 `cpupower frequency-set -g performance` 固定调度策略，必要时关闭睿频，记录频率 |
| 核间迁移 | 缓存失效、跨 NUMA 访问 | 绑核：`taskset -c 2 ./bin/...`；多线程用 `OPENCV_FOR_THREADS_NUM` 与绑核配合 |
| 其他进程与中断 | 偶发长尾 | 关闭无关服务，使用空闲机器，多次采样取中位数 |
| 首次运行开销 | 页缺失、动态库懒加载、OpenCL 编译 | 预热若干次后再计时 |
| 数据位于缓存还是内存 | 工作集大小决定落在哪一级 | 测多个尺寸：小于 L2、大于 L3 各一档 |
| 编译器消除死代码 | 结果没被使用被优化掉 | 使用结果（求和、写入全局），OpenCV 的 perf 框架已处理 |
| 热降频 | 长时间满载后变慢 | 控制测试时长，监控温度，或交替运行 A 与 B |

OpenCV 的做法见 [性能测试写法](1783_OpenCV_PerfTest_Writing.md)：`PERF_TEST_P` 自动预热、多次迭代、统计中位数、最小值、均值与标准差，并用参数化覆盖尺寸与类型。用 `--perf_time_limit`、`--perf_min_samples`、`--perf_force_samples` 控制采样量；`--perf_threads` 控制线程数；输出 XML 后用 `summary.py` 对比两次结果。

建议的数据规模：

- 至少覆盖 **VGA、720p、1080p、4K** 四档，因为缓存行为在这些尺寸上不同；
- 覆盖 `uchar`、`float` 等主要类型和 1、3、4 通道；
- 在多线程与单线程两种设置下各测一次，单线程用来衡量算子本身，多线程用来衡量实际体验。

## 优化前后的收益验证与回归

验证流程：

1. **建立基线**：在**未改动**的代码上，用固定环境跑目标 perf 用例，保存结果（XML）。多次运行取各自中位数，并记下方差，如果相同代码两次运行相差超过 5%，先解决噪声问题；
2. **改动**：一次只改一件事，便于归因；
3. **功能正确**：先过精度测试，再测性能。位精确算子要求结果完全一致，见 [数值与精度：浮点、定点、饱和与 bit-exact](1787_OpenCV_Prerequisite_Numeric.md) 与 [多 ISA 一致性验证](1765_OpenCV_SIMD_Verification.md)；
4. **同环境对比**：交替运行改动前后的二进制（A B A B），避免温度与后台干扰；
5. **读懂差异**：用 `summary.py` 对比两个 XML：

```bash
python modules/ts/misc/summary.py baseline.xml new.xml -f 'Resize' --show-all
```

6. **验证性质**：
   - 收益在多个尺寸与类型上是否一致，还是只在某个特定尺寸有效（可能是过拟合到某级缓存）；
   - 单线程与多线程下的表现；
   - 不同 ISA（`OPENCV_CPU_DISABLE` 关闭某些 ISA）下是否有退化；
   - 不同硬件上是否有退化：Intel 与 AMD 的微架构差异、ARM 上的表现；
7. **用硬件计数器解释收益**：`perf stat` 看指令数、IPC、缓存缺失的变化，确认「为什么快了」，避免凭运气得到的数字；
8. **回归守卫**：在 perf 测试里保留该用例，并让评审者能复现你的数字。提交性能优化 PR 时需要附上数据，见 [提交性能优化 PR 的规范、数据与测试要求](1837_OpenCV_Contrib_Process.md)。

**常见的自欺陷阱**：

| 陷阱 | 表现 |
|---|---|
| 只测一个尺寸 | 小图在 L1 内，大图在内存，结论不同 |
| 测的是被缓存的结果 | 同一输入反复计算，数据一直在缓存里，高估收益 |
| 忽略分配 | 输出矩阵每次新分配，把分配耗时算进算子 |
| 把噪声当收益 | 不到 3% 的差异常常是噪声 |
| 改了输出 | 结果错了所以快了；一定先过精度测试 |

## 流程小结

```mermaid
flowchart LR
  A["选定算子与尺寸"] --> B["Roofline 估算 I、W、Q"]
  B --> C["固定环境，测基线"]
  C --> D{"瓶颈类型"}
  D -->|"访存"| E["融合 分块 减少遍历"]
  D -->|"计算"| F["向量化 FMA 减少指令"]
  D -->|"都不高"| G["查依赖链 分支 线程"]
  E --> H["精度测试通过"]
  F --> H
  G --> H
  H --> I["A/B 对比 多尺寸 多 ISA"]
  I --> J["提交带数据的 PR"]
```

图中从估算、测基线、按瓶颈类型选择优化方向，到验证与提交，是一个循环：每次改动后回到「测基线」重新验证。

## Reference

- Williams, Waterman, Patterson, *Roofline: An Insightful Visual Performance Model*
- OpenCV 源码：`modules/ts/include/opencv2/ts/ts_perf.hpp`、`modules/ts/misc/summary.py`、`modules/ts/misc/run.py`
- [性能分析工具](1804_OpenCV_Profile_Tools.md)

