-----

| Title     | OpenCV VideoIO Property                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:48:53Z`                                 |
| Updated @ | `2026-12-09T09:26:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1823) |

-----

# VideoCapture 与 VideoWriter：属性、编码器与硬件加速

后端选好之后，实际使用 `VideoCapture` 和 `VideoWriter`
时最常碰到的是三类问题：**属性怎么读写**（相机参数、视频信息）、**写视频要选什么编码器与封装**、**怎样用硬件解码并避免拷贝**。本文基于
4.15-dev
源码（`modules/videoio/include/opencv2/videoio.hpp`、`src/cap_ffmpeg_impl.hpp`、`cap_ffmpeg_hw.hpp`、`cap_interface.hpp`）。后端选择见
[videoio 后端：选择、优先级、插件与新增后端](1822_OpenCV_VideoIO_Backend.md)，用法见
[Video](0352_OpenCV_IO_Video.md)、[硬件编解码](0772_Media_Video_HWCodec.md)，路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## VideoCapture 属性与相机参数设置

**读写接口**：`cap.get(propId)` 返回 `double`，`cap.set(propId, value)`
返回是否成功。`propId` 是 `VideoCaptureProperties`
枚举（`CAP_PROP_*`，源码里有约 300 行相关定义），分三类：

| 类别                  | 例子                                                                                                                                                                                                                 | 说明                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| 通用的流信息（读为主）         | `CAP_PROP_FRAME_WIDTH`、`CAP_PROP_FRAME_HEIGHT`、`CAP_PROP_FPS`、`CAP_PROP_FOURCC`、`CAP_PROP_FRAME_COUNT`、`CAP_PROP_POS_MSEC`、`CAP_PROP_POS_FRAMES`、`CAP_PROP_POS_AVI_RATIO`、`CAP_PROP_FORMAT`                        | 视频文件的信息与定位；`POS_FRAMES` 设置可跳转，但对只含关键帧间隔的视频实际定位到关键帧附近，精度取决于后端与编码 |
| 相机参数                | `CAP_PROP_BRIGHTNESS`、`CAP_PROP_CONTRAST`、`CAP_PROP_SATURATION`、`CAP_PROP_GAIN`、`CAP_PROP_EXPOSURE`、`CAP_PROP_AUTO_EXPOSURE`、`CAP_PROP_AUTOFOCUS`、`CAP_PROP_FOCUS`、`CAP_PROP_WB_TEMPERATURE`、`CAP_PROP_BUFFERSIZE` | 只有相机支持且后端实现了才有效；**不同后端同一属性的取值含义可能不同**                           |
| 仅打开时有效（`open-only`） | `CAP_PROP_HW_ACCELERATION`、`CAP_PROP_HW_DEVICE`、`CAP_PROP_HW_ACCELERATION_USE_OPENCL`、`CAP_PROP_OPEN_TIMEOUT_MSEC`、`CAP_PROP_READ_TIMEOUT_MSEC`、`CAP_PROP_N_THREADS`                                               | 只能通过 `open` 或构造函数的 `params` 参数（整数键值对列表）传入，打开后再 `set` 无效         |

**`params` 用法**（4.5 起）：

``` cpp
cv::VideoCapture cap("rtsp://host/stream", cv::CAP_FFMPEG, {
    cv::CAP_PROP_OPEN_TIMEOUT_MSEC, 5000,
    cv::CAP_PROP_READ_TIMEOUT_MSEC, 2000,
    cv::CAP_PROP_HW_ACCELERATION, cv::VIDEO_ACCELERATION_ANY });
```

实现里（`cap_interface.hpp` 的
`VideoParameters`）打开参数被解析成一个类型化的表，后端按需取用，并检查**未被使用的参数**，以便提示拼写或不支持（`CAP_PROP_OPEN_TIMEOUT_MSEC`
与 `CAP_PROP_READ_TIMEOUT_MSEC` 只对 FFmpeg 与 GStreamer
后端有效，`CAP_PROP_N_THREADS` 只对 FFmpeg 有效，这是头文件注释里写明的）。

**相机参数设置的实践**：

1.  **先 `set`
    分辨率与格式，再读**：`CAP_PROP_FRAME_WIDTH`、`CAP_PROP_FRAME_HEIGHT`、`CAP_PROP_FOURCC`（如
    `MJPG`，USB 相机用 MJPG 能获得更高帧率，因为 YUYV 受带宽限制）、`CAP_PROP_FPS`；设置完用 `get`
    **回读确认**，因为设置失败时后端不会抛异常，只是返回 `false` 或保持原值；
2.  **曝光与自动模式的取值因后端而异**：V4L2 的 `CAP_PROP_AUTO_EXPOSURE` 常用 1 表示手动、3
    表示自动（光圈优先），而 DSHOW、MSMF 的曝光值是对数刻度（如 -5 表示 $2^{-5}$ 秒）；要用时先
    `get` 看默认值再试；
