-----

| Title     | OpenCV Build Platform                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:45:28Z`                                 |
| Updated @ | `2026-12-09T09:23:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1796) |

-----

# 跨平台构建：ARM、Android、iOS、WebAssembly 与 RISC-V

OpenCV 的发布覆盖桌面、移动、浏览器与嵌入式，它们的构建方式差别很大：有的用 CMake 工具链文件交叉编译，有的用
`platforms/` 下的 Python 脚本封装。本文按平台说明入口、关键选项与常见坑。源码为 4.15-dev 的
`platforms/` 目录；通用构建流程见 [CMake
构建：流程、选项、依赖与排查](1793_OpenCV_Build_CMake.md)，路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## 交叉编译的共同点

  - 在宿主机上用目标平台的编译器构建，CMake 通过 `-DCMAKE_TOOLCHAIN_FILE=<文件>`
    接收配置：系统名、处理器、编译器路径、sysroot、查找规则；
  - 不能运行目标平台二进制：构建过程中依赖「试运行」的探测会失效，OpenCV 对此做了规避，但**测试要拷到目标机上运行**；
  - 宿主机工具（Python 绑定生成器等）仍在宿主机上运行；
  - `CPU_BASELINE`、`CPU_DISPATCH` 默认值依赖目标架构（见
    `OpenCVCompilerOptimizations.cmake` 中按平台分支的设置），交叉编译时也可能需要手动指定，见 [CPU
    特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)。

## ARM Linux 交叉编译

`platforms/linux/` 下提供了现成的工具链文件：

| 文件                                                  | 目标                                                                    |
| --------------------------------------------------- | --------------------------------------------------------------------- |
| `arm-gnueabi.toolchain.cmake`、`arm.toolchain.cmake` | 32 位 ARM（带 `GNU_MACHINE`、`FLOAT_ABI_SUFFIX` 参数）                       |
| `aarch64-gnu.toolchain.cmake`                       | 64 位 ARM，设置 `GNU_MACHINE=aarch64-linux-gnu` 后复用 `arm.toolchain.cmake` |
| 其他                                                  | `ppc64*`、`mips*`、`riscv*`、`flags-aarch64.cmake` 等                     |

`arm.toolchain.cmake` 里按
`${GNU_MACHINE}${FLOAT_ABI_SUFFIX}-gcc`、`-g++`、`-ld`
去查找编译器，所以要先安装对应的交叉编译器（如
`aarch64-linux-gnu-gcc`）。一个典型流程：

``` bash
cmake -S opencv -B build-aarch64 -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE=opencv/platforms/linux/aarch64-gnu.toolchain.cmake \
  -DCMAKE_BUILD_TYPE=Release -DBUILD_LIST=core,imgproc,ts \
  -DWITH_OPENCL=OFF -DBUILD_TESTS=ON -DBUILD_PERF_TESTS=ON
cmake --build build-aarch64
```

要点：

1.  **NEON** 在 AArch64 上是基线，不用额外选项；32 位 ARM 要确认 `NEON`、`VFPV3` 是否开启；
2.  系统库（zlib、libpng、GTK 等）需要目标平台版本的 sysroot；没有时用 `BUILD_ZLIB=ON`
    等选项走内置版；
3.  编出的测试 `opencv_test_*` 与测试数据（`opencv_extra`）拷到目标机，用
    `OPENCV_TEST_DATA_PATH` 指向数据；
4.  本机就是 ARM（Raspberry Pi、Apple Silicon 上的 Linux 虚拟机）时不需要交叉编译，直接本机构建。

## Android NDK 构建与 JNI

  - 入口：`platforms/android/build_sdk.py`，并配合配置文件（`--config`，默认
    `ndk-18-api-level-21.config.py`，另有 `ndk-25.config.py` 等），指定
    `--sdk_path`、`--ndk_path`，或设置 `ANDROID_SDK`、`ANDROID_NDK` 环境变量。
  - `default.config.py` 里列出了要构建的 ABI：`armeabi-v7a`（带
    NEON）、`arm64-v8a`、`x86_64`、`x86`，每个 ABI 对应一个 `ABI(...)` 对象，用
    `ANDROID_ABI`、`ANDROID_PLATFORM_ID` 等变量驱动 CMake。
  - 构建产物是 Android SDK 包（含 Java 绑定、native 库、`aar` 打包脚本
    `build_aar.sh`、`build_static_aar.py` 等）。
  - **JNI**：Java 绑定由 `modules/java` 的生成器根据头文件里 `CV_EXPORTS_W` 等标记生成 Java
    类与 JNI 胶水（C++ 侧的 `*_jni.cpp`），见 [Java 与 Android 绑定 JNI
    的生成机制](1835_OpenCV_Binding_Others.md)。
  - Android 上默认关闭 OpenCL（`WITH_OPENCL` 默认非 Android），`BUILD_SHARED_LIBS`
    默认关闭（静态库），这些是 `CMakeLists.txt` 里的默认值。

常见坑：NDK 版本与配置文件不匹配（选对应的 `ndk-*.config.py`）；STL 选择（脚本里 `ANDROID_STL`
在不同配置下是 `gnustl_static` 或 `c++_shared`）；16 KB 页大小对齐在较新的 ABI
配置里用 `ANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON` 打开。

