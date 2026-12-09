-----

| Title     | OpenCV Prerequisite CPP                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:22:22Z`                                 |
| Updated @ | `2026-12-09T09:28:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1839) |

-----

# C++ 惯例：标准、内联、Ptr 与错误处理

读 OpenCV 源码前先要看懂它的 C++
写法：它横跨十几年、同时要编译在嵌入式和桌面编译器上，所以有一套「保守但统一」的惯例。本文覆盖四点：C++
标准的使用边界、`CV_INLINE` 等宏、`Ptr` 与引用计数、断言与异常。路线总览见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)，源码为 4.15-dev 与 5.2-dev。

## C++ 标准的使用边界

| 版本  | 构建要求                                                          | 依据                                    |
| --- | ------------------------------------------------------------- | ------------------------------------- |
| 4.x | 至少 C++11，CMake 默认设置 `CMAKE_CXX_STANDARD 11`，用户显式设成低于 11 会直接报错 | `cmake/OpenCVDetectCXXCompiler.cmake` |
| 5.x | 默认 `CMAKE_CXX_STANDARD 17`                                    | 同一个文件                                 |

表中的差别决定了「能写什么」：

  - 在 4.x 的核心代码里只能用 C++11
    的特性：`auto`、lambda、`std::shared_ptr`、`nullptr`、右值引用、`std::array`、`constexpr`（受限形式）。公共头文件里更保守，不少地方保留了对旧编译器的兼容宏，例如
    `CV_CXX11`、`CV_NOEXCEPT`、`CV_OVERRIDE`、`CV_FINAL`，不直接写 `noexcept` /
    `override`。
  - 公共头文件（`include/opencv2/**`）是用户代码会包含的，所以它的 C++ 标准要求比库内部更严：新写法先在
    `src/` 内部使用，等最低标准抬高后再进头文件。
  - 5.x 抬到 C++17 后，才可以在新代码里用
    `std::optional`、`std::string_view`、结构化绑定、`if
    constexpr` 等，但已有的 4.x 兼容宏不会马上清理。
  - 编写补丁时的做法：先看同模块周围代码用了什么，沿用；不要在补丁里引入「只是更现代」的写法，review 时这会被要求改回去。

## 模板、内联与 CV\_INLINE

`cvdef.h` 里的定义：

``` cpp
#ifndef CV_INLINE
#  if defined __cplusplus
#    define CV_INLINE static inline
#  elif defined _MSC_VER
#    define CV_INLINE __inline
#  else
#    define CV_INLINE static
#  endif
#endif
```

含义：

  - 头文件里的函数既要给 C++ 用，也要给早期的 C API 用，所以用一个宏统一写法：C++ 下是 `static
    inline`，MSVC 的 C 模式是 `__inline`，其他 C 编译器是 `static`。
  - 带 `static` 是为了避免多个编译单元里的内联函数产生链接冲突，也让每个编译单元可以按自己的编译选项（不同的 SIMD
    级别）各生成一份。这一点对多 ISA 分派很关键，见 [CPU
    特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)。
  - `CV_ALWAYS_INLINE` 在 GCC 与 Clang 下是 `inline
    __attribute__((always_inline))`，MSVC 下是 `__forceinline`，用于
    `cvRound`、`saturate_cast` 这类几乎必须内联的热点函数。

模板的使用模式：

  - 像素类型模板：`Mat_<_Tp>`、`Vec<_Tp, n>`、`Matx<_Tp, m,
    n>`、`Point_<_Tp>`、`Rect_<_Tp>`，在编译期固定类型与尺寸。
  - 算子内部用「类型 + 函数对象」做编译期分派：同一个滤波循环对 `uchar`、`float` 各实例化一次，只在运行时按
    `depth` 选函数指针。这是理解 `src/` 里大量 `typedef void (*Func)(...)` 函数表的前提。
  - 为了控制二进制体积，显式实例化放在 `.cpp` 里，头文件只给声明。

## RAII、Ptr 与引用计数

`Ptr` 在 4.x / 5.x 里都建立在 `std::shared_ptr` 之上（`cvstd_wrapper.hpp`）：

``` cpp
template <typename _Tp> using Ptr = std::shared_ptr<_Tp>;
```

