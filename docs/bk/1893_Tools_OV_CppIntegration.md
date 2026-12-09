-----

| Title     | Tools OV CppIntegration                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:50Z`                                 |
| Updated @ | `2026-12-09T10:46:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1893) |

-----

# C++ 应用集成

在 C++ 项目里集成 OpenVINO，要处理三件事：模型生命周期、线程安全、错误处理。搭建工程见 [C 与 C++
工程搭建](1849_Tools_OV_CppProject.md)。

## 对象关系

``` mermaid
flowchart TD
    A[ov::Core] --> B[ov::Model]
    B --> C[ov::CompiledModel]
    C --> D1[ov::InferRequest 1]
    C --> D2[ov::InferRequest 2]
```

图说明：`Core` 创建一次即可；`CompiledModel` 昂贵，应长期持有；请求轻量，按并发数创建。

## 推荐写法

``` cpp
class Detector {
public:
    explicit Detector(const std::string& xml) {
        compiled_ = core_.compile_model(xml, "AUTO",
            ov::hint::performance_mode(ov::hint::PerformanceMode::LATENCY),
            ov::cache_dir("cache"));
        request_ = compiled_.create_infer_request();
    }
    ov::Tensor run(const ov::Tensor& in) {
        request_.set_input_tensor(in);
        request_.infer();
        return request_.get_output_tensor();
    }
private:
    ov::Core core_;
    ov::CompiledModel compiled_;
    ov::InferRequest request_;
};
```

其中：

  - 成员顺序保证析构时先释放请求，再释放编译模型，最后释放 `Core`。
  - 返回的输出张量属于请求内部，多线程需要拷贝或每线程一个请求。

## 线程安全

  - `CompiledModel` 可被多个线程共享创建请求。
  - 同一个 `InferRequest` 不能被多个线程同时使用。
  - 多请求并行见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md)，请求细节见 [InferRequest
    详解](1874_Tools_OV_InferRequest.md)。

## 错误处理

用 `try / catch (const ov::Exception&)` 包住编译与推理，见
[日志与错误处理](1878_Tools_OV_Logging.md)。

## Reference

  - [Integrate OpenVINO with Your
    Application](https://docs.openvino.ai/2025/openvino-workflow/running-inference/integrate-openvino-with-your-application.html)
