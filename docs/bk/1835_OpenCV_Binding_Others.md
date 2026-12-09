-----

| Title     | OpenCV Binding Others                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:50:19Z`                                 |
| Updated @ | `2026-12-09T09:28:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1835) |

-----

# 其他语言绑定：Java 与 Android JNI、JavaScript 与 WebAssembly、C API

除了 Python，OpenCV 还为 Java（含 Android）、JavaScript（opencv.js）、Objective-C 与
Swift 生成绑定，并且还保留了一套历史上的 C API。它们和 Python 绑定一样**由生成器读 C++
头文件产生**，只是输出的目标语言和白名单机制不同。本文基于 4.15-dev
源码（`modules/java/generator/gen_java.py`、`templates/`、`src/cpp/`、`modules/js/generator/embindgen.py`、`platforms/js/opencv_js.config.py`、`modules/core/include/opencv2/core/core_c.h`
等），讲 Java 与 JNI 的生成机制、JS 绑定与 WebAssembly、C API 的现状。Python 部分见 [Python
绑定：架构、gen2、hdr\_parser 与 numpy
共享内存](1833_OpenCV_Binding_Python.md)，Android 与 WebAssembly 的构建见
[跨平台构建：ARM、Android、iOS、WebAssembly 与
RISC-V](1796_OpenCV_Build_Platform.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## Java 与 Android 绑定 JNI 的生成机制

### 整体结构

| 位置                                        | 内容                                                                                                                              |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `modules/java/generator/gen_java.py`      | **生成器**：读 C++ 头的声明（复用 Python 的 `hdr_parser.py`），为每个模块生成 Java 源文件（`org/opencv/<模块>/*.java`）与 JNI 的 C++ 文件                        |
| `modules/java/generator/templates/`       | 代码模板：`java_class.prolog`、`java_class_inherited.prolog`、`java_module.prolog`、`cpp_module.template`                               |
| `modules/java/generator/src/cpp/`         | **手写的 JNI 运行时**：`Mat.cpp`、`CleanableMat.cpp`、`converters.cpp`、`listconverters.cpp`、`utils.cpp`、`jni_part.cpp`、`opencv_java.cpp` |
| `modules/<模块>/misc/java/`                 | 各模块的**手写 Java 与配置**：`gen_dict.json`（类型映射、手工添加或屏蔽的内容）、`src/java/*.java`、`src/cpp/*_manual.*`、`test/`                             |
| `modules/java/generator/android*`         | Android 平台相关的文件                                                                                                                 |
| `modules/java/jni/`、`jar/`、`android_sdk/` | JNI 库的构建、jar 打包、Android SDK 打包                                                                                                  |

标记宏与 Python 共用：`CV_EXPORTS_W`、`CV_WRAP`、`CV_OUT`、`CV_PROP`
等，所以**同一个头文件的标记同时服务于 Python、Java、JS**，见 [Python
绑定：架构、gen2、hdr\_parser 与 numpy
共享内存](1833_OpenCV_Binding_Python.md)；模块要在
`ocv_define_module(... WRAP java)` 里声明，见 [模块系统：目录规范、CMake
函数与新增模块](1794_OpenCV_Build_Module.md)。

### 生成的 Java 与 JNI 代码

对每个 C++ 类，生成一个 Java 类（下面是**示意**，依据 `java_class.prolog` 模板里的 `nativeObj`
字段与命名规则简化而来，不是逐字的生成结果）：

``` java
public class Net {
    protected final long nativeObj;                       // 持有 C++ 对象指针（java_class.prolog）
    protected Net(long addr) { nativeObj = addr; }
    public long getNativeObjAddr() { return nativeObj; }
    public Mat forward() { return new Mat(forward_0(nativeObj)); }
    private static native long forward_0(long nativeObj);  // JNI 声明
    @Override protected void finalize() throws Throwable { delete(nativeObj); super.finalize(); }
    private static native void delete(long nativeObj);
}
```

要点（来自模板与生成器）：

  - **`nativeObj`**：Java 对象通过 `long` 持有 C++ 对象的地址（`Ptr<T>` 的包装或原始指针）；类的
    `finalize()` 或 Cleaner 调用对应的 JNI `delete`，所以**依赖垃圾回收来释放 C++ 对象**，这在
    Android 上可能不及时，常见的显式做法是调用 `release()`；
  - **JNI
    函数的命名**：`Java_org_opencv_<模块>_<类>_<方法>_<序号>`，序号（`_0`、`_1`）区分重载；
  - **默认参数展开**：Java 没有默认参数，所以 C++ 里有 $n$ 个默认参数的函数在 Java 里生成 $n+1$ 个重载；
  - **输出参数**：C++ 的 `OutputArray` 参数在 Java 里是 `Mat` 参数（传入已创建的
    `Mat`，结果写入它），没有返回值的形式；
  - **`Mat`**：Java 的 `org.opencv.core.Mat` 是手写的（`src/cpp/Mat.cpp` 是对应的
    JNI），持有 `cv::Mat*`，提供 `get`、`put` 读写像素；因为 JNI 调用有开销，**逐像素
    `get`、`put` 很慢**，应该批量传 `byte[]`、`float[]`，或在 C++ 层完成处理；
  - **`CleanableMat`**（`CleanableMat.cpp`）：`Mat` 的 `finalize` 或 Cleaner
    的原生支持（注释里写明「native support for java finalize() or cleaners」）；
  - **容器转换**（`converters.cpp`、`listconverters.cpp`）：`std::vector<T>` 与
    Java 的 `MatOfPoint`、`MatOfKeyPoint`、`List<Mat>` 之间的转换；
  - **类型映射表 `gen_dict.json`**：每个模块用它描述 C++ 类型到 Java 与 JNI 类型的映射（如 `Size`
    到 `org.opencv.core.Size`、`Point` 到
    `org.opencv.core.Point`，它们是手写的值类）、需要忽略或手工提供的函数、特殊的参数转换代码（生成器源码里的
    `{ class : { func : {j_code, jn_code, cpp_code} } }`）；
  - **跳过的类与函数**：`gen_java.py` 开头有一个类名黑名单，另有各模块 `gen_dict.json` 的
    `ManualFuncs`、`func_arg_fix` 等；

### Android 与 JNI 的使用要点

  - 用 `platforms/android/build_sdk.py` 构建 Android SDK（得到 `OpenCV.aar` 或
    `opencv-android-sdk`，里面是 `libopencv_java4.so` 与 Java jar），构建选项见
    [跨平台构建：ARM、Android、iOS、WebAssembly 与
    RISC-V](1796_OpenCV_Build_Platform.md)；
  - Java 侧
    `System.loadLibrary("opencv_java4")`（`OpenCVLoader.initLocal()`）；
  - 内存：大量创建 `Mat` 时要显式 `release()`，避免等待 GC；用 `Mat.release()` 与
    try-finally；
  - 线程：JNI 调用默认在调用线程上同步执行，耗时 OpenCV 调用不要放在 UI 线程；
  - 与相机：`JavaCameraView` 用 Android Camera API 取帧再包成 `Mat`；原生相机用 videoio
    的 `CAP_ANDROID`（`MediaNDK` 与 `NDK Camera`），见 [videoio
    后端：选择、优先级、插件与新增后端](1822_OpenCV_VideoIO_Backend.md)；
  - 新增一个 API：在头文件里标注后，重新构建 Java 绑定即可；若需要特殊处理，在模块的
    `misc/java/gen_dict.json` 里加配置，或在 `misc/java/src/` 下写手写
    Java/JNI，并加测试（`misc/java/test/`）；
  - 5.x 的 Java 绑定生成同样在 `modules/java`，模块名随新结构变化，见
    [版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。

## JavaScript 绑定与 WebAssembly

### 生成机制

opencv.js 用 **Emscripten** 把 OpenCV 编译成 WebAssembly（或 asm.js），绑定用
**Embind**（Emscripten 的 C++ 到 JS 绑定库）：

| 位置                                      | 内容                                                                                 |
| --------------------------------------- | ---------------------------------------------------------------------------------- |
| `modules/js/generator/embindgen.py`     | 生成器（`JSWrapperGenerator`）：读头文件（同样用 `hdr_parser`），生成 `EMSCRIPTEN_BINDINGS` 的 C++ 代码 |
| `modules/js/generator/templates.py`     | 生成代码的模板                                                                            |
| `modules/js/src/core_bindings.cpp`      | 手写的核心绑定（`Mat` 的类型转换等）                                                              |
| `modules/js/src/helpers.js`、`loader.js` | 手写的 JS 辅助（如 `cv.matFromArray`、加载器）；`make_umd.py` 生成 UMD 包装                         |
| **`platforms/js/opencv_js.config.py`**  | **白名单**：决定哪些模块的哪些函数与类进入 JS 绑定                                                      |
| `platforms/js/build_js.py`              | 构建脚本                                                                               |

**白名单机制**（`opencv_js.config.py`）：形如 `core = { '': ['absdiff', 'add',
...], 'Algorithm': [] }`，键是类名（空字符串表示**自由函数**），值是允许暴露的方法列表。`embindgen.py`
在生成时用 `white_list` 过滤：不在白名单里的函数与类就不进入绑定。原因是 **JS 包体积敏感**：整个 OpenCV 编译成
WASM 有数十 MB，只导出常用功能才能控制大小。想暴露新 API，**必须把它加进白名单**（除了头文件里的 `CV_EXPORTS_W`
标注）。

### 使用特点

  - **内存要手动管理**：Embind 创建的 C++ 对象不会被 JS 垃圾回收释放，必须显式调用 `.delete()`（`let m
    = new cv.Mat(); ... m.delete();`），否则 WASM 堆泄漏；
  - **`cv.Mat` 与 JS 数组**：`cv.matFromArray(rows, cols, type,
    array)`、`cv.matFromImageData(imageData)`，`mat.data`（`Uint8Array`
    视图指向 WASM 堆）、`mat.data32F` 等；视图在 WASM 堆增长后可能失效，要重新获取；
  - **异步加载**：`cv = await cv`（或 `cv.onRuntimeInitialized` 回调），WASM
    模块加载完才能用；
  - **输入输出**：浏览器里读图用 `<canvas>` 的 `ImageData` 转 `Mat`，结果用
    `cv.imshow(canvasId, mat)` 画回；没有文件系统（需要时用 Emscripten 的虚拟文件系统
    `cv.FS_createDataFile`）；
  - **性能**：WASM SIMD（`--simd`）与多线程（`--threads`，需要 `SharedArrayBuffer`
    与跨域隔离头）能显著提速；构建选项见 [跨平台构建：ARM、Android、iOS、WebAssembly 与
    RISC-V](1796_OpenCV_Build_Platform.md)，Universal Intrinsics 有 WASM
    后端，见 [各指令集的特性与坑](1763_OpenCV_SIMD_ISA.md)；
  - 使用介绍见 [OpenCV.js](0339_OpenCV_js.md)。

## C API 与 其他语言封装 的现状

**C API 的位置**：OpenCV 1.x、2.x 的 API 是纯 C（`IplImage`、`CvMat`、`cvXxx`
函数）；3.x 起以 C++ 为主，**4.0 起 C API 大部分被移除**。4.15-dev 的源码里仍能看到一些 C
风格的头文件，例如：

| 头文件                                                                                                                 | 说明                                               |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `core/include/opencv2/core/core_c.h`、`types_c.h`                                                                    | `IplImage`、`CvMat` 与 `cvCreateMat`、`cvGetSize` 等 |
| `imgproc/include/opencv2/imgproc/imgproc_c.h`、`types_c.h`                                                           | 旧的图像处理 C 函数                                      |
| `highgui/include/opencv2/highgui/highgui_c.h`、`imgcodecs/imgcodecs_c.h`、`videoio/videoio_c.h`、`calib3d/calib3d_c.h` | 对应模块的 C 函数                                       |
| 各模块 `legacy/constants_c.h`                                                                                          | 旧的 `CV_` 前缀常量（如 `CV_BGR2GRAY`）的兼容定义              |

这些是**兼容层**：内部大多是 C++ 实现的薄封装（如 `CV_IMPL` 宏标记的 `cvXxx`，在 `.cpp` 里能看到
`#ifndef OPENCV_EXCLUDE_C_API` 包裹的 C 入口，见 [Mat 内存模型：头与数据分离、step、分配器与
TLS](1799_OpenCV_Core_Mat.md) 里引用的源码中的 `cvResize` 等）；构建时可以用
`OPENCV_EXCLUDE_C_API` 去掉。**新代码不应该使用 C API**；老代码应迁移到 C++（`IplImage*` 到
`cv::Mat`，`cvCvtColor` 到 `cv::cvtColor`）。

**其他语言的封装**：

| 语言                       | 方式                                                                                                                                                        | 说明                                     |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| **C 语言项目**               | 官方没有稳定的纯 C 接口；常见做法是写一层 `extern "C"` 的薄封装，或使用社区的 C 包装                                                                                                      | 注意异常不能穿过 C 边界，要在封装里 `try-catch` 并转成错误码 |
| **Objective-C / Swift**  | 官方绑定，模块声明里的 `WRAP objc`（见各模块的 `CMakeLists.txt`），产出 Objective-C 类并可用于 Swift，构建见 `platforms/ios`、`platforms/apple`（本文的源码快照未检出 `modules/objc` 的生成器，细节请以仓库为准） | 与 Java 类似，由生成器读同一套头文件标记                |
| **C\#**（.NET）            | 社区项目 OpenCvSharp、Emgu CV                                                                                                                                  | 不是 OpenCV 官方的一部分                       |
| **Rust、Go、Julia、Ruby 等** | 社区绑定（如 Rust 的 `opencv` crate 也是基于解析 OpenCV 头文件自动生成）                                                                                                       | 版本与功能覆盖看各项目                            |
| **MATLAB**               | 官方 contrib 的 `mexopencv`（社区）或 Computer Vision Toolbox                                                                                                     | —                                      |

**自己做一个绑定的参考**：复用 `hdr_parser.py`
的声明列表，针对目标语言写代码生成器，处理：类型映射（`Mat`、`vector`、`Ptr`、`string`）、所有权（谁释放）、输出参数、异常转换、重载与默认参数。`gen_java.py`、`embindgen.py`、`gen2.py`
三个生成器的结构高度相似，是很好的参考。

## Reference

  - OpenCV
    源码：`modules/java/generator/gen_java.py`、`templates/`、`src/cpp/`、`modules/*/misc/java/gen_dict.json`、`modules/js/generator/embindgen.py`、`platforms/js/opencv_js.config.py`、`modules/core/include/opencv2/core/core_c.h`
  - Emscripten Embind 文档；OpenCV Android 与 OpenCV.js
    教程：<https://docs.opencv.org/4.x/>
