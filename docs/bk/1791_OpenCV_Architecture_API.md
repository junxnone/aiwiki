-----

| Title     | OpenCV Architecture API                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:44:51Z`                                 |
| Updated @ | `2026-12-09T09:23:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1791) |

-----

# API 边界、ABI 与弃用策略

OpenCV 同时给 C++ 用户、Python 用户和各发行版维护者提供二进制库，所以「什么是公共
API、什么是内部实现、改了会不会破坏已有程序」有一套明确的约定。本文讲三件事：公共与内部
API 的边界（`CV_EXPORTS` 等宏与头文件约定）、ABI 兼容与命名空间、弃用策略。路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)，源码为 4.15-dev 与 5.2-dev。

## 公共 API 与内部 API 的边界

**符号可见性**：在 GCC、Clang、ICX 下，构建时默认加 `-fvisibility=hidden` 与
`-fvisibility-inlines-hidden`（`cmake/OpenCVCompilerOptions.cmake`，除非设置了
`OPENCV_SKIP_VISIBILITY_HIDDEN` 或用户自带 `-fvisibility`）。所以
**只有被显式导出的符号才会出现在共享库的导出表里**。导出宏定义在
`cvdef.h`：

| 宏                                                              | 含义                                                                                                               |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `CV_EXPORTS`                                                   | 导出符号：Windows 上 `__declspec(dllexport)`（编译 OpenCV 本身时）或 `dllimport`，其他平台 `__attribute__((visibility("default")))` |
| `CV_EXPORTS_W`                                                 | 导出并**暴露给语言绑定**，Python、Java 等绑定生成器按这个标记解析                                                                         |
| `CV_EXPORTS_W_SIMPLE`、`CV_EXPORTS_W_MAP`、`CV_EXPORTS_AS(name)` | 绑定相关的变体：按值传递的简单结构、映射类型、换名导出                                                                                      |
| `CV_WRAP`、`CV_PROP`、`CV_PROP_RW`、`CV_IN_OUT`、`CV_OUT`          | 绑定生成的细粒度标记：方法、属性、输入输出参数，C++ 编译时它们展开为空                                                                            |

这些宏的作用链：头文件里的标记 → `hdr_parser.py` 扫描 → 生成绑定代码，见 [hdr\_parser 解析头文件与
CV\_WRAP CV\_EXPORTS\_W 宏](1833_OpenCV_Binding_Python.md)。

**头文件的公共 / 私有划分**：

  - 安装时只安装「公共」头文件：`cmake/OpenCVModule.cmake` 里 `install(FILES ...)`
    之前的判断，文件名里含 `private` 的头文件不会被安装（如
    `private.hpp`、`buffer_area.private.hpp`）；
  - `include/opencv2/<mod>/` 下的头文件是公共的；`src/` 里的
    `precomp.hpp`、`*.simd.hpp`、`hal_replacement.hpp` 等是内部的；
  - `detail`、`internal`、`details` 等命名空间，以及名字里带 `CV__`
    双下划线前缀的宏，约定为内部实现，不保证稳定。例如
    `cv::detail`（`check.hpp` 里的检查实现）与 `cv::utils`（日志、文件系统、TLS 等工具）。

编程时的判断：**只有 `CV_EXPORTS` 出来的、在公共头文件里声明的符号才是 API**；用 `private.hpp` 或
`src/` 下的头文件开发外部扩展，升级时很可能失效。

