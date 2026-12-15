# STATUS

子模块状态快照（2026-12-15）。各仓版本的单一事实源在其自身 tag 与 CHANGELOG，本文件只记主 scope 版本与主仓库指针状态，不深入各仓内部 scope。

| 仓库 | 主 scope | 版本 | 指针 | 工作区 |
| --- | --- | --- | --- | --- |
| apps/qtcloud-consult | 根 | v0.1.0 | 落后 | 6 处修改 |
| apps/qtconsult | 根 | v0.3.2 | 同步 | 1 处修改 |
| data/archive | 根 | — | 同步 | 干净 |
| data/brochure | 根 | v0.1.1 | 同步 | 干净 |
| data/context | 根 | — | 同步 | 干净 |
| data/history | 根 | v0.1 | 同步 | 干净 |
| data/insight | 根 | — | 同步 | 干净 |
| data/intention | 根 | — | 同步 | 干净 |
| data/journal | 根 | v0.1.2 | 同步 | 干净 |
| data/library | 根 | — | 同步 | 干净 |
| data/profile | 根 | v0.1.3 | 同步 | 干净 |
| data/report | 根 | — | 同步 | 干净 |
| data/roadmap | 根 | — | 同步 | 干净 |
| docs/bylaw | 根 | v0.1.0 | 落后 | 干净 |
| docs/essay | 根 | v0.1.1 | 同步 | 干净 |
| docs/gallery | 根 | v0.1.0 | 落后 | 干净 |
| docs/handbook | 根 | v0.1.1 | 落后 | 干净 |
| docs/specification | 根 | v0.1.0 | 同步 | 干净 |
| docs/tutorial | 根 | v0.1.0 | 同步 | 干净 |
| examples/quanttide-consult-lab | 根 | — | 同步 | 干净 |
| packages/default | 根 | v0.1.0 | 落后 | 干净 |

## 说明

- **指针落后**：子模块已有新提交，主仓库 gitlink 未更新。docs 三仓各落后 1 笔（发版日志整理）；qtcloud-consult 与 packages/default 落后笔数未清点。更新指针按主仓库惯例（`chore: 更新 ×× 子模块指针`）另行执行。
- **版本 —**：仓库有提交但尚未打 tag。
- **刷新快照**：版本取根 scope 最新 tag（`git tag -l 'v*' | grep -v '/' | sort -V | tail -1`），指针看 `git submodule status`，改完重排本表。
