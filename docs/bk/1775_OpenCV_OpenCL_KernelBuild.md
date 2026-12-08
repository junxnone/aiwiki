-----

| Title     | OpenCV OpenCL KernelBuild                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T08:07:16Z`                                 |
| Updated @ | `2026-12-08T08:11:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1775) |

-----

# kernel 的嵌入、编译与缓存

OpenCV 的 OpenCL kernel
是**在线编译**的：源码以字符串嵌在库里，第一次使用时由驱动编译；为了避免每次启动都重新编译，有内存与磁盘两级缓存。同一份
kernel 通过 `-D` 宏被“模板化”成多个类型/通道/操作版本。本文讲这条链路，使用方在 [Kernel
解析](1776_OpenCV_OpenCL_KernelWalkthrough.md)、调优见 [Kernel
调优](1777_OpenCV_OpenCL_KernelTuning.md)。

## 从 .cl 到 C 字符串

构建时（`cmake/OpenCVModule.cmake` 的 `ocv_glob_module_sources`）：如果模块的
`src/opencl/` 下有 `.cl` 文件，就加一条自定义命令，调用 `cmake/cl2cpp.cmake` 生成
`opencl_kernels_<module>.cpp/.hpp`：

``` cmake
add_custom_command(
  OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/opencl_kernels_${name}.cpp"
  COMMAND ${CMAKE_COMMAND} "-DMODULE_NAME=${name}" "-DCL_DIR=.../src/opencl" "-DOUTPUT=..." -P ".../cmake/cl2cpp.cmake"
  DEPENDS ${cl_kernels} ".../cmake/cl2cpp.cmake")
```

`cl2cpp.cmake` 对每个 `.cl` 做的事：

1.  去掉注释和空行（多行注释、单行注释），压缩空白；
2.  转义反斜杠与双引号，每行变成 C 字符串字面量的一段；
3.  计算源码的 **MD5**；
4.  生成一个 `ProgramEntry` 对象，形如：

<!-- end list -->

``` cpp
struct cv::ocl::internal::ProgramEntry arithm_oclsrc = { moduleName, "arithm", "<源码字符串>", "<md5>", NULL };
```

并在头文件里声明 `extern struct ... arithm_oclsrc;`，放进 `cv::ocl::<module>`
命名空间。于是代码里
`ocl::core::arithm_oclsrc`、`ocl::imgproc::resize_oclsrc` 就是现成的
`ProgramSource`。

改 `.cl` 之后重新构建会重新生成并重新计算哈希。**哈希是后面缓存的键的一部分**，所以修改 kernel 源码会让旧缓存失效。

## 创建 Kernel

``` cpp
ocl::Kernel k("KF", ocl::core::arithm_oclsrc, opts);   // kernel 名、源码、build 选项
if (k.empty()) return false;                            // 编译失败
k.args(src1arg, src2arg, dstarg);
size_t globalsize[] = { (size_t)src1.cols * cn / kercn, ((size_t)src1.rows + rowsPerWI - 1) / rowsPerWI };
return k.run(2, globalsize, NULL, false);               // localsize=NULL：由驱动选择；false：不同步等待
```

`Kernel::create` 调用 `Context::getProg(source, buildflags,
errmsg)`：先查内存缓存，再查磁盘缓存，最后编译。

## 用 -D 宏做“模板”

一个 `.cl` 文件通过预处理宏支持多种类型和操作。以 `arithm.cl` 的调用为例，`ocl_arithm_op`
构造的选项字符串（节选）：

``` text
-D BINARY_OP -D OP_ADD -D srcT1=uchar4 -D srcT1_C1=uchar -D srcT2=uchar4 -D srcT2_C1=uchar
-D dstT=uchar4 -D DEPTH_dst=0 -D dstT_C1=uchar -D workT=int4 -D workST=int4 -D scaleT=int -D wdepth=4
-D convertToWT1=convert_int4 -D convertToWT2=convert_int4 -D convertToDT=convert_uchar4_sat
-D cn=4 -D rowsPerWI=1 -D convertFromU=noconvert [-D DOUBLE_SUPPORT]
```

含义与技巧：

  - **类型宏**：`srcT1`、`dstT`、`workT` 等由 `ocl::typeToStr(CV_MAKETYPE(depth,
    kercn))` 得到（如 `uchar4`、`float2`），kernel 里直接用这些名字；
  - **转换宏**：`convertToWT1=convert_int4` 等由 `ocl::convertTypeStr`
    生成（饱和转换用 `convert_uchar4_sat`）；`noconvert`
    表示无需转换，kernel 里定义成空宏；
  - **操作选择**：`-D OP_ADD`、`-D BINARY_OP`/`UNARY_OP`、`-D MASK_...`，用
    `#ifdef` 选取代码段；`oclop2str[]` 映射操作名到宏；
  - **向量宽度 `kercn` 与通道 `cn`**：`kercn =
    predictOptimalVectorWidth(...)`——每个工作项一次处理 `kercn` 个相邻元素（见
    [调优](1777_OpenCV_OpenCL_KernelTuning.md)）；
  - **`DOUBLE_SUPPORT`**：设备支持 `cl_khr_fp64` 或 `cl_amd_fp64` 时才添加，kernel
    里按它启用 `#pragma OPENCL EXTENSION`；
  - **设备特化宏**：OpenCV 自动添加 `-D AMD_DEVICE` 或 `-D INTEL_DEVICE`（仅源码形式的
    program），kernel 里可以按厂商选择实现；
  - **额外选项**：环境变量 `OPENCV_OPENCL_BUILD_EXTRA_OPTIONS` 会被追加到 build
    选项（调试时可加 `-cl-opt-disable` 等）。

