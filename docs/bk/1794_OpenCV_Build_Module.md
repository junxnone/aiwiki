-----

| Title     | OpenCV Build Module                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:45:13Z`                                 |
| Updated @ | `2026-12-09T09:23:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1794) |

-----

# 模块系统：目录规范、CMake 函数与新增模块

OpenCV 的所有功能都组织成「模块」，每个模块有统一的目录结构和 CMake 约定。理解这套系统，才能读懂各模块的
`CMakeLists.txt`，也才能新增一个模块（无论放进主仓库还是放进 contrib）。本文讲四件事：模块目录规范与 `opencv_`
前缀、`ocv_define_module` 等自带 CMake 函数、新增模块的完整流程、可选依赖与 `HAVE_` 条件编译。源码为
4.15-dev。路线见 [OpenCV RoadMap](1758_OpenCV_RoadMap.md)，构建流程见 [CMake
构建：流程、选项、依赖与排查](1793_OpenCV_Build_CMake.md)。

## 目录规范与 opencv\_ 前缀

一个模块（以 `photo` 为例）的目录：

``` text
modules/photo/
  CMakeLists.txt        模块声明
  include/opencv2/photo.hpp         公共入口头文件（与模块同名）
  include/opencv2/photo/...         其余公共头文件
  src/                  实现；precomp.hpp 是内部预编译头
  src/opencl/*.cl       OpenCL kernel（构建时转成 C++ 源）
  src/cuda/*.cu         CUDA 实现（开启 CUDA 时参与构建）
  test/                 精度测试：test_precomp.hpp、test_main.cpp、test_*.cpp
  perf/                 性能测试：perf_precomp.hpp、perf_main.cpp、perf_*.cpp
  misc/java|js|objc|python   各语言绑定的辅助代码（如手写的转换、测试）
```

规则：

  - **模块名**是目录名（`photo`），**目标名**是 `opencv_photo`（`opencv_` 前缀），在 CMake
    里依赖其他模块要写目标名（`opencv_imgproc`），用 `${the_module}` 引用当前模块目标。
  - 头文件放在 `include/opencv2/<模块名>/` 下，用户这样包含：`#include
    <opencv2/photo.hpp>`。文件名含 `private` 的头文件不会被安装，见 [API 边界、ABI
    与弃用策略](1791_OpenCV_Architecture_API.md)。
  - `src/` 里的文件通过 `ocv_glob_module_sources` 自动收集（递归匹配
    `src/*.cpp`、`src/*.hpp`、`src/*.h`），**新增源文件不需要改 CMake 列表**，但需要重新运行
    `cmake` 让通配符刷新。
  - `src/opencl/*.cl` 自动被收集，并用 `cmake/cl2cpp.cmake` 转成
    `opencl_kernels_<模块>.cpp/.hpp`，见 [kernel
    的嵌入、编译与缓存](1775_OpenCV_OpenCL_KernelBuild.md)；`src/cuda/*.cu`
    在 `HAVE_CUDA` 时参与构建。
  - 测试入口：精度测试用 `CV_TEST_MAIN("cv")`（`test_main.cpp`），性能测试用
    `CV_PERF_TEST_MAIN_WITH_IMPLS(photo, impls, ...)`
    一类宏（`perf_main.cpp`），见 [ts
    测试框架](1781_OpenCV_Test_TSFramework.md)。

## ocv\_define\_module 与自带 CMake 函数

这些函数集中在 `cmake/OpenCVModule.cmake`（SIMD 分派在
`OpenCVCompilerOptimizations.cmake`）。

**一行定义**：

``` cmake
ocv_define_module(photo opencv_imgproc OPTIONAL opencv_cudaarithm opencv_cudaimgproc WRAP java objc python js)
```

`ocv_define_module(module_name [INTERNAL] [EXCLUDE_CUDA] [REQUIRED]
[<依赖>] [OPTIONAL <可选依赖>] [WRAP <语言>])` 是一个宏，源码里展开为：

``` cmake
ocv_add_module(${module_name} ${_argn})
ocv_glob_module_sources(${exclude_cuda})
ocv_module_include_directories()
ocv_create_module()
ocv_add_accuracy_tests()
ocv_add_perf_tests()
ocv_add_samples()
```

**详细模板**（需要自定义时）：

| 函数                                                                                                 | 作用                                                                                                |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `ocv_add_module(name <依赖> [OPTIONAL ...] [WRAP ...] [INTERNAL] [BINDINGS] [PRIVATE_REQUIRED ...])` | 声明模块：登记依赖与可选依赖，决定是否构建（依赖缺失则整个模块被禁用）                                                               |
| `ocv_glob_module_sources([EXCLUDE_CUDA] [EXCLUDE_OPENCL] <额外文件>)`                                  | 收集 `src`、`include`、`src/opencl/*.cl`、`src/cuda/*.cu`                                              |
| `ocv_set_module_sources(...)`                                                                      | 不用通配符，手动指定源文件                                                                                     |
| `ocv_module_include_directories(<目录>)`                                                             | 设置包含路径                                                                                            |
| `ocv_create_module([依赖库])`                                                                         | 创建库目标 `opencv_<name>`，设置输出名、版本、安装规则、`-DCVAPI_EXPORTS` 等                                           |
| `ocv_add_accuracy_tests(<额外依赖>)`、`ocv_add_perf_tests(<额外依赖>)`                                      | 创建 `opencv_test_<name>`、`opencv_perf_<name>` 目标；`DEPENDS_ON`、`FILES` 子句可以指定额外依赖与分组                |
| `ocv_add_samples(...)`                                                                             | 把 `samples` 里与模块相关的例子加入构建                                                                         |
| `ocv_target_link_libraries`、`ocv_warnings_disable`、`ocv_add_precompiled_headers`                   | 链接依赖、屏蔽特定警告、预编译头                                                                                  |
| `ocv_add_dispatched_file(<文件> <ISA 列表>)`                                                           | 登记需要多 ISA 编译的 `*.simd.hpp` / `*.dispatch.cpp`，见 [CPU 特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md) |

