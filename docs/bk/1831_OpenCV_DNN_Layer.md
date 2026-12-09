-----

| Title     | OpenCV DNN Layer                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:49:50Z`                                 |
| Updated @ | `2026-12-09T09:27:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1831) |

-----

# DNN 层开发：ONNX 算子、新增层、融合、卷积优化与动态形状

要给 OpenCV 的 DNN 加一个新模型能力，通常就是这五件事：让 ONNX importer 认识一个新算子、写一个新的
`Layer`、让它参与融合与内存复用、把热点层（卷积）做到够快、处理动态形状。本文基于 4.15-dev 与 5.2-dev
源码（`modules/dnn/src/onnx/onnx_importer.cpp`、`layers/`、`layers/cpu_kernels/`、`net_impl_fuse.cpp`、`net_impl.cpp`、`init.cpp`），按实际开发的顺序讲。引擎整体结构见
[DNN 引擎架构：Net Layer Blob、新旧引擎与
importer](1830_OpenCV_DNN_Architecture.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## ONNX 解析器的实现与新增算子支持

**分派机制**（`onnx_importer.cpp`，4.x 经典 importer；5.x 的 `onnx_importer2.cpp`
思路类似）：

  - 类型 `DispatchMap = std::map<std::string,
    ONNXImporterNodeParser>`：算子类型字符串（如
    `"Conv"`、`"Gemm"`）到成员函数指针；`DomainDispatchMap` 再按
    **domain**（`ai.onnx`、`com.microsoft` 等）分组；
  - 读到模型的 opset 版本后（`parseOperatorSet`）调用
    `buildDispatchMap_ONNX_AI(opset)`、`buildDispatchMap_COM_MICROSOFT(opset)`
    填表，形如：`dispatch["Slice"] = &ONNXImporter::parseSlice;
    dispatch["ReduceMax"] = dispatch["ReduceMin"] = ... =
    &ONNXImporter::parseReduce;`（多个算子共用一个解析函数）；
  - `handleNode(node_proto)` 对每个节点：取名字与类型 → 找所属 domain 的分派表 →
    `getLayerParams` 把 ONNX 属性（`attribute`）转成 `LayerParams` → 设
    `layerParams.name`、`type`、`has_dynamic_shapes`、数据类型 → 在表里找
    `layer_type`：找到就调用对应 `parseXxx(layerParams, node_proto)`，**找不到就调用
    `parseCustomLayer`**（把 ONNX 算子名当层类型，去 `LayerFactory` 里找同名层）；
  - 解析函数的典型工作：处理输入（常量输入转成层的 `blobs`）、把 ONNX 属性映射到 OpenCV 层参数（如
    `pads`、`strides`、`dilations`、`group`）、处理 opset 之间的差异、最后调用
    `addLayer` 并连接输入输出。例如 `parseConv`（约 2022
    行）、`parseGemm`、`parseReshape`、`parseSoftMax`；
  - 出错时：`DNN_DIAGNOSTICS_RUN` 模式下，捕获异常后会打印节点与参数并尝试创建对应层以给出诊断，使用
    `readNetFromONNX` 前设置诊断模式可以**一次列出所有不支持的算子**，而不是遇到第一个就停。

**新增一个 ONNX 算子的步骤**：

1.  **确认算子语义**：读 ONNX 规范里该算子的各 opset 版本的属性与输入输出，写出最小测试模型（用 PyTorch 或
    `onnx.helper` 构造单算子模型并导出）；
2.  **看能否映射到现有层**：很多算子可以用已有层表示（如 `LeakyRelu` 到激活层、一组 `Reduce*` 到
    `ReduceLayer`），那只需要写 `parseXxx` 并 `dispatch["Op"] =
    &ONNXImporter::parseXxx`；
3.  **映射不到就新增层**（见下一节）；
4.  **写 `parseXxx`**：函数签名 `void ONNXImporter::parseXxx(LayerParams&
    layerParams, const opencv_onnx::NodeProto& node_proto)`；用
    `layerParams.set("key", value)` 传参数，`layerParams.type = "MyLayer"`
    指定层类型，对常量输入用 `getBlob(node_proto, i)` 取出放入
    `layerParams.blobs`，最后 `addLayer(layerParams, node_proto)`；
5.  **注册**：在 `buildDispatchMap_ONNX_AI` 里加一行；多个相近算子可以共用函数并在里面用
    `layerParams.type` 区分；
6.  **处理图简化**：如果这个算子常以多个小算子的**分解形式**出现（如 GELU、LayerNorm 被导出成一串基本算子），在
    `onnx_graph_simplifier.cpp` 里写**模式匹配**，把整串合并成单个算子，这比逐个映射小算子高效得多，见
    [DNN 引擎架构：Net Layer Blob、新旧引擎与
    importer](1830_OpenCV_DNN_Architecture.md) 的「图简化」；
7.  **测试**：在 `modules/dnn/test/test_onnx_importer.cpp`
    里加用例（`opencv_extra/testdata/dnn/onnx` 放模型、输入、期望输出），断言结果与
    ONNX Runtime 或 PyTorch 导出的参考输出一致，用 `normAssert` 控制容差，见
    [精度测试写法](1782_OpenCV_Test_Accuracy.md)；DNN 测试还要覆盖多后端，见
    [多后端测试](1784_OpenCV_Test_MultiBackend.md)；
8.  新引擎（5.x）的 importer2 还要考虑子图与动态形状，参见下文与 M1 的差异表。

## 新增一个 DNN 层的完整流程

以一个新的逐元素或通用层为例：

1.  **声明类**：在 `include/opencv2/dnn/all_layers.hpp` 里声明公共接口类（继承
    `cv::dnn::Layer`，用 `CV_EXPORTS` 与静态 `create(const
    LayerParams&)`），如果只在内部使用，可以直接在 `src/layers/xxx_layer.cpp`
    里定义，不暴露；

2.  **实现类**（`src/layers/xxx_layer.cpp`）继承接口，构造函数用 `LayerParams`
    读参数（`params.get<int>("axis", 1)`，`params.blobs`
    是权重），**实现这些虚函数**：
    
    | 函数                                                             | 要点                                                                                                                                           |
    | -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
    | `getMemoryShapes(inputs, requiredOutputs, outputs, internals)` | **必须**：由输入形状算出输出形状（与内部缓冲形状）；它被形状推导和内存规划共用，必须是纯函数                                                                                             |
    | `finalize(inputs, outputs)`                                    | 形状确定后调用一次：预处理权重、选算法、缓存形状相关量                                                                                                                  |
    | `forward(inputs, outputs, internals)`                          | 核心计算。**4.x 里推荐写 `Mat` 指针向量的版本，并在入口用 `CV_OCL_RUN` 加 `forward_ocl`、再 `CV_TRACE_FUNCTION()`**，见 [算子如何走到 OpenCL](1774_OpenCV_OpenCL_Dispatch.md) |
    | `supportBackend(backendId)`                                    | 返回支持的后端：`backendId == DNN_BACKEND_OPENCV` 恒支持；其他后端（CUDA、OpenVINO 等）只在实现了对应 `initXxx` 时返回 true                                                |
    | `dynamicOutputShapes()`（5.x）                                   | 输出形状取决于输入数据的值时返回 true                                                                                                                        |
    | `getFLOPS(inputs, outputs)`                                    | 返回乘加数的估计，用于统计与基准                                                                                                                             |
    

3.  **注册**：在 `src/init.cpp` 里加 `CV_DNN_REGISTER_LAYER_CLASS(MyLayer,
    MyLayerImpl)`，字符串名（`"MyLayer"`）就是 importer 里 `layerParams.type`
    要写的值；

4.  **性能要求**：`forward` 里按 `nstripes` 用 `parallel_for_` 并行（见
    [为串行算子加并行](1768_OpenCV_ParallelFor_Practice.md)），关键循环用
    SIMD（Universal Intrinsics，见 [从标量到 SIMD
    的算子改写](1764_OpenCV_SIMD_Practice.md)），必要时把热点放到
    `layers/cpu_kernels/` 下并用多 ISA 分派；

5.  **各后端**：可选
    `initCUDA`（`dnn/src/cuda4dnn/primitives/`）、`initNgraph`（OpenVINO）、`initVkCom`
    等；不实现则该后端下回退 CPU，见 [DNN 后端 OpenCV CPU OpenCL CUDA
    的接入](1832_OpenCV_DNN_Backend.md)；

6.  **ONNX 或其他 importer 对接**：见上一节；

7.  **测试**：`modules/dnn/test/test_layers.cpp` 里的 `Layer_Test_*`
    一类用例，用**纯 C++ 构造单层网络**（`net.addLayerToPrev`）验证；再加
    importer 的端到端用例；

8.  **文档**：在 `all_layers.hpp` 的注释里写清参数含义。

**设计注意**：层对象可能被多个线程同时用于不同的 `Net`，所以层内不要有非线程安全的全局状态；`forward` 不应改变输入
`Mat`（除非已声明可原地）；返回的输出必须是 `getMemoryShapes` 声明的形状。

## 层融合 内存复用 与 图优化

### 经典引擎的融合（`net_impl_fuse.cpp` 的 `fuseLayers`）

融合是**把后一层折叠进前一层**，省掉后一层的独立执行与中间内存读写。扫描逻辑（源码注释）：

1.  **对每个层**，向后看它的唯一消费者；若当前层是卷积，且下一层是 **BatchNorm、Scale、激活**，调用
    `currLayer->tryFuse(nextLayer)`（吸收 BN 与 Scale 的系数到卷积权重与偏置里，`tryFuse`
    里修改 `weights_` 与 `biasvec`）或
    `setActivation(activLayer)`（把激活函数嵌入卷积的输出阶段）；成功后下一层
    `skip = true`，不再单独执行；
2.  **后端限制**：OpenCL 目标只支持与 ReLU、ChannelsPReLU、Power、Tanh 的融合；Vulkan 只支持与
    ReLU、ReLU6 的融合；OpenCV CPU 后端融合最完整（源码里有关于不同目标的 `if`）；非 OpenCV 后端或
    `preferableTarget` 不匹配时可能完全不做融合（`if(!fusion || (preferableBackend !=
    DNN_BACKEND_OPENCV && ...))`）；
3.  **Conv + Add + 激活**：卷积后接 `Add`（残差连接）再接激活时，卷积层持有 `fusedAdd`
    标志，**直接把残差输入作为输出缓冲的初值累加**（`runFastConv(...,
    fusedAdd)`），再应用激活；一个层一旦带了 `fusedAdd` 就不能再与其他层融合；
4.  **`net.enableFusion(false)`**：可以关闭融合，用于调试数值差异（源码里写明关闭融合时某些层处理有问题，所以不是完全可靠的调试手段）。

### 内存复用

`allocateLayers` 在 `net_impl.cpp`
里按拓扑序遍历：为每层分配输出与内部缓冲（`blobManager.allocateBlobsForLayer`），一层处理完后
`releaseReferences`
释放它的输入引用，**引用计数降到零的缓冲可被后续层重用**。同样大小的缓冲在不同层之间交替使用，总内存约等于「最大同时存活的张量之和」而不是所有张量之和。部分逐元素层（如
ReLU）的输出可以与输入共享同一块缓冲（原地），具体由内存管理器的复用规则决定。环境变量
`OPENCV_DNN_DISABLE_MEMORY_OPTIMIZATIONS` 关闭复用，用于排查「疑似内存复用导致的数据踩踏」。

### 新引擎的图优化（5.x）

5.x
把图优化变成一组独立的遍（`graph_*.cpp`）：`graph_const_fold.cpp`（常量折叠）、`graph_simplifier.cpp`、`graph_fusion_basic.cpp`、`graph_fusion_chain.cpp`、`graph_fusion_attention.cpp`（多头注意力）、`graph_fusion_rmsnorm.cpp`、`graph_fusion_qdq.cpp`（量化反量化对）、`graph_fusion_matmul_to_gemm.cpp`、`graph_fusion_transpose_matmul.cpp`、`graph_fusion_reshape_transpose.cpp`、`graph_fusion_shared_gemm.cpp`、`graph_fusion_input_scalar.cpp`，基于
`adjacency_graph.cpp` 做**模式匹配与替换**，再用 `graph_buffer_allocator.cpp`
规划缓冲、`graph_block_layout.cpp`
决定内存块布局。这与编译器的图优化同构；新增一个融合就是**写一个模式、一个替换**并加测试，对
Transformer 类模型收益最大，见 [DNN 引擎架构：Net Layer Blob、新旧引擎与
importer](1830_OpenCV_DNN_Architecture.md)。

## 卷积层的实现 与 优化 Winograd im2col

卷积是 CNN 的计算主体，OpenCV CPU 路径的实现在 `layers/convolution_layer.cpp` 与
`layers/cpu_kernels/convolution.cpp`、`conv_winograd_f63.cpp`、`conv_depthwise.cpp`、`fast_gemm.cpp`：

**路径选择**（`initFastConv`，`convolution.cpp`）：

| `conv_type`                  | 条件                                                                                                                           | 算法                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `CONV_TYPE_DEPTHWISE`        | 3×3 深度可分离卷积                                                                                                                  | 专用的 depthwise kernel（`conv_depthwise.cpp`），不做 GEMM |
| `CONV_TYPE_DEPTHWISE_REMAIN` | 其他深度可分离卷积                                                                                                                    | 用通用路径实现（此时 `CONV_MR` 为 1）                          |
| `CONV_TYPE_WINOGRAD3X3`      | 3×3、步长 1、非 depthwise、2D，且有 SIMD（SIMD128、AVX、AVX2、NEON 或 RVV），输入至少 12×12（`canUseWinograd` 里 `size[2] >= 12 && size[3] >= 12`） | **Winograd F(6×6, 3×3)**                           |
| `CONV_TYPE_GENERIC`          | 其余                                                                                                                           | **im2row 加分块 GEMM**                                |

**通用路径：im2row 加 GEMM**（`runFastConv`）：

1.  **权重预打包**：`initFastConv` 把权重重排成适合微内核的布局（源码里的 `packed_wptr`），每
    `CONV_MR`（FP32 为 4）个输出通道为一组交织存放，并补零到 `MR` 的倍数；
2.  **im2row**：把输入的每个卷积窗口展开成一行（「zigzag 形式」），得到一个 `[输出像素 × (C·Kh·Kw)]`
    的矩阵；`1×1` 卷积的特例是只需要重排整个输入（源码注释：im2row 通常带来 `Hk·Wk` 倍的展开，3×3 是
    9 倍，所以对 1×1 不额外占内存）；
3.  **分块 GEMM**：以 `CONV_NR`（FP32 在不同 ISA 为 8、12、24、28）个输出像素为一块，调用 SIMD
    微内核（`conv_block.simd.hpp`、`fast_gemm_kernels.simd.hpp`）计算 `MR ×
    NR` 的输出小块，源码里有「Friendly to L1 cache」的块大小选择，使打包的权重块与输入块都能驻留在 L1；
4.  **并行**：按 `ntasks`（条带数）与 batch、group 划分，`parallel_for_`；
5.  **融合的后处理**：偏置、`fusedAdd`、激活（ReLU、ReLU6、LeakyReLU、PReLU
    等）在**写回输出前的寄存器里**完成，不额外遍历。

**Winograd**：F(6×6, 3×3) 用输入 8×8 的块与 3×3 的核，输出 6×6 的块。它用变换减少乘法次数：直接计算每个
6×6 输出需要 $6 \\times 6 \\times 9 = 324$ 次乘法，Winograd 在变换域只需 $8 \\times 8
= 64$ 次，约 **5 倍**的乘法减少：

$$ Y = A^T \\left\[ (G g G^T) \\odot (B^T d B) \\right\] A $$

其中：$g$ 为 $3\\times3$ 卷积核，$d$ 为 $8\\times8$ 输入块，$G$、$B$、$A$ 为 F(6,3)
的变换矩阵，$\\odot$ 为逐元素乘，$Y$ 为 $6\\times6$ 输出块。代码里 `CONV_WINO_STEP
= 6`、`CONV_WINO_KSIZE = 3`、`CONV_WINO_SIZE
= 8`。代价：变换本身有加法与访存开销、数值精度略差（尤其是大输出块与
FP16）、需要预先变换权重（`weightsWinoBuf`）、变换域的 GEMM
需要更多内存。小尺寸输入与通道数少时不划算，所以有尺寸门槛，且用环境或接口开关
`net.enableWinograd(bool)`（`net_impl.cpp`）控制，调试数值差异时先关 Winograd。

**其他后端的卷积**：OpenCL 用 `ocl4dnn`（`OCL4DNNConvSpatial`，自动调优多种 kernel
配置并缓存结果），CUDA 用 cuDNN（`cuda4dnn`），OpenVINO 用 oneDNN，见 [DNN
后端 OpenCV CPU OpenCL CUDA 的接入](1832_OpenCV_DNN_Backend.md)、[OpenVINO CPU
算子实现](0534_Tools_OV_OPs_CPUImpl.md)。

**优化方向**：FP16 路径（ARM `__fp16`，`CONV_ARM_FP16`）、INT8 卷积（`int8layers/`）、更多
ISA 的微内核（RVV、LASX）、通道最后的布局（NHWC）。每次改动都要对比基线的精度与速度，见
[性能分析方法](1805_OpenCV_Profile_Method.md)。

## 动态形状的支持

**经典引擎（4.x）**：形状**基本是静态**的：`setInput`
时的尺寸决定整个网络的形状，尺寸变化触发重新推导（`updateLayersShapes`）与内存重分配。支持动态的零散机制：

  - ONNX importer 检测到模型输入含**动态维度**（除了 batch 之外的维度是 `dim_param`，源码里
    `hasDynamicShapes`，只有 N 动态时不设置），就给相关层的参数加 `has_dynamic_shapes =
    true`（`pooling_layer.cpp`、`reshape_layer.cpp`、`slice_layer.cpp`
    等在构造时读取该参数），这些层在 `forward` 时**按运行时的实际输入重新计算输出形状**；
  - 层的 `updateMemoryShapes(inputs)` 虚函数：形状变化时让层更新自己的形状相关状态；
  - 用户侧：用 `net.setInputShape(name, shape)`
    或直接给不同尺寸的输入，**每次尺寸变化都会重新做形状推导与内存分配**，所以频繁变化的尺寸会慢，应当尽量固定（如把输入统一缩放到几个固定尺寸，或用固定尺寸做
    letterbox）。

**新引擎（5.x）**：动态形状是**一等公民**：

  - 层可声明 `dynamicOutputShapes()`（输出形状取决于**数据值**，如 `NonZero`、`TopK`
    的某些用法）；
  - `tryInferShapes`、`tryInferGraphShapes` 尝试做形状推导，推导不出的维度保持为动态；
  - 图里的 `Arg` 带有形状信息，缓冲分配器（`graph_buffer_allocator.cpp`）和
    `pinInteriorArgs` 等按运行时形状工作；
  - 子图（`If`、`Loop`、`Scan`，对应
    `layers/if_layer.cpp`、`loop_layer.cpp`、`scan_layer.cpp`）使控制流模型可以执行；
  - 头文件注释还提到：把输入固定（pin）后，依赖该输入的子图可被**常量折叠**，在 CUDA
    后端上若模型因此不再含动态形状就能使用静态图的优化。

**对使用者的建议**：能固定输入尺寸就固定；必须动态时，在 5.x 的新引擎上跑；对 Transformer 的变长序列，KV cache
与注意力融合在新引擎里有专门支持（`kv_cache_manager.cpp`）；动态形状会带来额外的形状推导与内存分配成本，用
[性能分析工具](1804_OpenCV_Profile_Tools.md) 确认它不是瓶颈。

## Reference

  - OpenCV
    源码：`modules/dnn/src/onnx/onnx_importer.cpp`、`onnx_graph_simplifier.cpp`、`init.cpp`、`layers/convolution_layer.cpp`、`layers/cpu_kernels/convolution.cpp`、`convolution.hpp`、`conv_winograd_f63.cpp`、`net_impl.cpp`、`net_impl_fuse.cpp`、`net_impl2.cpp`、`include/opencv2/dnn/all_layers.hpp`
  - Lavin & Gray, *Fast Algorithms for Convolutional Neural Networks*,
    CVPR 2016（Winograd）
