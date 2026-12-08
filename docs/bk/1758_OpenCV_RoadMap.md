-----

| Title     | OpenCV RoadMap                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T02:06:29Z`                                 |
| Updated @ | `2026-12-08T02:06:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1758) |

-----

# [OpenCV RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/aiwiki/1758_OpenCV_RoadMap.md&base=https://junxnone.github.io/aiwiki/%23)

> 面向 OpenCV
> 深度开发的学习路线：读懂源码结构、改构建、写和优化算子、改进框架（并行、HAL、OpenCL、CUDA、G-API、DNN
> 引擎）、做性能与精度测试，并向社区贡献代码。只会调用 API 的基础见 [CV
> RoadMap](/0857_CV_RoadMap)。路线按「前置 → 全景与构建 → 核心 → 优化技术 →
> 各模块内部 → 加速后端 → DNN → 工程化 → 贡献」递进，第 1 到 3 章是进入源码前必须打好的底子。

## 1 前置知识

  - C++ 与代码风格
      - [ ] 现代 C++ 11 14 17 在 OpenCV 中的使用边界（待补充）
      - [ ] 模板 内联 与 CV\_INLINE 宏的设计动机（待补充）
      - [ ] RAII 智能指针 Ptr 与 引用计数（待补充）
      - [ ] 异常 断言与错误处理惯例（待补充）
  - 体系结构
      - [x] [SIMD
        原理](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)
      - [x] [GPU 与 CPU
        的区别](https://junxnone.github.io/xwiki/#/0389_Hardware_GPU_VsCPU)
      - [x] [Roofline
        模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
      - [ ] cache 层次 对齐 与 伪共享（待补充）
      - [ ] 内存模型 与 多线程可见性（待补充）
  - 数值与精度
      - [ ] 浮点误差 定点运算 与 饱和运算 saturate\_cast（待补充）
      - [ ] 位精确 bit-exact 的含义与代价（待补充）
  - 工程工具
      - [ ] CMake 基础（待补充）
      - [ ] Git 工作流与 patch 管理（待补充）
      - [ ] gdb lldb 与 sanitizer 使用入门（待补充）

## 2 全景与源码结构

  - 总览
      - [x] [OpenCV 总览](/0105_OpenCV)
      - [x] [OpenCV 数据结构](/0364_OpenCV_data)
      - [ ] 3.x 4.x 5.x 版本演进与不兼容变化（待补充）
      - [ ] opencv opencv\_contrib opencv\_extra 仓库分工（待补充）
  - 模块架构
      - [ ] 模块依赖图与 core 的地位（待补充）
      - [ ] 源码目录结构与阅读顺序（待补充）
      - [ ] 公共 API 与内部 API 的边界 CV\_EXPORTS（待补充）
      - [ ] ABI 兼容 命名空间 与 弃用策略（待补充）
  - 配置与诊断
      - [ ] 环境变量与运行时配置 OPENCV\_ 系列（待补充）
      - [ ] 日志系统 与 cv::utils::logging（待补充）
      - [ ] getBuildInformation 与 构建信息排查（待补充）

## 3 构建系统与发行

  - CMake
      - [ ] OpenCV 的 CMake 构建流程与关键选项（待补充）
      - [ ] 模块选择 BUILD\_LIST 与 opencv\_contrib 外置模块（待补充）
      - [ ] 依赖探测 与 3rdparty 内置库（待补充）
      - [ ] 编译加速 Ninja ccache 与增量构建（待补充）
      - [ ] 构建问题排查 cmake 日志与缓存（待补充）
  - 模块系统
      - [ ] 模块目录规范 include src test perf misc 与 opencv\_ 前缀（待补充）
      - [ ] ocv\_define\_module 与 OpenCV 自带 CMake 函数（待补充）
      - [ ] 新增一个模块的完整流程 与 外部 contrib 模块（待补充）
      - [ ] 模块的可选依赖 与 条件编译 HAVE\_ 宏（待补充）
  - 后端编译
      - [ ] 开启 CUDA 的编译与架构选择（待补充）
      - [ ] 开启 OpenVINO IPP MKL 的编译配置（待补充）
      - [ ] 开启 OpenCL 与 Vulkan 的编译配置（待补充）
  - 跨平台
      - [ ] ARM Linux 交叉编译（待补充）
      - [ ] Android NDK 构建与 JNI（待补充）
      - [ ] iOS 与 Apple Silicon 构建（待补充）
      - [ ] WebAssembly 编译 opencv.js（待补充）
      - [x] [OpenCV.js](/0339_OpenCV_js)
      - [ ] RISC-V 平台构建与优化（待补充）
  - 调试
      - [x] [Debug OpenCV](/0434_OpenCV_Debug)
      - [ ] 用 gdb lldb 调试 OpenCV 内部（待补充）
  - 发行与分发
      - [ ] opencv-python wheel 的构建与 manylinux（待补充）
      - [ ] 静态库 动态库 与 许可证合规（待补充）

## 4 core 核心模块

  - Mat 与内存
      - [x] [Mat](/0473_OpenCV_IO_Mat)
      - [ ] Mat 头与数据分离 引用计数与 UMatData（待补充）
      - [ ] step 对齐 连续性与子矩阵 ROI 的内存布局（待补充）
      - [ ] MatAllocator 与自定义内存分配器（待补充）
      - [ ] fastMalloc 对齐与 线程局部存储 TLS（待补充）
  - 接口抽象
      - [ ] InputArray OutputArray 代理类机制（待补充）
      - [ ] 类型系统 depth channels 与 CV\_MAKETYPE（待补充）
      - [ ] MatExpr 表达式模板与惰性求值（待补充）
  - 通用设施
      - [ ] Algorithm 基类 与 参数序列化（待补充）
      - [ ] FileStorage 与 持久化格式（待补充）
      - [ ] TickMeter 与 计时 工具（待补充）
  - 数值算法
      - [ ] 矩阵运算 gemm solve SVD 的实现（待补充）
      - [ ] DFT DCT 的实现与 FFT 优化（待补充）
      - [ ] kmeans PCA 与 随机数生成（待补充）
  - 与外部框架互通
      - [x] [Mat 与 ndarray 以及 BGR 与 RGB](/1665_OpenCV_Python_NumPy)
      - [ ] 与 PyTorch Eigen 的零拷贝互操作（待补充）

## 5 SIMD 与 Universal Intrinsics 框架

  - 设计与分层
      - [x] [SIMD
        原理](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)
      - [x] [HAL Universal Intrinsics](/0435_OpenCV_HAL)
      - [ ] Universal Intrinsics 的设计目标 与 一份代码多 ISA（待补充）
      - [ ] 固定宽度 128 256 512 与 可扩展向量类型的两套抽象（待补充）
      - [ ] intrin.hpp 的文件组织 与 各 ISA 后端 SSE AVX NEON VSX RVV 的头文件（待补充）
      - [ ] intrin\_cpp.hpp 标量参考实现 与 作为接口文档（待补充）
  - 指令抽象
      - [ ] 向量类型 v\_uint8x16 v\_float32x4 与 通道数 nlanes（待补充）
      - [ ] 加载 存储 对齐 v\_load v\_load\_aligned v\_store（待补充）
      - [ ] 算术 逻辑 比较 与 饱和运算（待补充）
      - [ ] 类型转换 扩宽 与 打包 v\_expand v\_pack（待补充）
      - [ ] 重排 洗牌 交织 v\_interleave v\_rotate v\_extract（待补充）
      - [ ] 规约 与 掩码 v\_reduce\_sum v\_check\_any（待补充）
      - [ ] 点积 与 融合乘加 v\_dotprod v\_fma（待补充）
      - [ ] 浮点取整 舍入 与 浮点整数转换（待补充）
      - [ ] 尾部处理 与 不足一个向量的剩余元素（待补充）
  - CPU 特性与分派
      - [ ] CPU 特性检测 checkHardwareSupport 与 CV\_CPU\_ 常量（待补充）
      - [ ] CPU\_BASELINE 与 CPU\_DISPATCH 的 CMake 配置（待补充）
      - [ ] .simd.hpp 文件与 CV\_CPU\_DISPATCH 宏的展开机制（待补充）
      - [ ] 多版本函数的符号命名空间 CV\_CPU\_OPTIMIZATION\_NAMESPACE（待补充）
      - [ ] 运行时开关 setUseOptimized 与 OPENCV\_CPU\_DISABLE（待补充）
  - 各 ISA 的特性与坑
      - [x] [AVX
        编译](https://junxnone.github.io/xwiki/#/0150_Hardware_SIMD_AVX_CodeCompile)
      - [ ] SSE 到 AVX2 AVX512 的演进 与 跨 lane 洗牌（待补充）
      - [ ] AVX 与 SSE 混用的转换惩罚 vzeroupper 与 降频（待补充）
      - [ ] AVX512 掩码寄存器 与 子集差异（待补充）
      - [ ] NEON 与 SVE 的向量长度无关编程（待补充）
      - [ ] RVV 与 VSX 的后端实现（待补充）
  - 实战
      - [ ] 手写一个 Universal Intrinsics 算子 从标量到 SIMD（待补充）
      - [ ] 把一个 SSE 手写算子迁移到 Universal Intrinsics（待补充）
      - [ ] 多 ISA 一致性测试 与 SDE QEMU 模拟验证（待补充）
      - [ ] 反汇编检查 编译器自动向量化 与 手写 intrinsics 的取舍（待补充）

## 6 并行 框架 第三方加速与访存优化

  - 并行框架
      - [x] [CPU Optimizations](/0438_OpenCV_CPUOpt)
      - [x] [parallel\_for\_](/0437_OpenCV_ParallelFor)
      - [ ] parallel\_for\_ 与 ParallelLoopBody 接口 nstripes 的含义（待补充）
      - [ ] 并行后端抽象 与 TBB OpenMP pthreads GCD 的实现（待补充）
      - [ ] 内置线程池的任务切分 与 调度（待补充）
      - [ ] 并行后端的插件机制 与 运行时切换（待补充）
      - [ ] 线程数控制 setNumThreads 与 OPENCV\_FOR\_THREADS\_NUM（待补充）
      - [ ] 嵌套并行 与 数据竞争的排查（待补充）
      - [ ] 线程亲和性 绑核 与 NUMA 的影响（待补充）
      - [ ] 给一个串行算子加并行 的完整流程（待补充）
  - IPP 集成
      - [x] [OpenCV with IPP](/0430_OpenCV_IPP)
      - [ ] ippicv 的下载 与 动态 IPP 的接入（待补充）
      - [ ] CV\_IPP\_RUN 宏 与 IPP 路径的调用顺序（待补充）
      - [ ] IPP 与 SIMD 与 OpenCL 的优先级和开关（待补充）
      - [ ] IPP 结果与纯 C++ 的差异 与 位精确问题（待补充）
  - HAL 硬件抽象层
      - [ ] HAL 接口 hal\_replacement 与 函数签名约定（待补充）
      - [ ] 外部 HAL 的接入方式 与 CMake 配置（待补充）
      - [ ] Carotene 与 KleidiCV 的 ARM 加速（待补充）
      - [ ] Apple Accelerate 与 MKL 等平台库接入（待补充）
      - [ ] 为 HAL 增加一个新函数的流程（待补充）
  - 访存优化
      - [ ] 访存瓶颈 对齐 与 预取（待补充）
      - [ ] cache blocking 与 分块算法（待补充）
      - [ ] 行缓存 滑动窗口 与 就地算法（待补充）
      - [ ] 中间结果与内存复用 减少分配（待补充）
  - 精度与定点
      - [ ] 定点 与 位精确实现（待补充）
      - [ ] LUT 查表优化（待补充）

## 7 性能分析方法

  - 分析工具
      - [ ] perf 与火焰图 定位热点（待补充）
      - [ ] VTune 与 微架构分析（待补充）
      - [ ] Valgrind cachegrind 与 访存分析（待补充）
      - [ ] OpenCV 内置 trace 与 ITT 集成（待补充）
  - 分析方法
      - [ ] 从 Roofline 判断算子是计算还是访存受限（待补充）
      - [ ] 微基准 与 噪声控制 CPU 频率 绑核（待补充）
      - [ ] 优化前后的收益验证与回归（待补充）
  - 对照学习
      - [x] [OpenVINO 优化](/0509_Tools_OV_Optimizations)
      - [x] [benchmark\_app](/0937_Tools_OV_BenchmarkApp)

## 8 imgproc 图像处理内部

  - 滤波
      - [x] [Image Processing 总览](/0316_OpenCV_IP)
      - [x] [Image Filtering 总览](/0363_OpenCV_IP_Filter)
      - [x] [boxFilter](/0319_OpenCV_IP_Filter_boxFilter)
      - [x] [GaussianBlur](/0320_OpenCV_IP_Filter_GaussianBlur)
      - [x] [medianBlur](/0442_OpenCV_IP_Filter_medianBlur)
      - [x] [bilateralFilter](/0317_OpenCV_IP_Filter_bilateralFilter)
      - [x] [卷积与互相关 可分离性](/1634_CV_Math_Convolution)
      - [ ] 滤波引擎 FilterEngine 与行列分离实现（待补充）
      - [ ] filter2D 与 大核的 DFT 实现（待补充）
      - [ ] 边界处理 BorderInterpolate 的实现（待补充）
  - 变换
      - [x] [图像插值](/1640_Media_Image_Interpolation)
      - [ ] resize 源码解析与优化（待补充）
      - [ ] warpAffine 与 remap 的实现与向量化（待补充）
      - [ ] 几何变换的 定点坐标 与 插值表（待补充）
      - [x] [图像金字塔](/1641_Media_Image_Pyramid)
  - 颜色与点运算
      - [ ] cvtColor 的实现与 SIMD 优化（待补充）
      - [x] [二值化](/0330_OpenCV_IP_misc_BIN)
      - [ ] LUT 与 convertScaleAbs 的优化（待补充）
      - [x] [CLAHE](/0341_OpenCV_CLAHE)
  - 形态学与统计
      - [x] [膨胀腐蚀](/0344_OpenCV_IP_Filter_morphology)
      - [ ] 形态学的 van Herk 与 分解优化（待补充）
      - [ ] 直方图 与 calcHist 的并行化（待补充）
      - [ ] 积分图与 box 类算子的优化（待补充）
      - [x] [distanceTransform](/0346_OpenCV_IP_misc_distanceTransform)
  - 形状与分析
      - [x] [Contours](/0343_OpenCV_IP_shape_Contours)
      - [x] [连通域分析](/1650_CV_ConnectedComponents)
      - [ ] findContours 的实现 与 拓扑结构（待补充）
      - [ ] 矩 凸包 与 轮廓特征 的实现（待补充）
  - 频域
      - [x] [频域滤波器](/1651_CV_FrequencyFilter)
      - [ ] cv::dft 的实现 与 最优尺寸（待补充）

## 9 特征 匹配与几何

  - 特征点
      - [x] [Harris Corner](/0067_CV_Feature_Harris)
      - [x] [SIFT](/0069_CV_Feature_SIFT)
      - [x] [FAST BRIEF 与 ORB](/1654_CV_Feature_ORB)
      - [x] [BRISK](/0348_OpenCV_Brisk)
      - [ ] FAST 与 ORB 的 OpenCV 实现与优化（待补充）
      - [ ] SIFT 的实现 与 加速（待补充）
      - [ ] 新增一个 Feature2D 算法的接口规范（待补充）
  - 匹配
      - [x] [特征匹配](/1656_CV_Matching)
      - [ ] BFMatcher 与 FLANN 的实现（待补充）
      - [x] [模板匹配](/0433_OpenCV_IP_MatchTemplate)
      - [ ] matchTemplate 的 FFT 实现（待补充）
  - 几何估计
      - [x] [单应性估计与分解](/1657_CV_Geometry_Homography)
      - [ ] RANSAC 与 USAC 框架实现（待补充）
      - [x] [对极几何与三角化](/1658_CV_Geometry_Epipolar)
      - [ ] 非线性优化 Levenberg-Marquardt 在 calib3d 中的实现（待补充）
  - 精度
      - [x] [亚像素角点](/1721_CV_Subpixel)

## 10 calib3d 标定与三维

  - 相机标定
      - [x] [Calibration 标定](/0787_Media_Image_Camera_Calibration)
      - [x] [镜头畸变与去畸变](/1644_Media_Image_Camera_Distortion)
      - [x] [标定精度评估](/1646_Media_Image_Camera_Calibration_Accuracy)
      - [ ] calibrateCamera 的实现 与 初值估计（待补充）
      - [ ] 角点检测 findChessboardCorners 的实现（待补充）
      - [ ] 鱼眼 fisheye 标定模块（待补充）
  - 位姿
      - [ ] solvePnP 各算法 EPnP IPPE 与 迭代（待补充）
      - [ ] PnP 的 RANSAC 与 重投影误差（待补充）
      - [x] [手眼标定](/1645_Media_Image_Camera_HandEye)
  - 立体
      - [x] [双目视差与 SGM](/1725_3D_Camera_Stereo_Disparity)
      - [ ] StereoBM 与 StereoSGBM 的实现与优化（待补充）
      - [ ] 立体校正 stereoRectify 的实现（待补充）
  - 测量
      - [x] [视觉测量 像素当量与不确定度](/1722_CV_Measurement)

## 11 video objdetect photo stitching 等其他模块

  - video 模块
      - [x] [光流](/0559_CV_OpticalFlow)
      - [ ] calcOpticalFlowPyrLK 的实现与 金字塔（待补充）
      - [ ] Farneback 稠密光流的实现（待补充）
      - [x] [背景建模与运动检测](/1660_CV_Motion_Background)
      - [x] [相关滤波跟踪 KCF 与 CSRT](/1661_CV_Tracking_Correlation)
  - objdetect 模块
      - [ ] Haar 与 LBP 级联检测器 的实现（待补充）
      - [ ] HOGDescriptor 的实现与优化（待补充）
      - [ ] QRCodeDetector 与 ArUco 标记检测（待补充）
      - [ ] FaceDetectorYN 与 FaceRecognizerSF（待补充）
  - photo 模块
      - [ ] 去噪 inpaint 与 HDR 的实现（待补充）
  - stitching 模块
      - [x] [图像拼接](/1659_CV_Stitching)
      - [ ] Stitcher 流水线 与 各阶段可替换设计（待补充）
  - 分割
      - [x] [分水岭](/1662_CV_Segmentation_Watershed)
      - [x] [GrabCut](/1663_CV_Segmentation_GrabCut)

## 12 imgcodecs videoio highgui IO 模块

  - imgcodecs
      - [x] [Image](/0361_OpenCV_IO_Image)
      - [x] [Image Format](/0782_Media_Image_Format)
      - [x] [JPEG 压缩](/1637_Media_Image_Compression_JPEG)
      - [x] [PNG 压缩](/1638_Media_Image_Compression_PNG)
      - [ ] 编解码器的选择 libjpeg-turbo libpng WebP AVIF（待补充）
      - [ ] imread imwrite 的参数与 EXIF 方向（待补充）
      - [ ] 新增一种图像格式解码器的方法（待补充）
      - [ ] 解码器的安全性 与 fuzz（待补充）
  - videoio
      - [x] [Video](/0352_OpenCV_IO_Video)
      - [x] [RTSP Camera](/0351_OpenCV_IO_RTSPCamera)
      - [ ] VideoCapture 后端 FFmpeg GStreamer MSMF V4L2 的选择与优先级（待补充）
      - [ ] videoio 插件机制 与 动态加载后端（待补充）
      - [ ] VideoCapture 属性 与 相机参数设置（待补充）
      - [ ] VideoWriter 编码器与封装格式（待补充）
      - [ ] 硬件解码 加速 与 零拷贝（待补充）
      - [x] [硬件编解码](/0772_Media_Video_HWCodec)
      - [x] [FFmpeg](/0774_Media_Tools_FFmpeg)
      - [x] [GStreamer](/0109_Media_Tools_GStreamer)
      - [ ] 新增一个相机或视频后端的开发流程（待补充）
  - highgui
      - [ ] highgui 窗口后端 GTK Qt Win32 与 无头环境（待补充）

## 13 OpenCL 加速框架

  - 基础与封装
      - [x] [OpenCV with OpenCL](/0432_OpenCV_OpenCL)
      - [x] [TAPI](/0436_OpenCV_TAPI)
      - [ ] OpenCL 编程模型回顾 platform device context queue（待补充）
      - [ ] cv::ocl 的封装 Context Device Queue Program Kernel（待补充）
      - [ ] OpenCL 运行时的动态加载 与 无需链接 libOpenCL（待补充）
      - [ ] 设备选择 与 OPENCV\_OPENCL\_DEVICE（待补充）
  - UMat 与内存
      - [ ] UMat 的内存模型 UMatData 与 Mat 互转（待补充）
      - [ ] host device 同步 map unmap 与 零拷贝（待补充）
      - [ ] 缓冲区池 与 内存分配器（待补充）
      - [ ] 共享虚拟内存 与 核显统一内存的利用（待补充）
  - 算子分派
      - [ ] 一个算子如何走到 OpenCL 实现 CV\_OCL\_RUN 宏（待补充）
      - [ ] 失败回退 CPU 的条件 与 常见原因（待补充）
      - [ ] 算子的 OpenCL 实现位置 与 目录组织（待补充）
  - kernel 开发
      - [ ] .cl 源码的组织 嵌入 与 编译缓存（待补充）
      - [ ] kernel 参数 与 -D 宏模板化（待补充）
      - [ ] 逐元素算子 kernel 解析（待补充）
      - [ ] 滤波类 kernel 解析 boxFilter sepFilter（待补充）
      - [ ] resize 与 warp 类 kernel 解析（待补充）
      - [ ] cvtColor 与 规约类 kernel 解析（待补充）
      - [ ] 矩阵乘 gemm kernel 解析（待补充）
  - kernel 优化
      - [ ] work-group 大小选择 与 occupancy（待补充）
      - [ ] 向量化加载 vload vstore 与 访存合并（待补充）
      - [ ] local memory 使用 与 bank conflict（待补充）
      - [ ] 减少分支发散 与 循环展开（待补充）
      - [ ] Intel NVIDIA AMD Mali 设备的调优差异（待补充）
  - 调试与验证
      - [ ] OpenCL 性能剖析 profiling 与 kernel 耗时（待补充）
      - [ ] OpenCL kernel 调试 与 模拟器的使用（待补充）
      - [ ] OpenCL 与 CPU 结果的精度对齐 half 与 fp16（待补充）
  - 实战
      - [ ] 把一个 CPU 算子改写成 OpenCL 算子的完整流程（待补充）
      - [ ] OpenCL 算子的测试与性能对比（待补充）

## 14 CUDA 与其他加速后端

  - CUDA
      - [ ] cv::cuda 模块组成 与 与主模块的关系（待补充）
      - [ ] GpuMat 与 Stream 与 Event 的封装（待补充）
      - [ ] cudev 模板工具库 与 算子编写模式（待补充）
      - [ ] 一个 CUDA 算子的实现 解析（待补充）
      - [ ] 多流 异步 与 统一内存（待补充）
      - [ ] CUDA 算子的优化 访存合并 与 共享内存（待补充）
      - [ ] cv::cuda 与 PyTorch 互操作（待补充）
  - 其他后端
      - [ ] Vulkan 后端的现状 与 接入方式（待补充）
      - [ ] CANN 与 TIM-VX NPU 后端的接入（待补充）
      - [ ] 加速后端选择的通用原则（待补充）

## 15 G-API 图执行框架

  - 入门
      - [x] [G-API](/0439_OpenCV_GAPI)
      - [ ] G-API 的图表达 GMat 与 GComputation（待补充）
  - 编译与执行
      - [ ] 图编译 子图划分 与 后端选择（待补充）
      - [ ] 后端 CPU Fluid OpenCL 与 OpenVINO（待补充）
      - [ ] Fluid 后端的 tile 融合优化（待补充）
  - 扩展
      - [ ] 自定义 kernel 与 自定义操作（待补充）
      - [ ] 自定义后端的开发（待补充）
      - [ ] 流水线并行 与 视频流处理优化（待补充）

## 16 DNN 引擎

  - 使用
      - [x] [OpenCV DNN 模块](/1755_OpenCV_DNN)
      - [x] [NMS Soft-NMS 与 WBF](/1692_ML_Tasks_Image_Detection_NMS)
  - 引擎架构
      - [ ] Net Layer Blob 的架构（待补充）
      - [ ] 新旧引擎的差异 与 切换（待补充）
      - [ ] 模型加载 读取 ONNX Caffe TensorFlow 的 importer（待补充）
  - 算子与图优化
      - [ ] ONNX 解析器的实现 与 新增算子支持（待补充）
      - [ ] 新增一个 DNN 层的完整流程（待补充）
      - [ ] 层融合 内存复用 与 图优化（待补充）
      - [ ] 卷积层的实现 与 优化 Winograd im2col（待补充）
      - [ ] 动态形状的支持（待补充）
  - 后端
      - [ ] DNN 后端 OpenCV CPU OpenCL CUDA 的接入（待补充）
      - [ ] OpenVINO 后端的接入与 子图转换（待补充）
      - [ ] DNN 的 INT8 量化推理（待补充）
      - [x] [量化总览](/0312_MO_Quantization)
  - 对照学习
      - [x] [OpenVINO CPU 算子实现](/0534_Tools_OV_OPs_CPUImpl)
      - [x] [OpenVINO CPU Snippets](/0576_Tools_OV_OPs_CPUImpl_Snippets)
      - [x] [OpenVINO GPU 算子实现](/0531_Tools_OV_OPs_GPUImpl)
      - [x] [OneDNN PostOps](/0577_Tools_OV_OneDNN_PostOps)

## 17 测试框架 质量与持续集成

  - 测试体系总览
      - [ ] OpenCV 测试体系 accuracy perf 与 sanity 的分工（待补充）
      - [ ] 模块测试目录结构 test perf misc 约定（待补充）
      - [ ] 测试可执行文件 opencv\_test\_ 与 opencv\_perf\_ 的构建与运行（待补充）
  - ts 测试框架
      - [ ] ts 模块的结构 与 cvtest 命名空间（待补充）
      - [ ] GTest 在 OpenCV 中的封装 与 CV\_TEST\_MAIN（待补充）
      - [ ] TEST TEST\_P 与 参数化 Combine ValuesIn（待补充）
      - [ ] 测试数据 opencv\_extra 与 OPENCV\_TEST\_DATA\_PATH（待补充）
      - [ ] 测试标签 tag 与 skip 机制 大内存 慢速 测试（待补充）
      - [ ] 随机测试 与 种子的复现（待补充）
  - 精度测试写法
      - [ ] 参考实现 naive 与 实现对比（待补充）
      - [ ] 误差度量 norm cmpEps ULP 与 bit-exact 比较（待补充）
      - [ ] 边界 异常输入 与 类型 通道 组合的覆盖（待补充）
      - [ ] 为新算子写一个完整精度测试（待补充）
  - 性能测试写法
      - [x] [Performance Test](/0431_OpenCV_PerfTest)
      - [ ] PERF\_TEST\_P SANITY\_CHECK 与 TEST\_CYCLE 宏（待补充）
      - [ ] declare 的输入输出 与 样本数 稳定性策略（待补充）
      - [ ] 性能测试参数 perf\_min\_samples 与 过滤（待补充）
      - [ ] XML 结果 与 summary 脚本做对比回归（待补充）
      - [ ] 为新算子写一个完整 perf 测试（待补充）
  - 多后端测试
      - [ ] OpenCL 测试 OCL\_TEST\_P 与 OCL\_PERF\_TEST\_P（待补充）
      - [ ] CUDA 与 DNN 测试 的后端 target 组合（待补充）
      - [ ] 不同 SIMD 与后端的结果一致性验证（待补充）
      - [ ] Python 与 Java 绑定的测试（待补充）
  - 质量保障
      - [ ] Sanitizer 内存检查 与 Valgrind（待补充）
      - [ ] 代码覆盖率统计 与 解读（待补充）
      - [ ] fuzz 与 OSS-Fuzz 的使用（待补充）
      - [ ] 持续集成 平台矩阵 与 失败排查（待补充）

## 18 语言绑定与文档

  - Python 绑定
      - [ ] Python 绑定的整体架构 与 生成流程 gen2（待补充）
      - [ ] hdr\_parser 解析头文件 与 CV\_WRAP CV\_EXPORTS\_W 宏（待补充）
      - [ ] 参数 类型转换 pyopencv\_to pyopencv\_from 与 numpy 共享内存（待补充）
      - [ ] 新增 API 如何暴露给 Python（待补充）
      - [ ] GIL 释放 与 引用语义 的坑（待补充）
      - [ ] Python 类型存根 与 IDE 补全（待补充）
  - 其他语言
      - [ ] Java 与 Android 绑定 JNI 的生成机制（待补充）
      - [ ] JavaScript 绑定 与 WebAssembly（待补充）
      - [ ] C API 与 其他语言封装 的现状（待补充）
  - 文档
      - [ ] Doxygen 文档注释规范（待补充）
      - [ ] 教程与示例的编写规范（待补充）

## 19 参与社区贡献

  - 贡献流程
      - [ ] 提交 issue 与最小复现（待补充）
      - [ ] PR 流程 代码风格 与 review 要求（待补充）
      - [ ] 提交性能优化 PR 的规范 数据与测试要求（待补充）
      - [ ] 许可证与 CLA 相关事项（待补充）
  - 路线
      - [ ] 5.x 路线 与 重要的重构方向（待补充）
      - [ ] 阅读 release notes 与 跟踪上游变化（待补充）
      - [ ] 选择好的入门贡献点（待补充）

## 20 相关路线

  - 相关路线
      - [x] [CV RoadMap](/0857_CV_RoadMap)
      - [x] [AI RoadMap](/0855_RoadMap)
      - [x] [OpenVINO RoadMap](/0859_Tools_OV_RoadMap)
      - [x] [C++
        RoadMap](https://junxnone.github.io/xwiki/#/0335_Programing_CPP_RoadMap)
      - [x] [性能优化
        RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)
      - [x] [硬件
        RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap)
