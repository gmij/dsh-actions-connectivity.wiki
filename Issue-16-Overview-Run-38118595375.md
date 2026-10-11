<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118595375) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118595375](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118595375)

# 概要设计

慢读书库 MVP 概要：MS-01 贯通运营同步页、同步 API、模拟 Gutendex 供应商适配、PostgreSQL 持久化与批次结果展示。第二供应商与定时调度列入后续路线图，不阻塞第一版。

## MVP 里程碑

- MS-01 · 可交互同步 MVP：运营在同步页选择模拟供应商并同步，立即看到书目列表与成功/失败数量，失败可感知并可续跑。

## 模块导航

| 模块 | 职责与边界 | 涉及里程碑 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 供应商同步服务](Issue-16-Overview-Run-38118595375-MOD-01) | 管理模拟供应商适配、同步批次编排、页级幂等落库与书目/批次查询 API。；负责供应商协议适配、同步状态机、数据库写入与对外 HTTP API；不负责页面渲染与运营交互样式。外部真实供应商不在本轮范围。 | MS-01 | 无 |
| [MOD-02 · 运营同步界面](Issue-16-Overview-Run-38118595375-MOD-02) | 提供运营同步管理页 /sync，完成供应商选择、启动同步、续跑、批次状态展示与书目结果展示。；只负责页面布局、交互与状态展示，通过 MOD-01 的 API 读写；不直接访问数据库，不做业务计算。 | MS-01 | MOD-01 |
| [MOD-03 · 验收与交付](Issue-16-Overview-Run-38118595375-MOD-03) | 定义 MS-01 的集成验收场景、测试环境与种子、使用/运行/发布/回滚文档产物及验收标准。；负责验收与交付文档和场景清单；不实现业务代码，也不替代 MOD-01/MOD-02 的功能实现。 | MS-01 | MOD-01、MOD-02 |


## 跨模块总体设计

## 范围与基线
- 基线：仅采用本 Issue 提供的概要基线（单体内供应商适配、同步应用/持久化、运营界面、验收交付四类职责）。所有类、API、表结构均为本次拟定，尚未确认。
- 技术：ASP.NET Core 8 / C# / PostgreSQL；前端为同源静态 HTML/CSS/JavaScript，极简舒适、紧凑居中布局。
- 本轮只交付一个里程碑 MS-01：运营打开 /sync 页面，选择模拟 Gutendex 供应商，点击同步，看到书目列表、批次状态及成功/失败数量。
- 非目标：不访问真实供应商；不下载正文，只处理元数据；不做定时调度；不做第二供应商；不做登录体系（权限见下）。

## 用户闭环
运营打开 /sync → 页面加载供应商列表 → 选择模拟供应商并点击“开始同步” → API 逐页拉取、记录级校验、页级事务落库 → 页面轮询批次状态并展示书目列表与成功/失败计数。

## 架构与模块
- MOD-01 供应商同步服务（后端）：供应商适配、同步应用、持久化、批次与书目 API。
- MOD-02 运营同步界面（前端）：UI-01 /sync 页面，只通过 API 读取与触发，不直接访问数据库。
- MOD-03 验收与交付（无独立前后端）：集成验收场景、使用/接口/运行/发布/回滚文档，由 MS-01 集成门槛约束。
- 部署为单体 ASP.NET Core 应用，同源托管 wwwroot 静态页面与 /api 接口。

## 领域模型与数据所有权
- MOD-01 独占写入：suppliers、sync_batches、sync_pages、sync_record_failures、books。
- MOD-02 只读/只触发 API，不持有业务状态。
- 关键约束：books 唯一键 (supplier_id, external_id)；sync_pages 唯一键 (batch_id, page_id)；sync_batches 对同一 supplier 仅允许一个 status in (running, paused) 的批次（部分唯一索引）。

## 同步规则（统一采用的明确规则）
- pageId = 小写十六进制 SHA-256(supplierId + "|" + requestCursor) 的前 32 个字符；首页 requestCursor 固定为空字符串。
- BookPageDto 携带 pageId、hasMore、nextPageToken、records；下游 DTO 完整传递 pageId/hasMore/nextPageToken 与 batchId。
- Adapter 保留所有记录（包括缺少 externalId 的记录）及其原始索引，不在适配层整页拒绝；记录级非法数据由持久化校验分离并计入失败。
- 单页事务：锁定批次行（SELECT ... FOR UPDATE）→ 若 sync_pages 已存在 (batchId,pageId) 则视为重放，直接返回已存计数，不再累计 → 否则 upsert 合法书目、写入失败记录、插入 sync_pages、累加批次计数并推进 next_page_token/has_more → 提交。书目 upsert 与该页结果同一事务提交。
- 单供应商单批次串行：同一供应商同一时刻最多一个 running/paused 批次；启动时已有开放批次返回 409。
- 批次终结：仅当处理到 hasMore=false 的页并提交后，状态才进入终态：失败计数为 0 为 succeeded，否则 partial_failed。终态批次再次收到同页或续跑请求时只读返回，不再次累计。
- 重试固定上限：外部 HTTP 单次请求超时 5 秒，最多 3 次总尝试（首次 + 2 次重试），重试间隔固定 1 秒。超过上限后批次进入 paused，已提交页保留，可通过续跑继续。
- 崩溃恢复：页提交前崩溃则无持久化副作用，续跑按同一 next_page_token 重取；页提交后崩溃则 next_page_token 已推进，续跑不会重复计数。续跑需获取批次行锁；若 running 批次的 lease_until 早于当前时间 30 秒以上视为可接管。
- 每批次最多处理 50 页（固定上限），超出则批次进入 paused 并提示需续跑，本轮模拟数据远低于该上限。

## 接口概要（拟定）
- GET /api/suppliers：返回可用供应商列表。
- POST /api/sync：请求 {supplierId}，成功 202 返回 {batchId, status:"running"}；已有开放批次返回 409 {error:"batch_open", batchId}。
- POST /api/batches/{batchId}/resume：续跑 paused 或已过期 running 批次，返回批次状态。
- GET /api/batches/{batchId}：返回 {batchId, supplierId, status, pageCount, validCount, failedCount, hasMore}。
- GET /api/batches/{batchId}/books?page=1&pageSize=20：返回本批次书目列表 {items, total}。

## 权限（暂定）
MVP 无登录，接口仅面向内网运营使用，由部署侧反向代理限制访问；应用层不做角色区分。是否需要登录与角色，列为待确认问题。

## 非功能需求
- 错误响应统一为 {error, message, fields?}。
- 日志包含 batchId、supplierId、pageId、耗时、结果计数，不记录完整外部响应正文。
- 页面轮询间隔固定 2 秒，批次进入终态或页面离开时停止。

## 待确认问题
1. 是否需要运营登录及角色区分。
2. 书目字段是否只需 title/authors，是否保留原始 Gutendex 键到内部字段的映射清单。
3. 同步是否允许由页面以外的方式（脚本/其他入口）触发。

## 阅读导航

- [MVP 里程碑、集成验收与发布](Issue-16-Overview-Run-38118595375-Milestones)
- [界面与交互](Issue-16-Overview-Run-38118595375-UI)
- [文档交付](Issue-16-Overview-Run-38118595375-Documentation)
- [按模块的任务索引](Issue-16-Overview-Run-38118595375-Tasks)
- [设计决策](Issue-16-Overview-Run-38118595375-Decisions)
