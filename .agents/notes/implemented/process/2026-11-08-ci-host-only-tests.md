# Agent Note: CPU smoke job 实际执行 host-only 测试

Status: implemented

## Problem

`.github/workflows/ci.yml` 的 `cuda-build-smoke` 在 GPU-less runner 上构建
全部模块，然后只运行：

```bash
ctest --test-dir build/ci -N
```

`-N` 只列出测试，不执行。于是这个 job 实际只验证“能编译、能发现测试”；
`test_logger.cpp`、`test_config.cpp` 这类完全不依赖 CUDA 的用例从未在 CI
中运行。一个只改 logger/config 的回归可以带着绿色 CI 合入。

## Decision

在列出测试之后增加一步，运行纯主机用例：

```yaml
- name: Run host-only tests
  run: >-
    ./build/ci/bin/mini_inference_tests
    --gtest_filter='LoggerTest.*:ConfigTest.*'
```

只选 `LoggerTest` 与 `ConfigTest`：两者的头文件（`logger.h`、`config.h`）
只依赖标准库，fixture 不调用任何 CUDA API；其余测试（GEMM、Tensor、
MemoryPool、StreamManager 等）需要真实设备或 CUDA runtime 语义，继续留给
GPU workflow。

## Alternatives considered

- **在 CPU runner 上直接跑完整 `ctest`**：绝大多数用例会因无 GPU 失败，
  需要给每个 fixture 加 skip 逻辑或按名称过滤；当前测试没有统一的
  “无设备即 skip”约定，改动面更大。
- **新建一个只编译 host 测试的 target**：需要把测试源从 CUDA 语言拆开、
  为 `MemoryPool` 等提供 allocator 注入，属于结构性重构；先执行已有的
  纯主机用例成本更低。
- **保持 `ctest -N` 不变，只依赖 GPU workflow**：GPU workflow 是手动/打
  tag 触发，PR 阶段仍然没有 host 测试门禁。

## Consequences

Benefits:

- 每次 CPU CI 构建实际执行约 38 个 Logger/Config 用例，能拦住纯主机代码的
  回归。
- 不改变 GPU workflow，也不要求 CPU runner 具备 CUDA 设备。

Costs and limits:

- 覆盖范围只限这两个 suite；Tensor/MemoryPool 等仍只能在 GPU 机器上跑。
- `mini_inference_tests` 链接了 CUDA runtime；在 CPU runner 上能启动是因为
  这些 suite 不调用 CUDA API，而不是因为测试与 CUDA 解耦。
- 新增的过滤列表需要随 suite 名称维护；重命名 `LoggerTest`/`ConfigTest`
  会让过滤匹配不到用例（gtest 对空匹配返回 0，不会报错）。

## Verification

- `python3 -c "import yaml; ..."` 解析 `.github/workflows/ci.yml` 成功，
  新步骤位于 `ctest -N` 之后。
- 检查 `logger.h` / `config.h` 只包含标准库头；`test_logger.cpp` /
  `test_config.cpp` 的 fixture 与测试体不调用 CUDA API。
- 已确认 `gtest_discover_tests` 在构建期会以 `--gtest_list_tests` 运行同一
  二进制，因此全部测试 TU 的静态初始化在 GPU-less runner 上已经成功，
  过滤执行不会在启动阶段失败。
- 未运行：GitHub Actions 实跑、`cmake --build`、`mini_inference_tests`
  本体（本机无 nvcc/CUDA 设备）。新步骤的二进制路径
  `build/ci/bin/mini_inference_tests` 来自根 `CMakeLists.txt` 的
  `CMAKE_RUNTIME_OUTPUT_DIRECTORY=${CMAKE_BINARY_DIR}/bin`。