## iOS 与 Apple Silicon 构建

  - iOS：`platforms/ios/build_framework.py`，参数
    `--iphoneos_archs`、`--iphonesimulator_archs`、`--build_only_specified_archs`；产物是
    framework，Catalyst 与 visionOS
    有对应的目标与脚本（`build_visionos_framework.py`）。
  - macOS：`platforms/osx/build_framework.py`；Apple 平台统一打包为 xcframework 用
    `platforms/apple/build_xcframework.py`。
  - Apple Silicon（arm64 的 macOS）本机构建不需要工具链文件；注意
    `-DCMAKE_OSX_ARCHITECTURES=arm64;x86_64` 可生成通用二进制，但 SIMD
    分派要两个架构分别处理。
  - Apple 平台默认值：`BUILD_SHARED_LIBS` 在 Apple framework
    构建下关闭；`BUILD_ZLIB`、`BUILD_PNG`、`BUILD_JPEG` 等在 Apple
    上默认走内置源码（见 `CMakeLists.txt`），与 Linux 默认不同。
  - 部分后端在 Apple 上默认不可用：`OPENCV_DNN_OPENCL` 默认 `NOT APPLE`，OpenCL 在 macOS
    上已被苹果弃用，建议关注 Metal 与 Accelerate 的替代方案。

## WebAssembly 编译 opencv.js

  - 前置：安装 Emscripten，激活 `emsdk` 环境；
  - 构建命令（来自 `platforms/js/README.md`）：

<!-- end list -->

``` bash
emcmake python <opencv_src_dir>/platforms/js/build_js.py <build_dir> --build_wasm --simd --threads
```

成功后产物是 `<build_dir>/bin/opencv.js`；

  - 关键参数：`--build_wasm`（WebAssembly 格式）、`--disable_wasm`（asm.js
    格式）、`--simd`（WASM SIMD 优化）、`--threads`（多线程，需要浏览器支持
    SharedArrayBuffer）、`--build_test`、`--build_wasm_intrin_test`；
  - 导出的 API 由 `platforms/js/opencv_js.config.py` 里的白名单决定，哪些模块与函数进入 JS
    绑定，在这里增删；
  - Universal Intrinsics 有 WASM 后端，`BUILD_WASM_INTRIN_TESTS` 控制对应测试，见
    [各指令集的特性与坑](1763_OpenCV_SIMD_ISA.md)；
  - 使用介绍见 [OpenCV.js](0339_OpenCV_js.md)，绑定机制见 [JavaScript 绑定与
    WebAssembly](1835_OpenCV_Binding_Others.md)。

## RISC-V 平台构建与优化

  - 工具链：`platforms/linux/riscv64-gcc.toolchain.cmake`、`riscv64-clang.toolchain.cmake`，还有
    `riscv64-071-gcc`（面向 RVV 0.7.1 的编译器）和
    `riscv64-andes-gcc`；`flags-riscv64.cmake` 里按 `ENABLE_RVV` 或
    `RISCV_RVV_SCALABLE` 选择 `-march=rv64gcv`（带向量扩展）还是 `-march=rv64gc`；
  - CPU 优化：`OpenCVCompilerOptimizations.cmake` 对 RISC-V 只声明了 `RVV`
    一个已知优化项，用
    `ocv_default_baseline_detect_and_check_dispatch()` 检测基线；
  - 代码侧：Universal Intrinsics 有 RVV 后端（可扩展向量类型，见 [Universal Intrinsics
    设计与文件组织](1759_OpenCV_SIMD_Overview.md)），并且仓库的
    `hal/riscv-rvv`、`hal/ndsrvp` 提供 HAL 级的 RVV 实现，见 [HAL
    函数级替换接口](1770_OpenCV_HAL_Replacement.md)；
  - 运行与测试：可以用 QEMU 的用户模式运行交叉编译的测试，也可以直接在 RISC-V 开发板上本机构建；
  - 优化时的重点：RVV 向量长度是可变的（VLEN），不要把 128 位当成常量，见
    [各指令集的特性与坑](1763_OpenCV_SIMD_ISA.md)。

## 各平台对比

| 平台          | 入口                                          | 产物                      | 默认 SIMD                        |
| ----------- | ------------------------------------------- | ----------------------- | ------------------------------ |
| ARM Linux   | 工具链文件                                       | 库与测试二进制                 | NEON（AArch64 基线）               |
| Android     | `build_sdk.py`                              | SDK、aar                 | NEON（arm64-v8a）                |
| iOS / macOS | `build_framework.py`、`build_xcframework.py` | framework / xcframework | NEON；x86\_64 的 macOS 走 SSE/AVX |
| WebAssembly | `emcmake` + `build_js.py`                   | `opencv.js`             | 可选 WASM SIMD                   |
| RISC-V      | 工具链文件                                       | 库与测试二进制                 | 可选 RVV                         |

## Reference

  - OpenCV
    源码：`platforms/linux/*.toolchain.cmake`、`platforms/android/build_sdk.py`、`platforms/ios/build_framework.py`、`platforms/js/build_js.py`、`cmake/OpenCVCompilerOptimizations.cmake`
  - OpenCV 平台文档：<https://opencv.org/platforms/>
