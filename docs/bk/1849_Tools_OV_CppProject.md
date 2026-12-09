-----

| Title     | Tools OV CppProject                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:53Z`                                 |
| Updated @ | `2026-12-09T09:41:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1849) |

-----

# C 与 C++ 工程搭建

OpenVINO 提供 C++ API（`openvino/openvino.hpp`）和 C
API（`openvino/c/openvino.h`）。工程用 CMake 的 `find_package(OpenVINO)`
引入即可，不需要手写头文件与库路径。

## 最小工程

目录结构：

    demo/
    ├── CMakeLists.txt
    └── main.cpp

`CMakeLists.txt`：

``` cmake
cmake_minimum_required(VERSION 3.13)
project(ov_demo CXX)

set(CMAKE_CXX_STANDARD 17)
find_package(OpenVINO REQUIRED COMPONENTS Runtime)

add_executable(ov_demo main.cpp)
target_link_libraries(ov_demo PRIVATE openvino::runtime)
```

`main.cpp`：

``` cpp
#include <iostream>
#include <openvino/openvino.hpp>

int main() {
    ov::Core core;
    for (const auto& d : core.get_available_devices())
        std::cout << d << std::endl;
    return 0;
}
```

其中：

  - `COMPONENTS Runtime`：只链接运行时；要读取 ONNX 等前端时，运行时内部会按需加载前端插件。
  - `openvino::runtime`：导入目标，自动带上包含路径与依赖库。

## 配置与运行

``` bash
source /opt/intel/openvino/setupvars.sh        # 路径以实际安装位置为准
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/ov_demo
```

`setupvars` 设置动态库搜索路径与 `OpenVINO_DIR`。pip 安装的 Python 包不带 C++ 开发文件，C++
工程需要使用官方归档包、APT 或 从源码编译 的 install 目录。

## C API

``` c
#include <openvino/c/openvino.h>

ov_core_t* core = NULL;
ov_core_create(&core);
/* ... */
ov_core_free(core);
```

C API 需手动释放每个对象，适合需要稳定 ABI 或被其他语言绑定的场景；常规 C++ 项目优先用 C++ API。

## 应用集成要点

  - 异步与多路并发见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md)。
  - 编译耗时大的设备（GPU、NPU）打开 [模型缓存](0943_Tools_OV_ModelCache.md)。
  - 完整的读取、编译、推理代码见 [第一个推理程序](0935_Tools_OV_Quickstart.md)。
  - Windows 上用 Visual Studio 时，把 `bin` 目录加入 `PATH`，否则运行时找不到 DLL。

## Reference

  - [OpenVINO C++
    开发指南](https://docs.openvino.ai/2025/openvino-workflow/running-inference.html)
  - [openvino/samples](https://github.com/openvinotoolkit/openvino/tree/master/samples)
