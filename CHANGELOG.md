# Changelog

## [Unreleased]

## [0.1.0] - 2026-12-15

### Added

- **领域仓定型**：注册并补齐 21 个子模块——`apps` 2 个（qtcloud-consult、qtconsult）、`data` 11 个（profile、journal、intention、insight、roadmap、brochure、context、library、archive、history、report）、`docs` 6 个（tutorial、handbook、specification、gallery、essay、bylaw）、`packages/default`（quanttide-consult-toolkit）、`examples/quanttide-consult-lab`；各仓 AGENTS 冷启动。
- **章程**：`docs/bylaw` v0.1.0《量潮解决方案编制工作章程》——五段方案结构（背景 / 困境 / 诊断 / 处方 / 验证）、人机职责与责任划分、反迎合、澄清 / 总结 / 验证三阶段、质量六维与方案状态、证据纪律、内容分置与复用。
- **手册**：`docs/handbook` v0.1.1——解决方案写法说明（命名、摘要、四段内容、状态规则 `draft` / `pending` / `verified` / `outdated` / `retired`）与生命周期（澄清 / 总结 / 验证的分级负责）。
- **案例集**：`docs/gallery` v0.1.0——固化五个案例（`consulting-management`、`learning-management`、`software-engineering`、`vibe-coding`、`vibe-working`），元数据统一 `status: pending`。
- **领域文档**：`docs/specification` v0.1.0 新增《解决方案领域模型》（`Solution` 含 UUID `id` 与 `parent` 子方案关系）；`docs/tutorial` v0.1.0；`docs/essay` v0.1.1。
- **数据仓发版**：`data/profile` v0.1.3、`data/journal` v0.1.2、`data/brochure` v0.1.1、`data/history` v0.1。
- **咨询云 `apps/qtcloud-consult`**（根 v0.1.0）：
  - provider（v0.1.2）：接入标准库模型，OSS 读写，API 网关七条路由上线（写需认证、读公开）；`manifests/terraform` 建数据桶与 FC 函数，`deploy-provider.yml` 带版本门禁；五条方案经 CLI 上架，落桶 `qtcloud-consult-provider`。
  - CLI（`src/cli`，Rust，v0.1.1）：`list` 看已上架方案，`publish` 把 lite 清单推到数据面（按 id 对表：新建 / 替换 / 跳过，`--dry-run` 只算）；五平台二进制挂 GitHub Release。
  - lite（v0.1.4）：改从 provider 取清单（不再打包方案内容），代码与数据分离（`solutions.json`），接入账号系统并部署 `lite.consult.cloud.quanttide.com`；studio 首发（v0.1.1）；site（v0.1.0）。
  - 文档归位：provider 文档上移 `docs/`，用户指南改为方案上线指南。
- **qtconsult**：`apps/qtconsult` v0.3.2（lite v0.2.2），CLI 上架 crates.io。
- **标准库 `packages/default`**（根 v0.1.0）：五语言补齐 `Solution` 模型、校验与验收标准提取（Go 与 TypeScript 共用一份契约向量）；发 Rust v0.1.2、Go `packages/go/v0.1.1`、TypeScript v0.1.0-beta.1、Dart v0.1.0-alpha.2，文档 v0.1.1。

### Changed

- 四段文法第三段由「方案」更名为「处方」，`data/brochure`、`data/profile`、`docs/essay`、`docs/gallery` 四仓同步。

### Fixed

- `release-go.yml` 版本校验：`${RELEASE_TAG#go/}` 少去掉一个 `v`，门禁永远匹配不上 CHANGELOG，已修。