3.  **缓冲区**：`CAP_PROP_BUFFERSIZE` 设小（如 1）能减小延迟，对实时应用重要，但只有部分后端支持；
4.  **丢帧与延迟**：`grab()` 与 `retrieve()` 分开调用，先对多个相机都 `grab`，再依次
    `retrieve`，保证多相机帧在时间上接近；对实时流用单独线程不停读取，主线程取最新帧，避免缓冲积压；
5.  **后端特定的属性**：很多相机 SDK 的专有属性（如 OpenNI
    的深度模式、`CAP_PROP_XI_*`、`CAP_PROP_ARAVIS_*`）用
    `CAP_PROP_` 加厂商前缀，只在对应后端有效；
6.  **排查**：属性 `set` 返回 `false` 时，用
    `OPENCV_VIDEOIO_DEBUG=1`、`OPENCV_VIDEOCAPTURE_DEBUG=1` 看后端日志，见
    [运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md)。

## VideoWriter 编码器与封装格式

`VideoWriter(filename, [apiPreference,] fourcc, fps, frameSize,
isColor)` 或 `(…, params)`：

  - **fourcc**：用 `VideoWriter::fourcc('M','J','P','G')`
    生成四字符码，指定**视频编码器**（codec）；`0` 或
    `-1`（部分后端）表示由后端选择或弹出选择框；
  - **封装格式**（container）：由
    **文件扩展名**（`.avi`、`.mp4`、`.mkv`、`.mov`）决定（FFmpeg
    后端），所以要保证 fourcc 与扩展名兼容，例如：

| 容器     | 常用 fourcc                                                      | 说明                                                |
| ------ | -------------------------------------------------------------- | ------------------------------------------------- |
| `.avi` | `MJPG`、`XVID`、`DIVX`、`H264`/`X264`（依 FFmpeg 构建）                | AVI 兼容性好，`MJPG` 无需外部库（`cap_mjpeg_encoder.cpp` 内置） |
| `.mp4` | `mp4v`（MPEG-4 Part 2）、`avc1`/`H264`（需带 libx264 或硬件编码器的 FFmpeg） | 浏览器与手机兼容性好；`avc1` 依赖构建中包含的编码器                     |
| `.mkv` | 多种                                                             | 容错性好                                              |
| `.mov` | `mp4v`、`avc1` 等                                                | Apple 生态                                          |

  - **帧要求**：写入的 `Mat` 必须与构造时的 `frameSize` 一致，8
    位（`VIDEOWRITER_PROP_DEPTH` 默认 `CV_8U`），颜色通道数与 `isColor`
    一致（`VIDEOWRITER_PROP_IS_COLOR`）；尺寸不一致时写入会静默失败或失真，是常见错误；
  - **属性**（`VIDEOWRITER_PROP_*`）：`VIDEOWRITER_PROP_QUALITY`（0 到
    100，部分编码器可动态调整）、`VIDEOWRITER_PROP_FRAMEBYTES`（只读，刚编码的帧大小）、`VIDEOWRITER_PROP_NSTRIPES`（并行编码条带数，内置
    MJPEG 编码器用）、`VIDEOWRITER_PROP_COLOR_SPACE`（GStreamer 的像素格式，默认
    `I420`）、`VIDEOWRITER_PROP_ENABLE_ALPHA`（FFmpeg，输入含
    alpha）、`VIDEOWRITER_PROP_RAW_VIDEO`、`_KEY_INTERVAL`、`_KEY_FLAG`、`_PTS`、`_DTS_DELAY`（**封装已编码的原始流**，不重新编码，仅
    FFmpeg）；
  - **FFmpeg 的编码器选项**：环境变量 `OPENCV_FFMPEG_WRITER_OPTIONS`（格式为
    `key;value|key;value`，如
    `preset;ultrafast|crf;23`）把选项传给底层编码器，用来控制码率、预设、profile；`OPENCV_FFMPEG_CAPTURE_OPTIONS`
    对解码端同理；`OPENCV_FFMPEG_LOGLEVEL` 调整 FFmpeg 日志级别；
  - **GStreamer 写**：文件名位置传的是一段管线描述（`appsrc ! videoconvert ! x264enc !
    mp4mux ! filesink location=out.mp4`），可以接硬件编码器与网络推流（`rtph264pay !
    udpsink`），灵活但需要自己保证管线正确；
  - **关闭**：务必调用 `release()` 或让对象析构，写入 mp4 的 moov 头在结束时才落盘，不关闭会得到无法播放的文件；
  - **常见问题**：打不开写入器（`isOpened() == false`）通常是 fourcc 与构建中不存在的编码器不匹配，用
    `getBuildInformation()` 看 FFmpeg 与可用的编码库，或换 `MJPG`/`mp4v` 验证。

