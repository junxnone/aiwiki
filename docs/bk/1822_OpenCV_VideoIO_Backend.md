-----

| Title     | OpenCV VideoIO Backend                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:48:46Z`                                 |
| Updated @ | `2026-12-09T09:26:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1822) |

-----

# videoio 后端：选择、优先级、插件与新增后端

`VideoCapture` 与 `VideoWriter`
本身几乎没有「视频」逻辑：它们只是一层**调度器**，真正的取帧与写帧由各个**后端**（FFmpeg、GStreamer、MSMF、V4L2、AVFoundation
等）完成。理解后端的注册、选择、插件机制，才能排查「同一个文件在不同机器上能不能打开」「相机为什么用了这个后端」，也才能写新的后端。本文基于
4.15-dev
源码（`modules/videoio/src/videoio_registry.cpp`、`backend.hpp`、`backend_plugin.cpp`、`cap_interface.hpp`、`cap.cpp`、`include/opencv2/videoio.hpp`）。用法见
[Video](0352_OpenCV_IO_Video.md)、[RTSP
Camera](0351_OpenCV_IO_RTSPCamera.md)、[FFmpeg](0774_Media_Tools_FFmpeg.md)、[GStreamer](0109_Media_Tools_GStreamer.md)，路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## VideoCapture 后端 FFmpeg GStreamer MSMF V4L2 的选择与优先级

### 后端注册表

`videoio_registry.cpp` 里一张**编译期装配**的后端表，每条记录是 `VideoBackendInfo`：

| 字段               | 含义                                                                                                                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | `VideoCaptureAPIs` 枚举值：`CAP_FFMPEG`（1900）、`CAP_GSTREAMER`（1800）、`CAP_MSMF`（1400）、`CAP_DSHOW`（700）、`CAP_V4L2`（200）、`CAP_AVFOUNDATION`（1200）、`CAP_ANDROID`（1000）、`CAP_IMAGES`（2000，图像序列）等 |
| `mode`           | 支持的打开方式：`MODE_CAPTURE_BY_INDEX`（相机序号）、`MODE_CAPTURE_BY_FILENAME`（文件名或 URL 或设备路径）、`MODE_CAPTURE_BY_STREAM`（内存数据流）、`MODE_WRITER`（写）                                                       |
| `priority`       | 优先级，数字大者优先                                                                                                                                                                              |
| `name`           | 名称，如 `"FFMPEG"`                                                                                                                                                                         |
| `backendFactory` | 创建后端对象的工厂                                                                                                                                                                               |

注册宏：`DECLARE_STATIC_BACKEND`（静态链接进库，条件是对应 `HAVE_XXX` 宏）与
`DECLARE_DYNAMIC_BACKEND`（插件，优先级固定 1000，条件是
`ENABLE_PLUGINS`）。同一个后端会因不同的打开方式注册多条（比如 FFmpeg
既能按文件名，也能按流，还能按相机序号）。装配顺序在源码里的注释写明了原则：**现代优化的跨平台库**（FFmpeg、GStreamer、Media
SDK）优先于**平台专用 SDK**（WinRT、AVFoundation、MSMF/DSHOW、V4L/V4L2），其次是各类专用相机
SDK（OpenNI、RealSense、ximea、aravis、gphoto2 等），最后是内置的 `CAP_IMAGES` 与内置
MJPEG。

### 选择过程

`VideoCapture::open(filename, apiPreference)`（`cap.cpp`）：

1.  `apiPreference ==
    CAP_ANY`（默认）：取出所有支持该打开方式（按文件名还是按相机序号）的后端，**按优先级降序**逐个尝试，第一个成功打开的就用；失败的后端会记录日志然后继续下一个；
2.  指定了 `apiPreference`（如 `CAP_GSTREAMER`）：只尝试这一个后端，打不开就失败，不回退。

默认优先级是 `1000 - i * 10`（`i` 是装配表中的序号），所以表中靠前的优先；`CAP_FFMPEG` 通常最先被尝试打开文件。

### 用环境变量调整

