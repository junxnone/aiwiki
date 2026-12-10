-----

| Title     | OpenCV RoadMap                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T02:06:29Z`                                 |
| Updated @ | `2026-12-10T09:02:56Z`                                 |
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
      - [x] [现代 C++ 11 14 17 在 OpenCV
        中的使用边界](/1839_OpenCV_Prerequisite_CPP)
      - [x] [模板 内联 与 CV\_INLINE
        宏的设计动机](https://junxnone.github.io/xwiki/#/0248_Programing_CPP_Template)
      - [ ] RAII 智能指针 Ptr 与 引用计数（待补充）
      - [ ] 异常 断言与错误处理惯例（待补充）
  - 体系结构
      - [x] [SIMD
        原理](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)
      - [x] [GPU 与 CPU
        的区别](https://junxnone.github.io/xwiki/#/0389_Hardware_GPU_VsCPU)
      - [x] [Roofline
        模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
      - [x] [cache 层次 对齐 与 伪共享](/1786_OpenCV_Prerequisite_Arch)
      - [x] [内存模型 与
        多线程可见性](https://junxnone.github.io/xwiki/#/0408_Hardware_CPU_MemoryModel)
  - 数值与精度
      - [x] [浮点误差 定点运算 与 饱和运算
        saturate\_cast](https://junxnone.github.io/xwiki/#/0430_Hardware_Data_FixedPoint)
      - [ ] 位精确 bit-exact 的含义与代价（待补充）
  - 工程工具
      - [x] [CMake 基础](/1788_OpenCV_Prerequisite_Tools)
      - [x] [Git 工作流与 patch
        管理](https://junxnone.github.io/xwiki/#/0111_Tools_Git)
      - [x] [gdb lldb 与 sanitizer
        使用入门](https://junxnone.github.io/xwiki/#/0528_Programing_Debug_GDB_Breakpoint)

## 2 全景与源码结构

  - 总览
      - [x] [OpenCV 总览](/0105_OpenCV)
      - [x] [OpenCV 数据结构](/0364_OpenCV_data)
      - [x] [3.x 4.x 5.x 版本演进与不兼容变化](/1789_OpenCV_Overview_Versions)
      - [ ] opencv opencv\_contrib opencv\_extra 仓库分工（待补充）
  - 模块架构
      - [x] [模块依赖图与 core 的地位](/1790_OpenCV_Architecture_Modules)
      - [ ] 源码目录结构与阅读顺序（待补充）
      - [x] [公共 API 与内部 API 的边界
        CV\_EXPORTS](/1791_OpenCV_Architecture_API)
      - [x] [ABI 兼容 命名空间 与
        弃用策略](https://junxnone.github.io/xwiki/#/0252_X_APIvsABI)
  - 配置与诊断
      - [x] [环境变量与运行时配置 OPENCV\_ 系列](/1792_OpenCV_Config_Runtime)
      - [ ] 日志系统 与 cv::utils::logging（待补充）
      - [ ] getBuildInformation 与 构建信息排查（待补充）

## 3 构建系统与发行

  - CMake
      - [x] [OpenCV 的 CMake 构建流程与关键选项](/1793_OpenCV_Build_CMake)
      - [ ] 模块选择 BUILD\_LIST 与 opencv\_contrib 外置模块（待补充）
      - [x] [依赖探测 与 3rdparty
        内置库](https://junxnone.github.io/xwiki/#/0510_Build_Cmake_FindPackage)
      - [x] [编译加速 Ninja ccache
        与增量构建](https://junxnone.github.io/xwiki/#/0508_Build_Ninja)
      - [x] [构建问题排查 cmake
        日志与缓存](https://junxnone.github.io/xwiki/#/0057_Build_Cmake_Debug)
  - 模块系统
      - [x] [模块目录规范 include src test perf misc 与 opencv\_
        前缀](/1794_OpenCV_Build_Module)
      - [ ] ocv\_define\_module 与 OpenCV 自带 CMake 函数（待补充）
      - [ ] 新增一个模块的完整流程 与 外部 contrib 模块（待补充）
      - [ ] 模块的可选依赖 与 条件编译 HAVE\_ 宏（待补充）
  - 后端编译
      - [x] [开启 CUDA 的编译与架构选择](/1795_OpenCV_Build_Backend)
      - [ ] 开启 OpenVINO IPP MKL 的编译配置（待补充）
      - [ ] 开启 OpenCL 与 Vulkan 的编译配置（待补充）
  - 跨平台
      - [x] [ARM Linux
        交叉编译](https://junxnone.github.io/xwiki/#/0497_Programing_Compiler_CrossCompile)
      - [x] [Android NDK 构建与 JNI](/1796_OpenCV_Build_Platform)
      - [ ] iOS 与 Apple Silicon 构建（待补充）
      - [ ] WebAssembly 编译 opencv.js（待补充）
      - [x] [OpenCV.js](/0339_OpenCV_js)
      - [ ] RISC-V 平台构建与优化（待补充）
  - 调试
      - [x] [Debug OpenCV](/0434_OpenCV_Debug)
      - [x] [用 gdb lldb 调试 OpenCV 内部](/1797_OpenCV_Build_Debug)
  - 发行与分发
      - [x] [opencv-python wheel 的构建与
        manylinux](/1798_OpenCV_Build_Release)
      - [x] [静态库 动态库 与
        许可证合规](https://junxnone.github.io/xwiki/#/0147_X_OpenSourceLicense)

## 4 core 核心模块

  - Mat 与内存
      - [x] [Mat](/0473_OpenCV_IO_Mat)
      - [x] [Mat 头与数据分离 引用计数与 UMatData](/1799_OpenCV_Core_Mat)
      - [ ] step 对齐 连续性与子矩阵 ROI 的内存布局（待补充）
      - [ ] MatAllocator 与自定义内存分配器（待补充）
      - [ ] fastMalloc 对齐与 线程局部存储 TLS（待补充）
  - 接口抽象
      - [x] [InputArray OutputArray 代理类机制](/1800_OpenCV_Core_InputArray)
      - [ ] 类型系统 depth channels 与 CV\_MAKETYPE（待补充）
      - [ ] MatExpr 表达式模板与惰性求值（待补充）
  - 通用设施
      - [x] [Algorithm 基类 与 参数序列化](/1801_OpenCV_Core_Utility)
      - [ ] FileStorage 与 持久化格式（待补充）
      - [x] [TickMeter 与 计时
        工具](https://junxnone.github.io/xwiki/#/0084_Programing_CPP_CountTime)
  - 数值算法
      - [x] [矩阵运算 gemm solve SVD 的实现](/1802_OpenCV_Core_Numeric)
      - [x] [DFT DCT 的实现与 FFT 优化](/1635_CV_Math_DFT2D)
      - [ ] kmeans PCA 与 随机数生成（待补充）
  - 与外部框架互通
      - [x] [Mat 与 ndarray 以及 BGR 与 RGB](/1665_OpenCV_Python_NumPy)
      - [x] [与 PyTorch Eigen 的零拷贝互操作](/1803_OpenCV_Core_Interop)

## 5 SIMD 与 Universal Intrinsics 框架

  - 设计与分层
      - [x] [SIMD
        原理](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)
      - [x] [HAL Universal Intrinsics](/0435_OpenCV_HAL)
      - [x] [Universal Intrinsics 设计与文件组织](/1759_OpenCV_SIMD_Overview)
  - 指令抽象
      - [x] [基础 API：类型、加载存储、运算与规约](/1760_OpenCV_SIMD_API_Basic)
      - [x] [进阶 API：转换、重排、点积与查表](/1761_OpenCV_SIMD_API_Advanced)
  - CPU 特性与分派
      - [x] [CPU 特性检测与多版本分派](/1762_OpenCV_SIMD_CPUDispatch)
  - 各 ISA 的特性与坑
      - [x] [AVX
        编译](https://junxnone.github.io/xwiki/#/0150_Hardware_SIMD_AVX_CodeCompile)
      - [x] [各指令集的特性与坑](/1763_OpenCV_SIMD_ISA)
  - 实战
      - [x] [从标量到 SIMD 的算子改写](/1764_OpenCV_SIMD_Practice)
      - [x] [多 ISA 一致性验证](/1765_OpenCV_SIMD_Verification)

## 6 并行 框架 第三方加速与访存优化

  - 并行框架
      - [x] [CPU Optimizations](/0438_OpenCV_CPUOpt)
      - [x] [parallel\_for\_](/0437_OpenCV_ParallelFor)
      - [x] [parallel\_for\_ 的实现](/1766_OpenCV_ParallelFor_Framework)
      - [x] [并行后端与线程数配置](/1767_OpenCV_ParallelFor_Config)
      - [x] [为串行算子加并行](/1768_OpenCV_ParallelFor_Practice)
  - IPP 集成
      - [x] [OpenCV with IPP](/0430_OpenCV_IPP)
      - [x] [IPP 的接入方式与开关](/1769_OpenCV_IPP_Integration)
  - HAL 硬件抽象层
      - [x] [HAL 函数级替换接口](/1770_OpenCV_HAL_Replacement)
  - 访存优化
      - [x] [访存优化：对齐、分块、滑动窗口与定点](/1771_OpenCV_CPUOpt_Memory)
  - 精度与定点
      - [x] [数值与精度：浮点、定点、饱和与
        bit-exact](/1787_OpenCV_Prerequisite_Numeric)

## 7 性能分析方法

  - 分析工具
      - [x] [perf 与火焰图
        定位热点](https://junxnone.github.io/opt/#/0099_Tools_Linux_FlameGraph)
      - [x] [VTune 与
        微架构分析](https://junxnone.github.io/opt/#/0058_Tools_Vtune_AT_Microarchitecture)
      - [x] [Valgrind cachegrind 与
        访存分析](https://junxnone.github.io/opt/#/0102_Tools_Valgrind)
      - [x] [OpenCV 内置 trace 与 ITT 集成](/1804_OpenCV_Profile_Tools)
  - 分析方法
      - [ ] 从 Roofline 判断算子是计算还是访存受限（待补充）
      - [x] [微基准 与 噪声控制 CPU 频率 绑核](/1805_OpenCV_Profile_Method)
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
      - [x] [滤波引擎 FilterEngine 与行列分离实现](/1806_OpenCV_ImgProc_Filter)
      - [ ] filter2D 与 大核的 DFT 实现（待补充）
      - [ ] 边界处理 BorderInterpolate 的实现（待补充）
  - 变换
      - [x] [图像插值](/1640_Media_Image_Interpolation)
      - [x] [resize 源码解析与优化](/1807_OpenCV_ImgProc_Warp)
      - [ ] warpAffine 与 remap 的实现与向量化（待补充）
      - [ ] 几何变换的 定点坐标 与 插值表（待补充）
      - [x] [图像金字塔](/1641_Media_Image_Pyramid)
  - 颜色与点运算
      - [x] [cvtColor 的实现与 SIMD 优化](/1808_OpenCV_ImgProc_ColorLUT)
      - [x] [二值化](/0330_OpenCV_IP_misc_BIN)
      - [ ] LUT 与 convertScaleAbs 的优化（待补充）
      - [x] [CLAHE](/0341_OpenCV_CLAHE)
  - 形态学与统计
      - [x] [膨胀腐蚀](/0344_OpenCV_IP_Filter_morphology)
      - [x] [形态学的 van Herk 与 分解优化](/1809_OpenCV_ImgProc_Morph)
      - [ ] 直方图 与 calcHist 的并行化（待补充）
      - [ ] 积分图与 box 类算子的优化（待补充）
      - [x] [distanceTransform](/0346_OpenCV_IP_misc_distanceTransform)
  - 形状与分析
      - [x] [Contours](/0343_OpenCV_IP_shape_Contours)
      - [x] [连通域分析](/1650_CV_ConnectedComponents)
      - [x] [findContours 的实现 与 拓扑结构](/1810_OpenCV_ImgProc_Shape)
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
      - [x] [FAST 与 ORB 的 OpenCV 实现与优化](/1811_OpenCV_Features_Detector)
      - [ ] SIFT 的实现 与 加速（待补充）
      - [ ] 新增一个 Feature2D 算法的接口规范（待补充）
  - 匹配
      - [x] [特征匹配](/1656_CV_Matching)
      - [x] [BFMatcher 与 FLANN 的实现](/1812_OpenCV_Features_Matcher)
      - [x] [模板匹配](/0433_OpenCV_IP_MatchTemplate)
      - [ ] matchTemplate 的 FFT 实现（待补充）
  - 几何估计
      - [x] [单应性估计与分解](/1657_CV_Geometry_Homography)
      - [x] [RANSAC 与 USAC 框架实现](/1813_OpenCV_Geometry_RANSAC)
      - [x] [对极几何与三角化](/1658_CV_Geometry_Epipolar)
      - [ ] 非线性优化 Levenberg-Marquardt 在 calib3d 中的实现（待补充）
  - 精度
      - [x] [亚像素角点](/1721_CV_Subpixel)

## 10 calib3d 标定与三维

  - 相机标定
      - [x] [Calibration 标定](/0787_Media_Image_Camera_Calibration)
      - [x] [镜头畸变与去畸变](/1644_Media_Image_Camera_Distortion)
      - [x] [标定精度评估](/1646_Media_Image_Camera_Calibration_Accuracy)
      - [x] [calibrateCamera 的实现 与 初值估计](/1814_OpenCV_Calib_Camera)
      - [ ] 角点检测 findChessboardCorners 的实现（待补充）
      - [ ] 鱼眼 fisheye 标定模块（待补充）
  - 位姿
      - [x] [solvePnP 各算法 EPnP IPPE 与 迭代](/1815_OpenCV_Calib_PnP)
      - [ ] PnP 的 RANSAC 与 重投影误差（待补充）
      - [x] [手眼标定](/1645_Media_Image_Camera_HandEye)
  - 立体
      - [x] [双目视差与 SGM](/1725_3D_Camera_Stereo_Disparity)
      - [x] [StereoBM 与 StereoSGBM 的实现与优化](/1816_OpenCV_Calib_Stereo)
      - [ ] 立体校正 stereoRectify 的实现（待补充）
  - 测量
      - [x] [视觉测量 像素当量与不确定度](/1722_CV_Measurement)

## 11 video objdetect photo stitching 等其他模块

  - video 模块
      - [x] [光流](/0559_CV_OpticalFlow)
      - [x] [calcOpticalFlowPyrLK 的实现与
        金字塔](/1817_OpenCV_Video_OpticalFlow)
      - [ ] Farneback 稠密光流的实现（待补充）
      - [x] [背景建模与运动检测](/1660_CV_Motion_Background)
      - [x] [相关滤波跟踪 KCF 与 CSRT](/1661_CV_Tracking_Correlation)
  - objdetect 模块
      - [x] [Haar 与 LBP 级联检测器 的实现](/1818_OpenCV_ObjDetect_Cascade)
      - [x] [HOGDescriptor 的实现与优化](/1655_CV_Feature_HOG)
      - [x] [QRCodeDetector 与 ArUco 标记检测](/1819_OpenCV_ObjDetect_Marker)
      - [ ] FaceDetectorYN 与 FaceRecognizerSF（待补充）
  - photo 模块
      - [x] [去噪 inpaint 与 HDR 的实现](/1639_Media_Image_HDR)
  - stitching 模块
      - [x] [图像拼接](/1659_CV_Stitching)
      - [x] [Stitcher 流水线 与 各阶段可替换设计](/1820_OpenCV_Photo_Stitching)
  - 分割
      - [x] [分水岭](/1662_CV_Segmentation_Watershed)
      - [x] [GrabCut](/1663_CV_Segmentation_GrabCut)

## 12 imgcodecs videoio highgui IO 模块

  - imgcodecs
      - [x] [Image](/0361_OpenCV_IO_Image)
      - [x] [Image Format](/0782_Media_Image_Format)
      - [x] [JPEG 压缩](/1637_Media_Image_Compression_JPEG)
      - [x] [PNG 压缩](/1638_Media_Image_Compression_PNG)
      - [x] [编解码器的选择 libjpeg-turbo libpng WebP
        AVIF](/1821_OpenCV_ImgCodecs_Codec)
      - [ ] imread imwrite 的参数与 EXIF 方向（待补充）
      - [ ] 新增一种图像格式解码器的方法（待补充）
      - [ ] 解码器的安全性 与 fuzz（待补充）
  - videoio
      - [x] [Video](/0352_OpenCV_IO_Video)
      - [x] [RTSP Camera](/0351_OpenCV_IO_RTSPCamera)
      - [x] [VideoCapture 后端 FFmpeg GStreamer MSMF V4L2
        的选择与优先级](/1822_OpenCV_VideoIO_Backend)
      - [ ] videoio 插件机制 与 动态加载后端（待补充）
      - [x] [VideoCapture 属性 与 相机参数设置](/1823_OpenCV_VideoIO_Property)
      - [ ] VideoWriter 编码器与封装格式（待补充）
      - [ ] 硬件解码 加速 与 零拷贝（待补充）
      - [x] [硬件编解码](/0772_Media_Video_HWCodec)
      - [x] [FFmpeg](/0774_Media_Tools_FFmpeg)
      - [x] [GStreamer](/0109_Media_Tools_GStreamer)
      - [ ] 新增一个相机或视频后端的开发流程（待补充）
  - highgui
      - [x] [highgui 窗口后端 GTK Qt Win32 与
        无头环境](/1824_OpenCV_HighGUI_Backend)

## 13 OpenCL 加速框架

  - 基础与封装
      - [x] [OpenCV with OpenCL](/0432_OpenCV_OpenCL)
      - [x] [TAPI](/0436_OpenCV_TAPI)
      - [x] [OpenCL 加速架构](/1772_OpenCV_OpenCL_Architecture)
  - UMat 与内存
      - [x] [UMat 内存模型](/1773_OpenCV_OpenCL_UMat)
  - 算子分派
      - [x] [算子如何走到 OpenCL](/1774_OpenCV_OpenCL_Dispatch)
  - kernel 开发
      - [x] [kernel 的嵌入、编译与缓存](/1775_OpenCV_OpenCL_KernelBuild)
      - [x] [kernel 解析](/1776_OpenCV_OpenCL_KernelWalkthrough)
  - kernel 优化
      - [x] [kernel 调优](/1777_OpenCV_OpenCL_KernelTuning)
  - 调试与验证
      - [x] [性能剖析、调试与精度对齐](/1778_OpenCV_OpenCL_DebugVerify)
  - 实战
      - [x] [把 CPU 算子改写成 OpenCL 算子](/1779_OpenCV_OpenCL_PortOperator)

## 14 CUDA 与其他加速后端

  - CUDA
      - [x] [cv::cuda 模块组成 与 与主模块的关系](/1825_OpenCV_CUDA_Module)
      - [ ] GpuMat 与 Stream 与 Event 的封装（待补充）
      - [ ] cudev 模板工具库 与 算子编写模式（待补充）
      - [x] [一个 CUDA 算子的实现 解析](/1826_OpenCV_CUDA_Kernel)
      - [ ] 多流 异步 与 统一内存（待补充）
      - [x] [CUDA 算子的优化 访存合并 与
        共享内存](https://junxnone.github.io/opt/#/0177_GPU_CUDA_SharedMemory)
      - [ ] cv::cuda 与 PyTorch 互操作（待补充）
  - 其他后端
      - [x] [Vulkan 后端的现状 与 接入方式](/1827_OpenCV_Accel_Backend)
      - [ ] CANN 与 TIM-VX NPU 后端的接入（待补充）
      - [ ] 加速后端选择的通用原则（待补充）

## 15 G-API 图执行框架

  - 入门
      - [x] [G-API](/0439_OpenCV_GAPI)
      - [x] [G-API 的图表达 GMat 与 GComputation](/1828_OpenCV_GAPI_Graph)
  - 编译与执行
      - [ ] 图编译 子图划分 与 后端选择（待补充）
      - [ ] 后端 CPU Fluid OpenCL 与 OpenVINO（待补充）
      - [ ] Fluid 后端的 tile 融合优化（待补充）
  - 扩展
      - [x] [自定义 kernel 与 自定义操作](/1829_OpenCV_GAPI_Extend)
      - [ ] 自定义后端的开发（待补充）
      - [ ] 流水线并行 与 视频流处理优化（待补充）

## 16 DNN 引擎

  - 使用
      - [x] [OpenCV DNN 模块](/1755_OpenCV_DNN)
      - [x] [NMS Soft-NMS 与 WBF](/1692_ML_Tasks_Image_Detection_NMS)
  - 引擎架构
      - [x] [Net Layer Blob 的架构](/1830_OpenCV_DNN_Architecture)
      - [ ] 新旧引擎的差异 与 切换（待补充）
      - [ ] 模型加载 读取 ONNX Caffe TensorFlow 的 importer（待补充）
  - 算子与图优化
      - [x] [ONNX 解析器的实现 与 新增算子支持](/1831_OpenCV_DNN_Layer)
      - [ ] 新增一个 DNN 层的完整流程（待补充）
      - [ ] 层融合 内存复用 与 图优化（待补充）
      - [ ] 卷积层的实现 与 优化 Winograd im2col（待补充）
      - [ ] 动态形状的支持（待补充）
  - 后端
      - [x] [DNN 后端 OpenCV CPU OpenCL CUDA
        的接入](/1832_OpenCV_DNN_Backend)
      - [ ] OpenVINO 后端的接入与 子图转换（待补充）
      - [x] [DNN 的 INT8 量化推理](/0702_MO_Quantization_PTQ)
      - [x] [量化总览](/0312_MO_Quantization)
  - 对照学习
      - [x] [OpenVINO CPU 算子实现](/0534_Tools_OV_OPs_CPUImpl)
      - [x] [OpenVINO CPU Snippets](/0576_Tools_OV_OPs_CPUImpl_Snippets)
      - [x] [OpenVINO GPU 算子实现](/0531_Tools_OV_OPs_GPUImpl)
      - [x] [OneDNN PostOps](/0577_Tools_OV_OneDNN_PostOps)

## 17 测试框架 质量与持续集成

  - 测试体系总览
      - [x] [测试体系总览](/1780_OpenCV_Test_Overview)
  - ts 测试框架
      - [x] [ts 测试框架](/1781_OpenCV_Test_TSFramework)
  - 精度测试写法
      - [x] [精度测试写法](/1782_OpenCV_Test_Accuracy)
  - 性能测试写法
      - [x] [Performance Test](/0431_OpenCV_PerfTest)
      - [x] [性能测试写法](/1783_OpenCV_PerfTest_Writing)
  - 多后端测试
      - [x] [多后端测试](/1784_OpenCV_Test_MultiBackend)
  - 质量保障
      - [x] [质量保障：Sanitizer、覆盖率、fuzz 与 CI](/1785_OpenCV_Test_Quality)

## 18 语言绑定与文档

  - Python 绑定
      - [x] [Python 绑定的整体架构 与 生成流程 gen2](/1833_OpenCV_Binding_Python)
      - [ ] hdr\_parser 解析头文件 与 CV\_WRAP CV\_EXPORTS\_W 宏（待补充）
      - [ ] 参数 类型转换 pyopencv\_to pyopencv\_from 与 numpy 共享内存（待补充）
      - [x] [新增 API 如何暴露给 Python](/1834_OpenCV_Binding_PythonDev)
      - [ ] GIL 释放 与 引用语义 的坑（待补充）
      - [ ] Python 类型存根 与 IDE 补全（待补充）
  - 其他语言
      - [x] [Java 与 Android 绑定 JNI 的生成机制](/1835_OpenCV_Binding_Others)
      - [ ] JavaScript 绑定 与 WebAssembly（待补充）
      - [ ] C API 与 其他语言封装 的现状（待补充）
  - 文档
      - [x] [Doxygen
        文档注释规范](https://junxnone.github.io/xwiki/#/0563_Doc_Tools_Doxygen)
      - [x] [教程与示例的编写规范](/1836_OpenCV_Doc_Writing)

## 19 参与社区贡献

  - 贡献流程
      - [x] [提交 issue 与最小复现](/1837_OpenCV_Contrib_Process)
      - [ ] PR 流程 代码风格 与 review 要求（待补充）
      - [ ] 提交性能优化 PR 的规范 数据与测试要求（待补充）
      - [ ] 许可证与 CLA 相关事项（待补充）
  - 路线
      - [x] [5.x 路线 与 重要的重构方向](/1838_OpenCV_Contrib_Roadmap)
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
