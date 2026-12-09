-----

| Title     | Tools OV Build                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:51Z`                                 |
| Updated @ | `2026-12-09T09:41:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1848) |

-----

# 从源码编译

需要最新特性、调试运行时、裁剪体积，或给 OpenVINO 贡献代码时，要从源码编译。仓库是
[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)，构建系统为
CMake。

## 获取源码

``` bash
git clone https://github.com/openvinotoolkit/openvino.git
cd openvino
git submodule update --init --recursive
```

子模块里包含 oneDNN、各插件依赖等，漏掉会在 CMake 阶段失败。

## 依赖

  - 编译器：Linux 用 GCC 或 Clang，Windows 用 Visual Studio，具体最低版本看仓库的构建文档。
  - CMake、Python（要构建 Python API 时）、Ninja（可选，加速构建）。
  - 脚本 `install_build_dependencies.sh` 可以在 Ubuntu 上装好系统包。

## 构建

``` bash
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build . --parallel
cmake --install . --prefix ../install
```

其中：

  - `CMAKE_BUILD_TYPE`：`Release` 用于性能，`Debug` 用于调试，`RelWithDebInfo`
    兼顾两者。
  - `--parallel`：并行编译，完整构建耗时较长且占内存。
  - `--install`：安装到前缀目录，之后用 `setupvars.sh` 或 `find_package(OpenVINO)`
    引用。

## 常用 CMake 选项

| 选项                                                           | 作用              |
| ------------------------------------------------------------ | --------------- |
| `ENABLE_INTEL_CPU` / `ENABLE_INTEL_GPU` / `ENABLE_INTEL_NPU` | 开关对应插件          |
| `ENABLE_PYTHON`                                              | 构建 Python 绑定    |
| `ENABLE_TESTS`                                               | 构建测试，时间显著增加     |
| `ENABLE_SANITIZER`                                           | 启用 ASan 等调试辅助   |
| `SELECTIVE_BUILD`                                            | 条件编译裁剪，见 条件编译裁剪 |

选项名称随版本可能变化，以 `cmake -LH ..` 输出为准。

## 流程

``` mermaid
flowchart LR
    A[clone + submodule] --> B[装依赖]
    B --> C[cmake 配置]
    C --> D[build]
    D --> E[install]
    E --> F[验证 benchmark_app]
```

最后一步用 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)
跑一个模型，能列出设备并得出结果，说明构建成功。要调试内核行为时，可参考
[Debug](0527_Tools_OV_Debug.md)。

## 常见问题

  - 链接失败或找不到头文件：多半是子模块没拉全。
  - 内存不足被杀：降低并行度（`--parallel 4`）。
  - Python 绑定找不到库：把 install 目录加入 `PYTHONPATH` 与动态库搜索路径。

## Reference

  - [How to build
    OpenVINO](https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/build.md)