| 变量                                                                            | 作用                                                                                                       |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `OPENCV_VIDEOIO_PRIORITY_<名称>`                                                | 设某个后端的优先级，例如 `OPENCV_VIDEOIO_PRIORITY_MSMF=0` **禁用** MSMF（0 表示禁用，源码里 `param_priority > 0` 才保留），或设成更大的数提前 |
| `OPENCV_VIDEOIO_PRIORITY_LIST`                                                | 用逗号分隔的名字列表一次性指定顺序，例如 `FFMPEG,GSTREAMER`，源码里把列表中的后端优先级设为 `100000 + (n - i) * 1000`，高于其他所有后端               |
| `OPENCV_VIDEOIO_DEBUG`、`OPENCV_VIDEOCAPTURE_DEBUG`、`OPENCV_VIDEOWRITER_DEBUG` | 打开调试日志，看每个后端为什么失败                                                                                        |
| `OPENCV_LOG_LEVEL=INFO`                                                       | 能看到「VIDEOIO: Enabled backends(N, sorted by priority): ...」之类日志，直接显示最终顺序                                  |

另外，可以在运行时用
`cv::videoio_registry::getBackends()`、`getCameraBackends()`、`getStreamBackends()`、`getWriterBackends()`、`getBackendName(api)`、`hasBackend(api)`、`isBackendBuiltIn(api)`
查看当前构建里有哪些后端。

### 选择建议

| 场景         | 建议                                                                                                                          |
| ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| 读本地或网络视频文件 | FFmpeg（默认，兼容性最好），用 `OPENCV_FFMPEG_CAPTURE_OPTIONS` 传 `rtsp_transport;tcp` 等选项，见 [RTSP Camera](0351_OpenCV_IO_RTSPCamera.md) |
| Linux 相机   | V4L2；高性能或复杂管线（多路、硬编解码、自定义处理）用 GStreamer（`pipeline ! appsink`）                                                               |
| Windows 相机 | MSMF（默认，较新）或 DSHOW（旧但兼容性好，曝光等属性更多）；MSMF 打开慢可 `OPENCV_VIDEOIO_PRIORITY_MSMF=0` 让 DSHOW 优先                                    |
| macOS、iOS  | AVFoundation                                                                                                                |
| 内存中的字节流    | `VideoCapture(Ptr<IStreamReader>)`，FFmpeg 或 MSMF 支持 `MODE_CAPTURE_BY_STREAM`                                                |
| 写文件        | `VideoWriter` 同样按后端优先级，也可以指定 `apiPreference`                                                                                |
| 部署时的「打不开」  | 先打印 `getBuildInformation()` 的 Video I/O 段，再查 `videoio_registry`                                                             |

## videoio 插件机制与动态加载后端

大型的后端依赖（FFmpeg、GStreamer、MSMF）可以做成**插件**：主库 `opencv_videoio`
不直接链接它们，运行时按需用 `dlopen` 或 `LoadLibrary` 加载
`libopencv_videoio_ffmpeg.so`（Windows 上是
`opencv_videoio_ffmpeg*.dll`）之类的共享库。好处：

  - 主库体积小、启动快、不强制依赖这些库；
  - 带有 GPL 或 LGPL 的 FFmpeg 可以独立分发，规避静态链接的许可证问题，见 [发行与分发：Python
    wheel、静态库与许可证](1798_OpenCV_Build_Release.md)；
  - 用户可以替换或升级插件而不重编 OpenCV。

**实现**（`backend_plugin.cpp`）：

  - 插件导出初始化函数：`opencv_videoio_capture_plugin_init_v1`、`opencv_videoio_writer_plugin_init_v1`（现行）与旧的
    `opencv_videoio_plugin_init_v0`，传入 ABI 版本与 API
    版本，返回一个函数表（`plugin_capture_api.hpp`、`plugin_writer_api.hpp`
    定义的 C 接口：创建、取帧、属性等）。**全 C 接口**是为了避免 C++ ABI 在不同编译器间不兼容；
  - `PluginBackendFactory` 在第一次需要时尝试加载：先在
    `OPENCV_VIDEOIO_PLUGIN_PATH`（路径列表）里找，再在默认位置找，文件名模式默认是
    `libopencv_videoio_<名称小写>*.so`（可用 `OPENCV_VIDEOIO_PLUGIN_<大写名称>`
    覆盖）；FFmpeg 在 Windows 上还会参考 `OPENCV_FFMPEG_DLL_DIR`；
  - 加载后校验 ABI 版本与插件声明的 API 版本，不匹配就拒绝并记录日志（`CV_LOG_INFO` 的「plugin is
    ready to use」或错误信息）；
  - 构建开关：CMake 里 `VIDEOIO_PLUGIN_LIST`（取值如
    `ffmpeg`、`gstreamer`、`mfx`、`msmf`，或特殊值 `all`）指定要做成插件的后端（见
    `modules/videoio/CMakeLists.txt`），通用构建流程见 [CMake
    构建：流程、选项、依赖与排查](1793_OpenCV_Build_CMake.md)。

