# Agent Note: 恢复 CUDA 13 构建与真实 CTest 发现

Status: implemented

## Problem

在 RTX 5070 Ti（sm_120）/ CUDA 13.3 上有三类验证信号失真。第一，preset 默认
架构仍包含 `compute_70`，而 CUDA 13 已移除 Volta 及更早架构的离线编译，干净
`cmake --preset default` 在 compiler probe 阶段直接失败。第二，手工指定 sm_120
绕过架构问题后，SGEMM benchmark 又因 `cudaDeviceProp::clockRate` 与
`memoryClockRate` 已不可用而失败，导致 `sgemm_tutorial_tests` 等 19 个测试只注册为
`*_NOT_BUILT`。第三，补齐构建后发现测试 main 在执行 `--gtest_list_tests` 时也向
stdout 打印 GPU 信息，`gtest_discover_tests` 把这些输出行当成测试名，生成 7 个
永远不会匹配真实用例的 `GPU Device: ...` CTest 条目；它们以空 filter 通过，
虚增测试总数。第四，同一理论峰值函数不认识 sm_120，按 default 64 FP32 cores/SM
估算，会把 Blackwell consumer 实际的 128 cores/SM 低估一半。

## Decision

默认 preset 的架构下界从 sm_70 调整为 sm_75；Volta 仍保留显式 `volta`
preset，但标注为 CUDA 12.x 路径。根模块与各 standalone fallback 在无显式架构时按
CUDA compiler 版本选择默认列表：CUDA 13 起使用 `75;80;86`，CUDA 12 及更早仍保留
`70` 兼容路径。SGEMM benchmark 的理论峰值计算改用 `cudaDeviceGetAttribute` 读取
`cudaDevAttrClockRate` 与 `cudaDevAttrMemoryClockRate`，保持原有 kHz 单位和峰值公式，
不再依赖 CUDA 13 移除的 `cudaDeviceProp` 字段；`prop.major == 12` 的 Blackwell
consumer 按 128 FP32 cores/SM 计算理论峰值。测试 main 只在非
`--gtest_list_tests` 模式下打印 GPU 信息，判断使用 `GTEST_FLAG_GET(list_tests)`；
正常执行测试时仍保留硬件上下文输出。

## Alternatives considered

- **在 CMake 中过滤用户显式传入的 sm_70** — 可以保留 preset 文本不变；
  但 `project()` 的 CUDA compiler probe 在执行任何项目逻辑前就会因 `compute_70`
  失败，根 CMake 没有机会修正 preset，否决。
- **所有默认列表继续无条件包含 sm_70** — 能最大化旧硬件覆盖；但 CUDA 13 已移除
  pre-Turing 离线编译，默认 preset 会在配置期失败，而 Volta 用户仍可用 CUDA 12.x
  加显式 `volta` preset，否决。
- **按 CUDA 版本条件编译，旧版本继续读 `cudaDeviceProp`** — 改动表面上更小；
  但同一语义会分裂成两条实现，而 device attribute 在支持的旧 CUDA 版本同样可用，
  没有必要保留遗留字段路径，否决。
- **删除测试中的 GPU 信息输出** — 最彻底地避免 discovery 污染；但 GPU 名称、
  compute capability 和显存对本地 CUDA 测试排查仍有价值，保留并仅在 list 模式
  抑制更合适，否决。
- **把 GPU 信息改打 stderr** — 也能避开 discovery 的 stdout 解析；但正常测试日志
  仍会把诊断信息和测试结果混在一起，而且依赖 CTest/gtest 输出解析细节，否决。

## Consequences

- **收益**：CUDA 13.3 下干净 preset 配置恢复，sm_120 根构建完成；CTest 不再出现
  19 个 `*_NOT_BUILT` 失败，也不再用 7 个空 filter 假测试虚增通过率，最终 262 个
  条目都对应真实 GoogleTest 用例。CUDA 12 的无 preset fallback 仍保留 sm_70。
- **代价与已知上限**：默认 preset 不再为 Volta 直接产出 sm_70 二进制，Volta 用户必须
  使用 CUDA 12.x 和显式 `volta` preset；实现只验证 CUDA 13.3 一条当前 lane，不证明所有
  CUDA 12.x 与旧 GPU 组合。`GTEST_FLAG_GET` 绑定仓库当前 GoogleTest 1.14 Discovery
  机制，若未来改用其他测试注册方式，需要同步复查 stdout 约束。

## Verification

修复前 `cmake --build build -- -j2` 在 `benchmark.cuh` 的两个 removed field 上失败；
首次补构建后 `ctest --test-dir build --output-on-failure` 为 269/269，但前 7 项是
`GPU Device: ...` 伪测试。最终干净执行 `cmake --preset default &&
cmake --build --preset default -- -j2 && ctest --preset default`（CUDA 13.3，
架构列表 `75;80;86`，经 compute_86 PTX 在 sm_120 上运行）为 262/262；加入 Blackwell
core count 后 `cmake --build --preset default --target sgemm_tutorial_benchmark -- -j2`
通过，且
`build/default/01-sgemm-tutorial/sgemm_tutorial_tests[1]_tests.cmake` 首项为
`ErrorDetectionTest.StandardKernelErrorDetection`，不再包含 GPU 信息伪条目。
`npm run verify-notes`（9 篇）与 `git diff --check` 通过。
