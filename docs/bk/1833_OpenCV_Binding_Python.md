-----

| Title     | OpenCV Binding Python                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:50:04Z`                                 |
| Updated @ | `2026-12-09T09:28:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1833) |

-----

# Python 绑定：架构、gen2、hdr\_parser 与 numpy 共享内存

`import cv2` 背后的 Python 绑定**不是手写的**：它由构建时运行的生成器读 C++ 头文件，自动产出几万行 C
扩展代码。理解这条链路，才能解释「为什么这个 C++ 函数在 Python 里长这样」「为什么 `imread`
返回的数组与 `Mat` 共享内存」。本文基于 4.15-dev
源码（`modules/python/`：`src2/gen2.py`、`hdr_parser.py`、`cv2_convert.cpp`、`cv2_numpy.cpp`、`cv2_util.hpp`、`bindings/CMakeLists.txt`，以及各模块的
`misc/python/`），讲绑定的整体架构与 `gen2` 生成流程、`hdr_parser` 与 `CV_WRAP`
一族宏、参数类型转换与 numpy 共享内存。Python 与 numpy 的使用约定见 [Mat 与
ndarray 以及 BGR 与 RGB](1665_OpenCV_Python_NumPy.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## Python 绑定的整体架构与生成流程 gen2

### 目录与角色

| 位置                                                                                                          | 角色                                                                                                            |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `modules/python/src2/hdr_parser.py`                                                                         | **头文件解析器**：读 C++ 头，识别带标记的类、函数、枚举，输出声明列表                                                                       |
| `src2/gen2.py`                                                                                              | **生成器**：消费声明，生成 C++ 包装代码（`PythonWrapperGenerator` 类，里面有 `ClassInfo`、`FuncInfo`、`FuncVariant`、`ArgInfo` 等数据结构） |
| `src2/cv2.cpp`、`cv2_convert.cpp`、`cv2_numpy.cpp`、`cv2_util.cpp`、`cv2_highgui.cpp` 与对应 `.hpp`、`pycompat.hpp` | **手写的运行时支持**：模块初始化、类型转换、numpy 分配器、GIL 与异常处理、Python 2 与 3 的兼容                                                  |
| `modules/<模块>/misc/python/pyopencv_*.hpp`、`test/`                                                           | 各模块里**手写的转换器与扩展**（如 `pyopencv_core.hpp`、`pyopencv_cuda.hpp`），以及模块的 Python 测试                                  |
| `modules/python/bindings/CMakeLists.txt`                                                                    | 把生成器作为构建步骤调用                                                                                                  |
| `modules/python/python3/CMakeLists.txt`、`common.cmake`                                                      | 编译生成的代码得到 `cv2.*.so`（Windows 是 `.pyd`）                                                                        |
| `modules/python/package/`                                                                                   | Python 包装层：`cv2/__init__.py`、`load_config_py3.py`、模板 `config.py.in`，处理库的加载路径                                  |
| `src2/typing_stubs_generation/`、`typing_stubs_generator.py`                                                 | 生成**类型存根**（`.pyi`），见 [新增 API 暴露给 Python、GIL 与类型存根](1834_OpenCV_Binding_PythonDev.md)                          |

### 生成流程

``` mermaid
flowchart LR
  A["各模块公共头文件<br/>带 CV_EXPORTS_W / CV_WRAP 标记"] --> B["bindings/CMakeLists.txt<br/>汇总 headers.txt"]
  B --> C["gen2.py 调 hdr_parser 解析"]
  C --> D["生成 pyopencv_generated_*.h<br/>funcs, types, enums, modules"]
  D --> E["编译 cv2.cpp 并 include 生成文件"]
  E --> F["cv2.*.so"]
  C --> G["pyopencv_signatures.json<br/>供存根生成"]
```

图的各步骤对应 `bindings/CMakeLists.txt` 里的内容：

1.  **收集头文件**：CMake 对每个声明了 `WRAP python` 的模块（见
    [模块依赖与源码目录](1790_OpenCV_Architecture_Modules.md)）收集公共头文件，列表写进
    `headers.txt`；
2.  **调用生成器**：`COMMAND python gen2.py <输出目录>
    <headers.txt>`；`bindings/CMakeLists.txt`
    里列出的**输出文件**即：`pyopencv_generated_enums.h`（枚举常量）、`pyopencv_generated_funcs.h`（函数包装）、`pyopencv_generated_include.h`（要包含的头）、`pyopencv_generated_modules.h`、`pyopencv_generated_modules_content.h`（模块与子模块）、`pyopencv_generated_types.h`、`pyopencv_generated_types_content.h`（类的
    Python 类型对象）；还输出 `pyopencv_signatures.json`（所有函数签名的
    JSON，供存根生成与文档使用）；
3.  **编译**：`cv2.cpp` 包含这些生成文件，加上手写的转换器，链接 OpenCV 各模块库，得到扩展模块；
4.  **打包**：`package/` 下的 `__init__.py`
    在导入时按配置文件（`config.py`）找到并加载原生库与绑定的
    `.so`，处理 `LD_LIBRARY_PATH`，把子模块（`cv2.dnn`、`cv2.cuda`、`cv2.ml` 等）挂到
    `cv2` 上。

### 生成出来的包装函数是什么样

对每个被标记的 C++ 函数，`FuncInfo` 生成一个 `static PyObject*
pyopencv_cv_xxx(PyObject*, PyObject* py_args, PyObject* kw)`：

1.  声明一组 C++ 局部变量与对应的 `PyObject*`；
2.  `PyArg_ParseTupleAndKeywords` 解析位置与关键字参数（所以 Python 里可以按名字传参，名字就是 C++
    形参名）；
3.  对每个参数调用 `pyopencv_to_safe(obj, value, ArgInfo("name", flags))` 转成
    C++ 对象；
4.  在 **`ERRWRAP2(expr)`** 里调用 C++ 函数（见下一篇的 GIL 一节）；
5.  用 `pyopencv_from(...)` 把返回值与「输出参数」包成 Python 对象，多个输出打成元组；
6.  **重载**：同一 C++ 名字的多个重载变成一个 Python 函数里的多个
    `FuncVariant`，运行时**依次尝试**每个变体直到参数转换成功，失败时汇总错误信息（`conversionErrorsTLS`
    线程局部存储记录每个变体的转换错误，用来在最终的 `TypeError` 里列出所有尝试）；
7.  **输出参数的约定**：`OutputArray`、`CV_OUT` 参数不需要传，作为返回值给出（`dst =
    cv2.GaussianBlur(src, (5,5), 0)`），也可以显式传入已分配的数组以复用内存。

类（如 `cv2.ORB`）是 `PyTypeObject`：C++ 对象用 `Ptr<T>` 持有（`cv2_convert.hpp`
里的模板），Python 对象销毁时减引用，方法与属性由 `ClassInfo`
生成。子模块（`cv2.dnn`、`cv2.cuda` 等）由命名空间对应生成。

## hdr\_parser 解析头文件与 CV\_WRAP CV\_EXPORTS\_W 宏

`hdr_parser.py` 的 `CppHeaderParser` **不是**完整的 C++
解析器：它是一个基于正则与手写状态机的**逐语句扫描器**，只认
OpenCV 约定的写法。这就是为什么头文件里要用宏标出要导出的内容，也是为什么「写法不规范的声明会被默默忽略」。

### 标记宏（定义在 `cvdef.h`，C++ 编译时展开为空或为导出宏）

| 宏                                                              | 用在        | 含义                                                                                           |
| -------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------------- |
| `CV_EXPORTS_W`                                                 | 类、函数前     | 导出并生成绑定（对类：一个可以实例化的包装类型）                                                                     |
| `CV_EXPORTS_W_SIMPLE`                                          | 类         | **按值**的简单结构（如 `Rect`、`KeyPoint`），Python 里作为带属性的可拷贝对象，成员用 `CV_PROP` 标记                        |
| `CV_EXPORTS_W_MAP`                                             | 类         | 映射类型：Python 里是 `dict`，成员用 `CV_PROP`                                                          |
| `CV_EXPORTS_W_PARAMS`                                          | 类         | 参数结构，用于有大量可选参数的类（在 `cvdef.h` 里展开为 `CV_EXPORTS`）                                              |
| `CV_EXPORTS_AS(name)`                                          | 函数        | 导出并**改名**为 `name`（用于区分重载）                                                                    |
| `CV_WRAP`                                                      | 类的方法、构造函数 | 方法导出                                                                                         |
| `CV_WRAP_AS(name)`                                             | 方法        | 方法导出并改名                                                                                      |
| `CV_PROP`、`CV_PROP_RW`                                         | 成员变量      | 只读与读写属性                                                                                      |
| `CV_OUT`、`CV_IN_OUT`                                           | 函数参数      | 输出参数（不用传，作为返回值）与输入输出参数                                                                       |
| `CV_WRAP_DEFAULT(val)`                                         | 参数默认值     | 给绑定指定默认值（当 C++ 默认值表达式生成器读不懂时）                                                                |
| `CV_WRAP_FILE_PATH`                                            | 字符串参数     | 声明这是**文件路径**，Python 里接受 `os.PathLike`（见 `test_pathlike.py`）                                  |
| `CV_WRAP_MAPPABLE(mappable)`、`CV_WRAP_PHANTOM(phantom_header)` | 方法        | 较特殊的标记，在 `hdr_parser.py` 里各有专门的处理分支（`mappable` 与 `phantom_header` 参数的含义请读该分支与使用它们的头文件，本文不展开） |

### 解析过程（`parse` → `parse_stmt`）

1.  **预处理**：读头文件，去掉注释（保留 Doxygen 注释作为
    `docstring`），处理少量预处理指令（`#if`、`#ifdef`
    的条件求值在 `evaluate_conditional_inclusion_directive` 里，可以用
    `preprocessor_definitions` 传入宏，例如
    `CV_STATIC_ANALYSIS`、`OPENCV_BINDING_PARSER`）；
2.  **逐语句**：按 `;`、`{`、`}` 等分隔符切分语句，维护**命名空间栈**与**类栈**；
3.  **识别声明类型**：枚举（`parse_enum`）、类（`parse_class_decl`，识别基类、`CV_EXPORTS_W*`
    的变体）、函数（`parse_func_decl`，只有带 `CV_EXPORTS_W`、`CV_EXPORTS_AS` 或
    `CV_WRAP` 的才进入绑定，源码里 `if not (("CV_EXPORTS_AS" in decl_str) or
    ("CV_EXPORTS_W" in decl_str) or ("CV_WRAP" in decl_str)): return
    []`）、成员（带 `CV_PROP` 的才是属性）；
4.  **参数解析**（`parse_arg`）：识别类型、`const`
    与引用、`CV_OUT`、`CV_IN_OUT`、`CV_WRAP_DEFAULT`、默认值；`InputArray`、`OutputArray`、`InputOutputArray`
    等被识别为「数组类」参数，自动转成 `Mat`（以及 `UMat`、`GpuMat` 的变体，见
    `generate_umat_decls`、`generate_gpumat_decls` 选项）；
5.  **输出声明列表**：每项形如 `[名字, 返回类型, 修饰符列表, 参数列表, 原始名, docstring]`，作为
    `gen2.py` 的输入；也有 `print_decls` 用于调试（直接运行 `python hdr_parser.py
    header.hpp` 可以看到解析结果，**写新绑定时最有用的调试手段**）。

### 局限与坑

  - 模板函数与复杂模板类不被解析（需要手写 `pyopencv_*.hpp` 或通过 `cv::Ptr`、`std::vector<T>`
    等特定包装类型支持）；
  - 默认值表达式如果生成器无法翻译（如调用函数的表达式），要用 `CV_WRAP_DEFAULT`；
  - 宏必须出现在期望的位置，**拼写或位置错了不会报错，只是该声明不进入绑定**；
  - 能导出的类型有限：基础类型、`Mat`
    一族、`Point`、`Size`、`Rect`、`Scalar`、`std::vector<T>`、`std::string`、`Ptr<T>`（T
    是已导出的类）、枚举、`cv::Range` 等，其他类型需要在 `pyopencv_*.hpp` 里手写 `pyopencv_to`
    与 `pyopencv_from`；
  - 新增加的 GAPI 一类模块通过宏重映射（`hdr_parser.py` 里把 `GAPI_EXPORTS_W` 换成
    `CV_EXPORTS_W`），说明这套机制可以被别的模块复用。

## 参数类型转换 pyopencv\_to pyopencv\_from 与 numpy 共享内存

每个 C++ 类型 `T` 对应两个函数（模板特化，`cv2_convert.hpp`）：

``` cpp
template<typename T> bool pyopencv_to(PyObject* obj, T& value, const ArgInfo& info);   // Python -> C++
template<typename T> PyObject* pyopencv_from(const T& src);                              // C++ -> Python
```

`ArgInfo` 携带参数名与标志（源码里可见的：`outputarg` 表示是输出参数，`nd_mat` 表示多维
`Mat`、不把最后一维当通道，另有其他标志）。

### 数组：numpy 与 Mat

**Python 到 C++**（`cv2_convert.cpp` 的 `pyopencv_to(PyObject*, Mat&, const
ArgInfo&)`）：

1.  参数不是 `ndarray` 时：数字或元组转成 `Scalar` 一类的 1 到 4 元素数组，列表尝试转成 `ndarray`；
2.  是 `ndarray` 时检查**数据类型**：映射
    `NPY_UBYTE`→`CV_8U`、`NPY_BYTE`→`CV_8S`、`NPY_USHORT`→`CV_16U`、`NPY_SHORT`→`CV_16S`、`NPY_INT`/`NPY_INT32`→`CV_32S`、`NPY_HALF`→`CV_16F`、`NPY_FLOAT`→`CV_32F`、`NPY_DOUBLE`→`CV_64F`；**不支持的类型**（如
    `int64`）会被**转换**（源码里 `NPY_INT64`、`NPY_UINT64`、`NPY_LONG` 触发
    `needcopy = needcast = true`，转成 `NPY_INT`），其他不识别的报错「data type = ...
    is not supported」；
3.  **维数**：不超过 `CV_MAX_DIM`；**3 维数组**默认解释为 `H×W×C`（`ismultichannel =
    ndims == 3 && !info.nd_mat`），最后一维是通道数（要在 `[1, CV_CN_MAX]`），所以 `(H,
    W, 3)` 的数组对应 `CV_8UC3` 的 `Mat`，见 [接口抽象：InputArray、类型系统与
    MatExpr](1800_OpenCV_Core_InputArray.md) 里 4.x 与 5.x 的通道上限差异；
4.  **是否需要拷贝**：检查字节序（`PyArray_ISNOTSWAPPED`）与
    **strides**。若最内层不是紧凑的元素步长（`_strides[ndims-1]
    != elemsize`）、或存在转置（strides 非降序）、或翻转（负
    strides），就**必须拷贝成连续数组**（`PyArray_GETCONTIGUOUS`）；输出参数遇到这种布局会直接报错「Layout
    of the output array ... is incompatible with
    cv::Mat」，因为拷贝后写入就不会反映到原数组；
5.  **零拷贝**：满足条件时，直接用数组的数据指针和 strides 构造 `Mat` 头（`m.allocator =
    &GetNumpyAllocator()`，`step` 取自 numpy 的
    strides，行间距可以大于紧凑值），**不拷贝像素**；因此在
    Python 里 `cv2.GaussianBlur(a, (5,5), 0, dst=a)` 的原地操作是安全的，对
    `a[10:20, 30:40]` 这样的**切片视图**也能直接处理；
6.  **引用计数**：`Mat` 持有对 `ndarray` 的 Python 引用（`NumpyAllocator` 的
    `UMatData::userdata` 存 `PyObject*`，`Py_INCREF`），保证数据在 `Mat`
    使用期间不被释放。

**C++ 到 Python**（`pyopencv_from(const Mat&)`）：若 `Mat` 的分配器**已经是
`NumpyAllocator`**（说明它的数据是从 numpy 来的或由绑定创建的），直接返回原来的
`ndarray`（增加引用，零拷贝）；否则**创建新的 numpy 数组并拷贝数据**。

### NumpyAllocator：Mat 与 numpy 的桥

`NumpyAllocator`（`cv2_numpy.cpp`）是一个 `MatAllocator` 的子类（见 [Mat
内存模型：头与数据分离、step、分配器与
TLS](1799_OpenCV_Core_Mat.md)）：

  - `allocate(dims, sizes, type, data, step, ...)`：**由 numpy
    来分配**：`PyArray_SimpleNew` 创建 `ndarray`，再把它的数据指针填进
    `UMatData`（`u->data = u->origdata = PyArray_DATA(o)`，`u->userdata
    = o`）；当 C++ 里的算子 `dst.create(...)` 时，输出直接就是 numpy 数组，无需拷贝；
  - `deallocate(u)`：`refcount` 降为 0 时 `Py_DECREF` 对应的 `ndarray`（需要持有
    GIL，所以内部用 `PyEnsureGIL`）；
  - 通道维度处理：`Mat` 的通道数大于 1 时，numpy 数组多出一个末维。

这个设计的结果：

| 现象                                                                              | 原因                                |
| ------------------------------------------------------------------------------- | --------------------------------- |
| `img = cv2.imread(...)` 得到的就是 `ndarray`，修改它 `img[...] = ...` 立即反映在后续 OpenCV 调用里 | 同一块内存，无拷贝                         |
| `cv2.add(a, b)` 返回新数组，不修改 `a`、`b`                                               | 输出由 `NumpyAllocator` 新分配          |
| 传 `a.T`（转置视图）会慢，传输出参数时报布局不兼容                                                    | 需要连续化拷贝                           |
| `int64` 数组被悄悄转 `int32`                                                          | `needcast` 路径，注意数值溢出              |
| `(H, W)` 的灰度图与 `(H, W, 1)` 的区别                                                  | 前者是 `CV_8UC1`；后者通道维被识别为 1 通道，通常等价 |
| 数组切片后调用函数，原数组也被修改（对输出参数）                                                        | 共享内存                              |

更多约定与用法见 [Mat 与 ndarray 以及 BGR 与 RGB](1665_OpenCV_Python_NumPy.md)、与
PyTorch 的互操作见 [与 PyTorch、Eigen 的零拷贝互操作](1803_OpenCV_Core_Interop.md)。

## Reference

  - OpenCV
    源码：`modules/python/src2/gen2.py`、`hdr_parser.py`、`cv2.cpp`、`cv2_convert.cpp`、`cv2_numpy.cpp`、`cv2_util.hpp`、`modules/python/bindings/CMakeLists.txt`、`modules/core/include/opencv2/core/cvdef.h`
  - OpenCV 文档：Python bindings 的开发说明（OpenCV Wiki 与
    `doc/py_tutorials`）；NumPy C-API 文档
