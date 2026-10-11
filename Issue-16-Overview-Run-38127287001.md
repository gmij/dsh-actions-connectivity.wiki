<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38127287001) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38127287001](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127287001)

# 概要设计

慢读书库 MVP：运营在同步管理页选择模拟 Gutendex 供应商并点击同步，看到批次状态与成功/失败计数及书目列表，页面、API、同步、PostgreSQL 持久化与结果反馈完整贯通。第二供应商与定时调度列入后续路线图，不阻塞 MS-01。

## MVP 里程碑

- MS-01 · 可交互同步 MVP：运营在页面选择模拟供应商、点击同步后，看到书目列表与批次成功/失败计数。

## 模块导航

| 模块 | 职责与边界 | 涉及里程碑 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 同步服务](Issue-16-Overview-Run-38127287001-MOD-01) | 供应商适配、同步应用与持久化、批次与书目查询 API。；负责后端数据与 HTTP 契约；不负责页面渲染与运营文档正文，界面由 MOD-02 承担，使用文档由 MOD-02 汇编。 | MS-01 | 无 |
| [MOD-02 · 运营界面与交付](Issue-16-Overview-Run-38127287001-MOD-02) | 同步管理页、端到端集成验收、使用与发布文档。；负责页面与验收交付；不实现同步规则与数据库访问，数据只通过 MOD-01 的 API 获取。 | MS-01 | MOD-01 |


## 跨模块总体设计

## 范围与基线

- 基线：用户给出的概要基线（单体内供应商适配、同步应用/持久化、运营界面、验收交付四类职责）。所有类名、API、表结构均为本次拟定的新方案，尚未有已交付代码或原型。
- 技术：ASP.NET Core 8、C#、PostgreSQL；第一版前端为同源静态 HTML/CSS/JavaScript，极简舒适、紧凑居中布局。
- 本轮只交付 MS-01。仅做设计，不开发代码、不访问真实供应商、不声称已部署。

## 用户闭环与版本路径

运营打开 /sync → 选择 Gutendex 模拟供应商 → 点击同步 → 页面轮询批次状态 → 看到书目列表与成功/失败计数。

- MS-01：单供应商（模拟 Gutendex）、只下载元数据、单批次串行。
- 后续路线图（不在本轮范围）：第二供应商、定时调度、正文下载、权限体系。

## 模块职责

- MOD-01 同步服务（后端）：供应商适配、同步应用与持久化、批次与书目查询 API。
- MOD-02 运营界面与交付（前端 + 集成 + 文档）：同步管理页、端到端集成验收、使用与发布文档。

模块是职责单元，任务是实现单元，里程碑是集成验收与发布单位。

## 领域模型与数据所有权（拟定）

- suppliers：供应商配置，由 MOD-01 拥有。
- sync_batches：批次（id、supplier_id、status、cursor_token、success_count、failed_count、has_more、lease_until），由 MOD-01 拥有。
- sync_page_results：已应用页账本，主键 (batch_id, page_id)，由 MOD-01 拥有。
- books：统一书目，唯一键 (supplier_id, external_id)，由 MOD-01 拥有；记录携带 last_batch_id。
- 页面只读取 API 结果，不直接访问数据库。

## 同步规则（核心并发与重试，固定方案）

1. 数据键：supplierId 与 externalId。pageId = SHA-256 十六进制（supplierId + "|" + 请求游标，首页游标为空串），由 supplierId 与请求游标稳定派生。
2. Adapter 保留记录级数据：一页中合法与非法记录同时返回，缺少 externalId 的记录标记 invalid 并附错误码；Adapter 不因单条非法拒绝整页。记录级分离由持久化层完成。
3. 单供应商单批次串行：数据库部分唯一索引 sync_batches(supplier_id) WHERE status='running' 保证同一供应商只有一个运行批次；POST /api/sync 若已有运行批次，返回该 batchId（200），不新建。
4. 页提交：书目 upsert 与该页结果（pageId、成功数、失败数、hasMore、nextPageToken）在同一短事务内提交；同事务内更新批次累计计数与游标。
5. 去重：若 sync_page_results 已存在 (batchId, pageId)，则读取已存计数直接返回，不再累计。
6. 末页终结：仅 hasMore=false 的页提交后，批次进入终态：失败数为 0 为 succeeded，否则 partial_failed。终态批次重放不再累计。
7. 远端重试：供应商超时或 5xx 时，同一页固定最多 3 次尝试，间隔固定 1 秒、2 秒；耗尽后该页不提交，批次置为 failed（终态），游标保留在最后已提交页之后，页面提示失败并允许重新同步；新批次从首页开始，依靠 pageId 与书目唯一键保证书目不重复。
8. 崩溃恢复：提交前崩溃，该页未入账，恢复后以相同 pageId 重取并只应用一次；提交后响应前崩溃，前端轮询或重放读取已存计数。运行中批次通过 lease_until（60 秒）与恢复扫描续跑。

## 示例验收数据

模拟一页 3 条：2 条合法、1 条缺少 externalId。预期书目入库 2 条，failed_count=1，末页批次 status=partial_failed。

## 权限与安全（暂定，待确认）

MVP 为内网单一运营角色，无登录；是否需要认证待业务确认。错误响应统一结构化，不暴露堆栈。

## 非功能要求

- 页面一次同步的书目列表分页，pageSize 最大 100。
- 同步页面轮询间隔 1 秒，终态或 10 分钟后停止。
- 所有 API 响应含 batchId 或资源 ID，便于集成测试与排障日志关联。

## 阅读导航

- [MVP 里程碑、集成验收与发布](Issue-16-Overview-Run-38127287001-Milestones)
- [界面与交互](Issue-16-Overview-Run-38127287001-UI)
- [文档交付](Issue-16-Overview-Run-38127287001-Documentation)
- [按模块的任务索引](Issue-16-Overview-Run-38127287001-Tasks)
- [设计决策](Issue-16-Overview-Run-38127287001-Decisions)
