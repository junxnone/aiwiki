-----

| Title     | OpenCV Core Interop                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:46:20Z`                                 |
| Updated @ | `2026-12-09T09:24:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1803) |

-----

# 与 PyTorch、Eigen 的零拷贝互操作

真实项目里 OpenCV 很少单独使用：预处理在 OpenCV，推理在 PyTorch，数值部分用
Eigen。每次跨库都拷贝一次图像，在高分辨率、高帧率下就是瓶颈。本文说明「什么情况下可以零拷贝、需要满足什么条件、怎样验证没有拷贝」，覆盖
Eigen（C++）、PyTorch（C++ 的 libtorch 与 Python 的 DLPack / NumPy）。基于 4.15-dev
源码（`core/eigen.hpp`、`modules/core/misc/python/pyopencv_core.hpp`），路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## 零拷贝的前提：只共享指针

`Mat` 可以用外部数据构造：`Mat(rows, cols, type, void* data, size_t
step)`，此时它只是一个「视图」（`USER_ALLOCATED`），不拥有内存，见 [Mat
内存模型：头与数据分离、step、分配器与
TLS](1799_OpenCV_Core_Mat.md)。所有零拷贝互操作都建立在这个能力上，需要满足四个条件：

| 条件     | 说明                                                                         |
| ------ | -------------------------------------------------------------------------- |
| 元素类型对应 | `float` 对应 `CV_32F`，`uint8_t` 对应 `CV_8U`，等等；通道数要和布局一致                      |
| 布局一致   | OpenCV 是 **HWC 行主序、交织通道**（`BGRBGR...`）；PyTorch 默认 **NCHW**；Eigen 默认**列主序** |
| 步长已知   | 对非紧凑数据要传 `step`（字节数），不然按紧凑处理                                               |
| 生命周期   | 视图不拥有内存，原数据先释放就是悬空指针                                                       |

## 与 Eigen 的互操作

`opencv2/core/eigen.hpp` 提供 `eigen2cv` 与 `cv2eigen`：

| 函数                                             | 是否拷贝                                  | 说明                                             |
| ---------------------------------------------- | ------------------------------------- | ---------------------------------------------- |
| `eigen2cv(Eigen::Matrix, OutputArray)`         | 行主序：`copyTo` 拷贝；列主序：`transpose` 拷贝并转置 | 源码里先用外部数据构造一个 `Mat` 视图（带 `outerStride`），再拷贝到目标 |
| `cv2eigen(Mat, Eigen::Matrix)`                 | 拷贝                                    | 目标尺寸不匹配时先 resize                               |
| `eigen2cv(Eigen::Tensor<_, 3>, OutputArray)` 等 | 拷贝                                    | 三维张量版本，需要定义 `OPENCV_EIGEN_TENSOR_SUPPORT`      |

所以这两个函数**都会拷贝**。要真正零拷贝，用 `Eigen::Map` 与 `Mat` 的外部数据构造互相包装：

``` cpp
// Mat -> Eigen（共享内存）：Mat 必须是 CV_32F 且最好是连续的
cv::Mat m(480, 640, CV_32FC1);
Eigen::Map<Eigen::Matrix<float, Eigen::Dynamic, Eigen::Dynamic, Eigen::RowMajor>,
           Eigen::Unaligned, Eigen::OuterStride<>>
    em(m.ptr<float>(), m.rows, m.cols, Eigen::OuterStride<>(m.step1()));

// Eigen -> Mat（共享内存）：Eigen 是行主序时才直接对应
Eigen::Matrix<float, Eigen::Dynamic, Eigen::Dynamic, Eigen::RowMajor> A(480, 640);
cv::Mat view(A.rows(), A.cols(), CV_32FC1, A.data(), A.outerStride() * sizeof(float));
```

要点：

  - Eigen 默认**列主序**，直接包装成 `Mat` 得到的是转置后的矩阵；要么声明 Eigen 矩阵为
    `RowMajor`，要么接受转置；
  - `Map` 的 stride 参数以**元素个数**为单位，`Mat::step` 以**字节**为单位，要用 `step1()` 或
    `step / sizeof(T)` 转换；
  - 小的固定尺寸矩阵（`Matx`、`Eigen::Matrix<float,3,3>`）拷贝代价可忽略，不必追求零拷贝。

## 与 PyTorch（C++ libtorch）的互操作

libtorch 与 OpenCV 共享指针的做法：

