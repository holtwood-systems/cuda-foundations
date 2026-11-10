# Agent Note: 高级术语实现状态标注（TMA/Cluster/FP8/Winograd 占位与回退）

Status: implemented

## Problem

portfolio 审计（`portfolio-audit-and-development-roadmap.md` P0.1）要求把
cuda-foundations 中的 TMA、Cluster、FP8、Winograd、PTX MMA 明确区分为
真实实现、兼容 fallback、演示或 roadmap。逐文件核查发现源码其实诚实
（三个 cuda13 源文件自述 placeholder、`conv_winograd.cu` 自述回退到
implicit GEMM、`features.hpp` 用 `TC_HAS_FP8`/`TC_HAS_WGMMA` 门控），
缺口在文档层：

- `docs/zh/whitepaper/advanced-showcase.md` 与 `docs/en/...` 开篇声称
  「展示本仓的前沿技术实现」，TMA/Cluster/FP8 章节贴的是真实 API
  代码（`CUtensorMap`、`cuda_fp8.h`），与仓内占位实现不是一回事；
  总结清单把 6 项技术并列、不分实现状态。
- `docs/en/modules/03-hpc.md` 缺失 zh 版已有的「占位/兼容实现」
  重要说明（双语漂移）。
- `mma.sync` PTX 指令在 `01-sgemm-tutorial` 与 `03_gemm/gemm.cu` 为
  真实实现，不参与本问题。

## Decision

- 双语 whitepaper 开篇各加 `::: warning` 实现状态分级块：FlashAttention
  与 RoPE 标注为仓内真实实现；TMA/Cluster/FP8 GEMM 标注为
  `07_cuda13_features/` 教学占位（代码块仅为 API 演示，真实 TMA/FP8
  需 sm_90a+，超出已验证硬件 sm_86/sm_89）；Winograd 标注为 implicit
  GEMM 回退。
- 双语总结清单逐项加实现状态标注。
- `docs/en/modules/03-hpc.md` 补与 zh 版一致的 "Important note" 占位
  声明，消除双语漂移。
- 不改源码、测试名或构建（文档层修复）；占位测试（TMATest 等）继续
  验证占位语义本身，其存在不构成特性完成声明。

## Alternatives considered

- **把占位源码改名或删除**——能根除误读；但会动 ABI/测试与构建，
  超出文案口径任务范围，且占位文件自述清晰、对教学有接口演示价值，
  否决。
- **在 whitepaper 每个小节分别标注**——更醒目但改动面大；分级块 +
  总结清单标注已能拦截「读标题就信」的误读路径，否决。
- **把占位测试移出 261 计数**——测试计数口径牵涉 CI 与多仓引用，
  单仓改动会造成新的不一致；保留现状并在笔记中记为已知限制。

## Consequences

- 「读 whitepaper 即以为仓内有真 TMA/FP8」的误读路径被拦截；
  实现状态在源码注释、模块页声明与 whitepaper 三处一致。
- 已知残留：`test_tma/test_fp8/test_cluster` 计入测试总数，验证的是
  占位语义而非硬件特性；面试口径须说明其为占位测试。
- 双语模块页声明恢复一致。

## Verification

- `grep -nE "placeholder|占位|回退|fallback|implicit GEMM"` 在双语
  whitepaper 与 en/03-hpc.md 均可命中分级说明。
- `npm run verify-notes` 通过。
