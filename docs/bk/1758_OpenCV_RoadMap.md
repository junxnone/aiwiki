-----

| Title     | OpenCV RoadMap                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T02:06:29Z`                                 |
| Updated @ | `2026-12-10T09:34:20Z`                                 |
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
      - [x] [C++ 惯例：标准、内联、Ptr 与错误处理](/1839_OpenCV_Prerequisite_CPP)
      - [x] [模板 内联 与 CV\_INLINE
        宏的设计动机](https://junxnone.github.io/xwiki/#/0248_Programing_CPP_Template)
  - 体系结构
      - [x] [SIMD
        原理](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)
      - [x] [GPU 与 CPU
        的区别](https://junxnone.github.io/xwiki/#/0389_Hardware_GPU_VsCPU)
      - [x] [Roofline
        模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
      - [x] [体系结构：cache、对齐、伪共享与多线程可见性](/1786_OpenCV_Prerequisite_Arch)
      - [x] [内存模型 与
        多线程可见性](https://junxnone.github.io/xwiki/#/0408_Hardware_CPU_MemoryModel)
  - 数值与精度
      - [x] [浮点误差 定点运算 与 饱和运算
        saturate\_cast](https://junxnone.github.io/xwiki/#/0430_Hardware_Data_FixedPoint)
      - [x] [数值与精度：浮点、定点、饱和与
        bit-exact](/1787_OpenCV_Prerequisite_Numeric)
  - 工程工具
      - [x] [工程工具：CMake、Git 与调试入门](/1788_OpenCV_Prerequisite_Tools)
      - [x] [Git 工作流与 patch
        管理](https://junxnone.github.io/xwiki/#/0111_Tools_Git)
      - [x] [用 gdb 与 lldb 调试 OpenCV 内部](/1797_OpenCV_Build_Debug)

## 2 全景与源码结构

  - 总览
      - [x] [OpenCV 总览](/0105_OpenCV)
      - [x] [OpenCV 数据结构](/0364_OpenCV_data)
      - [x] [版本演进与仓库分工](/1789_OpenCV_Overview_Versions)
  - 模块架构
      - [x] [模块依赖与源码目录](/1790_OpenCV_Architecture_Modules)
      - [x] [API 边界、ABI 与弃用策略](/1791_OpenCV_Architecture_API)
      - [x] [ABI 兼容 命名空间 与
        弃用策略](https://junxnone.github.io/xwiki/#/0252_X_APIvsABI)
  - 配置与诊断
      - [x] [运行时配置、日志与构建信息](/1792_OpenCV_Config_Runtime)

## 3 构建系统与发行

  - CMake
      - [x] [CMake 构建：流程、选项、依赖与排查](/1793_OpenCV_Build_CMake)
      - [x] [依赖探测 与 3rdparty
        内置库](https://junxnone.github.io/xwiki/#/0510_Build_Cmake_FindPackage)
      - [x] [编译加速 Ninja ccache
        与增量构建](https://junxnone.github.io/xwiki/#/0508_Build_Ninja)
      - [x] [构建问题排查 cmake
        日志与缓存](https://junxnone.github.io/xwiki/#/0057_Build_Cmake_Debug)
  - 模块系统
      - [x] [模块系统：目录规范、CMake 函数与新增模块](/1794_OpenCV_Build_Module)
  - 后端编译
      - [x] [后端编译：CUDA、IPP MKL OpenVINO、OpenCL
        Vulkan](/1795_OpenCV_Build_Backend)
  - 跨平台
      - [x] [ARM Linux
        交叉编译](https://junxnone.github.io/xwiki/#/0497_Programing_Compiler_CrossCompile)
      - [x] [跨平台构建：ARM、Android、iOS、WebAssembly 与
        RISC-V](/1796_OpenCV_Build_Platform)
      - [x] [OpenCV.js](/0339_OpenCV_js)
  - 调试
      - [x] [Debug OpenCV](/0434_OpenCV_Debug)
  - 发行与分发
      - [x] [发行与分发：Python wheel、静态库与许可证](/1798_OpenCV_Build_Release)
      - [x] [静态库 动态库 与
        许可证合规](https://junxnone.github.io/xwiki/#/0147_X_OpenSourceLicense)

## 4 core 核心模块

  - Mat 与内存
      - [x] [Mat](/0473_OpenCV_IO_Mat)
      - [x] [Mat 内存模型：头与数据分离、step、分配器与 TLS](/1799_OpenCV_Core_Mat)
  - 接口抽象
      - [x] [接口抽象：InputArray、类型系统与
        MatExpr](/1800_OpenCV_Core_InputArray)
  - 通用设施
      - [x] [通用设施：Algorithm、FileStorage 与
        TickMeter](/1801_OpenCV_Core_Utility)
      - [x] [TickMeter 与 计时
        工具](https://junxnone.github.io/xwiki/#/0084_Programing_CPP_CountTime)
  - 数值算法
      - [x] [数值算法：矩阵运算、DFT 与 kmeans PCA RNG](/1802_OpenCV_Core_Numeric)
      - [x] [DFT DCT 的实现与 FFT 优化](/1635_CV_Math_DFT2D)
  - 与外部框架互通
      - [x] [Mat 与 ndarray 以及 BGR 与 RGB](/1665_OpenCV_Python_NumPy)
      - [x] [与 PyTorch、Eigen 的零拷贝互操作](/1803_OpenCV_Core_Interop)

## 5 SIMD 与 Universal Intrinsics 框架

  - 设计与分层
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

## 7 性能分析方法

  - 分析工具
      - [x] [perf 与火焰图
        定位热点](https://junxnone.github.io/opt/#/0099_Tools_Linux_FlameGraph)
      - [x] [VTune 与
        微架构分析](https://junxnone.github.io/opt/#/0058_Tools_Vtune_AT_Microarchitecture)
      - [x] [Valgrind cachegrind 与
        访存分析](https://junxnone.github.io/opt/#/0102_Tools_Valgrind)
      - [x] [性能分析工具：perf、VTune、Valgrind 与 OpenCV
        trace](/1804_OpenCV_Profile_Tools)
  - 分析方法
      - [x] [性能分析方法：Roofline、微基准与收益验证](/1805_OpenCV_Profile_Method)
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
      - [x] [滤波内部：FilterEngine、filter2D
        与边界处理](/1806_OpenCV_ImgProc_Filter)
  - 变换
      - [x] [图像插值](/1640_Media_Image_Interpolation)
      - [x] [几何变换内部：resize、warpAffine、remap
        与定点插值表](/1807_OpenCV_ImgProc_Warp)
      - [x] [图像金字塔](/1641_Media_Image_Pyramid)
  - 颜色与点运算
      - [x] [颜色与点运算：cvtColor、LUT 与
        convertScaleAbs](/1808_OpenCV_ImgProc_ColorLUT)
      - [x] [二值化](/0330_OpenCV_IP_misc_BIN)
      - [x] [CLAHE](/0341_OpenCV_CLAHE)
  - 形态学与统计
      - [x] [膨胀腐蚀](/0344_OpenCV_IP_Filter_morphology)
      - [x] [形态学、直方图与积分图的优化](/1809_OpenCV_ImgProc_Morph)
      - [x] [distanceTransform](/0346_OpenCV_IP_misc_distanceTransform)
  - 形状与分析
      - [x] [Contours](/0343_OpenCV_IP_shape_Contours)
      - [x] [连通域分析](/1650_CV_ConnectedComponents)
      - [x] [形状分析内部：findContours、矩、凸包与轮廓特征](/1810_OpenCV_ImgProc_Shape)
  - 频域
      - [x] [频域滤波器](/1651_CV_FrequencyFilter)

## 9 特征 匹配与几何

  - 特征点
      - [x] [Harris Corner](/0067_CV_Feature_Harris)
      - [x] [SIFT](/0069_CV_Feature_SIFT)
      - [x] [FAST BRIEF 与 ORB](/1654_CV_Feature_ORB)
      - [x] [BRISK](/0348_OpenCV_Brisk)
      - [x] [特征点内部：FAST、ORB、SIFT 与 Feature2D
        接口](/1811_OpenCV_Features_Detector)
  - 匹配
      - [x] [特征匹配](/1656_CV_Matching)
      - [x] [匹配内部：BFMatcher、FLANN 与 matchTemplate 的 FFT
        实现](/1812_OpenCV_Features_Matcher)
      - [x] [模板匹配](/0433_OpenCV_IP_MatchTemplate)
  - 几何估计
      - [x] [单应性估计与分解](/1657_CV_Geometry_Homography)
      - [x] [几何估计内部：RANSAC、USAC 与
        Levenberg-Marquardt](/1813_OpenCV_Geometry_RANSAC)
      - [x] [对极几何与三角化](/1658_CV_Geometry_Epipolar)
  - 精度
      - [x] [亚像素角点](/1721_CV_Subpixel)

## 10 calib3d 标定与三维

  - 相机标定
      - [x] [Calibration 标定](/0787_Media_Image_Camera_Calibration)
      - [x] [镜头畸变与去畸变](/1644_Media_Image_Camera_Distortion)
      - [x] [标定精度评估](/1646_Media_Image_Camera_Calibration_Accuracy)
      - [x]
        [相机标定内部：calibrateCamera、棋盘格检测与鱼眼模型](/1814_OpenCV_Calib_Camera)
  - 位姿
      - [x] [位姿估计内部：solvePnP 各算法与 RANSAC 重投影](/1815_OpenCV_Calib_PnP)
      - [x] [手眼标定](/1645_Media_Image_Camera_HandEye)
  - 立体
      - [x] [双目视差与 SGM](/1725_3D_Camera_Stereo_Disparity)
      - [x] [立体视觉内部：StereoBM、StereoSGBM 与
        stereoRectify](/1816_OpenCV_Calib_Stereo)
  - 测量
      - [x] [视觉测量 像素当量与不确定度](/1722_CV_Measurement)

## 11 video objdetect photo stitching 等其他模块

  - video 模块
      - [x] [光流](/0559_CV_OpticalFlow)
      - [x] [光流内部：calcOpticalFlowPyrLK 与
        Farneback](/1817_OpenCV_Video_OpticalFlow)
      - [x] [背景建模与运动检测](/1660_CV_Motion_Background)
      - [x] [相关滤波跟踪 KCF 与 CSRT](/1661_CV_Tracking_Correlation)
  - objdetect 模块
      - [x] [经典检测器：Haar 与 LBP
        级联、HOGDescriptor](/1818_OpenCV_ObjDetect_Cascade)
      - [x] [HOGDescriptor 的实现与优化](/1655_CV_Feature_HOG)
      - [x] [标记与人脸：QRCodeDetector、ArUco 与
        FaceDetectorYN](/1819_OpenCV_ObjDetect_Marker)
  - photo 模块
      - [x] [去噪 inpaint 与 HDR 的实现](/1639_Media_Image_HDR)
  - stitching 模块
      - [x] [图像拼接](/1659_CV_Stitching)
      - [x] [计算摄影与拼接：photo 模块与 Stitcher
        流水线](/1820_OpenCV_Photo_Stitching)
  - 分割
      - [x] [分水岭](/1662_CV_Segmentation_Watershed)
      - [x] [GrabCut](/1663_CV_Segmentation_GrabCut)

## 12 imgcodecs videoio highgui IO 模块

  - imgcodecs
      - [x] [Image](/0361_OpenCV_IO_Image)
      - [x] [Image Format](/0782_Media_Image_Format)
      - [x] [JPEG 压缩](/1637_Media_Image_Compression_JPEG)
      - [x] [PNG 压缩](/1638_Media_Image_Compression_PNG)
      - [x] [imgcodecs：编解码器选择、imread
        参数、新增格式与安全](/1821_OpenCV_ImgCodecs_Codec)
  - videoio
      - [x] [Video](/0352_OpenCV_IO_Video)
      - [x] [RTSP Camera](/0351_OpenCV_IO_RTSPCamera)
      - [x] [videoio 后端：选择、优先级、插件与新增后端](/1822_OpenCV_VideoIO_Backend)
      - [x] [VideoCapture 与
        VideoWriter：属性、编码器与硬件加速](/1823_OpenCV_VideoIO_Property)
      - [x] [硬件编解码](/0772_Media_Video_HWCodec)
      - [x] [FFmpeg](/0774_Media_Tools_FFmpeg)
      - [x] [GStreamer](/0109_Media_Tools_GStreamer)
  - highgui
      - [x] [highgui：窗口后端、GTK Qt Win32
        与无头环境](/1824_OpenCV_HighGUI_Backend)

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
      - [x] [CUDA 模块：cv::cuda 组成、GpuMat Stream Event 与
        cudev](/1825_OpenCV_CUDA_Module)
      - [x] [CUDA 算子：实现解析、多流与统一内存、优化与 PyTorch
        互操作](/1826_OpenCV_CUDA_Kernel)
      - [x] [CUDA 算子的优化 访存合并 与
        共享内存](https://junxnone.github.io/opt/#/0177_GPU_CUDA_SharedMemory)
  - 其他后端
      - [x] [其他加速后端：Vulkan、CANN、TIM-VX
        与后端选择原则](/1827_OpenCV_Accel_Backend)

## 15 G-API 图执行框架

  - 入门
      - [x] [G-API](/0439_OpenCV_GAPI)
      - [x] [G-API 内部：图表达、图编译、后端与 Fluid](/1828_OpenCV_GAPI_Graph)
  - 扩展
      - [x] [G-API 扩展：自定义 kernel 与后端、流水线并行](/1829_OpenCV_GAPI_Extend)

## 16 DNN 引擎

  - 使用
      - [x] [OpenCV DNN 模块](/1755_OpenCV_DNN)
      - [x] [NMS Soft-NMS 与 WBF](/1692_ML_Tasks_Image_Detection_NMS)
  - 引擎架构
      - [x] [DNN 引擎架构：Net Layer Blob、新旧引擎与
        importer](/1830_OpenCV_DNN_Architecture)
  - 算子与图优化
      - [x] [DNN 层开发：ONNX 算子、新增层、融合、卷积优化与动态形状](/1831_OpenCV_DNN_Layer)
  - 后端
      - [x] [DNN 后端接入：OpenCV CPU OpenCL CUDA、OpenVINO 子图与 INT8
        量化](/1832_OpenCV_DNN_Backend)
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
      - [x] [Python 绑定：架构、gen2、hdr\_parser 与 numpy
        共享内存](/1833_OpenCV_Binding_Python)
      - [x] [Python 绑定开发：暴露新 API、GIL
        与引用语义、类型存根](/1834_OpenCV_Binding_PythonDev)
  - 其他语言
      - [x] [其他语言绑定：Java 与 Android JNI、JavaScript 与 WebAssembly、C
        API](/1835_OpenCV_Binding_Others)
  - 文档
      - [x] [Doxygen
        文档注释规范](https://junxnone.github.io/xwiki/#/0563_Doc_Tools_Doxygen)
      - [x] [文档开发：Doxygen 注释规范与教程示例编写](/1836_OpenCV_Doc_Writing)

## 19 参与社区贡献

  - 贡献流程
      - [x] [贡献流程：issue、PR、性能优化 PR 与许可证](/1837_OpenCV_Contrib_Process)
  - 路线
      - [x] [社区路线：5.x 方向、跟踪上游与入门贡献点](/1838_OpenCV_Contrib_Roadmap)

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
