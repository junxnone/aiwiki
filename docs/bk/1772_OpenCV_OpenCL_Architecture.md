-----

| Title     | OpenCV OpenCL Architecture                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:06:51Z`                                 |
| Updated @ | `2026-12-08T08:06:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1772) |

-----

# OpenCL 加速架构

OpenCV 通过 **T-API（Transparent API）+ OpenCL** 提供异构加速：调用者只需把 `Mat` 换成
`UMat`，同一个 API（`cv::blur`、`cv::resize` ……）就可能在 GPU 上执行。本文讲底层：OpenCL 概念在
OpenCV 里的封装类、运行时如何加载 OpenCL 库、如何选择设备。入门见 [OpenCV with
OpenCL](0432_OpenCV_OpenCL.md)、[TAPI](0436_OpenCV_TAPI.md)。源码为
`modules/core/src/ocl.cpp`、`include/opencv2/core/ocl.hpp`（4.15-dev /
5.2-dev）。

## OpenCL 概念回顾

| 概念                   | 含义                                               |
| -------------------- | ------------------------------------------------ |
| Platform             | OpenCL 实现（Intel、NVIDIA、AMD、PoCL 等的驱动）            |
| Device               | 具体计算设备：GPU、CPU、加速器                               |
| Context              | 一个或多个设备的资源上下文，缓冲区与程序属于它                          |
| Command Queue        | 命令队列：提交内存拷贝、kernel 执行；默认顺序执行                     |
| Program              | 编译后的 kernel 集合（源码在线编译或加载二进制）                     |
| Kernel               | 一个可执行入口，带参数                                      |
| NDRange / work-group | 全局工作项与分组；`global_size` 为总工作项数，`local_size` 为每组大小 |
| Buffer / Image / SVM | 设备内存                                             |

执行路径：创建 context 与 queue → 构建 program（编译）→ 创建 kernel 并设置参数 → 入队
`clEnqueueNDRangeKernel` → 等待结果。

## cv::ocl 的封装

`opencv2/core/ocl.hpp` 里的类与 OpenCL 对象一一对应：

