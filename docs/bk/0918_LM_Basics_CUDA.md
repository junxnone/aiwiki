-----

| Title     | LM Basics CUDA                                        |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:27:07Z`                                |
| Updated @ | `2026-12-02T13:21:36Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/918) |

-----

# CUDA 与 GPU 架构入门

**CUDA** 是 NVIDIA 的并行计算平台与编程模型。大模型框架（PyTorch、vLLM）最终都会调用 CUDA kernel。了解
GPU 的并行结构与 CUDA 的执行模型，能读懂性能分析并写出（或调用）高效算子。属于 [LM
RoadMap](0858_LM_RoadMap.md)，前置见 [GPU
显存与算力基础](0917_LM_Basics_GPUBasics.md)。

## GPU 与 CPU 的区别

CPU 少量**强**核心，擅长复杂控制流、低延迟；GPU
数千个**简单**核心，擅长**大规模数据并行**（同一操作作用于海量数据）、高吞吐。矩阵乘、卷积、逐元素运算天然符合。

## GPU 硬件层次（以 NVIDIA 为例）

``` mermaid
flowchart TB
    G["GPU 芯片"] --> S1["SM 流多处理器 ×N（H100 有 132 个）"]
    S1 --> C["CUDA Core（FP32/INT）"]
    S1 --> T["Tensor Core（矩阵乘加）"]
    S1 --> R["寄存器堆 + 共享内存 / L1（每 SM 约 256 KB + 228 KB）"]
    G --> L2["L2 缓存（数十 MB）"] --> HBM["HBM 显存"]
```

图中：GPU 由多个 SM 构成；每个 SM 包含 CUDA Core、Tensor Core、寄存器和共享内存；所有 SM 共享 L2 与
HBM。**SM 是调度与资源分配的基本单位**。

## CUDA 执行模型

| 软件概念           | 对应硬件                | 说明                                   |
| -------------- | ------------------- | ------------------------------------ |
| **Thread（线程）** | CUDA Core 上的一条执行流   | 最小执行单位，各有私有寄存器                       |
| **Warp（线程束）**  | 32 个线程              | **SIMT 锁步执行**同一条指令；分支分歧会导致串行         |
| **Block（线程块）** | 调度到一个 SM            | 块内线程可用**共享内存**与 `__syncthreads()` 同步 |
| **Grid（网格）**   | 整个 kernel 的所有 Block | 各 Block 相互独立，由硬件调度到不同 SM             |
| **Kernel**     | 在 GPU 上运行的函数        | 由主机（CPU）异步启动                         |

表中三列：软件概念、对应硬件、说明。

## 内存层次（程序员可见）

| 内存         | 范围      | 速度       | 备注                         |
| ---------- | ------- | -------- | -------------------------- |
| 寄存器        | 线程私有    | 最快       | 用量过多会降低占用率（寄存器溢出到本地内存）     |
| 共享内存       | Block 内 | 很快（片上）   | 手动管理，\*\*分块（tiling）\*\*的关键 |
| L1 / L2 缓存 | SM / 全局 | 快        | 自动                         |
| 全局内存（HBM）  | 所有线程    | 慢（数百周期）  | 需要**合并访问**（相邻线程访问相邻地址）     |
| 常量 / 纹理内存  | 只读缓存    |          | 特殊用途                       |
| 主机内存       | CPU     | 最慢（PCIe） | 用 pinned memory + 异步拷贝重叠   |

表中四列：内存、范围、速度、备注。

## 最小 CUDA 示例

``` cuda
// vec_add.cu  编译：nvcc vec_add.cu -o vec_add
#include <cstdio>
__global__ void add(const float* a, const float* b, float* c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;      // 全局线程编号
    if (i < n) c[i] = a[i] + b[i];
}
int main() {
    int n = 1 << 20; size_t sz = n * sizeof(float);
    float *a, *b, *c; cudaMallocManaged(&a, sz); cudaMallocManaged(&b, sz); cudaMallocManaged(&c, sz);
    for (int i = 0; i < n; i++) { a[i] = 1.0f; b[i] = 2.0f; }
    add<<<(n + 255) / 256, 256>>>(a, b, c, n);           // <<<Block 数, 每 Block 线程数>>>
    cudaDeviceSynchronize();
    printf("c[0]=%f\n", c[0]);
    cudaFree(a); cudaFree(b); cudaFree(c);
}
```

