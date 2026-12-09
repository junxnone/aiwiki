-----

| Title     | Tools OV IRFormat                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:48Z`                                 |
| Updated @ | `2026-12-09T10:43:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1868) |

-----

# IR 格式详解

IR（Intermediate Representation）是 OpenVINO 的模型磁盘格式，由两个文件构成：`.xml`
描述拓扑，`.bin` 存放权重。

## 文件结构

| 文件          | 内容                   |
| ----------- | -------------------- |
| `model.xml` | 层（算子）、端口、边（连接）、元信息   |
| `model.bin` | 二进制权重，按偏移与大小被 xml 引用 |

表中是两个文件的职责，二者必须配对使用。

## xml 的主要段

``` xml
<net name="model" version="11">
  <layers>
    <layer id="0" name="x" type="Parameter" version="opset1"> ... </layer>
    <layer id="1" name="w" type="Const" version="opset1">
      <data element_type="f16" shape="64,3,3,3" offset="0" size="3456"/>
    </layer>
  </layers>
  <edges> <edge from-layer="0" from-port="0" to-layer="2" to-port="0"/> </edges>
  <rt_info> ... </rt_info>
</net>
```

其中：

  - `layers`：每个节点的类型、所属 opset、属性。
  - `Const` 层的 `offset` 与 `size` 指向 `.bin` 中的位置。
  - `edges`：端口之间的连接。
  - `rt_info`：运行时信息，比如转换时的参数。

## 要点

  - 默认把权重压成 FP16 保存，可在保存时关闭。
  - 读取：`core.read_model("model.xml")`，也可以只给 `.xml`，`.bin` 按同名查找。
  - 算子集见 [Opset 算子集](1869_Tools_OV_Opset.md)，保存相关选项见
    [权重共享与序列化](1870_Tools_OV_Serialization.md)。

## Reference

  - [OpenVINO IR
    格式](https://docs.openvino.ai/2025/documentation/openvino-ir-format.html)
