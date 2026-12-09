-----

| Title     | OpenCV Core Utility                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:46:05Z`                                 |
| Updated @ | `2026-12-09T09:24:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1801) |

-----

# 通用设施：Algorithm、FileStorage 与 TickMeter

OpenCV 的 `core` 里有几个贯穿各模块的小设施：`Algorithm`
是所有「可保存、可加载、带工厂函数」的算法类的基类；`FileStorage`
负责把参数和数据存成 XML、YAML、JSON；`TickMeter` 与 `getTickCount`
是计时工具。写新的算法类、保存模型、做性能测量都会用到。本文基于
4.15-dev
源码（`core.hpp`、`persistence.hpp`、`utility.hpp`、`algorithm.cpp`、`system.cpp`）。路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## Algorithm 基类与参数序列化

`cv::Algorithm`（`core.hpp`）是一个很薄的抽象类，接口只有几个虚函数：

| 方法                                   | 作用                           |
| ------------------------------------ | ---------------------------- |
| `clear()`                            | 清空算法状态，默认什么都不做               |
| `write(FileStorage& fs) const`       | 把参数写进文件存储，默认空实现              |
| `read(const FileNode& fn)`           | 从文件节点读参数，默认空实现               |
| `empty() const`                      | 对象是否为空（未训练、未加载），默认返回 `false` |
| `save(const String& filename) const` | 保存到文件，内部依赖子类的 `write`        |
| `getDefaultName() const`             | 返回字符串标识，同时是保存时的顶层节点名         |
| `writeFormat(FileStorage&)`          | 保护方法，写入格式版本信息                |

注意：4.x 的 `Algorithm` **没有**通用的 `set("name", value)` / `get("name")`
动态参数表（早期的 2.x 有）；参数通过各子类自己的 `setXxx` / `getXxx` 虚函数暴露，并用
`CV_WRAP` 标记给 Python 等绑定，见 [hdr\_parser 解析头文件与 CV\_WRAP CV\_EXPORTS\_W
宏](1833_OpenCV_Binding_Python.md)。

**工厂与加载**：约定子类提供静态的 `create()`，返回 `Ptr<子类>`；`Algorithm`
的静态模板函数在此基础上提供加载：

``` cpp
Ptr<SVM> svm = Algorithm::load<SVM>("my_svm_model.xml");          // 从文件
Ptr<SVM> svm2 = Algorithm::loadFromString<SVM>(modelString);        // 从字符串
Ptr<SVM> svm3 = Algorithm::read<SVM>(fileNode);                     // 从节点
```

它们的实现（`core.hpp`）是：打开 `FileStorage`（字符串版本用 `READ + MEMORY`）→
取节点（`getFirstTopLevelNode()` 或名字对应的节点）→ `_Tp::create()` →
`obj->read(fn)` → 若 `!obj->empty()`
返回，否则返回空指针。所以子类要实现三样东西：`create()`、`read()`、`write()`，并且在读失败时让
`empty()` 返回 `true`。

**为新算法类加持久化的步骤**：

1.  继承 `cv::Algorithm`（或它的某个中间基类），在头文件里声明纯接口，用 `CV_EXPORTS_W` 标记；
2.  用 pimpl 实现，在 `.cpp` 里写 `Impl` 并提供 `create()`；
3.  实现 `write(FileStorage&)`：用 `fs << "param" << value` 写每个参数，必要时先调用
    `writeFormat(fs)` 写入版本号；
4.  实现 `read(const FileNode&)`：用 `fn["param"] >> value`
    读，读不到时给默认值或保持对象为空；
5.  实现 `getDefaultName()`，返回形如 `"opencv_ml_svm"`
    的唯一标识（命名约定：`opencv_<模块>_<算法>`）。

这套机制的使用范围：ml 里的模型、特征检测器、背景建模、立体匹配等都继承自 `Algorithm`，所以它们的 `save` 与 `load`
用法一致。

## FileStorage 与持久化格式

`cv::FileStorage`（`persistence.hpp`、`persistence*.cpp`）读写结构化数据。

**模式与格式**（`FileStorage::Mode` 枚举）：

| 常量                                                     | 含义                                                          |
| ------------------------------------------------------ | ----------------------------------------------------------- |
| `READ`(0)、`WRITE`(1)、`APPEND`(2)                       | 读、写、追加                                                      |
| `MEMORY`(4)                                            | 标志：读时数据来自传入的字符串，写时写入内部缓冲（之后用 `releaseAndGetString()` 取出）    |
| `FORMAT_AUTO`、`FORMAT_XML`、`FORMAT_YAML`、`FORMAT_JSON` | 格式标志；自动模式按文件扩展名判断（`.xml`、`.yml`、`.yaml`、`.json`），内存模式需要显式指定 |
| `BASE64`、`WRITE_BASE64`                                | 把原始数据（如大矩阵）用 Base64 编码写入，文件更紧凑，写入与解析更快                      |

实现按格式分成独立的文件：`persistence_xml.cpp`、`persistence_yml.cpp`、`persistence_json.cpp`，通用逻辑在
`persistence.cpp`，Base64 在 `persistence_base64_encoding.cpp`，各种类型的读写适配在
`persistence_types.cpp`。

**写与读的用法**：