## 影响性能的关键因素

1.  **访存合并**：一个 warp 的 32 个线程访问连续地址，一次事务完成；跨步 / 随机访问浪费带宽；
2.  **占用率（Occupancy）**：每个 SM 同时驻留的 warp 数 / 上限，受寄存器、共享内存、Block
    大小限制；占用率高有助于隐藏访存延迟；
3.  **分支分歧**：warp 内线程走不同分支会串行执行；
4.  **共享内存 Bank 冲突**；
5.  **算术强度**：每字节数据对应的运算量，决定是算力受限还是带宽受限，见 [HBM 带宽与
    Roofline](0920_LM_Basics_Roofline.md)；
6.  **Kernel 启动开销**：小 kernel 很多时，CPU 启动开销成为瓶颈——用 **CUDA
    Graph**、**算子融合**减少，见 [算子融合与
    Triton](1040_MO_Compile_Triton.md)；
7.  **异步与流（Stream）**：计算与数据传输、多个 kernel 可并行重叠。

## 大模型常用的软件栈

| 层        | 组件                                                                                                               |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| 驱动 / 运行时 | NVIDIA Driver、CUDA Toolkit（nvcc、runtime）                                                                         |
| 数学库      | **cuBLAS**（矩阵乘）、**cuDNN**（卷积 / 注意力）、cuSPARSE、**CUTLASS**（可定制 GEMM 模板）                                            |
| 通信       | **NCCL**（多卡集合通信），见 [通信 NCCL 与拓扑](0957_LM_Train_NCCL.md)                                                          |
| 编译 / DSL | **Triton**（Python 写 GPU kernel）、TVM、MLIR、`torch.compile`，见 [编译优化 torch.compile](1039_MO_Compile_TorchCompile.md) |
| 高性能算子    | FlashAttention、xFormers、Transformer Engine（FP8）、FlashInfer                                                       |
| 框架       | PyTorch、JAX、TensorRT-LLM、vLLM                                                                                    |
| 工具       | `nvidia-smi`、Nsight Systems / Compute、`torch.profiler`                                                           |

表中两列：层、组件。

## 在 PyTorch 中使用与分析

``` python
import torch
x = torch.randn(8192, 8192, device="cuda", dtype=torch.bfloat16)
y = x @ x                                      # 调用 cuBLAS GEMM，使用 Tensor Core
torch.cuda.synchronize()                       # kernel 异步，计时前必须同步

from torch.profiler import profile, ProfilerActivity
with profile(activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA]) as prof:
    for _ in range(3): y = x @ x
print(prof.key_averages().table(sort_by="cuda_time_total", row_limit=5))      # 按 kernel 耗时排序
```

## 排错与注意

  - **异步错误**：CUDA 错误可能在后面的调用才报，调试用 `CUDA_LAUNCH_BLOCKING=1`；
  - **版本匹配**：驱动、CUDA Toolkit、PyTorch 构建版本需兼容（`nvidia-smi` 显示的是驱动支持的最高
    CUDA）；
  - **计算能力（SM 版本）**：如 A100=8.0、H100=9.0、RTX
    4090=8.9，决定可用特性（BF16、FP8、异步拷贝 TMA）；
  - 学习路径：先会用 PyTorch，再看 Triton，最后接触 CUDA C++。

## Reference

  - [CUDA C++ Programming
    Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
  - [GPU MODE 学习资源](https://github.com/gpu-mode)
  - [Triton](https://triton-lang.org/)
  - [Programming Massively Parallel
    Processors](https://shop.elsevier.com/books/programming-massively-parallel-processors/hwu/978-0-323-91231-0)