实际代码里对部分编译器还有一个继承 `std::shared_ptr` 的兼容版本，用来处理历史上 `Ptr<T>` 的构造方式。工厂函数返回
`Ptr<Algorithm
子类>`：`cv::ORB::create()`、`cv::StereoSGBM::create()`、`cv::dnn`
里的各类 `create`。用法的约束：

  - 不要手动 `delete`；所有权由 `Ptr` 管理，用 `Ptr<T> p = T::create();` 获取。
  - `Mat` 不用 `Ptr`，而是自带引用计数：`Mat` 头和数据块分离，拷贝构造只复制头并给
    `UMatData`/数据块的引用计数加 1，细节见 [Mat
    头与数据分离](1799_OpenCV_Core_Mat.md)。
  - 线程里传递对象：`Ptr` 的引用计数是原子的，可以安全地跨线程拷贝指针，但被指向对象本身的读写不会因此线程安全。

RAII 的其他例子：`AutoBuffer<_Tp, fixed_size>` 在栈上预留一块固定大小的缓冲，不够再退化为
`fastMalloc`，析构时自动释放；`Mutex` + `AutoLock` 管锁；`TLSData<T>`
管线程局部数据。写算子时的临时缓冲区优先用
`AutoBuffer`，避免热路径上反复分配。

## 异常、断言与错误处理惯例

OpenCV 用**异常**报错，类型是 `cv::Exception`，字段有
`code`、`err`、`func`、`file`、`line`。常用宏：

| 宏                                                                                  | 用途                                                  |
| ---------------------------------------------------------------------------------- | --------------------------------------------------- |
| `CV_Assert(expr)`                                                                  | 校验输入条件，失败抛 `cv::Exception`（`StsAssert`）；Release 也保留 |
| `CV_DbgAssert(expr)`                                                               | 只在 Debug 构建里等价 `CV_Assert`，Release 为空，用于内部不变量       |
| `CV_Error(code, msg)` / `CV_Error_(code, args)`                                    | 直接抛出指定错误码，`args` 是带括号的 `printf` 风格参数                |
| `CV_Check*` 系列（`CV_CheckEQ`、`CV_CheckTypeEQ`、`CV_CheckDepth`、`CV_CheckChannels` 等） | 带「期望值与实际值」的检查，报错信息比 `CV_Assert` 友好                  |
| `CV_Assert_N(a, b, c)`                                                             | 一次断言多个条件                                            |

错误码在
`cv::Error::Code`（`StsOk`、`StsError`、`StsInternal`、`StsNoMem`、`StsBadArg`、`StsBadFunc`、`StsNoConv`
等）。调试时可调用 `cv::setBreakOnError(true)`，让错误在抛出点直接中断，更容易在 gdb 里拿到调用栈。

惯例：

  - **公共 API 的入口**用 `CV_Assert` 或 `CV_Check*`
    校验类型、尺寸、通道数；内部热点函数不再重复校验，只用
    `CV_DbgAssert`。
  - 不要在算子里 `printf` 或 `abort`；用 `CV_Error`，让上层（包括 Python 绑定）能转成对应语言的异常。
  - 内存分配失败走 `StsNoMem`，而不是返回空指针。
  - 并行代码（`parallel_for_` 的 body）里抛异常会被捕获并在主线程重新抛出，见 [parallel\_for\_
    的实现](1766_OpenCV_ParallelFor_Framework.md)。

## 阅读源码时的落地建议

1.  看到 `CV_INLINE` / `CV_ALWAYS_INLINE` 就知道这是头文件里的小函数，可能在多个 ISA
    的编译单元里各有一份。
2.  看到 `Ptr<...> create(...)` 就找 `static` 工厂与 `Impl` 子类（pimpl 模式）。
3.  看到大量 `CV_Assert` 在函数开头，对照它们能快速读出该函数支持的输入范围。
4.  补丁中的新写法以周围代码和目标分支（4.x 或 5.x）的最低标准为界。

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core/cvdef.h`、`cvstd_wrapper.hpp`、`base.hpp`、`check.hpp`、`private.hpp`
  - `cmake/OpenCVDetectCXXCompiler.cmake`
  - [Mat 头与数据分离](1799_OpenCV_Core_Mat.md)
