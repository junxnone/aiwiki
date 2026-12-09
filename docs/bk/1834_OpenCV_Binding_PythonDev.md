-----

| Title     | OpenCV Binding PythonDev                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:50:12Z`                                 |
| Updated @ | `2026-12-09T09:28:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1834) |

-----

# Python 绑定开发：暴露新 API、GIL 与引用语义、类型存根

[Python 绑定：架构、gen2、hdr\_parser 与 numpy
共享内存](1833_OpenCV_Binding_Python.md)
讲了绑定怎样生成。本文面向**写补丁的人**：怎样让一个新的
C++ API 在 Python 里可用、写绑定时在 GIL 与对象生命周期上有哪些坑、`.pyi` 类型存根是怎样生成的。基于
4.15-dev
源码（`modules/python/src2/cv2_util.hpp`、`cv2_numpy.cpp`、`gen2.py`、`typing_stubs_generator.py`、`typing_stubs_generation/`、`modules/*/misc/python/`、`modules/python/test/`）。路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## 新增 API 如何暴露给 Python

### 大多数情况：只改头文件

在公共头文件里给 API 加上标记宏，**不需要写任何 Python 绑定代码**，重新构建后 Python 里就有了：

``` cpp
// include/opencv2/imgproc.hpp
CV_EXPORTS_W void myFilter(InputArray src, OutputArray dst, int ksize = 3, double sigma = 0.0);

class CV_EXPORTS_W MyDetector : public Algorithm {
public:
    CV_WRAP virtual void detect(InputArray image, CV_OUT std::vector<KeyPoint>& keypoints) = 0;
    CV_WRAP virtual void setThreshold(double t) = 0;
    CV_WRAP static Ptr<MyDetector> create(int mode = 0);
};
```

对应关系见 [Python 绑定：架构、gen2、hdr\_parser 与 numpy
共享内存](1833_OpenCV_Binding_Python.md) 的宏表：

  - 函数与类前用 `CV_EXPORTS_W`；类里的方法用 `CV_WRAP`；成员变量用 `CV_PROP`、`CV_PROP_RW`；
  - 输出参数用 `CV_OUT`；既输入又输出用 `CV_IN_OUT`；`OutputArray` 本身就是输出，不需要再加；
  - 要改名用 `CV_EXPORTS_AS(name)` 或 `CV_WRAP_AS(name)`（常见于 C++ 重载在 Python
    里要区分名字，或避开 Python 关键字）；
  - 默认值写在 C++ 里，简单的数字、`Size()`、`Mat()`、`noArray()` 生成器能翻译；复杂的用
    `CV_WRAP_DEFAULT(val)`；
  - 路径参数加 `CV_WRAP_FILE_PATH`，Python 里就接受 `pathlib.Path`；
  - **模块要声明 WRAP**：模块的 `CMakeLists.txt` 里 `ocv_define_module(... WRAP
    python)`，见 [模块系统：目录规范、CMake
    函数与新增模块](1794_OpenCV_Build_Module.md)，否则整个模块不参与
    Python 绑定。

**验证**（逐步，从便宜到贵）：

1.  先**单独跑头文件解析器**，看声明有没有被识别：`python modules/python/src2/hdr_parser.py
    include/opencv2/imgproc.hpp | grep myFilter`；
2.  构建后在 Python 里 `help(cv2.myFilter)`（docstring 来自 Doxygen
    注释）、`cv2.myFilter(img)` 试用；
3.  看
    `build/modules/python_bindings_generator/pyopencv_signatures.json`，确认签名；
4.  在 `modules/<模块>/misc/python/test/` 或 `modules/python/test/`
    里加测试（见下）。

### 需要手写的情况

自动生成不覆盖的，要在模块的 `misc/python/` 里写手写代码：

