# cuda-foundations

[English](README.md) | [简体中文](README.zh-CN.md)

cuda-foundations is a teaching repository for CUDA kernel engineering. It starts with a correct SGEMM, optimizes the same kernel step by step, and then reuses those ideas in a small operator library and inference-oriented examples.

The repository is **stable**: the four modules are complete and only correctness fixes or teaching refinements are expected. On the recorded test machine (RTX 3060 Laptop, sm_86, CUDA 12.0, 2026-08-23), `ctest --preset default` passed 261/261 tests. A newer local lane (RTX 5070 Ti, sm_120, CUDA 13.3, 2026-12-22) passed 262/262 tests.

## What is inside

| Module | Focus |
|--------|-------|
| [01-sgemm-tutorial](01-sgemm-tutorial/README.md) | The main SGEMM optimization ladder |
| [02-tensorcraft-core](02-tensorcraft-core/README.md) | A compact header-only operator library layout |
| [03-hpc-advanced](03-hpc-advanced/README.md) | Advanced CUDA/HPC experiments and teaching kernels |
| [04-inference-engine](04-inference-engine/README.md) | A small inference-system preview built from the earlier pieces |

Module 01 is the core of the repository:

```text
naive SGEMM
  → shared-memory tiling
  → bank-conflict-free layout
  → double buffering
  → WMMA Tensor Core
  → cuBLAS comparison
```

Each step is a separate kernel with correctness checks and a benchmark. The point is not to beat cuBLAS; it is to understand what each optimization changes and why.

## Scope

This repository covers CUDA programming fundamentals, memory hierarchy, SGEMM optimization, operator-library organization, and measurement methodology.

It intentionally does not try to be:

- a production inference runtime — see [tiny-llm](https://github.com/holtwood-systems/tiny-llm)
- a deep FlashAttention implementation — see [cuflash](https://github.com/holtwood-systems/cuflash)
- a serving system — see [paged-serving](https://github.com/holtwood-systems/paged-serving)

The FlashAttention kernel in module 03 is a teaching simplification. The maintained deep implementation is in `cuflash`.

## Quick start

```bash
git clone https://github.com/holtwood-systems/cuda-foundations.git
cd cuda-foundations

cmake --list-presets
cmake --preset default
cmake --build --preset default
ctest --preset default
```

The first module can also be built standalone:

```bash
cd 01-sgemm-tutorial
make GPU_ARCH=sm_86
make test
```

The root CMake graph covers all four modules, `common/`, and `examples/`. GitHub Actions only runs CPU-safe checks; real CUDA validation needs a local NVIDIA GPU.

## Documentation

- [English documentation](docs/en/index.md)
- [中文文档](docs/zh/index.md)
- [Getting started](docs/en/guides/getting-started.md)
- [Development workflow](docs/en/guides/workflow.md)
- [Changelog](CHANGELOG.md)

## Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| CUDA Toolkit | 12.0 | 12.x / 13.x |
| CMake | 3.20 | 3.24+ |
| Compiler | GCC 9 / Clang 10 | GCC 11+ |
| GPU | Volta (sm_70) | Ampere / Ada / Hopper / Blackwell |

CUDA 13 removed offline compilation for Volta and earlier GPUs. Volta builds remain a CUDA 12.x path through the explicit `volta` preset; CUDA 13 default presets start at Turing (sm_75).

## References

- [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
- [CUTLASS](https://github.com/NVIDIA/cutlass)
- [Simon Boehm's GEMM Tutorial](https://siboehm.com/articles/22/CUDA-MMM)

## License

[MIT](LICENSE)
