# Agent Note: 证据目录 gitignore 例外 + ctest.log 缺失如实披露

Status: implemented

## Problem

2026-12-22 跨仓证据审计发现：根 `.gitignore` 的裸 `*.log`（及裸 `*.csv`）
规则无任何例外，`docs/en/benchmarks/rtx4090-2026-11-06.md` 引用的
`data/2026-11-06-rtx4090/ctest.log` 从未入库——归档时被忽略规则吞掉，
`git log --all` 无记录，已不可恢复。该目录只有三个 benchmark JSON 真正
归档。同一审计还发现 rtx3060 页面"only benchmark page"表述已过期
（rtx4090 页 2026-11-06 起已是第二个实测页面）。

这与 cuflash 2026-12-22 早些时候的 evidence-gitignore 事故同构，说明
裸 `*.log` 规则与证据归档共存时必须在入库环节有强制核对。

## Decision

- `.gitignore` 增加窄例外 `!docs/**/benchmarks/data/**/*.log` 与
  `!docs/**/benchmarks/data/**/*.csv`，只覆盖证据数据目录，不放宽全仓
  忽略规则。
- 不伪造、不以重跑冒充历史证据；在 rtx4090 页就地以英文证据缺口块如实
  标注，明确 36/36 汇总是唯一记录、证据强度降级。
- rtx3060 页"only"改为"first"，并指向 rtx4090 页作为第二个实测页面。
- 本仓文档面为英文，披露块随页面语言用英文；与 tiny-llm/cuflash 同批
  修复口径一致。

## Alternatives considered

- **重跑 ctest 生成新日志补进 11-06 目录** — 能制造完整外观；但硬件、
  toolkit、commit 都与原运行不同，混入历史证据包违背 provenance 冻结
  原则。现行 CUDA 13 lane（262/262）已是更强的现行正确性证据。
- **删除引用不解释** — 隐藏缺口，reviewer 无法分辨笔误与从未归档。
- **例外放宽到全 `docs/**`** — 更简单；但会把非证据的临时日志也放行进
  库，窄例外迫使归档者保持目录纪律。

## Consequences

- **收益**：未来 benchmark 证据归档不再被吞；既有缺口对读者透明；
  rtx3060 页表述恢复为真。
- **代价**：rtx4090 页永久携带证据缺口标注——这正是意图所在；36/36
  汇总证据强度低于原始日志，引用时应附带该边界。
- **验证**：`git check-ignore -v` 对 data 子目录下 log/csv 命中例外；
  `npm run verify-notes` 通过。
