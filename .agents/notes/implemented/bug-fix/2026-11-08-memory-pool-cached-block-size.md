# Agent Note: MemoryPool 复用缓存块时记录真实容量

Status: implemented

## Problem

`04-inference-engine/include/memory_pool.h` 的 `allocate(size)` 用
`free_blocks_.lower_bound(size)` 找一个足够大的缓存块，但命中后写回：

```cpp
allocated_blocks_[ptr] = size;   // 本次请求大小，而不是缓存块容量
```

`deallocate(ptr)` 随后按 `allocated_blocks_[ptr]` 把块重新插入
`free_blocks_`：

```cpp
size_t size = it->second;
free_blocks_.insert({size, ptr});
stats_.cached_size += size;
```

于是 8192 字节的缓存块被 1024 字节请求复用后，会以 1024 字节的身份回到
缓存：

- 块的真实容量永久丢失，后续 8192 字节请求无法再命中，只能重新
  `cudaMalloc`；
- `stats_.cached_size` 先减 8192、再加 1024，统计与真实缓存字节数不一致；
- 反复的“大块小块复用”会逐步把缓存池缩水，违背 MemoryPool 的复用目的。

## Decision

缓存命中时记录块的真实容量：

```cpp
size_t cached_size = it->first;
...
allocated_blocks_[ptr] = cached_size;
```

这样 `deallocate()` 按原始容量归还，`cached_size` 记账平衡，后续同尺寸或
更小的请求都能继续命中。

## Alternatives considered

- **在 `allocated_blocks_` 里同时记录请求大小和容量**：需要额外的 map 或
  结构体，但调用方只会用到容量；请求大小对池的复用逻辑没有价值。
- **只复用大小完全相等的块**（`equal_range`）：实现简单，但会放弃
  “大块可满足小请求”的缓存收益，降低命中率。
- **按 2 的幂分级缓存**：能避免尺寸碎片，但改变了分配策略和显存占用，
  超出本 bug 的修复范围。

## Consequences

Benefits:

- 复用后的块保留原始容量；大块不会被一次小块请求“缩水”。
- `cached_size`、`free_blocks_` 与真实缓存容量重新一致。
- 精确尺寸命中的行为不变。

Costs and limits:

- 缓存块被小请求占用期间，大请求仍无法使用该块（本来就被占用）；但归还后
  可以恢复。
- 池仍按首次 `cudaMalloc` 的尺寸记账，不做尺寸合并或拆分。

## Verification

- 主机侧 shim harness：symlink 真实 `memory_pool.h`，用
  `cudaMalloc`/`cudaFree` 的假实现记录分配并检测重复释放。
  - 修复后：`ALL PASS`（8192 块被 1024 请求复用后，`cached_size` 恢复
    8192，下一次 8192 请求命中同一块）。
  - 同一 harness 对旧代码（`allocated_blocks_[ptr] = size`）：4 项断言失败，
    包括容量缩水和后续 8192 请求 miss。
- 新增 gtest 用例
  `MemoryPoolTest.CacheHitPreservesLargerCachedBlockCapacity`，随 GPU
  workflow 执行。
- `clang-format --dry-run --Werror` 通过。
- CUDA 12.2.2 devel 容器内用 `g++ -fsyntax-only` 编译
  `tests/test_memory_pool.cpp`（含真实 `common.h`、cuBLAS/CUDA 头与
  GTest）：通过。
- 未运行：真实 CUDA 全量构建与 `ctest`（容器缺少 fmt/rapidcheck/cutlass
  依赖，且无 GPU），因此新增 gtest 用例本身未在 GPU 上执行；主机 harness
  覆盖的是同一段池逻辑。
