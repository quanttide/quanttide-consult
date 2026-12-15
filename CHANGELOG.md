# Changelog

## [Unreleased]

- `docs/bylaw` 新增《量潮解决方案编制工作章程》：人机职责与反迎合、澄清/总结/验证三阶段、质量六维与方案状态、证据纪律、内容分置成章；方案结构以案例集四段文法为准，不另立结构

- `apps/qtcloud-consult`：lite `0.1.0-rc.1` 改从 provider 取清单（不再打包方案内容），provider `0.1.0-alpha.4` 补 CORS；site/studio 的 HTTPS 已通

- `apps/qtcloud-consult`：docs 按惯例补齐（总览 + 四个新开发页 + 命令行用法）；cli 发 `cli/v0.1.0-alpha.4`（五平台二进制挂 GitHub Release）；studio 首发 `studio/v0.1.0-alpha.2` 已部署，域名 http 502 / https 未通待查

- `apps/qtcloud-consult` 的 lite 与 studio 接入账号系统（site 不接）：lite 清单要登录才出，已发 `lite/v0.1.0-beta.5` 并部署到 `lite.consult.cloud.quanttide.com`；studio 台账同样要登录，发版待定

- `apps/qtcloud-consult` 接入账号系统并接上 API 网关：provider `0.1.0-alpha.3`（写要认证、读公开），`api.quanttide.com/qtcloud-consult` 下七条路由已发布，cli 发 `0.1.0-alpha.3`（默认走网关）

- `apps/qtcloud-consult` 新增 `src/cli`（量潮咨询云命令行工具，Rust）：`list` 看数据面已上架方案，`publish` 把 lite 清单推到数据面（按 id 对表，新建 / 替换 / 跳过，`--dry-run` 只算）；发 `cli/v0.1.0-alpha.1`
- provider 发 `0.1.0-alpha.2`（模型接入标准库那版）；`deploy-provider.yml` 加版本门禁，回读改等 `/version` 报出本次版本
- 用 CLI 把 lite 里定下来的五条方案推到线上 provider，落桶 `qtcloud-consult-provider`：`vibe-working`、`vibe-coding`、`software-engineering` 与它的两个子方案

- **解决方案四仓发布**：`data/brochure` v0.1.0-alpha.1、`data/profile` v0.1.1、`docs/essay` v0.1.1、`docs/gallery` v0.1.0-rc.1；四段文法第三段由「方案」更名为「处方」，父仓指针同步更新。

- 标准库发布 Go 包 `0.1.0-beta.1`（标签 `go/v0.1.0-beta.1`，模块别名 `packages/go/v0.1.0-beta.1`）：`Solution` 与验收标准提取首次以 Go 模块形式可取；顺手修了 `release-go.yml` 的版本校验（`${RELEASE_TAG#go/}` 少去掉一个 `v`，门禁永远匹配不上 CHANGELOG）
- `apps/qtcloud-consult` 的 provider 接入标准库模型：字段为 `id`/`name`/`parent`/`title`/`description`/`content`，去掉方向、状态、步骤与时间戳，列表过滤改 `?parent=`

- `apps/qtcloud-consult` 补上 provider 的基础设施与发布路径：`manifests/terraform`（数据桶 `qtcloud-consult-provider`、FC 函数、HTTP 触发器，状态键 `qtcloud-consult/provider.tfstate`）与 `deploy-provider.yml`；桶已实际建成，provider 以 oss 驱动读写成真对象

- **qtcloud-consult 文档归位**：provider 文档从 `src/provider/docs/` 上移到仓根 `docs/`，用户指南、开发指南、API 参考按 scope 分文件
- **用户指南改为方案上线指南**：删除 `docs/user-guide/provider.md`，新增 `docs/user-guide/solution.md`，记录档案 → lite 的手工同步与 tag 发版流程
- **lite 代码与数据分离**：方案数据移到 `src/lite/src/data/solutions.json`，`solutions.ts` 只留类型与读取入口
- **lite 方案数据模型调整**：`name` / `title` / `description` / `content`，步骤合并为 Markdown 正文，移除方向、状态与事实源字段
- **lite 引入标准库**：`Solution` 类型改从 `quanttide-consult@0.1.0-alpha.1`（npm）引入
- **lite 方案数据改为子方案模型**：`name` 取子方案唯一标识，新增 `parent` 指回父方案；标准库同步发 `0.1.0-alpha.2`
- **子方案命名统一**：`name` 用 `{parent}-{child}`，如 `software-engineering-collect`
- **解决方案文档与标准库**：gallery 新增《解决方案最佳实践》，specification 新增《解决方案领域模型》；标准库五语言补齐 `Solution` 模型、校验与验收标准提取
- **解决方案模型补充 `id`**：specification 增加 UUID 必填属性；标准库五语言同步，TypeScript 发布 `0.1.0-alpha.4`
- **lite 数据补充 `id`**：六条方案各补 UUID，依赖升级到 `quanttide-consult@0.1.0-alpha.4`

- **补齐二十档位**：新增并注册十三个子模块——`data/{context,library,archive,history,report}` 五个语境与资料仓、`docs/{tutorial,handbook,specification,gallery,essay,bylaw}` 六个文档仓、`packages/default`（quanttide-consult-toolkit，Go 与 TypeScript 两侧的方案模型共用一份契约向量）、`examples/quanttide-consult-lab`（实验室：lite 与 provider 两个 scope）；原先未检出的 `data/{brochure,insight,intention,roadmap}` 一并检出

- 注册 `apps/qtcloud-consult`（qtcloud-consult）：解决方案清单 lite，上架五个在研咨询方案

- 初始化领域仓库：注册档案仓（`data/profile` → `quanttide-profile-of-consulting-management`）；journal、intention、insight、roadmap、brochure 其余五资产仓同日初始化注册，AGENTS 均已冷启动。