其他在模块脚本里常见的控制变量：`the_description`（模块描述）、`OPENCV_MODULE_TYPE`（强制静态或共享）、`OPENCV_MODULE_IS_PART_OF_WORLD`（是否并入
`opencv_world`）、`BUILD_${the_module}_INIT`（模块的初始开关）。

## 新增一个模块（含外部 contrib 模块）

以新增 `mymod`，依赖 `imgproc` 为例，最小步骤：

1.  **建目录**：`mymod/CMakeLists.txt`、`include/opencv2/mymod.hpp`、`src/precomp.hpp`
    与 `src/*.cpp`、`test/test_precomp.hpp` 与
    `test/test_main.cpp`、`perf/perf_precomp.hpp` 与
    `perf/perf_main.cpp`（可以复制一个简单模块如 `photo` 作模板）。

2.  **写 CMakeLists.txt**：
    
    ``` cmake
    set(the_description "My experimental module")
    ocv_define_module(mymod opencv_imgproc WRAP python)
    ```

3.  **写公共头文件**：用 `CV_EXPORTS_W` 标记要暴露给 Python 的类和函数，把函数声明放进 `cv`
    命名空间，并在文件开头写 Doxygen 的 `@defgroup mymod`，见 [Doxygen
    文档注释规范](1836_OpenCV_Doc_Writing.md)。

4.  **写测试**：`test_main.cpp` 里 `CV_TEST_MAIN("cv")`；至少写一个精度测试，见
    [精度测试写法](1782_OpenCV_Test_Accuracy.md)。

5.  **接入构建**：
    
      - 放进主仓库：直接放在 `modules/mymod` 下重新配置即可；
      - **放进 contrib 或外部目录**：把它放在 `<contrib>/modules/mymod`，配置时加
        `-DOPENCV_EXTRA_MODULES_PATH=<contrib>/modules`；也可以自建一个目录，里面放若干模块，把这个目录加入
        `OPENCV_EXTRA_MODULES_PATH`（分号分隔多个目录）。

6.  **验证**：看配置输出的模块列表里有 `mymod`；构建 `opencv_test_mymod`；Python 里 `import
    cv2; cv2.<函数>`。

常见坑：忘记在 CMake 里声明对其他模块的依赖（头文件找不到）、新增文件后没重新运行
cmake（通配符未刷新）、公共头文件包含了内部头文件（安装后用户编译失败）。

## 可选依赖与 HAVE\_ 宏

模块声明里的 `OPTIONAL opencv_xxx`，在缺失时不阻止模块构建。配置阶段 CMake 会生成两个头文件：

| 文件                           | 内容                                                                                              | 来源                                                            |
| ---------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| `cvconfig.h`                 | 第三方后端的开关：`HAVE_CUDA`、`HAVE_OPENCL`、`HAVE_IPP`、`HAVE_TBB`、`HAVE_FFMPEG`、`HAVE_JPEG`、`HAVE_PNG` 等 | `cmake/templates/cvconfig.h.in`，由 `OpenCVGenHeaders.cmake` 生成 |
| `opencv2/opencv_modules.hpp` | 当前构建里启用的模块：`HAVE_OPENCV_CORE`、`HAVE_OPENCV_IMGCODECS` 等                                         | `cmake/templates/opencv_modules.hpp.in`                       |

在代码里按宏条件编译，例如 `highgui` 的 Win32 后端有 `#ifdef HAVE_OPENCV_IMGCODECS`。写法约定：

``` cpp
#include "opencv2/opencv_modules.hpp"
#ifdef HAVE_OPENCV_IMGCODECS
#include "opencv2/imgcodecs.hpp"
#endif
```

  - 在 `.cpp` 里使用 `HAVE_XXX` 前要先包含生成的头文件（模块内部的 `precomp.hpp` 已经包含）；
  - 在公共头文件里使用 `HAVE_`
    宏要特别谨慎：公共头文件会被安装给用户，用户的编译环境未必有相同的宏定义，所以公共接口不应依赖这些宏，而应通过运行时判断或单独的头文件；
  - 同一类能力既要有「有后端」的实现，也要有「无后端」的回退，让没有开启该选项的构建也能通过编译与测试，例如 `HAVE_OPENCL`
    关闭时 `CV_OCL_RUN` 宏展开为空，见 [算子如何走到
    OpenCL](1774_OpenCV_OpenCL_Dispatch.md)。

## Reference

  - OpenCV
    源码：`cmake/OpenCVModule.cmake`、`cmake/templates/opencv_modules.hpp.in`、`cmake/OpenCVGenHeaders.cmake`、`modules/photo/CMakeLists.txt`
  - OpenCV Wiki：How to create a new
    module（<https://github.com/opencv/opencv/wiki>）
