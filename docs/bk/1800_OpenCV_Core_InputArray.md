-----

| Title     | OpenCV Core InputArray                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:45:58Z`                                 |
| Updated @ | `2026-12-09T09:24:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1800) |

-----

# 接口抽象：InputArray、类型系统与 MatExpr

OpenCV 的公共函数几乎都写成 `void f(InputArray src, OutputArray dst, ...)`，而不是
`const Mat&`、`Mat&`。这套「代理类」让同一个函数同时接受
`Mat`、`UMat`、`std::vector`、`Matx`、`GpuMat` 等，也是 T-API（透明
OpenCL）的接口基础。本文讲三件事：`InputArray` / `OutputArray`
的代理机制、`depth`、`channels` 与 `CV_MAKETYPE` 的类型系统、`MatExpr`
表达式模板与惰性求值。基于 4.15-dev
源码（`mat.hpp`、`matrix_wrap.cpp`、`matrix_expressions.cpp`、`hal/interface.h`），并标出
5.x 的差异。路线见 [OpenCV RoadMap](1758_OpenCV_RoadMap.md)，`Mat` 的内存布局见 [Mat
内存模型：头与数据分离、step、分配器与 TLS](1799_OpenCV_Core_Mat.md)。

## InputArray 与 OutputArray 代理类

`InputArray` 实际是 `const _InputArray&` 的别名，`OutputArray` 是 `const
_OutputArray&`，`InputOutputArray` 是 `const
_InputOutputArray&`。代理对象内部只存三样东西：

| 成员      | 含义                                                        |
| ------- | --------------------------------------------------------- |
| `flags` | 高位是\*\*种类（kind）\*\*与 `FIXED_TYPE`、`FIXED_SIZE` 标志，低位是元素类型 |
| `obj`   | 指向原对象的 `void*`                                            |
| `sz`    | 部分种类（如 `Matx`、`std::array`）需要的大小信息                        |

`kind` 的取值（`mat.hpp` 里的
`KindFlag`）：`NONE`、`MAT`、`MATX`、`STD_VECTOR`、`STD_VECTOR_VECTOR`、`STD_VECTOR_MAT`、`OPENGL_BUFFER`、`CUDA_HOST_MEM`、`CUDA_GPU_MAT`、`UMAT`、`STD_VECTOR_UMAT`、`STD_BOOL_VECTOR`、`STD_VECTOR_CUDA_GPU_MAT`、`STD_ARRAY_MAT`、`CUDA_GPU_MATND`
等。

### 输入侧：getMat 把任何东西变成 Mat 头

算子内部拿到 `InputArray` 后，调用 `_src.getMat()`（或 `getMat(i)` 取向量里的第 i 个）得到一个
`Mat` 头。`getMat_`（`matrix_wrap.cpp`）按种类分情况：

  - `MAT`：直接返回（共享数据，不拷贝）；`i >= 0` 时返回第 i 行；
  - `UMAT`：调用 `UMat::getMat(accessFlags)` 把设备数据映射到主机，得到 `Mat` 头；
  - `MATX`、`STD_VECTOR`：用对象内部的指针与大小构造一个**不拥有数据**的 `Mat` 头（零拷贝）；
  - `STD_BOOL_VECTOR`：`std::vector<bool>` 没有连续字节存储，必须**拷贝**到一个新的 `CV_8U`
    的 `Mat`；
  - `NONE`：返回空 `Mat`，对应 `noArray()`。

因此写算子时的规则：

1.  入口处用 `_src.type()`、`_src.size()`、`_src.empty()`
    等**不触发数据访问**的查询做校验与形状推导；
2.  需要访问像素时才 `getMat()`；对 `UMat` 会触发设备到主机的同步，所以 OpenCL 路径应该在
    `CV_OCL_RUN` 里先处理，见 [算子如何走到 OpenCL](1774_OpenCV_OpenCL_Dispatch.md)；
3.  向量输入（`_src.getMatVector(...)`）会生成一个 `std::vector<Mat>` 头列表。

### 输出侧：create 保证目标就绪

`OutputArray` 的核心方法是 `create(...)`：

``` cpp
void f(InputArray _src, OutputArray _dst) {
    Mat src = _src.getMat();
    _dst.create(src.size(), src.type());   // 按需分配或复用
    Mat dst = _dst.getMat();               // 拿到可写的头
    ...
}
```