| 场景                          | 做法                                                                                             | 例子                                                                                                                                                                                         |
| --------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 新的**参数或返回类型**（模板类、自定义容器、回调） | 写 `pyopencv_to` 与 `pyopencv_from` 特化                                                           | `core/misc/python/pyopencv_core.hpp`（DLPack）、`pyopencv_umat.hpp`                                                                                                                           |
| **嵌套类型**的命名                 | 用 `typedef` 取一个平的名字                                                                            | `features2d/misc/python/pyopencv_features2d.hpp` 里 `typedef SimpleBlobDetector::Params SimpleBlobDetector_Params;`、`typedef ORB::ScoreType ORB_ScoreType;` 等                               |
| 给 Python 类**额外加方法**         | 定义宏 `PYOPENCV_EXTRA_METHODS_<类名大写>`，生成器在方法表里展开它（`gen2.py` 里的 `PYOPENCV_EXTRA_METHODS_${name}`） | `pyopencv_cuda.hpp` 里给 `cuda_GpuMat` 加 `__dlpack__`                                                                                                                                        |
| 给模块加**额外常量**                | `PYOPENCV_EXTRA_CONSTANTS_<模块>`                                                                | 各模块                                                                                                                                                                                        |
| 把 **Python 对象适配成 C++ 接口**   | 写 C++ 适配类，里面调用 Python                                                                          | `videoio/misc/python/pyopencv_videoio.hpp` 的 `PythonStreamReader`（把带 `read()` 方法的 Python 对象包成 `IStreamReader`，见 [VideoCapture 与 VideoWriter：属性、编码器与硬件加速](1823_OpenCV_VideoIO_Property.md)） |
| 回调函数（`createTrackbar` 的回调）  | 用 `Py_INCREF` 保存回调对象，回调触发时 `PyEnsureGIL` 再调用                                                   | `cv2_highgui.cpp`                                                                                                                                                                          |
| 子模块特殊处理                     | 在 `modules/python/src2/cv2.cpp` 的初始化里挂接                                                        | `cv2.dnn`、`cv2.cuda`                                                                                                                                                                       |

**测试**：Python 测试放在 `modules/python/test/`（通用）或
`modules/<模块>/misc/python/test/`（模块专有），基类
`NewOpenCVTests`（`tests_common.py`，提供
`find_file`、`get_sample`、`hashimg` 等辅助），文件名
`test_*.py`；测试里**既测功能，也测各种输入形态**（连续与非连续数组、不同
dtype、输出参数预分配），因为绑定的 bug 多出在转换层，见
[精度测试写法](1782_OpenCV_Test_Accuracy.md)。

**文档**：C++ 头里的 Doxygen 注释会成为 Python 的 docstring，所以注释要写清参数含义，见 [Doxygen
文档注释规范](1836_OpenCV_Doc_Writing.md)。

## GIL 释放 与 引用语义 的坑

### GIL：谁持有、什么时候放

**生成的包装函数**在调用 C++ 时用 `ERRWRAP2(expr)`（`cv2_util.hpp`）：

``` cpp
#define ERRWRAP2(expr) \
try { PyAllowThreads allowThreads; expr; } \
catch (const cv::Exception &e) { pyRaiseCVException(e); return 0; } \
catch (const std::exception &e) { PyErr_SetString(opencv_error, e.what()); return 0; } \
catch (...) { PyErr_SetString(opencv_error, "Unknown C++ exception from OpenCV code"); return 0; }
```

  - **`PyAllowThreads`** 是 RAII：构造时 `PyEval_SaveThread()` 释放 GIL，析构时
    `PyEval_RestoreThread` 重新获取。所以**调用 OpenCV 的整个过程中 GIL 是放开的**，其他
    Python 线程可以并行运行；这是用多线程并行处理图像在 Python 里有效的原因（C++ 部分并行，不被 GIL 串行化）；
  - **异常转换**：`cv::Exception` 变成 Python 的
    `cv2.error`（`pyRaiseCVException`），`std::exception` 与未知异常也被转成
    Python 异常，**C++ 异常不会穿过 Python 帧**。这与 [C++ 惯例：标准、内联、Ptr
    与错误处理](1839_OpenCV_Prerequisite_CPP.md) 里说的「用 `CV_Error`
    而不是 `abort`」是一回事。

