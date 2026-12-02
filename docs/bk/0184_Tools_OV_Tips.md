-----

| Title     | Tools OV Tips                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2020-12-09T05:35:25Z`                                |
| Updated @ | `2026-12-02T10:48:00Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/184) |

-----

# Tips

OpenVINO 使用中的小技巧，目前记录：输入尺寸的修改（`reshape`）和动态形状。静态与动态形状的完整对比见 [静态 Shape vs
动态 Shape](0581_Tools_OV_InputShape.md)。

## 改变输入尺寸：model.reshape

``` python
import openvino as ov

core = ov.Core()
model = core.read_model("model.xml")
print(model.input(0).partial_shape)                    # 例如 [1,3,224,224]

model.reshape([1, 3, 320, 320])                        # 全部固定成新的静态形状
# model.reshape({"input": [1, 3, 320, 320]})           # 多输入时用 {输入名: 形状}
# model.reshape([1, 3, -1, -1])                        # H、W 设成动态维度
# model.reshape([ov.Dimension(1, 8), 3, 224, 224])     # batch 在 1 到 8 之间的动态维度（带上界）

compiled = core.compile_model(model, "CPU")            # 必须在 compile_model 之前 reshape
```

其中：

  - `reshape` 会推导模型里所有中间层的形状；必须在 `compile_model`
    **之前**调用，编译之后形状就固定了，要改就重新
    `reshape` 再编译。
  - `-1` 或 `ov.Dimension()` 表示完全不受约束的动态维度；`ov.Dimension(下界, 上界)`
    给动态维度加上界，能让运行时少分配内存，也让部分设备能支持，通常比无界更好。
  - 形状不变时尽量用静态形状：能提前分配内存、做更多图优化；有些设备对动态形状支持有限（GPU 部分支持，NPU 只有有限的预览支持，见
    [OpenVINO](0185_Tools_OV.md)）。
  - 转换阶段也可以直接固定形状：`ovc model.onnx --input [1,3,320,320]`，见 [ovc 与
    convert\_model](0940_Tools_OV_OVC.md)。
  - 不是所有模型都能随意改形状：模型里有写死形状的算子（如固定尺寸的 `Reshape`）时，`reshape` 会报错。

C++ 写法对应：

``` cpp
std::shared_ptr<ov::Model> model = core.read_model("model.xml");
model->reshape({1, 3, 320, 320});
ov::CompiledModel compiled = core.compile_model(model, "CPU");
```

## 输入尺寸为什么常常要是 16 的倍数

网络里每做一次 stride 为 2 的下采样，特征图尺寸减半。要使每次减半后仍是整数，输入尺寸应满足：

$$ H\\bmod 2^{n}=0,\\qquad W\\bmod 2^{n}=0 $$

其中：

  - $H,W$：输入的高和宽；$n$：网络中的下采样（含池化）次数
  - 若 $n=4$（如典型 U-Net 有 4 次下采样），则 $2^4=16$，所以输入尺寸必须是 16
    的倍数；否则上采样后的特征图尺寸无法与跳连对齐

所以用 `reshape` 改输入尺寸时，先看网络的总下采样倍数，再决定新的
$H,W$；任意尺寸的图片通常要先缩放或补边（padding）到合法尺寸。

## 批大小

  - 单独改批大小可以用 `model.reshape` 把第 0 维设成需要的值，或者用 `ov.set_batch(model,
    n)`（要求模型有批维度的布局信息）。
  - 想让运行时自动把请求攒成批，用性能提示 `THROUGHPUT`，GPU 上会自动启用自动批处理，见
    [异步推理与多流](0941_Tools_OV_AsyncInfer.md)。
  - 官方已将「运行时的 auto shape 和 auto batch size」标记为弃用，将来会移除，推荐使用动态形状模型。

## 旧 API 的写法（仅供读老代码）

早期的 Inference Engine API 1.0（2024.0 起停止支持）的做法：

``` python
from openvino.inference_engine import IECore    # 已不再提供
ie = IECore()
net = ie.read_network(model=model_xml, weights=model_bin)
net.reshape({'input': [1, 3, new_height, new_width]})
exec_net = ie.load_network(network=net, device_name=device)
```

``` text
ReadNetwork -> reshape(input_1_shape) -> LoadNetwork -> infer(input_1)
           \
            -> reshape(input_2_shape) -> LoadNetwork -> infer(input_2)
```

图中：旧版读入网络后，每换一种输入形状都要重新 `reshape` 并重新加载（编译）一次，所以多种尺寸要保存多个已加载的网络。旧版里还有
`CNNNetwork::setBatchSize` 与 `reshape` 不能连用的限制（`setBatchSize`
会把内部表示转成旧模型表示），这些限制在 API 2.0 里不再存在。

对应关系：`IECore.read_network` → `Core.read_model`；`IENetwork.reshape` →
`Model.reshape`；`load_network` →
`compile_model`。新版支持动态维度，一次编译可以处理多种尺寸，不必为每种尺寸各编译一次，见
[Inference Engine](0180_Tools_OV_IE.md)。

## Reference

  - [Changing Input
    Shapes](https://docs.openvino.ai/2026/openvino-workflow/running-inference/model-input-output/changing-input-shape.html)
  - [Dynamic
    Shapes](https://docs.openvino.ai/2026/openvino-workflow/running-inference/model-input-output/dynamic-shapes.html)
  - [Setting Input
    Shapes（转换阶段）](https://docs.openvino.ai/2026/openvino-workflow/model-preparation/setting-input-shapes.html)
  - [unet 网络接受任意大小的输入](https://www.cnblogs.com/fanhaha/p/7867301.html)
  - [unet openvino reshape inference
    code](https://github.com/IntelAI/unet/blob/master/2D/openvino/inference_openvino.py#L252)