## 硬件解码加速与零拷贝

**打开时选择加速**：`CAP_PROP_HW_ACCELERATION`（`open-only`）取值
`VideoAccelerationType`：

| 取值                            | 含义                              |
| ----------------------------- | ------------------------------- |
| `VIDEO_ACCELERATION_NONE`（0）  | 不要求硬件加速，软件处理                    |
| `VIDEO_ACCELERATION_ANY`（1）   | 优先硬件，不支持则回退软件                   |
| `VIDEO_ACCELERATION_D3D11`（2） | Windows 的 DirectX 11 视频加速       |
| `VIDEO_ACCELERATION_VAAPI`（3） | Linux 的 VA-API（Intel、AMD 的 GPU） |
| `VIDEO_ACCELERATION_MFX`（4）   | Intel Media SDK 或 oneVPL        |
| `VIDEO_ACCELERATION_DRM`（5）   | 头文件注释标注为 Raspberry Pi V4        |

`CAP_PROP_HW_DEVICE` 选 GPU 序号（多块时）。同样的属性名
`VIDEOWRITER_PROP_HW_ACCELERATION` 与 `_HW_DEVICE` 控制硬件**编码**。FFmpeg
后端（`cap_ffmpeg_hw.hpp`）创建硬件设备上下文（`hw_create_device`）与硬件帧池（`hw_create_frames`），解码器把帧输出为硬件像素格式（`AV_PIX_FMT_VAAPI`、`AV_PIX_FMT_D3D11`、`AV_PIX_FMT_QSV`）。有些编解码器对硬件有黑名单（`disabled_codecs`
参数）。

**零拷贝的含义**：默认情况下，硬件解码出的帧在**显存**里，要用 `av_hwframe_transfer_data`
拷回**主机内存**（GPU 到 CPU 的 PCIe 或总线传输），再转成 BGR 的
`Mat`，这一步常成为瓶颈。零拷贝（或接近零拷贝）路径是：

1.  打开时设置 `CAP_PROP_HW_ACCELERATION_USE_OPENCL = 1`（`open-only`）：OpenCV
    创建一个**与视频加速上下文绑定**的 OpenCL 上下文，并把它设为当前线程的默认；
2.  用 `cap.read(UMat)` 读取：解码得到的 VAAPI surface 或 D3D11 texture，通过 OpenCL
    的**共享扩展**（源码里的
    `CL_CONTEXT_VA_API_DISPLAY_INTEL`、`CL_CONTEXT_D3D11_DEVICE_KHR`
    上下文属性，以及
    `cv::va_intel::convertFromVASurface`、`cv::directx::convertFromD3D11Texture2D`
    一类函数）直接转换成 `UMat`，**整个过程数据留在 GPU 上**，不经过主机内存；
3.  后续用 T-API 的算子（`UMat` 输入）在 GPU 上继续处理，见 [OpenCL
    加速架构](1772_OpenCV_OpenCL_Architecture.md) 与 [UMat
    内存模型](1773_OpenCV_OpenCL_UMat.md)；
4.  最后需要显示或编码时再下载或直接送给硬件编码器（`VideoWriter` 的
    `VIDEOWRITER_PROP_HW_ACCELERATION_USE_OPENCL` 对称地支持 `UMat` 输入直达编码器）。

**限制**：零拷贝路径需要 GPU 驱动支持 OpenCL 与视频 API 的互操作扩展（Intel 的 iGPU 最常见）；NVIDIA 的
NVDEC 一般通过 FFmpeg 的 `cuvid` 或 `cv::cudacodec`（contrib
模块）使用，不在这条路径里；开销要实测，小分辨率下 GPU
路径的启动开销可能不划算。

**验证与排查**：

  - 看日志（`OPENCV_LOG_LEVEL=DEBUG`）里是否出现 hw
    相关信息；`cap.get(cv::CAP_PROP_HW_ACCELERATION)` 查询实际使用的类型；
  - 用 `intel_gpu_top`（Intel）、`nvidia-smi dmon`（NVIDIA）或任务管理器 GPU 的 Video
    Decode 栏确认真的在用硬件解码；
  - 测同一视频在软件与硬件解码下的 CPU 占用与帧率，并核对输出像素是否一致（硬件解码器对颜色矩阵与范围的处理可能与软件不同）；
  - 性能测量方法见 [性能分析方法](1805_OpenCV_Profile_Method.md)。

## Reference

  - OpenCV
    源码：`modules/videoio/include/opencv2/videoio.hpp`、`modules/videoio/src/cap_ffmpeg_impl.hpp`、`cap_ffmpeg_hw.hpp`、`cap_interface.hpp`、`cap_mjpeg_encoder.cpp`
  - FFmpeg 文档：Hardware Acceleration；Intel oneVPL 文档