**需要重新持有 GIL 的地方**：C++ 代码在放开 GIL 的状态下，如果要**调用 Python**（回调）或**操作 Python
对象**（引用计数），必须先 `PyEnsureGIL`（RAII，`PyGILState_Ensure` 与
`PyGILState_Release`）。源码里的例子：

  - `NumpyAllocator::allocate` 与 `deallocate`（`cv2_numpy.cpp`）：创建与释放
    `ndarray` 要有 GIL，所以内部用 `PyEnsureGIL gil;`（`deallocate`
    可能在**任意线程**被调用，比如 `Mat` 在 `parallel_for_`
    的工作线程里析构）；
  - `PythonStreamReader::read`（`pyopencv_videoio.hpp`）：`PyEnsureGIL
    gil;` 之后才 `PyObject_CallMethod(obj, "read", "L", size)`；它的析构函数同样先拿
    GIL 再 `Py_DECREF`；
  - 回调：`cv2_highgui.cpp` 的 trackbar 与鼠标回调。

**坑与规则**：

| 问题                           | 说明                                                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 在放开 GIL 的 C++ 代码里碰 Python 对象 | 崩溃或随机的内存错误；任何 `Py_*` 调用前必须有 GIL                                                                                                |
| 回调里抛 Python 异常               | 要在回调内部 `PyErr_Clear()` 或转成 C++ 异常（`CV_Error`），不能让 Python 异常带着未处理状态返回 C++（`PythonStreamReader` 就是 `PyErr_Clear()` 后 `CV_Error`） |
| 死锁                           | 持有自己的互斥量时去拿 GIL，而另一个线程持 GIL 又在等这个互斥量；回调里要避免持锁                                                                                  |
| 回调线程不是 Python 线程             | 在 C++ 线程（如视频采集线程）里触发回调，`PyGILState_Ensure` 会为它创建线程状态，是正确做法                                                                     |
| 长时间计算要放开 GIL                 | 手写绑定里的耗时 C++ 调用也要用 `PyAllowThreads`，否则会卡住所有 Python 线程                                                                          |
| 子解释器、自由线程 Python（无 GIL 版）    | 要重新审视：`PyGILState_*` 的语义随版本变化，这是未来的兼容点                                                                                         |

### 引用语义的坑

1.  **与 numpy 共享内存**（见上一篇）：`a = cv2.imread(...)`，`b = a[10:20]`
    是**视图**，改 `b` 就改了 `a`；`cv2.xxx(a, dst=a)` 原地处理；需要独立副本要
    `a.copy()`；
2.  **输出参数复用**：传入预分配的 `dst`，函数可能在类型或尺寸不符时**重新分配**（`create` 的语义，见
    [接口抽象：InputArray、类型系统与
    MatExpr](1800_OpenCV_Core_InputArray.md)），此时返回的是新数组，**你持有的旧 `dst`
    并没有被写入**。正确写法是**使用返回值**：`dst = cv2.xxx(src, dst)`；
3.  **返回的内部引用**：有些 getter 返回内部缓冲的视图（比如 `Net.getParam`
    返回的权重），对象销毁后可能悬空，需要的话
    `copy()`；
4.  **`Ptr<T>` 对象**：Python 对象持有 `Ptr<T>`（共享所有权），多个 Python 变量指向同一个 C++
    对象时，改一个可见于另一个；`copy.copy` 不会复制 C++ 对象；
5.  **生命周期与回调**：把 Python 函数作为回调传入后，OpenCV 持有对它的引用（要
    `Py_INCREF`），回调所引用的对象要在 OpenCV 使用期间保持存活；
6.  **多线程与同一个对象**：多个 Python 线程同时对**同一个**
    `VideoCapture`、`CascadeClassifier`、`dnn.Net` 调用，因为 GIL 被放开，C++
    层可能真的并发进入，而这些类不保证线程安全，需要自己加锁或每线程一个对象；
7.  **大数组与垃圾回收**：循环里反复创建大数组依赖 Python 的引用计数及时回收，不要无意间让它们被全局列表引用；
8.  **`cv2.UMat`**：Python 里的 `UMat` 是持有 C++ `UMat` 的对象，不和 numpy 共享内存，需要
    `.get()` 取回 `ndarray`（这是一次设备到主机的拷贝），见 [UMat
    内存模型](1773_OpenCV_OpenCL_UMat.md)。

## Python 类型存根 与 IDE 补全

