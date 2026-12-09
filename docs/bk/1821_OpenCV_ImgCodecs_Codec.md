-----

| Title     | OpenCV ImgCodecs Codec                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:48:39Z`                                 |
| Updated @ | `2026-12-09T09:26:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1821) |

-----

# imgcodecs：编解码器选择、imread 参数、新增格式与安全

`imgcodecs`
模块（`imread`、`imwrite`、`imdecode`、`imencode`）表面是几个简单函数，背后是一个**编解码器注册表**：每种格式对应一个
`Decoder` 与一个 `Encoder`，调用时按文件头签名挑选。读源码、加格式、做安全加固，都要先理解这套结构。本文基于
4.15-dev
源码（`modules/imgcodecs/src/loadsave.cpp`、`grfmt_base.hpp`、`grfmt_*.cpp`、`exif.cpp`、`include/opencv2/imgcodecs.hpp`），讲编解码器的选择、`imread`
/ `imwrite` 的参数与 EXIF 方向、新增一种格式解码器的方法、解码器的安全性与 fuzz。格式本身的知识见 [Image
Format](0782_Media_Image_Format.md)、[JPEG
压缩](1637_Media_Image_Compression_JPEG.md)、[PNG
压缩](1638_Media_Image_Compression_PNG.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## 编解码器的选择：libjpeg-turbo libpng WebP AVIF

**注册表**（`loadsave.cpp` 的 `ImageCodecInitializer`）在构造时按编译选项把解码器和编码器依次放进两个
`vector`，每种格式一对：

| 格式                                      | 解码器                                                                      | 依赖（编译选项）                                                       |
| --------------------------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------- |
| BMP、PAM、PFM、PXM（PBM/PGM/PPM）、Sun Raster | 自带实现                                                                     | 无外部依赖                                                          |
| GIF                                     | `GifDecoder`（4.12 起支持动画）                                                 | 自带                                                             |
| JPEG                                    | `JpegDecoder`                                                            | libjpeg 或 **libjpeg-turbo**（`WITH_JPEG`、`BUILD_JPEG`）          |
| PNG                                     | `SPngDecoder`（`WITH_SPNG`）或 `PngDecoder`（libpng，`WITH_PNG`）              | libspng 或 libpng，二选一，依赖 zlib                                   |
| TIFF                                    | `TiffDecoder`                                                            | libtiff（`WITH_TIFF`）                                           |
| WebP                                    | `WebPDecoder`                                                            | libwebp（`WITH_WEBP`）                                           |
| AVIF                                    | `AvifDecoder`                                                            | libavif（`WITH_AVIF`）                                           |
| JPEG 2000                               | `Jpeg2KDecoder`（Jasper）或 `Jpeg2KJP2OpjDecoder`/`J2KOpjDecoder`（OpenJPEG） | `WITH_JASPER`、`WITH_OPENJPEG`                                  |
| JPEG XL                                 | `JpegXLDecoder`                                                          | libjxl（`WITH_JPEGXL`）                                          |
| OpenEXR                                 | `ExrDecoder`                                                             | OpenEXR（`WITH_OPENEXR`；环境变量 `OPENCV_IO_ENABLE_OPENEXR` 控制是否启用） |
| HDR（Radiance）                           | `HdrDecoder`                                                             | 自带                                                             |
| DICOM                                   | `DICOMDecoder`                                                           | GDCM（`WITH_GDCM`）                                              |
| 通用地理格式                                  | `GdalDecoder`                                                            | GDAL，用 `IMREAD_LOAD_GDAL` 触发                                   |

**选择逻辑**：读文件时 `findDecoder(filename)`
先读出文件头若干字节（`maxSignatureLength`），然后遍历注册表，对每个解码器调用
`signatureLength()` 与
`checkSignature(signature)`，**第一个匹配的**负责解码，与文件**扩展名无关**（扩展名只在写文件时决定用哪个编码器）。因此：改了扩展名的文件仍然能正确读；注册顺序影响冲突时的选择（如同一签名的两个实现，前者生效）。`imdecode`
对内存缓冲做同样的签名匹配。

**选择依赖库的取舍**：

| 问题        | 建议                                                                                                                          |
| --------- | --------------------------------------------------------------------------------------------------------------------------- |
| JPEG 解码速度 | libjpeg-turbo（SIMD 加速，比 libjpeg 快数倍），`BUILD_JPEG=ON` 时默认内置的就是它（`3rdparty/readme.txt` 说明）                                    |
| PNG       | libspng 是更小的实现（`WITH_SPNG` 时优先使用）；`IMWRITE_PNG_ZLIBBUFFER_SIZE` 等部分选项只对 libpng 有效（API 注释里写明）                                |
| 压缩比       | WebP、AVIF、JPEG XL 对同等画质压缩更好，但解码与编码更慢、依赖更重                                                                                   |
| 许可证与体积    | 内置库与系统库的取舍见 [发行与分发：Python wheel、静态库与许可证](1798_OpenCV_Build_Release.md)                                                      |
| 构建里没有的格式  | `imread` 返回空 `Mat`（不抛异常），先检查构建信息：`cv::getBuildInformation()` 的 Media I/O 段，见 [运行时配置、日志与构建信息](1792_OpenCV_Config_Runtime.md) |

## imread imwrite 的参数与 EXIF 方向

**imread 的 `flags`**（`IMREAD_*`，`imgcodecs.hpp`）：

| 标志                                              | 含义                                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------------ |
| `IMREAD_UNCHANGED`（-1）                          | 按原样读取（包括 alpha 通道），**忽略 EXIF 方向**                                        |
| `IMREAD_GRAYSCALE`（0）                           | 转单通道灰度（由解码器内部转换）                                                         |
| `IMREAD_COLOR` / `IMREAD_COLOR_BGR`（1）          | 转 3 通道 BGR（默认）                                                           |
| `IMREAD_COLOR_RGB`（256）                         | 转 3 通道 RGB（新增，省去 `cvtColor`）                                             |
| `IMREAD_ANYDEPTH`（2）                            | 输入有 16 位或 32 位时保持原深度，否则转 8 位                                             |
| `IMREAD_ANYCOLOR`（4）                            | 按任意可能的色彩格式读取                                                             |
| `IMREAD_LOAD_GDAL`（8）                           | 走 GDAL                                                                   |
| `IMREAD_REDUCED_*`（如 `_GRAYSCALE_2`、`_COLOR_4`） | 读取时直接缩小为 1/2、1/4、1/8，**JPEG 解码器在 DCT 域缩放**（`setScale`），比先读后 `resize` 快得多 |
| `IMREAD_IGNORE_ORIENTATION`（128）                | 不按 EXIF 方向旋转                                                             |

默认行为：不加 `IMREAD_UNCHANGED` 时，**会按 EXIF 的 Orientation
标签自动旋转图像**（`exif.cpp` 读取，`ApplyExifOrientation`
对图像做对应的翻转与转置，`loadsave.cpp` 里的 `ExifTransform` 是 8 种取值的
`switch`）。这是手机拍的照片「读进来方向正确」的原因；但做像素级算法与坐标标注时要注意：图像的像素行列顺序可能和文件里存储的不同，标注坐标是否对应旋转后的图像需要核对。需要原始存储顺序时加
`IMREAD_IGNORE_ORIENTATION` 或用 `IMREAD_UNCHANGED`。

**imwrite 的 `params`**（`IMWRITE_*`，成对的「键、值」整数列表）常用的：

| 格式      | 参数                                                                                                                                                                                |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| JPEG    | `IMWRITE_JPEG_QUALITY`（0 到 100，默认 95）、`IMWRITE_JPEG_PROGRESSIVE`、`IMWRITE_JPEG_OPTIMIZE`、`IMWRITE_JPEG_LUMA_QUALITY`、`IMWRITE_JPEG_CHROMA_QUALITY`、`IMWRITE_JPEG_SAMPLING_FACTOR` |
| PNG     | `IMWRITE_PNG_COMPRESSION`（0 到 9，默认 1，即速度优先）、`IMWRITE_PNG_STRATEGY`、`IMWRITE_PNG_FILTER`、`IMWRITE_PNG_BILEVEL`                                                                     |
| WebP    | `IMWRITE_WEBP_QUALITY`（1 到 100；不设或大于 100 则无损）、`IMWRITE_WEBP_LOSSLESS_MODE`                                                                                                        |
| TIFF    | `IMWRITE_TIFF_COMPRESSION`、`_COMPRESSION_LEVEL`、`_PREDICTOR`、`_XDPI`、`_YDPI`、`_RESUNIT`、`_ROWSPERSTRIP`                                                                           |
| AVIF    | `IMWRITE_AVIF_QUALITY`、`_DEPTH`（8、10、12、16）、`_SPEED`                                                                                                                              |
| JPEG XL | `IMWRITE_JPEGXL_QUALITY`、`_EFFORT`、`_DISTANCE`、`_DECODING_SPEED`                                                                                                                  |
| EXR     | `IMWRITE_EXR_TYPE`、`_COMPRESSION`、`_DWA_COMPRESSION_LEVEL`                                                                                                                        |
| 其他      | `IMWRITE_PXM_BINARY`、`IMWRITE_PAM_TUPLETYPE`、`IMWRITE_BMP_COMPRESSION`、GIF 的 `IMWRITE_GIF_QUALITY`、`_DITHER`                                                                      |

编码器通过 `isValidEncodeKey` 校验键，不识别的键会被忽略或报错；`IMWRITE_PNG_COMPRESSION` 默认 1
说明 OpenCV 偏向速度，要小文件就设 9 但会更慢。深度支持不同：`isFormatSupported(depth)` 决定能否写 16
位或 32 位。动画格式（GIF、WebP、AVIF、APNG）用 `imreadanimation` 与
`imwriteanimation`，`Animation` 结构保存帧与时长。

## 新增一种图像格式解码器的方法

按现有格式（如 `grfmt_bmp.cpp`、`grfmt_pxm.cpp`）为模板，步骤如下：

1.  **写类**：继承 `BaseImageDecoder`（`grfmt_base.hpp`），构造里设置
    `m_signature`（格式签名字节）与 `m_buf_supported`（是否支持内存缓冲解码），实现：
      - `readHeader()`：解析头部，设置
        `m_width`、`m_height`、`m_type`（像素类型），返回是否有效；
      - `readData(Mat& img)`：按 `img` 已分配好的内存解码像素；
      - `checkSignature(signature)` 与 `signatureLength()`（默认由
        `m_signature` 实现）；
      - `newDecoder()`：返回一个新的实例（注册表里的对象是模板，每次 `imread` 克隆一个）；
      - 可选：`setScale`、`nextPage`（多页）、`setRGB`、元数据（`getMetadata`）。
2.  **写编码器**（可选）：继承 `BaseImageEncoder`，实现 `write(img,
    params)`、`isFormatSupported(depth)`、`isValidEncodeKey(key)`、`newEncoder()`、`getDescription()`，构造里设
    `m_description`（扩展名列表，如 `"Windows bitmap (*.bmp;*.dib)"`）。
3.  **注册**：在 `grfmts.hpp` 里包含头文件，在 `loadsave.cpp` 的
    `ImageCodecInitializer` 里按编译宏 `HAVE_XXX` 加入
    `decoders.push_back(makePtr<MyDecoder>())` 与
    `encoders.push_back(...)`。注意**顺序**：靠前的优先，让更严格的签名在前；
4.  **构建选项**：如果依赖外部库，在 `cmake/OpenCVFindLibsGrfmt.cmake` 里加探测与
    `WITH_XXX` 选项，在 `imgcodecs/CMakeLists.txt` 里加源文件与链接，生成 `HAVE_XXX`
    宏，见 [模块系统：目录规范、CMake 函数与新增模块](1794_OpenCV_Build_Module.md)；
5.  **验证**：
      - **测试**：在 `modules/imgcodecs/test/` 里加
        `test_<fmt>.cpp`：往返（写再读，像素一致）、各种深度与通道、损坏文件不崩溃、内存缓冲
        `imdecode`，见
        [精度测试写法](1782_OpenCV_Test_Accuracy.md)；`test_grfmt.cpp`、`test_read_write.cpp`
        是通用测试，加入新格式可以复用；
      - **测试数据**：放在 `opencv_extra` 的 `testdata/` 下，见
        [版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)；
6.  **文档**：在 `imgcodecs.hpp` 里补文档，若有新的写参数，加 `IMWRITE_*` 枚举。

**设计提示**：`readHeader` 与 `readData` 分开，让 `imread`
能在分配内存前先检查大小（见下一节的限制）；多线程并发读取时，解码器必须是**可重入**的，所以注册表里存的是原型、每次
`newDecoder`，不要在类的静态变量里保存解码状态。

## 解码器的安全性与 fuzz

图像解码器处理的是**不可信输入**，历史上图像库是 CVE 的重灾区（整数溢出、越界读写、无限循环、压缩炸弹）。OpenCV 的防护与建议：

**内置限制**（`loadsave.cpp`）：

| 限制       | 默认                | 环境变量                         |
| -------- | ----------------- | ---------------------------- |
| 单边最大宽度   | $2^{20}$（1048576） | `OPENCV_IO_MAX_IMAGE_WIDTH`  |
| 单边最大高度   | $2^{20}$          | `OPENCV_IO_MAX_IMAGE_HEIGHT` |
| 总像素数上限   | $2^{30}$（约 10 亿）  | `OPENCV_IO_MAX_IMAGE_PIXELS` |
| 编码参数个数上限 | 50                | `OPENCV_IO_MAX_IMAGE_PARAMS` |

`validateInputImageSize` 在读完头部、分配内存**之前**检查，超限直接 `CV_Assert`
失败，防止「几十字节的文件声明 100 万 × 100
万像素」导致的内存耗尽（压缩炸弹）。服务端处理用户上传时，应把这些上限调到业务实际需要的范围，而不是依赖默认值。

**其他实践**：

1.  **使用最新的第三方库**：多数漏洞在 libpng、libtiff、libjpeg、libwebp 里，3rdparty 内置的版本随
    OpenCV 更新，系统库由发行版更新；
2.  **不需要的格式不要编进去**：`WITH_JASPER=OFF`、`WITH_GDAL=OFF`
    等，减小攻击面；`OPENCV_IO_ENABLE_OPENEXR`、`OPENCV_IO_ENABLE_JASPER`
    这类默认关闭的开关，遵循「默认安全」；
3.  **沙箱**：对不可信的文件，在单独的低权限进程里解码；
4.  **fuzz 测试**：用 libFuzzer 或 AFL 对 `cv::imdecode`、各个
    `Decoder::readHeader`/`readData` 做模糊测试，配合 ASan、UBSan（编译标志见
    [工程工具：CMake、Git
    与调试入门](1788_OpenCV_Prerequisite_Tools.md)）。OpenCV 加入了
    Google 的 OSS-Fuzz 持续模糊测试项目（具体模糊目标由 `opencv/opencv` 与
    `google/oss-fuzz` 的配置决定，请以那两个仓库为准）；构建时的宏
    `OPENCV_ENABLE_MEMORY_SANITIZER` 与
    `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`（`alloc.cpp`
    里可见）就是为模糊环境准备的，见
    [质量保障：Sanitizer、覆盖率、fuzz 与
    CI](1785_OpenCV_Test_Quality.md)；
5.  **自己写解码器时的检查清单**：所有来自文件的尺寸字段先校验再使用；乘法前检查溢出（宽 × 高 × 通道 ×
    位深）；循环有上限；对游程编码与字典压缩限制展开后的总大小；失败路径释放内存；绝不信任文件里的「长度」字段去决定读取量；
6.  **测试里放损坏文件**：截断、翻转比特、超大尺寸字段、重复的块，验证只会得到「读取失败」而不是崩溃。

## Reference

  - OpenCV
    源码：`modules/imgcodecs/src/loadsave.cpp`、`grfmt_base.hpp`、`grfmt_*.cpp`、`exif.cpp`、`modules/imgcodecs/include/opencv2/imgcodecs.hpp`、`3rdparty/readme.txt`
  - OSS-Fuzz：<https://github.com/google/oss-fuzz>；libFuzzer 文档
