-----

| Title     | OpenCV Doc Writing                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:50:27Z`                                 |
| Updated @ | `2026-12-09T09:28:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1836) |

-----

# 文档开发：Doxygen 注释规范与教程示例编写

OpenCV 的在线文档（API 参考与教程）全部由 Doxygen 从源码注释与 Markdown 页面生成。给 PR
附上正确的文档，既是合并的要求，也直接决定 Python、Java 绑定里的 docstring
质量（见 [Python 绑定开发：暴露新 API、GIL
与引用语义、类型存根](1834_OpenCV_Binding_PythonDev.md)）。本文基于
4.15-dev
源码中的官方文档开发教程（`doc/tutorials/introduction/documenting_opencv/documentation_tutorial.markdown`）与教程示例（`doc/tutorials/introduction/display_image/display_image.markdown`
等），讲 Doxygen 文档注释的规范与教程、示例的编写规范。路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)，贡献流程见 [PR 流程、代码风格与 review
要求](1837_OpenCV_Contrib_Process.md)。

## 本地生成文档

按官方文档开发教程里的步骤：

``` bash
cmake -DBUILD_DOCS=ON ../opencv            # 有 contrib 时再加 -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib/modules
make doxygen                                # 生成
# 打开 doc/doxygen/html/index.html
make check_pylint                           # 测试 Python 示例（需要先装 pylint，且在 cmake 前就已安装）
```

`BUILD_DOCS` 默认 OFF（见 [CMake
构建：流程、选项、依赖与排查](1793_OpenCV_Build_CMake.md)）。文档构建依赖
Doxygen（并按需要 LaTeX、Graphviz）。**提交前一定要本地生成一次，看有没有 Doxygen
警告**（引用不存在的名字、`@param` 与形参不符会报警告）。

## Doxygen 文档注释规范

### 文件与目录约定

| 位置                                      | 内容                                                                                                                    |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `modules/<模块>/include/opencv2/**/*.hpp` | **代码文档**：解析器读取 `include` 目录及子目录下的 `.h`、`.hpp`（`.inl.hpp`、`.impl.hpp`、`_detail.hpp` 除外）；C++ 模板的实现与特化放进被忽略的 `.impl.hpp` |
| `modules/<模块>/include/opencv2/<模块>.hpp` | 放该模块的**组定义**（`@defgroup`）与模块级文档                                                                                       |
| `modules/<模块>/doc/`                     | 模块的页面与图片；`opencv_contrib` 里模块还有 BibTeX 文件 `<模块>.bib`                                                                  |
| `modules/<模块>/src/`                     | **不解析**（文档面向库的使用者而非开发者），要生成完整文档需要改 `doc/CMakeLists.txt` 与 `doc/Doxyfile.in`                                           |
| `doc/tutorials/`                        | 教程页面（C++/Java 为主）；`doc/py_tutorials`、`doc/js_tutorials` 对应 Python 与 JS                                                |
| `doc/opencv.bib`                        | 全局的 BibTeX 文献库                                                                                                        |
| `samples/`                              | 示例代码，教程里引用                                                                                                            |

### 注释写法

