-----

| Title     | Tools OV ExtLibPack                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:56:19Z`                                 |
| Updated @ | `2026-12-09T10:56:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1954) |

-----

# 扩展库打包

自定义算子、前端扩展通常编译为一个动态库，通过 `add_extension` 加载，这样不需要修改 OpenVINO 本身。

## 结构

``` mermaid
flowchart TD
    A[扩展库 libmy_ext.so] --> B[自定义算子]
    A --> C[前端转换规则]
    D[应用] -->|core.add_extension| A
```

图说明：一个库内可同时放算子定义和转换规则，应用只需加载库一次。

## 构建

``` cmake
find_package(OpenVINO REQUIRED COMPONENTS Runtime)
add_library(my_ext SHARED my_op.cpp ov_extension.cpp)
target_link_libraries(my_ext PRIVATE openvino::runtime)
```

库中通过导出宏声明扩展：

``` cpp
#include <openvino/core/extension.hpp>
OPENVINO_CREATE_EXTENSIONS(std::vector<ov::Extension::Ptr>({
    std::make_shared<ov::OpExtension<MyOp>>(),
}));
```

其中：`OPENVINO_CREATE_EXTENSIONS` 导出创建函数，运行时加载库时调用它取得扩展列表。

## 使用

``` python
core = ov.Core()
core.add_extension("libmy_ext.so")
model = core.read_model("model_with_my_op.xml")
```

## 分发要点

  - 库需与运行的 OpenVINO 版本（头文件、ABI）一致，升级后要重新编译。
  - Windows 为 `.dll`，Linux 为 `.so`，macOS 为 `.dylib`。
  - 带前端转换规则时，转换工具和运行时都要加载同一个库。
  - 总体最小化分发见 [本地分发与最小体积](1895_Tools_OV_MinFootprint.md)，算子基础见
    [自定义算子](0948_Tools_OV_CustomOp.md)。

## Reference

  - [OpenVINO
    Extensibility](https://docs.openvino.ai/2025/documentation/openvino-extensibility.html)