``` cpp
{   // 写
    cv::FileStorage fs("cfg.yml", cv::FileStorage::WRITE);
    fs << "threshold" << 0.5
       << "kernel" << cv::Mat::eye(3, 3, CV_32F)
       << "points" << "[" << cv::Point(1, 2) << cv::Point(3, 4) << "]"
       << "meta" << "{" << "name" << "demo" << "n" << 3 << "}";
}   // 析构时关闭并落盘
{   // 读
    cv::FileStorage fs("cfg.yml", cv::FileStorage::READ);
    double t;  fs["threshold"] >> t;
    cv::Mat k; fs["kernel"] >> k;
    std::string name = (std::string)fs["meta"]["name"];
}
```

要点：

  - `fs << "key" << value` 的写法；映射用 `"{" ... "}"`，序列用 `"[" ... "]"`；读取时
    `fs["key"]` 得到 `FileNode`，`>>` 或类型转换取值，也支持迭代 `FileNodeIterator`；
  - 自定义类型要提供 `void write(FileStorage&, const std::string&, const T&)` 与
    `void read(const FileNode&, T&, const T& default)`
    两个自由函数，`Algorithm` 的子类通过 `write(FileStorage&)` 与
    `read(const FileNode&)` 方法参与；
  - 数据大时（模型权重、点云）用 `WRITE_BASE64`，文本格式的逐数字输出会很慢也很大；
  - 输出文件是否 gzip 压缩由扩展名决定（`.xml.gz`、`.yml.gz`），源码里有对应处理；
  - **安全**：解析来自不可信来源的 XML、YAML、JSON 时，要把它当作不可信输入，解析器的缺陷会影响整个进程，参见
    [质量保障：Sanitizer、覆盖率、fuzz 与
    CI](1785_OpenCV_Test_Quality.md) 与 [解码器的安全性与
    fuzz](1821_OpenCV_ImgCodecs_Codec.md)。

DNN、标定、级联分类器的配置文件都用这套格式，例如相机标定结果的 `.yml`、`haarcascade_*.xml`。

## TickMeter 与计时

底层函数（`utility.hpp`、`system.cpp`）：

| 函数                   | 说明                                                             |
| -------------------- | -------------------------------------------------------------- |
| `getTickCount()`     | 返回计时器的 tick 数，4.15-dev 里基于 `std::chrono::steady_clock`         |
| `getTickFrequency()` | tick 每秒的数量，由 `steady_clock` 的周期推出                              |
| `getCPUTickCount()`  | x86 与 ppc 的 GCC 下读 CPU 周期计数器（如 `rdtsc`），其他平台回退到 `getTickCount` |

秒数 = tick 差 / `getTickFrequency()`。`steady_clock`
保证单调，不受系统时间调整影响，适合测时间间隔；`getCPUTickCount`
的周期数受频率缩放、多核同步等因素影响，只适合粗略的相对比较。

`cv::TickMeter` 封装了「多次计时 + 统计」，接口都带 `CV_WRAP`（Python 里也能用）：

| 方法                                                                | 含义                                |
| ----------------------------------------------------------------- | --------------------------------- |
| `start()`、`stop()`                                                | 开始、结束一次计时，`stop` 时累加次数与总时间，记录最近一次 |
| `reset()`                                                         | 清零                                |
| `getCounter()`                                                    | 计时次数                              |
| `getTimeTicks()`、`getTimeMicro()`、`getTimeMilli()`、`getTimeSec()` | 累计时间                              |
| `getLastTimeSec()` 等                                              | 最近一次时间                            |
| `getAvgTimeSec()`、`getAvgTimeMilli()`                             | 平均每次耗时                            |
| `getFPS()`                                                        | 帧率，约等于次数 / 总时间                    |

``` cpp
cv::TickMeter tm;
for (int i = 0; i < 100; ++i) {
    tm.start();
    cv::GaussianBlur(src, dst, cv::Size(5, 5), 0);
    tm.stop();
}
std::cout << tm.getAvgTimeMilli() << " ms, " << tm.getFPS() << " fps\n";
```

做性能测量时的注意事项：

1.  先做一次**预热**（第一次调用有初始化、页缺失、OpenCL 编译等开销），不要计入统计；
2.  多次重复取平均或中位数；
3.  异步后端（OpenCL、CUDA）要在 `stop`
    之前同步（`cv::ocl::finish()`、`cudaDeviceSynchronize`），否则测到的只是提交命令的时间；
4.  正式的性能回归应使用 perf 测试框架而不是手写计时，它处理了预热、迭代次数、统计与基线比较，见
    [性能测试写法](1783_OpenCV_PerfTest_Writing.md)；
5.  更深入的剖析工具见 [性能分析工具](1804_OpenCV_Profile_Tools.md)。

## Reference

  - OpenCV
    源码：`modules/core/include/opencv2/core.hpp`（`Algorithm`）、`modules/core/src/algorithm.cpp`、`modules/core/include/opencv2/core/persistence.hpp`、`modules/core/src/persistence*.cpp`、`modules/core/include/opencv2/core/utility.hpp`（`TickMeter`）、`modules/core/src/system.cpp`
  - OpenCV 文档：File Input and Output using XML / YAML / JSON files