`_OutputArray::create` 的行为（`matrix_wrap.cpp`）：

  - 对
    `MAT`、`UMAT`、`CUDA_GPU_MAT`、`CUDA_GPU_MATND`、`OPENGL_BUFFER`、`CUDA_HOST_MEM`
    等种类，直接转发到各自类的 `create`，而在 CUDA 或 OpenGL 没有编进库时会抛
    `StsNotImplemented`，信息里写明缺少 `HAVE_CUDA` 或 `HAVE_OPENGL`；
  - 如果 `fixedSize()`（目标大小被调用者固定，比如传入的是 `Mat` 的 ROI 子视图或 `cv::Mat_`
    等固定类型），断言目标大小与要求一致，不一致就报错，而不是悄悄重新分配；`fixedType()` 同理；
  - 已经匹配时，`Mat::create` 直接返回，实现输出内存的**复用**。

所以调用者可以放心地反复向同一个 `dst` 里写：第一次分配，后面复用，这是 OpenCV
在循环里调用不会反复分配内存的原因。`fixedType`
的另一个作用：传入 `std::vector<Point2f>`、`Matx`
等类型确定的对象时，算子不能改变其元素类型。

### 其他要点

  - `noArray()` 表示可选参数缺省，内部种类为 `NONE`。
  - `InputOutputArray` 表示既读又写（如原地操作）。
  - `_InputArray` 可以由
    `Mat`、`Mat_<T>`、`Matx<T,m,n>`、`std::vector<T>`、`std::array<T,n>`、`UMat`、`cuda::GpuMat`
    隐式构造，所以用户代码不用显式转换。
  - **ABI 注意**：`_InputArray` 的 `EXPR` 与 `STD_ARRAY` 两个 kind 在源码里被 `#if
    OPENCV_ABI_COMPATIBILITY < 500` 包裹，注释指向对应的 PR 与 issue，说明它们计划在 5.x
    里去掉，见 [API 边界、ABI 与弃用策略](1791_OpenCV_Architecture_API.md)。
  - 性能：代理对象很轻，但每次 `getMat` 与 `create` 都有分支；热点函数内部常常在入口处一次性取出 `Mat`
    头，内层循环只用裸指针。

## 类型系统：depth、channels 与 CV\_MAKETYPE

一个 `Mat`
元素的类型是一个整数，由\*\*深度（depth）**与**通道数（channels）\*\*组成（`hal/interface.h`）：

$$ \\text{type} = \\text{depth} + (\\text{cn} - 1) \\ll
\\text{CV\_CN\_SHIFT} $$

其中：$\\text{depth}$ 是 `CV_8U`、`CV_32F` 等的编号，$\\text{cn}$
是通道数，$\\text{CV\_CN\_SHIFT}$ 是通道字段的起始位。对应宏：

| 宏                                          | 含义                                               |
| ------------------------------------------ | ------------------------------------------------ |
| `CV_MAKETYPE(depth, cn)`                   | 由深度与通道数合成类型，`CV_8UC3` 就是 `CV_MAKETYPE(CV_8U, 3)` |
| `CV_MAT_DEPTH(type)`                       | 取低位的深度                                           |
| `CV_MAT_CN(type)`                          | 取通道数                                             |
| `CV_ELEM_SIZE(type)`、`CV_ELEM_SIZE1(type)` | 一个元素（含全部通道）与单个通道分量的字节数                           |

深度编号：

| depth             | 编号  | 含义         |
| ----------------- | --- | ---------- |
| `CV_8U`、`CV_8S`   | 0、1 | 8 位无符号、有符号 |
| `CV_16U`、`CV_16S` | 2、3 | 16 位       |
| `CV_32S`          | 4   | 32 位整数     |
| `CV_32F`、`CV_64F` | 5、6 | 单精度、双精度浮点  |
| `CV_16F`          | 7   | 半精度浮点      |

4.x 与 5.x 的差异（对比两个分支的 `interface.h` 得到）：

| 项                     | 4.x      | 5.x                                                              |
| --------------------- | -------- | ---------------------------------------------------------------- |
| `CV_CN_SHIFT`         | 3        | 5                                                                |
| 深度字段容量 `CV_DEPTH_MAX` | 8（0 到 7） | 32                                                               |
| `CV_CN_MAX`           | 512      | 128                                                              |
| 新增深度                  | 无        | `CV_16BF`（8）、`CV_Bool`（9）、`CV_64U`（10）、`CV_64S`（11）、`CV_32U`（12） |

4.x 里 `CV_USRTYPE1` 已经被移除（头文件里是一个提示字符串）。写算子时，**不要硬编码 `type & 7` 或 `type
>> 3`**，用 `CV_MAT_DEPTH`、`CV_MAT_CN` 等宏，这样才能同时在 4.x 与 5.x 上工作。

