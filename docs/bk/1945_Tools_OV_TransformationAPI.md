-----

| Title     | Tools OV TransformationAPI                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:58Z`                                 |
| Updated @ | `2026-12-09T10:54:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1945) |

-----

# Transformation API

Transformation API 是 OpenVINO 改写计算图的机制。融合、常量折叠、布局转换、量化相关转换都用它实现。

## 两类变换

| 类型  | 基类            | 说明           |
| --- | ------------- | ------------ |
| 逐节点 | `MatcherPass` | 用模式匹配找到子图并替换 |
| 整图  | `ModelPass`   | 遍历或重构整个模型    |

表说明：大多数优化是 `MatcherPass`；需要全局信息时用 `ModelPass`。

## 管理

变换被注册进 `Manager`，按顺序运行：

``` mermaid
flowchart LR
    A[ov.Model] --> B[Manager]
    B --> C[Pass 1]
    C --> D[Pass 2]
    D --> E[改写后的 Model]
```

图说明：每个 Pass 读取并就地修改模型，Manager 依次执行。

## 模式匹配

用 `pattern` 描述要匹配的子图，如“卷积后接加法”，匹配成功后在回调里创建新节点并替换：

``` cpp
auto conv = pattern::wrap_type<ov::op::v1::Convolution>();
auto add  = pattern::wrap_type<ov::op::v1::Add>({conv, pattern::any_input()});
ov::matcher_pass_callback cb = [](pattern::Matcher& m) {
    // 取匹配到的节点，创建融合节点，ov::replace_node(...)
    return true;
};
```

其中：`wrap_type` 声明节点类型，`any_input` 匹配任意输入；回调返回 `true` 表示已修改图。

## 应用

融合见 [算子融合](0563_Tools_OV_MO_Fusion.md)，BN 折叠见 [BN
折叠](0564_Tools_OV_MO_BNFolding.md)，布局见
[布局重排](0565_Tools_OV_MO_Layout.md)。自行编写见
[自定义图变换](1946_Tools_OV_CustomTransform.md)。

## Reference

  - [Transformation
    API](https://docs.openvino.ai/2025/documentation/openvino-extensibility/transformation-api.html)
