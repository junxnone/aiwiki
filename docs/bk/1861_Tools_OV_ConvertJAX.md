-----

| Title     | Tools OV ConvertJAX                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:35Z`                                 |
| Updated @ | `2026-12-09T10:43:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1861) |

-----

# JAX 与 Flax 转换

JAX 模型没有专属的 OpenVINO 前端，常用路径是通过 TensorFlow 或 ONNX 中转。

## 路径

``` mermaid
flowchart LR
    A[JAX Flax 模型] -->|jax2tf| B[TF SavedModel]
    B -->|convert_model| E[OpenVINO]
    A -->|导出 ONNX 工具| C[ONNX]
    C -->|convert_model| E
```

图说明：两条路径分别借助 `jax2tf` 与 ONNX 导出工具，把 JAX 函数变成已被支持的格式。

## 经 TensorFlow

``` python
from jax.experimental import jax2tf
import tensorflow as tf, openvino as ov

tf_fn = tf.function(jax2tf.convert(apply_fn, enable_xla=False),
                    input_signature=[tf.TensorSpec([1, 224, 224, 3], tf.float32)])
ov_model = ov.convert_model(tf_fn.get_concrete_function())
```

其中：

  - `enable_xla=False` 避免产生 XlaCallModule 等 OpenVINO 无法转换的算子。
  - 必须固定 `input_signature` 才能得到具体函数。

## 注意

  - 参数要先绑定到函数里（`functools.partial` 或闭包），再转换。
  - 转换后务必做 [数值校验](1854_Tools_OV_ConvertValidate.md)。
  - 后续步骤同 [TensorFlow 转换](1858_Tools_OV_ConvertTF.md)。

## Reference

  - [jax2tf
    文档](https://github.com/google/jax/tree/main/jax/experimental/jax2tf)