好处：同一 kernel 源码在运行时按需“实例化”；代价：每组不同的 `-D` 组合都是一次单独的编译（并分别缓存）。

## 两级缓存

``` mermaid
flowchart LR
    A["Context::getProg(src, buildflags)"] --> B{"内存缓存命中? key=模块+名字+哈希+设备前缀+选项"}
    B -- 是 --> R[返回 Program]
    B -- 否 --> C{"磁盘二进制缓存存在且有效?"}
    C -- 是 --> D["clCreateProgramWithBinary + clBuildProgram"]
    C -- 否 --> E["clBuildProgram 编译源码, 写入磁盘缓存"]
    D --> R
    E --> R
```

图中：先查内存，再查磁盘，最后才真正编译；编译结果（包括失败）都会放入内存缓存，避免重复调用编译器。

### 内存缓存

  - 键包含：模块名、kernel 源码名、源码哈希、设备前缀串（`<厂商>--<设备名>--<驱动版本>`，把非字母数字替换为
    `_`）、build 选项；
  - 容量上限：环境变量 `OPENCV_OPENCL_PROGRAM_CACHE`（个数，默认 0 表示不限）；超过上限则按 LRU
    近似淘汰最旧的，并打印一次警告；
  - 编译失败的结果**也被缓存**，避免对同一个必然失败的 kernel 反复调用编译器。

### 磁盘二进制缓存

由 `OpenCLBinaryCacheConfigurator` 管理：

| 项    | 说明                                                                                                                                                                                                                                                                                                                    |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 开关   | `OPENCV_OPENCL_CACHE_ENABLE`（默认开）、`OPENCV_OPENCL_CACHE_WRITE`（默认开：是否写入）                                                                                                                                                                                                                                               |
| 目录   | `OPENCV_OPENCL_CACHE_DIR`；未设置时用 `getCacheDirectory("opencl_cache", ...)`：基目录在 Windows 是临时目录，macOS 是 `TMPDIR`（否则 `/tmp/`），Linux 依次取 `XDG_CACHE_HOME`、`~/.cache/`、`/var/tmp/`、`/tmp/`（后两者会警告“world accessible”）；其下是 `opencv/<版本>/opencl_cache/`，**版本号目录**使得升级 OpenCV 后换新目录；**Android 无默认**，需要自己设置才会启用；设为 `disabled` 则关闭 |
| 文件名  | `<模块>--<名字>_<源码哈希>.bin`，放在以设备前缀串命名的子目录下                                                                                                                                                                                                                                                                               |
| 内容校验 | 文件里记录 build 选项与哈希，读取时比较；`OPENCV_OPENCL_VALIDATE_BINARY_PROGRAMS=1` 可额外校验二进制                                                                                                                                                                                                                                           |
| 并发   | 文件锁保护（`OPENCV_OPENCL_CACHE_LOCK_ENABLE`），多进程同时启动不会写坏；没有可用的锁时会提示                                                                                                                                                                                                                                                       |
| 清理   | `OPENCV_OPENCL_CACHE_CLEANUP`（**默认开启**）：为新的“设备+驱动版本”目录建立缓存时，清理同一设备下旧驱动版本遗留的缓存目录，并打印警告列出被删条目；设为 0 可保留                                                                                                                                                                                                                  |

效果：第一次运行编译，之后启动直接加载二进制，节省首帧的几百毫秒到数秒。驱动升级后设备前缀串变了，会自动换新目录重新编译。

### 部署上的建议

  - 在容器/嵌入式里把 `OPENCV_OPENCL_CACHE_DIR` 指到可写且持久的位置；只读文件系统下设为
    `disabled`，同时在应用启动时对关键算子做一次**预热**；
  - 需要稳定的首帧延迟：随应用预置缓存目录（注意与设备/驱动版本绑定）；
  - 排查“编译错误”：设置日志级别（`OPENCV_LOG_LEVEL=INFO` 或 `DEBUG`），失败信息（含编译器
    log）会打印；`OPENCV_OPENCL_ABORT_ON_BUILD_ERROR=1` 让进程直接中止。

## 开发者工作流

1.  修改或新增 `.cl`，重新构建（`cl2cpp` 自动执行）；
2.  在 `ocl_xxx` 里加 `-D` 选项与参数；
3.  用 `OPENCV_OPENCL_CACHE_ENABLE=0`（或换一个新的
    `OPENCV_OPENCL_CACHE_DIR`）运行，确保没用到旧缓存；
4.  单独在目标设备上测编译通过（不同厂商编译器对语法、`vload3` 等的支持不同）；
5.  提交前清掉缓存目录再跑一遍测试。

## Reference

  - `cmake/cl2cpp.cmake`、`cmake/OpenCVModule.cmake`（`opencl_kernels_<m>`）
  - `modules/core/src/ocl.cpp`（`Program`、`OpenCLBinaryCacheConfigurator`、`Context::Impl::getProg`）
  - `modules/core/src/arithm.cpp`（`ocl_arithm_op`）、`modules/core/src/opencl/arithm.cl`