在声明**之前**放一个 Doxygen 块注释，用 `/** ... */`，命令前缀用 `@`（OpenCV 统一用 `@`，不用
`\`）：

``` cpp
/** @brief Calculates an absolute value of each matrix element.

The function computes the absolute value of every element. In case of a floating point input ...

@param src input array.
@param dst output array of the same size and type as src.
@sa log, cartToPolar, polarToCart, phase, pow, sqrt, magnitude
*/
CV_EXPORTS_W void abs(InputArray src, OutputArray dst);
```

要点（来自教程的各节）：

1.  **`@brief`**：一段简短的描述，写在第一行，一个句子；其后空一行再写详细描述；
2.  **`@param name 说明`**：每个形参一条；**函数要么一个参数都不写，要么全部写**；参数名与签名不符会触发
    Doxygen 警告；相邻的 `@param` 自动合并成一个列表；输出参数说明要写清**尺寸与类型如何确定**（「output
    array of the same size and type as src」）；
3.  **`@return` 或 `@returns`**：返回值含义；
4.  **`@sa`**：「See also」，列相关的类、函数、页面、URL；
5.  **`@note`**、**`@warning`**、**`@todo`**：突出显示的段；连续的 `@note` 合并为一块；
6.  **`@overload`**：为重载函数自动加固定说明（「This is an overloaded member
    function...」），重载只写与主函数的差别；
7.  **链接**：`@ref name` 显式引用已有的符号、页面、锚点，找不到会警告；`@ref name "显示文字"`
    指定文字；直接写 `cv::abc::MyClass1` 或 `MyClass1`
    会**自动生成链接**，不想要链接就在词前加 `%`；
8.  **公式**：行内 `\f$ ... \f$`，独立公式 `\f[ ... \f]`（LaTeX
    语法）。公式后紧跟「其中：」式变量说明是 OpenCV
    文档的好习惯；
9.  **代码**：`@code ... @endcode`，语言用 `@code{.sh}`、`@code{.py}` 指定；
10. **行内强调**：Markdown 语法（`*斜体*`、`**粗体**`、`` `代码` ``、列表、表格、链接、图片），与
    Doxygen 命令混用；
11. **段落边界**：命令前缀与段落结束要空行或新的命令，避免把后面的文字吞进 `@note` 里；
12. **命名**：页面 `@page name 标题`、组 `@defgroup 名 标题`、锚点 `@anchor
    name`，名字要全局唯一。

### 分组

所有代码实体应放进**以模块命名的组**，组在模块的主头文件里定义：

``` cpp
/**
@defgroup mymodule My great module
    optional description
@{
    @defgroup mymodule_basic Basic operations
    @defgroup mymodule_experimental Experimental operations
@}
*/
```

实体放进组：在它的文档里写 `@ingroup mymodule_basic`，或用 `@addtogroup
mymodule_experimental @{ ... @}` 包住一整块声明。Doxygen 的组在网页上显示为「Modules」页面。

### 引用文献

用 `@cite key` 引用论文，BibTeX 记录放在 `doc/opencv.bib`（contrib 模块放在
`modules/<模块>/doc/<模块>.bib`），引用会自动汇集到 `citelist` 页面。算法类 API
在注释里应当引用原始论文（例如 `@cite Lowe04`），这也是评审里的常见要求。

### 注释质量的检查清单

| 项     | 要求                                                                                       |
| ----- | ---------------------------------------------------------------------------------------- |
| 首句    | `@brief` 一句话说清**做什么**，不是「这是一个函数」                                                         |
| 参数    | 每个都写，说明取值范围、单位、默认值含义、是否输入输出                                                              |
| 类型与尺寸 | 输出的尺寸与类型如何确定、支持的深度与通道数                                                                   |
| 错误    | 什么条件会抛异常（对应 `CV_Assert` 的条件），见 [C++ 惯例：标准、内联、Ptr 与错误处理](1839_OpenCV_Prerequisite_CPP.md) |
| 线程与原地 | 是否线程安全、是否支持原地操作                                                                          |
| 后端    | 与 OpenCL、CUDA、IPP 的相关行为（如「只有 `UMat` 输入时才用 OpenCL」）                                       |
| 绑定    | 注释会进入 Python、Java 的 docstring，避免只在 C++ 里才成立的写法（如 `std::vector` 的具体细节）                    |
| 示例    | 复杂 API 附 `@snippet` 示例，见下                                                                |

## 教程与示例的编写规范

### 目录与页面结构

教程页面是 Markdown（`.markdown`），放在
`doc/tutorials/<分类>/<教程名>/<教程名>.markdown`，图片放同一目录。页面骨架（参考
`display_image.markdown`）：

``` markdown
Getting Started with Images {#tutorial_display_image}
===========================

@prev_tutorial{tutorial_building_tegra_cuda}
@next_tutorial{tutorial_documentation}

|    |    |
| -: | :- |
| Original author | Ana Huamán |
| Compatibility | OpenCV >= 3.4.4 |

@tableofcontents

Goal
----
In this tutorial you will learn how to:
-   Read an image from file (using @ref cv::imread)
...

Source Code
-----------
@add_toggle_cpp
...
@end_toggle
```

  - **标题后的 `{#tutorial_xxx}`** 是页面 ID，全局唯一，其他页面用 `@ref tutorial_xxx` 引用；
  - **`@prev_tutorial{...}` 与 `@next_tutorial{...}`**
    设置上一篇与下一篇的导航；新加教程要在**目录页**（`table_of_content_*.markdown`）里登记，并更新相邻教程的前后链接；
  - **作者与兼容性表**（`Original author`、`Compatibility`）、`@tableofcontents`；
  - 过时内容用 `@warning This tutorial can contain obsolete information.`；
  - 章节结构一般是：目标（Goal）→ 理论或背景 → 源码（Source Code）→ 代码讲解（Explanation）→
    结果（Result）。

### 代码示例

1.  **示例代码放在 `samples/` 下**：C++ 在
    `samples/cpp/tutorial_code/<分类>/<名>/`，Python 在
    `samples/python/tutorial_code/...`，Java 在
    `samples/java/tutorial_code/...`；**不要把大段代码直接写在 Markdown
    里**，因为那样无法被编译和测试；示例要能独立编译运行（CI 会构建 samples）；
2.  **用标记切分片段**：在示例源码里用 `//! [tag]` 与 `//! [tag]` 包住要展示的行（Python 里 `##
    [tag]`），然后在页面里 `@snippet samples/cpp/tutorial_code/.../xxx.cpp tag`
    引用；比起行号引用，**`@snippet` 更不容易因示例修改而失效**（教程里明确建议新示例用 `snippet` 而不是旧的
    `dontinclude`）；
3.  **引用整个文件**：`@include samples/cpp/...` 或带行号的
    `@includelineno`（带行号会妨碍复制）；
4.  **多语言切换按钮**：用
    `@add_toggle_cpp`、`@add_toggle_java`、`@add_toggle_python`、通用的
    `@add_toggle{名称}`，必须以 `@end_toggle` 结束；同一教程应把 C++、Java、Python
    三种实现用并列的按钮展示；
5.  **示例的约定**：用 `CommandLineParser` 读参数；提供默认输入（`samples/data/`
    里的图片）；检查输入是否成功读取并给出清晰报错；不要依赖当前目录；代码风格同库（见 [PR
    流程、代码风格与 review 要求](1837_OpenCV_Contrib_Process.md)）。

### 图片与数据

  - 图片放在教程目录，用 Markdown 的 `![说明](xxx.png)` 或 Doxygen 的 `@image`，体积要小（优先
    PNG 或 JPG，能压缩就压缩）；
  - 示例用的数据放 `samples/data/`；大文件不要提交到主仓库，放在 `opencv_extra`，见
    [版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。

### 验证清单

1.  本地 `make doxygen` 无新增警告；
2.  页面的前后链接、目录页登记正确；
3.  每个 `@snippet` 的 tag 在源码里存在且唯一；
4.  示例编译通过、结果与教程描述一致；Python 示例通过 `make check_pylint`；
5.  公式在页面里渲染正常；
6.  引用论文都在 `.bib` 里有记录。

## Reference

  - OpenCV
    源码：`doc/tutorials/introduction/documenting_opencv/documentation_tutorial.markdown`、`doc/tutorials/introduction/display_image/display_image.markdown`、`doc/opencv.bib`、`doc/Doxyfile.in`、`doc/CMakeLists.txt`
  - Doxygen 手册：<https://www.doxygen.nl/manual/>
