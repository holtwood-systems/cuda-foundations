---
outline: [2, 3]
---

# 03-HPC Advanced

Advanced CUDA / HPC tutorial module focusing on complex operator organization, GEMM optimization paths, property-based testing, and new architecture experiments.

## Prerequisites

Completion of `01-sgemm-tutorial` and `02-tensorcraft-core` is recommended.

## Important note

`src/07_cuda13_features/` currently contains **teaching-oriented placeholder /
compatibility implementations** that demonstrate interfaces, organization and
experiment directions; they must **not** be read as complete production-grade
Hopper / Blackwell implementations.

In particular:

- TMA
- Thread Block Clusters
- FP8 GEMM

These are better treated as learning entry points and a base for future work
than as full wrappers of the real hardware features.

## Contents

- GEMM optimization path (Naive → Pipeline)
- Reduction / Attention / Convolution / Quantization examples
- GoogleTest + RapidCheck testing
- Optional Python bindings
- CUDA 12/13 experimental features

## Sub-topics

- [GEMM Optimization](./03/gemm-optimization.md)
- [Memory Optimization](./03/memory-optimization.md)
- [Reduction Optimization](./03/reduction-optimization.md)
- [Flash Attention](./03/flash-attention.md)
- [CUDA 13 Features](./03/cuda13-features.md)

## References