类型相关的实践：

  - 同一算子要对多种 depth 实现时，用函数表按 `depth` 索引，见 [IPP
    的接入方式与开关](1769_OpenCV_IPP_Integration.md) 里的类似写法；
  - 用 `CV_Assert(src.type() ==
    CV_8UC1)`、`CV_CheckDepth`、`CV_CheckChannels` 校验，见 [C++
    惯例：标准、内联、Ptr
    与错误处理](1839_OpenCV_Prerequisite_CPP.md)；
  - 模板类 `Mat_<_Tp>` 通过 `traits::Type<_Tp>::value` 在编译期映射到类型值；
  - 数值语义（饱和、舍入）见 [数值与精度：浮点、定点、饱和与
    bit-exact](1787_OpenCV_Prerequisite_Numeric.md)。

## MatExpr 表达式模板与惰性求值

`Mat` 重载了运算符，`C = A * B + D` 这样的写法看起来像数学公式。重载的返回值不是 `Mat`，而是
`MatExpr`——一个记录「做什么操作、操作数是谁」的轻量对象，**到赋值时才真正计算**。

`MatExpr`（`mat.hpp`）的主要成员：

| 成员                 | 含义                           |
| ------------------ | ---------------------------- |
| `op`               | 指向 `MatOp` 的指针，决定表达式的类型与计算方式 |
| `flags`            | 操作相关的标志（如转置、比较类型）            |
| `a`、`b`、`c`        | 操作数，都是 `Mat` 头（只拷贝头，不拷贝数据）   |
| `alpha`、`beta`、`s` | 缩放系数与标量                      |

`MatOp` 是抽象类，每种表达式对应一个子类，在 `matrix_expressions.cpp` 里，如
`MatOp_Identity`（普通 `Mat` 包装）、`MatOp_AddEx`（`alpha*A + beta*B +
s`）、`MatOp_Bin`（逐元素乘、除、与或）、`MatOp_Cmp`（比较）、`MatOp_GEMM`（矩阵乘）、`MatOp_Invert`（求逆）、`MatOp_T`（转置）、`MatOp_Solve`（解线性方程）、`MatOp_Initializer`（`zeros`、`ones`、`eye`）。每个子类都是全局单例（`g_MatOp_*`）。

**惰性求值与融合**：

  - `Mat::operator=(const MatExpr&)` 实现是 `e.op->assign(e,
    *this)`（`mat.inl.hpp`）。赋值时才分派到具体 `MatOp` 的 `assign`，它再调用相应的函数，如
    `MatOp_GEMM::assign` 调用 `cv::gemm`。
  - 表达式在构建阶段可以**融合**：例如 `A * B + C` 中，`MatOp_GEMM::add` 识别出「矩阵乘 +
    缩放或转置的矩阵」，直接合成一个带 `beta` 的 GEMM 表达式，一次 `cv::gemm`
    调用完成，而不是先算 `A*B` 的临时矩阵再加。
  - 但 OpenCV 的表达式模板**远没有 Eigen 那样彻底**：它只融合少数模式，大多数情况下每个二元运算会产生一个临时
    `Mat`。所以在性能敏感的热点里，用显式函数（`cv::add`、`cv::scaleAdd`、`cv::addWeighted`、`cv::gemm`）并复用输出矩阵，往往比链式运算符更可控。

使用注意：

1.  把 `MatExpr` 绑到 `auto` 会得到表达式对象而不是 `Mat`，其中的 `a`、`b`
    仍引用原数据，原矩阵修改会影响后面的求值，容易出问题，所以接收时写
    `Mat C = ...`；
2.  表达式只检查必要的操作数存在，不做复杂的形状校验，真正的校验发生在最终调用的函数里；
3.  `_InputArray` 里的 `EXPR` 种类在源码中被标注为「removed」，并受
    `OPENCV_ABI_COMPATIBILITY < 500` 保护（注释引用 PR 17046），所以不要依赖「把
    `MatExpr` 当作一种独立的输入种类」；需要传表达式结果时先落成 `Mat`。

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core/mat.hpp`（`_InputArray`、`_OutputArray`、`MatOp`、`MatExpr`）、`modules/core/src/matrix_wrap.cpp`、`modules/core/src/matrix_expressions.cpp`、`modules/core/include/opencv2/core/hal/interface.h`
  - OpenCV 文档：InputArray 与 OutputArray 的说明（`mat.hpp` 头部注释）
