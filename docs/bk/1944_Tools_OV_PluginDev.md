-----

| Title     | Tools OV PluginDev                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:56Z`                                 |
| Updated @ | `2026-12-09T10:54:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1944) |

-----

# 插件开发指南

OpenVINO 的设备通过插件接入。给新硬件写一个插件，需要实现几个核心接口，并遵循运行时的加载约定。

## 插件的组成

``` mermaid
flowchart TD
    A[ov::Core] --> B[ov::IPlugin 实现]
    B --> C[ICompiledModel 实现]
    C --> D[ISyncInferRequest 实现]
    B --> E[属性 设备查询]
```

图说明：`Core` 通过插件创建编译模型，编译模型再创建推理请求，属性机制用于配置与查询。

## 需要实现的类

| 类                              | 职责                                                          |
| ------------------------------ | ----------------------------------------------------------- |
| `ov::IPlugin` / `ov::ICore` 交互 | `compile_model`、`import_model`、`query_model`、`get_property` |
| `ov::ICompiledModel`           | 持有设备端的编译产物，创建推理请求                                           |
| `ov::ISyncInferRequest`        | 执行推理，管理输入输出张量                                               |
| 属性实现                           | 公开支持的配置与只读信息                                                |

表说明：从 `compile_model` 起步，先做出“能运行一个简单模型”的最小版本，再补功能。

## 注册

插件库导出创建函数，并在 `plugins.xml` 里登记设备名与库路径，运行时按设备名按需加载：

``` xml
<ie><plugins>
  <plugin name="MYDEV" location="libopenvino_mydev_plugin.so"/>
</plugins></ie>
```

## 步骤建议

1.  参照 [OpenVINO
    开发文档](https://github.com/openvinotoolkit/openvino/tree/master/docs/dev)
    的插件模板（template plugin）。
2.  先实现 `query_model`，声明支持的算子，见 [算子支持查询](1931_Tools_OV_OpSupport.md)。
3.  用 [Transformation API](1945_Tools_OV_TransformationAPI.md)
    做设备特定的图改写。
4.  补全属性与 [性能分析](0580_Tools_OV_Profiling.md) 支持。

## Reference

  - [Plugin
    Development](https://docs.openvino.ai/2025/documentation/openvino-extensibility/openvino-plugin-library.html)