| 类                                | 对应                       | 说明                                                                                                                                                                                                                                                   |
| -------------------------------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ocl::Platform` / `PlatformInfo` | `cl_platform_id`         | 平台信息                                                                                                                                                                                                                                                 |
| `ocl::Device`                    | `cl_device_id`           | 设备属性：`name()`、`vendorName()`、`isIntel()`/`isAMD()`/`isNVidia()`、`maxComputeUnits()`、`maxWorkGroupSize()`、`localMemSize()`、`hostUnifiedMemory()`、`doubleFPConfig()`、`preferredVectorWidthChar/Short/Int/Float/Double/Half()` 等；`Device::getDefault()` |
| `ocl::Context`                   | `cl_context`             | `Context::getDefault()`；`ctx.device(0)`；`ctx.useSVM()`                                                                                                                                                                                               |
| `ocl::Queue`                     | `cl_command_queue`       | `Queue::getDefault()`                                                                                                                                                                                                                                |
| `ocl::ProgramSource`             | kernel 源码/二进制            | 保存模块名、名字、源码、哈希、build 选项                                                                                                                                                                                                                              |
| `ocl::Program`                   | `cl_program`             | 编译结果                                                                                                                                                                                                                                                 |
| `ocl::Kernel`                    | `cl_kernel`              | `create(name, source, buildopts)`、`args(...)`、`run(...)`、`runProfiling(...)`                                                                                                                                                                         |
| `ocl::KernelArg`                 | 参数描述                     | 描述 UMat 参数（只读/只写/读写、是否带尺寸、通道/向量宽度）                                                                                                                                                                                                                   |
| `ocl::Image2D`                   | `cl_mem` image           | 与 UMat 互转                                                                                                                                                                                                                                            |
| `ocl::Timer`                     | 事件计时                     | 测 kernel 耗时（`durationNS()`）                                                                                                                                                                                                                          |
| `ocl::OpenCLExecutionContext`    | context + device + queue | **每线程**的执行上下文，`getCurrent()`、`bind()`                                                                                                                                                                                                                |

全局开关：`ocl::haveOpenCL()`（是否有可用的 OpenCL
运行时与设备）、`ocl::useOpenCL()`、`ocl::setUseOpenCL(bool)`、`ocl::isOpenCLActivated()`。

## 动态加载 OpenCL 运行时

OpenCV **默认不链接 `libOpenCL`**，而是运行时用 `dlopen`/`LoadLibrary`
加载（`HAVE_OPENCL_STATIC` 未定义时）。实现在
`core/src/opencl/runtime/opencl_core.cpp`，对应的函数表由生成器
`runtime/generator/` 生成到 `runtime/autogenerated/opencl_core_impl.hpp`：

``` cpp
static std::string getRuntimePath(const std::string& defaultPath)
{
    const std::string res = cv::utils::getConfigurationParameterString("OPENCV_OPENCL_RUNTIME", defaultPath);
    if (res == "disabled") return std::string();     // 显式禁用
    else return res;
}
```

  - 默认路径：Linux `libOpenCL.so`（也尝试 `libOpenCL.so.1`）；Android 依次尝试
    `/system/lib64/libOpenCL.so`、`/system/vendor/lib64/libOpenCL.so`
    等；macOS 用系统框架；Windows 加载 `OpenCL.dll`；
  - 环境变量 `OPENCV_OPENCL_RUNTIME=<路径>` 指定库；`=disabled` 完全禁用 OpenCL；
  - 每个 OpenCL 函数通过 `opencl_check_fn(ID)` 在**首次调用时**解析符号。找不到库或版本低于 1.1（检查
    `clEnqueueReadBufferRect` 是否存在）时，输出 `Failed to load OpenCL runtime`
    并让 OpenCL 路径不可用——**这是为什么没有 OpenCL 的机器上 OpenCV 仍能正常运行**；
  - 同样的机制用于 clBLAS、clFFT（`opencl_clblas.cpp`、`opencl_clfft.cpp`）与 OpenGL
    互操作。

静态链接的方式（`HAVE_OPENCL_STATIC`）用于一些嵌入式平台，直接链接 `libOpenCL`。

## 设备选择

默认选择：`selectOpenCLDevice()` 按配置字符串筛选平台和设备。**未配置时只找 GPU**（`deviceTypes`
为空且配置串为空时只加入 `"GPU"`，所以只有 CPU 型 OpenCL 实现（如 PoCL）的机器默认不会启用
OpenCL）；配置串非空但没写设备类型时，依次找 GPU、CPU；用单个数字当设备编号时类型为 ALL。配置来源是
`OPENCV_OPENCL_DEVICE`：

``` text
<平台名子串>:<设备类型>:<设备名或编号>
示例：
AMD:GPU:                       # AMD 平台的 GPU
AMD:GPU:Tahiti                 # 指定设备名
:GPU|CPU:                      # 冒号分隔三段，类型之间用 |，空表示不限
Intel:GPU:1                    # 设备编号（0–9，单个数字当作 ID）
disabled                       # 禁用
```

注意：

  - 设备名里**单个数字**会被当成设备 ID（0–9），所以 `2500` 被当作名字匹配 `i5-2500`，而 `1` 是 ID；
  - 配置字符串会作为 `Context` 缓存键，同样配置会复用同一个 context；
  - 代码里可以用
    `ocl::Context::create(configuration)`、`ocl::Device::getDefault()`
    获取；**`Device` 的 `getDefault()` 是进程级的“默认设备”**，所有 UMat 与 kernel
    默认绑定它；
  - 想使用应用已有的 OpenCL context（与其他库共享内存）：`ocl::attachContext(platformName,
    platformID, context, deviceID)` 或
    `ocl::OpenCLExecutionContext::create(platformName, platformID,
    context, deviceID)` 把外部的 `cl_context` 接入，然后 UMat 与 kernel 就用它；
  - 多线程时使用 `OpenCLExecutionContext::getCurrent()`：每个线程有自己的执行上下文（默认复用主线程的
    context），可以 `bind()` 到不同设备，实现多设备并行；
  - 想限制 work-group 大小（调试某些驱动的
    bug）：`OPENCV_OPENCL_DEVICE_MAX_WORK_GROUP_SIZE`。

## 查看信息

``` cpp
std::cout << cv::ocl::haveOpenCL() << std::endl;
cv::ocl::setUseOpenCL(true);
const cv::ocl::Device& d = cv::ocl::Device::getDefault();
std::cout << d.name() << " | " << d.vendorName() << " | " << d.maxComputeUnits()
          << " CU | wg=" << d.maxWorkGroupSize() << std::endl;
```

要打印所有平台与设备，可以使用 `opencv2/core/opencl/opencl_info.hpp` 里的
`dumpOpenCLInformation()`。

## 常见问题

| 现象                                      | 排查                                                                                              |
| --------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `haveOpenCL()` 为 false                  | 驱动没装/`libOpenCL.so` 不在路径；`OPENCV_OPENCL_RUNTIME` 指向的库不存在；设备被 `OPENCV_OPENCL_DEVICE=disabled` 禁用 |
| 机器上只有 CPU 型 OpenCL（PoCL 等），OpenCV 却没有用它 | 默认只找 GPU；用 `OPENCV_OPENCL_DEVICE=:CPU:` 明确指定 CPU 设备                                             |
| 多 GPU 机器上选错卡                            | 设备字符串指定名字或编号；注意 Windows 上集显与独显的顺序                                                               |
| 容器里无法使用 GPU                             | 驱动/ICD（`/etc/OpenCL/vendors/*.icd`）没挂入容器                                                        |

## Reference

  - `modules/core/include/opencv2/core/ocl.hpp`
  - `modules/core/src/ocl.cpp`（`selectOpenCLDevice`、`parseOpenCLDeviceConfiguration`）、`modules/core/src/opencl/runtime/opencl_core.cpp`