**排查插件问题**：`OPENCV_LOG_LEVEL=DEBUG` 看加载日志；用 `ldd`
看插件依赖是否齐全；版本不匹配时重新构建与主库同版本的插件。

## 新增一个相机或视频后端的开发流程

1.  **选接口**：现行的接口是 `IVideoCapture` 与
    `IVideoWriter`（`cap_interface.hpp`）：
    
    | 方法                                            | 说明                                                                               |
    | --------------------------------------------- | -------------------------------------------------------------------------------- |
    | `grabFrame()`                                 | 抓取下一帧到内部缓冲（纯虚）                                                                   |
    | `retrieveFrame(int flag, OutputArray)`        | 把抓到的帧解码并交给调用者，`flag` 是通道序号（纯虚）                                                   |
    | `isOpened()`                                  | 是否已打开（纯虚）                                                                        |
    | `getProperty(int)`、`setProperty(int, double)` | 属性读写，参见 [VideoCapture 属性与相机参数设置](1823_OpenCV_VideoIO_Property.md)，默认返回 0 或 false |
    | `getCaptureDomain()`                          | 返回后端标识（如 `CAP_V4L2`）                                                             |
    | `IVideoWriter::write(InputArray)`             | 写一帧                                                                              |
    

    旧的 `CvCapture`、`CvVideoWriter`（C 风格）仍有历史后端使用，新后端应使用 `IVideoCapture`。

2.  **写实现类**：继承接口，在构造里按 `VideoCaptureParameters`（打开参数，如
    `CAP_PROP_HW_ACCELERATION`）打开设备或文件，设置默认属性。`grabFrame` 与
    `retrieveFrame` 分开，是为了多相机同步（先对所有相机 `grab`，再依次 `retrieve`）；

3.  **写工厂函数**：`createXxxCapture_file`、`createXxxCapture_cam`、`createXxxWriter`，返回
    `Ptr<IVideoCapture>`（失败返回空指针）；

4.  **注册**：在 `videoio_registry.cpp` 里用 `DECLARE_STATIC_BACKEND(CAP_XXX,
    "XXX", MODE_..., ...)` 加入装配表，**位置决定默认优先级**；需要新增枚举值就加到
    `VideoCaptureAPIs`（`videoio.hpp`），取一个未用的整数；

5.  **构建**：依赖探测放在 `modules/videoio/cmake/detect_<名称>.cmake`（参照
    `detect_ffmpeg.cmake`、`detect_v4l.cmake` 等一组文件），并在顶层
    `cmake/OpenCVFindLibsVideo.cmake` 与 `WITH_XXX` 选项里接入，生成
    `HAVE_XXX`；`videoio/CMakeLists.txt` 里加源文件与链接，见 [模块系统：目录规范、CMake
    函数与新增模块](1794_OpenCV_Build_Module.md)；

6.  **插件化**（可选）：实现 `plugin_capture_api.hpp` 与 `plugin_writer_api.hpp` 的
    C 接口，参照现有的 FFmpeg、GStreamer、MSMF 插件的构建写法，把后端编成单独的共享库，并把它加入
    `VIDEOIO_PLUGIN_LIST` 的可选值；

7.  **测试**：`modules/videoio/test/` 里有通用的
    `test_video_io.cpp`，会对每个后端做读写往返、属性测试，新后端加入后能自动参与（需要对应的测试数据在
    `opencv_extra`）；相机类后端无法做自动化测试时，写手动测试程序并在 PR 里说明；

8.  **文档**：补 `videoio.hpp` 里该后端的注释、平台注意事项。

**设计要点**：线程安全（同一对象不要求并发，不同对象应可并发）；错误用返回值而非异常；`retrieveFrame`
要给出尺寸稳定、类型正确的 `Mat`；属性不支持时返回 0，不要抛异常；资源在析构里释放。

## Reference

  - OpenCV
    源码：`modules/videoio/src/videoio_registry.cpp`、`videoio_registry.hpp`、`backend.hpp`、`backend_plugin.cpp`、`cap_interface.hpp`、`plugin_capture_api.hpp`、`cap.cpp`、`modules/videoio/include/opencv2/videoio.hpp`
  - OpenCV 文档：Video I/O（`videoio.hpp` 头部注释）与 `videoio_registry.hpp`