``` cpp
// Mat (HWC, CV_32FC3, 连续) -> Tensor（共享内存）
cv::Mat img = ...;                    // 连续，CV_32FC3
at::Tensor t = torch::from_blob(img.data, {img.rows, img.cols, 3}, torch::kFloat32);
// 需要 NCHW 时 permute 是视图操作，不拷贝，但结果不再是 contiguous
at::Tensor nchw = t.permute({2, 0, 1}).unsqueeze(0);

// Tensor (HWC, float, contiguous) -> Mat（共享内存）
at::Tensor out = ...;                 // 形状 [H, W, 3]，contiguous
cv::Mat view(out.size(0), out.size(1), CV_32FC3, out.data_ptr<float>());
```

注意：

1.  **`from_blob` 不拥有内存**，`img` 必须比 `t` 活得久；需要所有权时用带 deleter 的版本，或在 `t`
    上 `clone()`；
2.  **`permute` 之后张量不连续**，许多算子（含送进模型前的
    `.contiguous()`）会触发拷贝；要避免，就让预处理直接产出所需的内存布局，或者把
    HWC→CHW 的转换放进 `cv::dnn::blobFromImage`、`cv::split`
    加写入目标缓冲的方式里（`split` 的目标可以是 CHW 缓冲里的三个平面视图）；
3.  **类型与归一化**：`uint8` 转 `float` 并缩放不是零拷贝（`convertTo`），可以把这一步放在 GPU 上；
4.  **通道顺序**：OpenCV 默认 BGR，PyTorch 模型多数按 RGB 训练，`cvtColor(BGR2RGB)`
    是一次拷贝，也可以在 `permute` 时用索引翻转通道（`flip` 也会拷贝），按需权衡，见 [Mat 与
    ndarray 以及 BGR 与 RGB](1665_OpenCV_Python_NumPy.md)；
5.  **GPU**：`cv::cuda::GpuMat` 也支持外部设备指针构造（`GpuMat(rows, cols, type,
    void* data, size_t step)`），与 CUDA 张量共享显存时，保证设备与流同步，见 [cv::cuda 与
    PyTorch 互操作](1826_OpenCV_CUDA_Kernel.md)。

## Python 里的零拷贝

  - **NumPy**：Python 绑定把 `Mat` 与 `ndarray` 通过 buffer 共享内存（`cv2.imread`
    返回的就是一个包着 `Mat` 数据的数组），反向传入 `ndarray`
    时只在满足连续性、类型对应的前提下零拷贝，否则会先拷贝，见
    [参数 类型转换 pyopencv\_to pyopencv\_from 与 numpy
    共享内存](1833_OpenCV_Binding_Python.md)。`torch.from_numpy(arr)`
    也共享内存，所以 `cv2` → `numpy` → `torch` 在 CPU 上可以全程零拷贝；
  - **DLPack**：4.x 的 Python 绑定里有 DLPack
    的实现（`modules/core/misc/python/pyopencv_core.hpp`，引用了
    `dlpack/dlpack.h`）：提供 `__dlpack__` 导出与 `cv2.from_dlpack` 导入，能在
    `GpuMat`（CUDA）与支持 DLPack 的框架（PyTorch 的
    `torch.from_dlpack`）之间交换设备内存，无需经过主机；`GpuMat`
    带偏移（memory offset）的情况源码里明确标为未实现。DLPack
    是否可用取决于构建（`cmake/OpenCVDetectDLPack.cmake`）与具体版本，使用前先
    `hasattr(cv2, 'from_dlpack')` 检查；
  - 验证是否零拷贝：比较 `a.__array_interface__['data'][0]` 或 `tensor.data_ptr()`
    与对方的数据指针；对 `Mat`，C++ 里看 `mat.data` 指针是否一致。

## 常见陷阱

| 问题               | 原因                                                                                                             |
| ---------------- | -------------------------------------------------------------------------------------------------------------- |
| 修改一边另一边也变了       | 零拷贝的正常现象，需要独立副本时显式 `clone()`                                                                                   |
| 偶发崩溃或乱码          | 原数据先被释放，视图悬空                                                                                                   |
| 结果被转置或通道错乱       | 行主序与列主序、HWC 与 CHW 没对上                                                                                          |
| 看起来零拷贝，但性能没提升    | 中间的 `contiguous()`、`convertTo`、`cvtColor` 悄悄拷贝了；用 profiler 看 `memcpy`，见 [性能分析工具](1804_OpenCV_Profile_Tools.md) |
| 带 ROI 的图像送入框架后越界 | 外部框架假设紧凑内存，却收到了带行间距的数据，需要先 `clone()` 或传 `step`                                                                 |

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core/eigen.hpp`、`modules/core/misc/python/pyopencv_core.hpp`、`pyopencv_cuda.hpp`、`cmake/OpenCVDetectDLPack.cmake`
  - PyTorch 文档：`torch::from_blob`、DLPack 互操作；Eigen 文档：`Eigen::Map`