没有类型信息时，IDE 对 `cv2.xxx` 几乎无法补全或检查，因为 `cv2` 是一个 C 扩展。OpenCV 在构建时生成
**`.pyi` 存根文件**（PEP 484 与 PEP 561），让 IDE 与类型检查器（mypy、pyright）能看到函数签名与类型。

### 生成链路

1.  `bindings/CMakeLists.txt` 在调用 `gen2.py`
    时同时传入存根生成的依赖（`src2/typing_stubs_generation/*.py`、`typing_stubs_generator.py`），并建立目标
    `copy_opencv_typing_stubs`（`common.cmake` 里 `if(TARGET
    copy_opencv_typing_stubs) add_dependencies(${the_module}
    copy_opencv_typing_stubs)`），把生成的存根拷贝到包目录；
2.  `gen2.py` 在处理每个声明时，把它们交给 `typing_stubs_generator.py`
    的类（`TypingStubsGenerator`）：`add_enum`、`create_function_node`、`find_class_node`
    等方法，**建立一棵抽象语法树**：命名空间、类、函数、常量、枚举节点（`typing_stubs_generation/nodes/`）；
3.  `typing_stubs_generation/generation.py` 的
    `generate_typing_stubs(root, output_path)` 把树**输出为 `.pyi`
    文件**：每个命名空间一个文件（如
    `cv2/__init__.pyi`、`cv2/dnn/__init__.pyi`），类生成
    `_generate_class_stub`，函数生成 `_generate_function_stub`（含重载
    `@typing.overload`），枚举 `_generate_enumeration_stub`，另外生成一个
    `cv2/typing/__init__.pyi` 的类型别名模块（`_generate_typing_module`，如
    `MatLike`、`Size`、`Point`、`Scalar`、`RotatedRect` 等别名）；
4.  **类型映射**（`types_conversion.py`、`predefined_types.py`）：`InputArray`
    映射为 `MatLike`（`numpy.ndarray` 或可转成数组的对象），`OutputArray` 作为返回类型
    `MatLike`，`Size` 映射为 `tuple[int, int]` 的别名，`std::vector<T>` 映射为
    `Sequence[T]` 或 `list[T]`，`Ptr<T>` 映射为 `T`，枚举映射为 `int`（兼容旧代码）加具名常量；
5.  **容错**：存根生成失败**不影响构建**（生成器里的 `wrap_exceptions_as_warnings`
    把异常转成警告，并在失败时删除不完整的文件，`delete_on_failure`），生成需要
    Python 3.6 以上。

### 使用与排错

  - **安装**：官方 wheel 里带存根；自己构建时存根在构建目录的 `cv2` 包里，`pip install` 或设置
    `PYTHONPATH` 后 IDE 自动识别；
  - **补全不工作**：确认 IDE 使用的 Python 解释器就是装了 `cv2` 的那个；pyright 与 PyCharm 能读
    `.pyi`；旧 IDE 不识别 C 扩展，需要存根在包目录里；
  - **类型检查报错**：有些地方存根比运行时严格或宽松，重载生成不完整时会出现误报，遇到时可以在 issue
    里提供最小用例；`api_refinement.py`
    允许对自动生成的签名做人工修正（例如收窄返回类型）；
  - **给新 API 好的存根**：头文件里用清晰的 C++ 类型（避免 `void*`），Doxygen 里写明参数，确保
    `CV_OUT` 标注正确；
  - **测试**：`test_input_array_typing.py` 一类的测试保证传 `Scalar`
    等各种形态时行为与类型标注一致；
  - 存根版本要与 `cv2` 二进制一致，升级 OpenCV 时一起升级。

## Reference

  - OpenCV
    源码：`modules/python/src2/cv2_util.hpp`、`cv2_numpy.cpp`、`gen2.py`、`typing_stubs_generator.py`、`typing_stubs_generation/generation.py`、`modules/videoio/misc/python/pyopencv_videoio.hpp`、`modules/features2d/misc/python/pyopencv_features2d.hpp`、`modules/python/test/`
  - PEP 484、PEP 561；Python C-API 文档：Initialization, Finalization, and
    Threads（GIL）
