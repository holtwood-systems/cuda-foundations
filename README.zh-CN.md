# cuda-foundations

[English](README.md) | [简体中文](README.zh-CN.md)

cuda-foundations 是一个 CUDA 算子工程教学仓库。它从第一个正确的 SGEMM 开始，围绕同一个 kernel 逐级优化，再把这些方法带进小型算子库和推理系统示例。

仓库状态为 **stable**：四个模块已经完成，后续只做正确性修复和教学打磨。2026-08-23 在 RTX 3060 Laptop（sm_86、CUDA 12.0）上运行 `ctest --preset default`，结果为 261/261 通过。2026-12-22 在 RTX 5070 Ti（sm_120、CUDA 13.3）本地 lane 运行 CTest，结果为 262/262 通过。

## 内容

| 模块 | 内容 |
|------|------|
| [01-sgemm-tutorial](01-sgemm-tutorial/README.md) | 核心 SGEMM 优化阶梯 |
| [02-tensorcraft-core](02-tensorcraft-core/README.md) | 小型 header-only 算子库组织方式 |
| [03-hpc-advanced](03-hpc-advanced/README.md) | 进阶 CUDA/HPC 实验和教学 kernel |
| [04-inference-engine](04-inference-engine/README.md) | 把前面组件拼成小型推理系统的教学预览 |

模块 01 是本仓的主线：

```text
naive SGEMM
  → shared memory 分块
  → 消除 bank conflict
  → double buffering
  → WMMA Tensor Core
  → cuBLAS 对照
```

每一级都是独立 kernel，并配正确性检查和 benchmark。目标不是超过 cuBLAS，而是看清每一步解决了什么瓶颈、代价是什么。

## 项目边界

本仓库负责 CUDA 编程基础、内存层级、SGEMM 优化、算子库组织方式和测量方法。

它不负责：

- 生产级推理运行时：见 [tiny-llm](https://github.com/holtwood-systems/tiny-llm)
- 完整 FlashAttention 深挖：见 [cuflash](https://github.com/holtwood-systems/cuflash)
- Serving、分页 KV 和 continuous batching：见 [paged-serving](https://github.com/holtwood-systems/paged-serving)

模块 03 里的 FlashAttention 是教学简化版；维护中的完整实现位于 `cuflash`。

## 快速开始

```bash
git clone https://github.com/holtwood-systems/cuda-foundations.git
cd cuda-foundations

cmake --list-presets
cmake --preset default
cmake --build --preset default
ctest --preset default
```

第一个模块也可以独立构建：

```bash
cd 01-sgemm-tutorial
make GPU_ARCH=sm_86
make test
```

根 CMake 图覆盖四个模块、`common/` 和 `examples/`。GitHub Actions 只做 CPU-safe 检查；真正的 CUDA 编译和运行验证需要在本地 NVIDIA GPU 上完成。

## 文档

- [中文文档](docs/zh/index.md)
- [English documentation](docs/en/index.md)
- [快速开始](docs/zh/guides/getting-started.md)
- [开发流程](docs/zh/guides/workflow.md)
- [变更日志](CHANGELOG.md)

## 环境要求

| 组件 | 最低版本 | 推荐版本 |
|------|----------|----------|
| CUDA Toolkit | 12.0 | 12.x / 13.x |
| CMake | 3.20 | 3.24+ |
| 编译器 | GCC 9 / Clang 10 | GCC 11+ |
| GPU | Volta (sm_70) | Ampere / Ada / Hopper / Blackwell |

CUDA 13 已移除 Volta 及更早架构的离线编译。Volta 构建保留为 CUDA 12.x 路径，需要显式使用 `volta` preset；CUDA 13 默认 preset 从 Turing（sm_75）开始。

## 参考资料

- [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
- [CUTLASS](https://github.com/NVIDIA/cutlass)
- [Simon Boehm's GEMM Tutorial](https://siboehm.com/articles/22/CUDA-MMM)

## License

[MIT](LICENSE)
