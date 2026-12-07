-----

| Title     | CV RoadMap                                            |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-11-30T06:37:44Z`                                |
| Updated @ | `2026-12-07T14:07:14Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/857) |

-----

# [CV RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/aiwiki/0857_CV_RoadMap.md&base=https://junxnone.github.io/aiwiki/%23)

## 1 入门与全局

  - 总览
      - [x] [CV 计算机视觉](/0371_CV)
      - [x] [CV Tools](/0063_CV_Tools)
      - [x] [Image Tasks 总览](/0420_ML_Tasks_Image)
      - [ ] 任务输入输出对照表
      - [ ] 各任务的典型指标
      - [ ] 任务与数据集对应关系
      - [ ] 任务选型决策树
  - 技术演进史
      - [ ] 手工特征时代 SIFT 与 HOG
      - [ ] CNN 时代 AlexNet 到 ResNet
      - [ ] 检测与分割时代 R-CNN 到 YOLO
      - [ ] Transformer 与基础模型
  - 实践项目
      - [ ] 入门项目 手写数字与猫狗分类
      - [ ] 进阶项目 目标检测落地
      - [ ] 工业项目 缺陷检测
      - [ ] 论文复现与消融实验方法
  - 数学与信号基础
      - [x] [采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)
      - [x] [滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)
      - [x]
        [刚体变换与齐次坐标](https://junxnone.github.io/math/#/0136_线性代数_线性变换_刚体变换与齐次坐标)
      - [x] [Math
        RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)
      - [ ] 卷积与互相关的区别
      - [ ] 卷积的可分离性
      - [ ] 二维 DFT 与频谱解读
      - [ ] 频域滤波与空域滤波的等价关系
      - [ ] 齐次坐标与射影变换
      - [ ] 消失点与无穷远点

## 2 图像基础

  - 图像表示
      - [x] [Media 总览](/0417_Media)
      - [x] [2D 图像](/0035_Media_Image_2DImage)
      - [x] [Image Format](/0782_Media_Image_Format)
      - [x] [直方图](/0342_Media_Image_Histogram)
  - 图像压缩
      - [ ] JPEG 的 DCT 与量化
      - [ ] 块效应与压缩伪影
      - [ ] PNG 无损压缩与滤波
      - [ ] 压缩伪影对模型精度的影响
  - 动态范围
      - [ ] 位深与动态范围
      - [ ] HDR 合成与色调映射
  - 色彩
      - [x] [Color 总览](/0126_Media_Image_Color)
      - [x] [色彩模型](/0125_Media_Image_Color_Model)
      - [x] [YUV](/0121_Media_Image_Color_Model_YUV)
      - [x] [色彩空间](/0041_Media_Image_Color_Space)
      - [x] [色彩空间转换](/0120_Media_Image_Color_Space_Transform)
      - [x] [Gamma](/0783_Media_Image_Color_Gamma)
      - [x] [色域](/0124_Media_Image_Color_Gamut)
  - 几何变换与重采样
      - [x] [Resize](/0347_Media_Image_Resize)
      - [x] [最近邻插值](/0397_CV_NearestNeighborInterpolation)
      - [x] [Affine 仿射变换](/0786_Media_Image_Affine)
      - [x] [透视变换](/0345_Media_Image_PT)
      - [ ] 双线性插值公式
      - [ ] 双三次插值
      - [ ] 缩放中的抗混叠
      - [ ] 插值方式对模型精度的影响
      - [ ] 高斯金字塔
      - [ ] 拉普拉斯金字塔
      - [ ] 多尺度处理与检测

## 3 成像与相机

  - 成像系统
      - [x] [Camera 总览](/0107_Media_Image_Camera)
      - [x] [Sensor](/0788_Media_Image_Camera_Sensor)
      - [x] [Exposure](/0789_Media_Image_Camera_Exposure)
      - [x] [Bayer](/0784_Media_Image_Bayer)
      - [x] [ISP](/0785_Media_Image_ISP)
      - [x] [像素格式](/0119_Media_Image_Camera_PixelFormat)
      - [ ] 焦距与视场角计算
      - [ ] 光圈与景深
      - [ ] 镜头分辨率与传感器匹配
      - [ ] 远心镜头
      - [ ] 光源类型 环形 条形 同轴
      - [ ] 明场与暗场照明
      - [ ] 频闪与相机同步
  - 工业相机
      - [x] [GenICam](/0106_Media_Image_Camera_GenICam)
      - [x] [Aravis](/0108_Media_Image_Camera_GenICam_Aravis)
      - [x] [低延迟](/0037_Media_Image_Camera_LowLatency)
      - [x] [定拍 vs 飞拍](/0038_Media_Image_Camera_定拍飞拍)
  - 相机模型与标定
      - [x] [Calibration 标定](/0787_Media_Image_Camera_Calibration)
      - [x] [相机内参](/0547_Media_Image_Camera_相机内参)
      - [x] [相机坐标系](/0548_Media_Image_Camera_相机坐标系)
      - [ ] 径向与切向畸变模型
      - [ ] 畸变标定与去畸变
      - [ ] 鱼眼相机模型
      - [ ] eye-in-hand 与 eye-to-hand
      - [ ] AX=XB 求解
      - [ ] 标定精度评估

## 4 传统图像处理

  - 点运算与增强
      - [x] [二值化](/0099_CV_BIN)
      - [x] [直方图均衡](/0100_CV_HE)
      - [x] [CLAHE](/0341_OpenCV_CLAHE)
      - [x] [Gamma 校正](/0783_Media_Image_Color_Gamma)
      - [ ] 线性变换与对比度拉伸
      - [ ] 自动曝光与白平衡
  - 空间滤波
      - [x] [Image Filtering](/0363_OpenCV_IP_Filter)
      - [x] [GaussianBlur](/0320_OpenCV_IP_Filter_GaussianBlur)
      - [x] [双边滤波](/0317_OpenCV_IP_Filter_bilateralFilter)
      - [x] [medianBlur](/0442_OpenCV_IP_Filter_medianBlur)
      - [x] [Sobel](/0443_OpenCV_IP_Filter_Sobel)
      - [ ] 常见噪声模型 高斯 椒盐 泊松
      - [ ] 非局部均值 NLM
      - [ ] BM3D
  - 形态学与轮廓
      - [x] [膨胀腐蚀](/0344_OpenCV_IP_Filter_morphology)
      - [x] [distanceTransform](/0346_OpenCV_IP_misc_distanceTransform)
      - [x] [Contours](/0343_OpenCV_IP_shape_Contours)
      - [ ] 连通域标记算法
      - [ ] 连通域统计与过滤
  - 边缘
      - [x] [边缘](/0065_CV_Edge)
      - [x] [Canny](/0101_CV_Edge_Canny)
      - [x] [结构张量](/0070_CV_StructureTensor)
  - 频域
      - [ ] 低通 高通与带阻滤波
      - [ ] 陷波滤波去周期噪声
      - [ ] 小波分解与多分辨率
      - [ ] 小波去噪

## 5 特征与传统视觉任务

  - 局部特征
      - [x] [图像特征](/0064_CV_Feature)
      - [x] [Moravec Corner](/0066_CV_Feature_Moravec)
      - [x] [Harris Corner](/0067_CV_Feature_Harris)
      - [x] [Blob Detection](/0068_CV_Blob)
      - [x] [SIFT](/0069_CV_Feature_SIFT)
      - [ ] FAST 角点
      - [ ] SURF
      - [ ] BRIEF 二进制描述子
      - [ ] ORB 旋转不变与尺度不变
      - [ ] HOG 特征计算
      - [ ] HOG 与 SVM 行人检测
  - 匹配与几何
      - [x] [BRISK 特征匹配](/0348_OpenCV_Brisk)
      - [x] [模板匹配](/0433_OpenCV_IP_MatchTemplate)
      - [x] [霍夫变换](/0071_CV_HoughTransform)
      - [ ] 暴力匹配
      - [x] [FLANN](/0122_ML_NNS_KDTree_FLANN)
      - [ ] Lowe ratio test
      - [ ] RANSAC 估计单应性
      - [ ] 单应性分解
      - [ ] 本质矩阵与基础矩阵
      - [ ] 八点法
      - [ ] 三角化
      - [ ] 特征配准与曝光补偿
      - [ ] 融合与接缝处理
  - 运动分析
      - [x] [光流](/0559_CV_OpticalFlow)
      - [x] [运动侦测](/0243_ML_Tasks_MD)
      - [ ] 帧差法
      - [ ] 高斯混合 MOG2
      - [ ] 前景后处理
      - [ ] 相关滤波原理
      - [ ] KCF 与 CSRT
      - [ ] OTB 评测
  - 传统分割与识别
      - [x] [传统图像分割](/0158_CV_TIS)
      - [x] [传统 OCR](/0199_CV_TOCR)
      - [ ] 分水岭算法
      - [ ] GrabCut 与图割
      - [ ] 视觉词袋 BoW
      - [ ] BoW 与 SVM 分类流程

## 6 OpenCV 实战

  - 基础
      - [x] [OpenCV](/0105_OpenCV)
      - [x] [读写总览](/0426_OpenCV_IO)
      - [x] [Image](/0361_OpenCV_IO_Image)
      - [x] [Mat](/0473_OpenCV_IO_Mat)
      - [x] [Video](/0352_OpenCV_IO_Video)
      - [x] [RTSP Camera](/0351_OpenCV_IO_RTSPCamera)
      - [x] [Core 总览](/0425_OpenCV_Core)
      - [x] [OpenCV.js](/0339_OpenCV_js)
      - [x] [Debug OpenCV](/0434_OpenCV_Debug)
  - 模块
      - [x] [Image Processing 总览](/0316_OpenCV_IP)
      - [x] [UseCase 总览](/0362_OpenCV_UC)
      - [ ] Mat 与 ndarray 内存共享
      - [ ] 通道顺序 BGR 与 RGB 陷阱
  - 性能优化
      - [x] [CPU Optimizations](/0438_OpenCV_CPUOpt)
      - [x] [HAL Universal Intrinsics](/0435_OpenCV_HAL)
      - [x] [OpenCV with IPP](/0430_OpenCV_IPP)
      - [x] [OpenCV with OpenCL](/0432_OpenCV_OpenCL)
      - [x] [TAPI](/0436_OpenCV_TAPI)
      - [x] [parallel\_for\_](/0437_OpenCV_ParallelFor)
      - [x] [G-API](/0439_OpenCV_GAPI)
      - [x] [Performance Test](/0431_OpenCV_PerfTest)

## 7 视觉深度学习基础

  - CNN 基础
      - [x] [Convolution](/0009_ML_Op_Convolution)
      - [x] [Pooling](/0268_ML_Op_Pooling)
      - [x] [Global Average Pooling](/0267_ML_Op_Pooling_GAP)
      - [x] [BatchNorm](/0614_ML_Op_Norm_BatchNorm)
      - [ ] 感受野计算
      - [ ] 有效感受野
      - [ ] 空洞卷积
      - [ ] 深度可分离卷积
      - [ ] 转置卷积与上采样
      - [ ] 可变形卷积
  - 经典 CNN
      - [x] [分类网络总览](/0061_ML_Tasks_Image_Classification)
      - [x] [分类网络 History](/0166_ML_Tasks_Image_Classification_History)
      - [x] [LeNet](/0024_ML_Tasks_Image_Classification_LeNet)
      - [x] [AlexNet](/0027_ML_Tasks_Image_Classification_AlexNet)
      - [x] [VGGNet](/0146_ML_Tasks_Image_Classification_VGGNet)
      - [x] [Inception](/0049_ML_Tasks_Image_Classification_Inception)
      - [x] [ResNet](/0051_ML_Tasks_Image_Classification_ResNet)
      - [x] [DenseNet](/0799_ML_Tasks_Image_Classification_DenseNet)
      - [x] [SENet](/0800_ML_Tasks_Image_Classification_SENet)
      - [x]
        [EfficientNet](/0801_ML_Tasks_Image_Classification_EfficientNet)
      - [ ] ConvNeXt 设计演进
  - 轻量网络
      - [x] [MobileNet](/0045_ML_Tasks_Image_Classification_MobileNet)
      - [x] [Xception](/0050_ML_Tasks_Image_Classification_Xception)
      - [x] [CSPNet](/0385_paper_CSPNet)
      - [ ] 通道混洗与分组卷积
      - [ ] Ghost 模块
  - Vision Transformer
      - [x] [Vision Transformer 总览](/0226_ML_Transformer_Vision)
      - [x] [ViT](/0223_ML_Transformer_ViT)
      - [x] [DeiT](/0253_ML_Transformer_DeiT)
      - [x] [T2T-ViT](/0227_ML_Transformer_T2TViT)
      - [ ] 窗口注意力与移位窗口
      - [ ] 层级特征与下游任务
      - [ ] 状态空间模型用于视觉
  - 训练与迁移
      - [x] [损失函数](/0281_ML_Arch_Func_LossFunction)
      - [x] [数据增强 AutoAugment](/0256_ML_PreP_DataAug_AutoAugment)
      - [ ] 预训练权重加载与冻结策略
      - [ ] 分层学习率
      - [ ] 小数据集微调
      - [ ] 对比学习 SimCLR 与 MoCo
      - [ ] MAE 掩码重建
      - [ ] DINO 与 DINOv2
      - [ ] timm 与 torchvision 模型库
      - [ ] 线性探测与特征提取

## 8 目标检测

  - 两阶段
      - [x] [检测总览](/0152_ML_Tasks_Image_Detection)
      - [x] [RCNN](/0057_ML_Tasks_Image_Detection_RCNN)
      - [x] [Fast RCNN](/0058_ML_Tasks_Image_Detection_FastRCNN)
      - [x] [Faster RCNN](/0059_ML_Tasks_Image_Detection_FasterRCNN)
      - [x] [RCNN 系列对比](/0060_ML_Tasks_Image_Detection_RCNNs)
      - [x] [FPN](/0803_ML_Tasks_Image_Detection_FPN)
  - 单阶段
      - [x] [SSD](/0802_ML_Tasks_Image_Detection_SSD)
      - [x] [RetinaNet](/0804_ML_Tasks_Image_Detection_RetinaNet)
      - [x] [YOLO 系列](/0053_ML_Tasks_Image_Detection_YOLO)
      - [x] [YOLO V1](/0054_ML_Tasks_Image_Detection_YOLO_V1)
      - [x] [YOLO V2](/0055_ML_Tasks_Image_Detection_YOLO_V2)
      - [x] [YOLO V3](/0056_ML_Tasks_Image_Detection_YOLO_V3)
      - [x] [YOLO V5](/0379_ML_Tasks_Image_Detection_YOLO_V5)
      - [x] [YOLO tiny](/0052_ML_Tasks_Image_Detection_YOLO_tiny)
      - [ ] Ultralytics 训练流程
      - [ ] 解耦头与 Anchor-Free
      - [ ] 训练技巧与数据格式
      - [ ] YOLOv9 与 YOLOv10 差异
      - [ ] YOLO11 与 NMS-free
  - Anchor-Free 与 DETR
      - [ ] FCOS
      - [ ] CenterNet
      - [x] [DETR](/0165_paper_DETR)
      - [x] [Deformable DETR](/0484_paper_DeformableDETR)
      - [x] [DINO](/0483_paper_DINO)
      - [ ] RT-DETR 实时 DETR
  - 开放词汇检测
      - [x] [GLIP](/0463_LM_VLM_GLIP)
      - [x] [Grounding DINO](/0464_paper_GroundingDINO)
      - [x] [YOLO-World](/0465_paper_YOLOWorld)
      - [ ] OWL-ViT 开放词汇检测
  - 检测要素
      - [x] [检测 Loss](/0805_ML_Tasks_Image_Detection_Loss)
      - [x] [BBox Format](/0488_Datasets_Image2D_Detection_BBox)
      - [x] [IoU](/0383_ML_Metrics_Detection_IoU)
      - [x] [GIoU](/0232_ML_Metrics_Detection_GIoU)
      - [ ] 切片推理 SAHI
      - [ ] 高分辨率输入与多尺度
      - [ ] 小目标的特征金字塔改进
      - [ ] 旋转框表示
      - [ ] 旋转 IoU 与损失
      - [ ] Anchor 设计与聚类
      - [ ] NMS 与 Soft-NMS
      - [ ] WBF 加权框融合

## 9 图像分割

  - 语义分割
      - [x] [分割总览](/0159_ML_Tasks_Image_Segmentation)
      - [x] [FCN](/0160_ML_Tasks_Image_Segmentation_FCN)
      - [x] [UNet](/0161_ML_Tasks_Image_Segmentation_UNet)
      - [x] [Deeplab](/0162_ML_Tasks_Image_Segmentation_Deeplab)
      - [x] [PSPNet](/0806_ML_Tasks_Image_Segmentation_PSPNet)
      - [x] [Dice Loss](/0283_ML_Arch_Func_LossFunction_DiceLoss)
  - 实例分割
      - [x] [实例分割](/0167_ML_Tasks_Image_Segmentation_Instance)
      - [x] [MaskRCNN](/0163_ML_Tasks_Image_Segmentation_MaskRCNN)
      - [x] [Mask Scoring
        RCNN](/0164_ML_Tasks_Image_Segmentation_MSRCNN)
      - [x] [IS-Net](/0734_paper_ISNet)
      - [ ] Mask2Former 统一分割架构
      - [x] [全景分割 PQ 指标](/0713_ML_Metrics_Segmentation_PQ)
      - [ ] 全景分割任务与方法
  - 基础模型
      - [x] [SAM](/0414_LM_VLM_SAM)
      - [ ] SAM 2 视频分割
      - [ ] 提示词与记忆机制
      - [ ] Trimap 抠图
      - [ ] 无 Trimap 抠图
  - 评估
      - [x] [分割指标](/0231_ML_Metrics_Segmentation)

## 10 识别 检索与人脸

  - 图像检索
      - [x] [检索总览](/0278_ML_Tasks_Image_Retrieval)
      - [x] [CBIR](/0155_ML_Tasks_Image_Retrieval_CBIR)
      - [x] [Siamese
        Network](/0153_ML_Tasks_Image_Retrieval_CBIR_SiameseNetwork)
      - [x] [Triplet
        Network](/0156_ML_Tasks_Image_Retrieval_CBIR_TripletNetwork)
      - [x] [VLAD](/0154_ML_Tasks_Image_Retrieval_CBIR_VLAD)
      - [x] [ArcFace](/0807_ML_Tasks_Image_Retrieval_ArcFace)
      - [x] [ANN 近似最近邻](/0103_ML_NNS_ANN)
      - [x] [HNSW](/0334_ML_NNS_ANN_HNSW)
      - [ ] IVF 倒排索引
      - [ ] 乘积量化 PQ
      - [ ] FAISS 使用
  - 人脸与行人
      - [x] [人脸数据集](/0238_Datasets_Image2D_Face)
      - [ ] MTCNN 与 RetinaFace
      - [ ] 人脸对齐
      - [ ] 检测 对齐 特征 比对流程
      - [ ] 阈值选择与 ROC
      - [ ] ReID 基线与损失
      - [ ] 跨相机域差异
  - 细粒度与长尾
      - [ ] 局部定位与注意力
      - [ ] 重采样与重加权
      - [ ] 长尾损失函数
      - [ ] 原型网络
      - [ ] 基于 CLIP 的少样本

## 11 跟踪 姿态与其他任务

  - 深度学习多目标与单目标跟踪
      - [ ] SORT 与卡尔曼滤波
      - [ ] DeepSORT 外观特征
      - [ ] ByteTrack 低分框关联
      - [ ] 孪生网络跟踪 SiamFC
      - [ ] Transformer 跟踪
  - 视频理解
      - [ ] 双流网络与 3D 卷积
      - [ ] 视频 Transformer
      - [ ] 动作提议与定位
  - 人体与关键点
      - [x] [关键点数据集](/0248_Datasets_Image2D_KeyPoint)
      - [ ] 自顶向下与自底向上
      - [ ] 热图回归 HRNet
      - [x] [关键点指标 OKS](/0717_ML_Metrics_Keypoint)
      - [ ] 手部关键点检测
  - 低层视觉
      - [x] [高光去除](/0540_ML_Tasks_Image_SHR)
      - [x] [Uformer](/0539_paper_Uformer)
      - [x] [LaMa 图像修复](/0404_LM_VLM_LaMa)
      - [ ] SRCNN 到 ESRGAN
      - [ ] 真实场景超分
      - [ ] 深度去噪
      - [ ] 运动模糊与去模糊
      - [ ] Retinex 与深度低光增强
  - 深度与光流估计
      - [ ] 相对深度与绝对深度
      - [ ] Depth Anything
      - [ ] FlowNet 与 RAFT

## 12 OCR 与文档

  - OCR 总览
      - [x] [OCR 总览](/0200_ML_Tasks_Image_OCR)
      - [x] [传统 OCR](/0199_CV_TOCR)
      - [x] [OCR Metrics](/0190_ML_Tasks_Image_OCR_Metrics)
  - 文本检测
      - [x] [CTPN](/0197_ML_Tasks_Image_OCR_CTPN)
      - [x] [EAST](/0193_ML_Tasks_Image_OCR_EAST)
      - [x] [DBNet](/0778_ML_Tasks_Image_OCR_DBNet)
  - 文本识别
      - [x] [CRNN](/0196_ML_Tasks_Image_OCR_CRNN)
      - [x] [CTC](/0189_ML_Tasks_Image_OCR_CTC)
      - [x] [SVTR](/0779_ML_Tasks_Image_OCR_SVTR)
      - [x] [TrOCR](/0780_ML_Tasks_Image_OCR_TrOCR)
      - [x] [Donut](/0781_ML_Tasks_Image_OCR_Donut)
      - [x] [DeepSeek-OCR](/0790_ML_Tasks_Image_OCR_DeepSeekOCR)
  - 工具与工程
      - [x] [PaddleOCR](/0791_ML_Tasks_Image_OCR_PaddleOCR)
      - [x] [Tesseract](/0792_ML_Tasks_Image_OCR_Tesseract)
      - [x] [OCR 数据增强](/0203_ML_Tasks_Image_OCR_Augmentation)
  - 文档解析
      - [ ] 版面检测
      - [ ] 表格结构识别
      - [ ] 公式识别
      - [ ] 文档解析流水线

## 13 视觉异常检测与工业视觉

  - 异常检测
      - [x] [Image Anomaly Detection](/0277_ML_Tasks_Image_Anomaly)
      - [x] [MVTec](/0323_ML_Tasks_Image_Anomaly_MVTec)
      - [x] [算法落地实践](/0521_ML_Tasks_Image_Anomaly_Pipeline)
      - [x] [anomalib](/0321_Tools_anomalib)
      - [x] [异常检测指标](/0711_ML_Metrics_Anomaly)
      - [x] [PaDiM](/0322_paper_PaDiM)
      - [x] [PatchCore](/0535_paper_PatchCore)
      - [x] [STFPM](/0324_paper_STFPM)
      - [x] [Reverse Distillation](/0749_paper_ReverseDistillation)
      - [x] [EfficientAD](/0748_paper_EfficientAD)
      - [x] [FastFlow](/0736_paper_FastFlow)
      - [x] [DRAEM](/0744_paper_DRAEM)
      - [x] [WinCLIP](/0468_paper_WinCLIP)
      - [x] [异常缺陷生成](/0517_ML_Tasks_Image_Anomaly_Synthesis)
  - 工业视觉系统
      - [x] [缺陷数据集](/0245_Datasets_Image2D_Defect)
      - [x] [缺陷图片生成](/0403_x_DefectGen)
      - [ ] 需求与节拍分析
      - [ ] 视野与精度计算
      - [ ] 相机镜头光源选型流程
      - [ ] 数据采集与标注规范
      - [ ] 漏检率与误检率验收指标
      - [ ] 上线后数据漂移监控
      - [ ] 亚像素边缘
      - [ ] 标定板与像素当量
      - [ ] 测量不确定度
  - 更多方法
      - [x] [更多方法见 AI RoadMap](/0855_RoadMap)

## 14 3D 视觉

  - 基础
      - [x] [3D 总览](/0076_3D)
      - [x] [3D 图像](/0039_Media_Image_3DImage)
      - [x] [旋转矩阵](/0234_3D_Cloud_RM)
      - [ ] 欧拉角与万向锁
      - [ ] 四元数与旋转插值
  - 3D 相机
      - [x] [3D Camera](/0040_3D_Camera)
      - [x] [双目](/0307_3D_Camera_双目)
      - [x] [结构光](/0308_3D_Camera_结构光)
      - [ ] ToF 原理与多径干扰
      - [ ] 视差与深度关系
      - [ ] SGM 半全局匹配
  - 点云
      - [x] [点云总览](/0423_3D_Cloud)
      - [x] [降采样](/0285_3D_Cloud_Sampling)
      - [x] [离群点移除](/0287_3D_Cloud_SOR)
      - [x] [特征描述子总览](/0424_3D_Cloud_Features)
      - [x] [FPFH](/0299_3D_Cloud_Features_FPFH)
      - [ ] PCA 法向量估计
      - [ ] 法向量朝向一致性
  - 配准与重建
      - [x] [配准总览](/0235_3D_Algos_Registration)
      - [x] [RANSAC](/0595_3D_Algos_Registration_RANSAC)
      - [x] [ICP](/0086_3D_Algos_Registration_ICP)
      - [x] [3D 重建](/0305_3D_Algos_Reconstruction)
      - [ ] 增量式 SfM
      - [ ] COLMAP 使用
      - [ ] 视觉里程计
      - [ ] 回环检测与后端优化
      - [ ] ORB-SLAM
      - [ ] NeRF 体渲染原理
      - [ ] NeRF 加速
      - [ ] 3DGS 表示与渲染
      - [ ] 3DGS 训练流程
  - 3D 深度学习与位姿
      - [x] [3D 深度学习综述](/0233_3D_DL)
      - [x] [PointNet++](/0541_paper_PointNet)
      - [x] [FoundationStereo](/0542_paper_FoundationStereo)
      - [x] [FoundationPose](/0549_paper_FoundationPose)
      - [x] [SAM-6D](/0545_paper_sam6d)
      - [ ] PointPillars
      - [ ] 体素与 BEV 检测
  - 工具
      - [x] [PCL](/0077_3D_Tools_PCL)
      - [ ] Open3D 基础操作
      - [ ] Open3D 配准与重建

## 15 视频 多模态与生成

  - 视频
      - [x] [Video 总览](/0036_Media_Video)
      - [x] [Video Codec](/0770_Media_Video_Codec)
      - [x] [硬件编解码](/0772_Media_Video_HWCodec)
      - [x] [Video Streaming](/0771_Media_Video_Streaming)
      - [x] [FFmpeg](/0774_Media_Tools_FFmpeg)
      - [x] [GStreamer](/0109_Media_Tools_GStreamer)
      - [ ] RTSP 与 RTP 协议
      - [ ] WebRTC 低延迟传输
      - [ ] DeepStream 流水线
      - [ ] DL Streamer 流水线
      - [ ] 多路视频吞吐优化
  - 视觉语言模型
      - [x] [VLM 总览](/0506_LM_VLM)
      - [x] [CLIP](/0448_paper_CLIP)
      - [x] [CLIP Finetune](/0487_paper_CLIP_Finetune)
      - [x] [LLaVA](/1117_LM_VLM_LLaVA)
      - [ ] 视觉编码器与投影层
      - [ ] 文档 VQA
      - [ ] 图表理解
  - 生成
      - [x] [Diffusion Model](/0512_x_DM)
      - [x] [Stable Diffusion](/0402_LM_VLM_StableDiffusion)
      - [x] [Latent Space](/0455_LM_VLM_LatentSpace)
      - [ ] GAN 基础
      - [x] [VAE](/1136_LM_Diffusion_VAE)
      - [x] [ControlNet](/0407_paper_ControlNet)
      - [x] [LoRA](/0406_LM_FT_LoRA)
      - [ ] 视频扩散模型

## 16 数据 标注与评估

  - 数据集
      - [x] [Datasets 总览](/0017_Datasets)
      - [x] [图像数据集](/0018_Datasets_Image2D)
      - [x] [ImageNet](/0031_Datasets_Image2D_Classification_ImageNet)
      - [x] [COCO](/0247_Datasets_Image2D_COCO)
      - [x] [PascalVOC](/0092_Datasets_Image2D_PascalVOC)
      - [x] [Cityscapes](/0093_Datasets_Image2D_Segmentation_Cityscapes)
      - [x] [LVIS](/0094_Datasets_Image2D_Segmentation_LVIS)
      - [x] [3D 数据集](/0087_Datasets_3D)
  - 标注
      - [x] [标注工具总览](/0006_Tools_Label)
      - [x] [CVAT](/0073_Tools_Label_CVAT)
      - [x] [Labelme](/0074_Tools_Label_Labelme)
      - [x] [LabelImg](/0250_Tools_Label_LabelImg)
      - [ ] SAM 辅助分割标注
      - [ ] 模型预标注与人工校正
      - [ ] 标注规范与审核
      - [ ] 标注一致性度量
      - [ ] 三种格式对比
      - [ ] 格式转换脚本
  - 指标
      - [x] [指标总览](/0138_ML_Metrics)
      - [x] [分类指标](/0137_ML_Metrics_Classification)
      - [x] [检测指标 AP mAP](/0382_ML_Metrics_Detection_APmAPAR)
      - [x] [COCO 指标](/0384_ML_Metrics_Detection_COCO)
      - [x] [分割指标](/0231_ML_Metrics_Segmentation)
      - [ ] MOTA 与 MOTP
      - [ ] IDF1 与 HOTA
      - [ ] PSNR 与 SSIM
      - [ ] LPIPS 与 FID
  - 数据增强
      - [x] [AutoAugment](/0256_ML_PreP_DataAug_AutoAugment)
      - [ ] 翻转 旋转 裁剪
      - [ ] 色彩抖动与噪声
      - [ ] 增强对标注框的同步变换
      - [ ] Mixup 与 CutMix
      - [ ] Mosaic 增强
      - [ ] 渲染合成数据
      - [ ] 域随机化与域适应

## 17 部署与性能优化

  - 模型优化
      - [x] [模型性能优化总览](/0471_MO)
      - [x] [量化总览](/0312_MO_Quantization)
      - [x] [知识蒸馏总览](/0207_MO_KD)
      - [ ] 结构化剪枝在 CNN 上的应用
      - [ ] NMS 的 CPU 与 GPU 实现
      - [ ] 后处理融合进模型
  - OpenVINO
      - [x] [OpenVINO 总览](/0185_Tools_OV)
      - [x] [Inference Engine](/0180_Tools_OV_IE)
      - [x] [NNCF](/0451_Tools_OV_NNCF)
      - [x] [OpenVINO 优化](/0509_Tools_OV_Optimizations)
      - [x] [GPU Impl](/0531_Tools_OV_OPs_GPUImpl)
      - [x] [benchmark\_app](/0937_Tools_OV_BenchmarkApp)
      - [ ] 同步与异步推理
  - 硬件基础
      - [x] [硬件
        RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap)
      - [x] [SIMD
        原理](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)
      - [x] [GPU 与 CPU
        的区别](https://junxnone.github.io/xwiki/#/0389_Hardware_GPU_VsCPU)
      - [x]
        [媒体引擎与视频编解码](https://junxnone.github.io/xwiki/#/0440_Hardware_GPU_MediaEngine)
      - [x] [Roofline
        模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
      - [x]
        [硬件选型指南](https://junxnone.github.io/xwiki/#/0450_Hardware_Practice_Selection)
  - 边缘与端侧
      - [ ] Jetson 平台与 TensorRT
      - [ ] 边缘功耗约束
      - [x] [NPU Impl](/0575_Tools_OV_OPs_NPUImpl)
      - [ ] 手机 NPU 与端侧算子支持
      - [ ] 端侧量化与精度
  - OpenCV DNN 部署
      - [ ] DNN 模块加载 ONNX
      - [ ] DNN 后端 CPU OpenVINO CUDA
      - [ ] DNN 推理速度与精度对比
  - 端到端流水线与服务化
      - [ ] 延迟预算分解 采集 预处理 推理 后处理
      - [ ] 流水线并行与零拷贝
      - [ ] 服务化框架与动态批处理
      - [ ] GPU 利用率与并发

## 18 相关 RoadMap

  - 相关路线
      - [x] [AI RoadMap](/0855_RoadMap)
      - [x] [OpenVINO RoadMap](/0859_Tools_OV_RoadMap)
      - [x] [硬件
        RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap)
      - [x] [性能优化
        RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)
      - [x] [Math
        RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)