## ABI 兼容

  - **宏 `OPENCV_ABI_COMPATIBILITY`**（`cvdef.h`，默认值 400）声明了当前要保持兼容的 ABI
    主版本。代码里用 `#if OPENCV_ABI_COMPATIBILITY < 500` 包裹「5.x
    将会移除或改变」的部分，例如 `_InputArray` 的 `EXPR` 与
    `STD_ARRAY` 两种 kind（注释指向对应 PR 与 issue），以及 `Point_` 的拷贝构造默认实现。这样在 4.x
    里保持类布局与符号稳定，5.x 里可以清理，见 [InputArray OutputArray
    代理类机制](1800_OpenCV_Core_InputArray.md)。
  - **Debug 构建防护**：MSVC 的 Debug 构建或 `_GLIBCXX_DEBUG` 下，STL 的二进制布局与
    Release 不同，混用会崩溃。所以 `cvdef.h` 里 `CV__DEBUG_NS_BEGIN` 在这种情况下展开成
    `namespace debug_build_guard {`，把相关符号放进另一个内联命名空间，链接时如果混用 Debug 与
    Release 库会直接报符号找不到，而不是在运行时崩溃。
  - **小版本之间的承诺**：同一个主版本里（如 4.x）公共 API 保持源码与二进制兼容，新增 API
    可以，改变已有函数签名、类布局（增删成员变量、虚函数）不可以。为了在不破坏布局的前提下加成员，OpenCV
    常用 pimpl（`Impl` 指针）模式或把新状态放到内部结构里。
  - 给已有的类加虚函数、改变基类、调整默认参数，都是 ABI 或源码兼容的雷区；评审时维护者会特别关注。

## 命名空间

| 命名空间                                                              | 用途                                                                                                |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `cv`                                                              | 公共 API                                                                                            |
| `cv::cuda`、`cv::ocl`、`cv::dnn`、`cv::hal`、`cv::utils`、`cv::detail` | 子系统或实现细节；`cv::hal` 是低层接口，函数名可能带 `hal_ni_` 前缀的占位实现，见 [HAL 函数级替换接口](1770_OpenCV_HAL_Replacement.md) |
| `cv::cpu_baseline`、`cv::opt_AVX2` 等                               | 多 ISA 分派生成的命名空间，见 [CPU 特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)                               |
| `cv::dnn::dnn4_v20XXXXXX`（`CV__DNN_INLINE_NS`）等内联命名空间             | 给 API 加版本号，破坏性更新时换名，防止新旧二进制符号冲突                                                                   |
| `cv::debug_build_guard`                                           | Debug 构建防护（见上）                                                                                    |

内联命名空间的作用：用户代码写
`cv::dnn::Net`，实际符号在带版本号的内联命名空间里；换版本后，新旧库的符号不同，混用会在链接期报错。

## 弃用策略

宏（`cvdef.h`）：

| 宏                                                                          | 作用                                                                                   |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `CV_DEPRECATED`                                                            | 给 GCC、Clang 加 `__attribute__((deprecated))`，MSVC 加 `__declspec(deprecated)`，调用时编译器告警 |
| `CV_DEPRECATED_EXTERNAL`                                                   | 对外部用户代码生效、对 OpenCV 自身构建不生效的弃用标记（编译 OpenCV 时展开为空），避免库内部引用旧接口时刷屏                       |
| `OPENCV_DISABLE_DEPRECATED_COMPATIBILITY`、`DISABLE_OPENCV_3_COMPATIBILITY` | 编译 OpenCV 自己时（`__OPENCV_BUILD`）默认定义，关闭 3.x 兼容层                                       |

流程惯例：

1.  想去掉一个 API：先标 `CV_DEPRECATED`，保留至少一个主版本周期，文档里写出替代方案；
2.  在下一个主版本（5.x）里删除，用 `#if OPENCV_ABI_COMPATIBILITY < 500`
    把过渡代码圈起来，到时候一并清理；
3.  在 release notes 里记录，见 [阅读 release notes
    与跟踪上游变化](1838_OpenCV_Contrib_Roadmap.md)。

给新 API 的建议：公共函数签名保守设计，参数用 `InputArray` / `OutputArray`，选项用 `enum class`
或 flag 整数、预留扩展；绑定要用的类才加 `CV_EXPORTS_W`；内部用的东西放 `detail`、`cv::utils` 或
`*.private.hpp`，不要随手导出。

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core/cvdef.h`、`mat.hpp`、`types.hpp`、`cmake/OpenCVCompilerOptions.cmake`、`cmake/OpenCVModule.cmake`
  - OpenCV Wiki：Coding Style Guide
