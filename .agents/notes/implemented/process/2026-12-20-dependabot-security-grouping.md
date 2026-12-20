# Agent Note: Dependabot security-only 分组与 docs 安全积压合并修复

Status: implemented

## Problem

2026-12-20 本仓出现 4 个打开的 Dependabot security PR，全部针对
`docs/` npm 依赖：`@vue/server-renderer+vue`、`source-map-js`、
`dompurify`、`katex+mermaid`。仓库没有 `dependabot.yml`，因此安全修复
按依赖链逐个到达；其中 `katex+mermaid` PR 会把 mermaid 推到 13，直接与
`vitepress-plugin-mermaid@2.0.17` 的 `mermaid: 10 || 11` peer 合同冲突，
不是可合并修复。与此同时，`vite` critical/high 链来自 VitePress 1.6.4
内部仍解析到 vite 5/esbuild 0.21，单独升级几个外层包不能消除。

## Decision

新增 `.github/dependabot.yml`，只组织安全更新，不恢复普通版本追逐：

1. 覆盖现有依赖面：npm `/docs` 与 GitHub Actions `/`；
2. `open-pull-requests-limit: 0` 禁用普通 version updates，安全更新不受
   该限制影响；
3. 每个生态设置 `applies-to: security-updates`、`patterns: ["*"]` 的单一
   分组，让未来同生态安全修复尽量合并为一个 PR；
4. `schedule.interval` 采用 monthly，作为配置必填项与低频默认值；
5. 对既有 `/docs` 积压做一次人工合并修复：`npm update` 刷新可在声明范围
   内移动的直接与 transitive 依赖，并用 npm `overrides` 把 VitePress 1.6.4
   内部声明为 vite 5 的传递依赖提升到 vite 6.4.6；
6. 不强迫 katex/mermaid 链升级。完整修复需要 mermaid 12/13 或 katex 0.18，
   超出 mermaid 11 声明范围并与当前插件 peer 合同冲突。docs 输入是仓内
   受信静态内容，不渲染外部用户输入；因此接受剩余 low 风险，等上游出现
   兼容修复再处理；
7. 不修改 Pages workflow：主 CI 的 `Docs and Pages Build` 已在 pull_request
   上执行 `npm ci`、文档测试与 build，Pages 不需要为 PR 增加重复构建。

## Alternatives considered

- **维持无配置现状** — 不增加仓内配置，安全修复仍会到达；但 4 个 docs
  PR 已证明逐依赖开 PR 会形成高噪音、低审阅价值队列，否决。
- **直接关闭 Dependabot 安全修复** — PR 噪音最低；但 docs 依赖进入
  GitHub Pages 构建供应链，关闭修复只是把风险移出视野，否决。
- **启用 monthly version updates** — 更新更规律且能分组；但仓内文档依赖
  并非常维护产品面，普通版本追逐会引入不必要的更新噪音，否决。
- **逐条合并既有 Dependabot PR** — 单条 diff 最小；但这些 PR 修改同一
  lockfile，且 `katex+mermaid` PR 因 peer conflict 无法通过 `npm ci`，
  逐条合并会制造连锁 rebase 并留下 vite 嵌套漏洞，否决。
- **升级到 VitePress 2 alpha** — 可原生吸收新 Vite 线；但 2.x 在本仓决策
  时点仍是 alpha，把文档发布面绑到预发布框架比 npm override 的局部越界
  风险更大，否决。
- **升级 mermaid 到 12/13 或直接改写 mermaid 集成** — 可消除 katex 低危
  提醒；但当前插件 peer 只支持 mermaid 10/11，绕过 peer 或重写集成都比
  静态受信文档上的低危收益更大，否决。
- **给 Pages workflow 增加 pull_request 触发** — 与 master 部署路径更相似；
  但主 CI 已完整构建 docs 并检查 Pages artifact 文件，重复触发只会增加
  噪音，否决。

## Consequences

- **收益**：普通依赖追逐保持关闭；未来安全修复从“每依赖一 PR”降为
  “每生态尽量一 PR”；当前 high/critical 与可兼容 moderate 修复合并验证，
  不再依赖一组互相冲突的小 PR。
- **代价**：人工合并修复的 blast radius 比单依赖 PR 大，必须用完整
  `npm ci`、文档测试和 build 判定，而不是只看单个包 diff。
- **残余风险**：katex/mermaid 的 low 提醒仍会在 audit/alert 中存在；这是
  基于受信静态输入与上游兼容性的有意接受，不是遗漏。
- **重访条件**：vitepress-plugin-mermaid 支持新 mermaid、VitePress 2 达到
  稳定版、或 docs 开始渲染外部不可信输入时，重访残余 low 风险与集成方案。

## Verification

- `python3` + PyYAML 可解析 `.github/dependabot.yml`；配置包含 2 个
  update 块，均为 `open-pull-requests-limit: 0` 且含 security-only 分组。
- 修复前 `npm audit` 为 1 critical / 4 high / 3 moderate / 2 low；人工合并
  修复后为 0 critical / 0 high / 0 moderate，剩余 2 low（katex/mermaid 链）。
- `npm ci` 后 `npm run build` 先执行 node:test 8/8 通过，再以 VitePress
  1.6.4 + vite 6.4.6 完成 client/server bundle、页面渲染与 sitemap 生成。
- lockfile 中 vite 6.4.6、esbuild 0.25.12、vue 3.5.48、
  `@vue/server-renderer` 3.5.48、dompurify 3.5.2、source-map-js 1.3.0、
  mermaid 11.17.2；所有 resolved tarball 均来自 `https://registry.npmjs.org/`。
- 现有 PR 证据：`gh pr list -R holtwood-systems/cuda-foundations --state open`
  曾显示 4/4 为 Dependabot security PR，路径均为 `/docs`；其中 #17 的
  `Docs and Pages Build` 已因 mermaid 13 与插件 peer 冲突失败，证明它
  不是可合并修复。
