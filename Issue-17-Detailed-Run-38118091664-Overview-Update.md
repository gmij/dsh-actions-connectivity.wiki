<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118091664) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118091664](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118091664)

## 范围与基线
本次概要修订基于 Issue #17 已确认需求，形成单里程碑 MVP：运营从同步管理页选择模拟 Gutendex，点击同步后在同页查看书目列表、批次状态及成功/失败数量。技术基线为 ASP.NET Core 8 / C# / PostgreSQL，前端采用同源静态 HTML/CSS/JavaScript。所有类、API、表结构均为本次拟定方案。未来第二供应商与定时调度列入后续路线图，不纳入当前发布范围。

## MVP 里程碑
### MS-01 模拟 Gutendex 同步管理 MVP
- **用户价值**：运营可从真实页面完成一次同步并立即看到结果。
- **操作路径**：打开 `/ops/sync` → 选择模拟 Gutendex → 点击开始同步 → 查看批次状态 partial_failed、成功 2、失败 1 → 查看 2 条合法书目。
- **发布边界**：页面、API、同步编排、数据库持久化、结果回显贯通；包含 frontend/backend/integration/documentation 四类任务。
- **关键验收**：正常闭环、混合非法记录、批次查询失败后的界面重试、同页重放不重复计数、页提交后汇总前崩溃恢复。

## 模块导航
### MOD-01 供应商接入与同步编排
- **职责**：供应商目录、启动批次 API、模拟 Gutendex 适配、pageId 稳定派生、单批次串行编排。
- **边界**：不负责书目主数据与批次累计；这些由 MOD-02 负责。
- **核心接口**：`GET /api/ops/suppliers`、`POST /api/ops/sync/batches`。
- **数据所有权**：拥有供应商目录契约与批次启动入口；批次记录由其创建初始状态。

### MOD-02 书目持久化与批次状态
- **职责**：记录级校验、书目 upsert、页结果落库、批次累计、终态收敛、批次与书目查询 API。
- **边界**：不负责供应商协议和前端页面。
- **核心接口**：`GET /api/ops/sync/batches/{batchId}`、`GET /api/ops/sync/batches/{batchId}/books`。
- **数据所有权**：拥有 `books`、`batch_pages`、`rejected_book_records`，并独占修改批次累计与终态。

### MOD-03 运营界面与交付文档
- **职责**：同步管理页、状态与数据流、错误展示、集成验证、使用/发布/回滚文档。
- **边界**：不新增后端业务逻辑，仅消费 MOD-01/02 接口。
- **核心页面**：`/ops/sync`。
- **数据所有权**：拥有页面状态模型、文档清单与验收说明。

## 共享领域模型
- `SyncBatch`：`batchId`、`supplierId`、`status`、`successCount`、`failureCount`、`processedPageCount`、`startedAtUtc`、`finishedAtUtc`。
- `BookPageDto`：`batchId`、`supplierId`、`pageId`、`pageToken`、`hasMore`、`nextPageToken`、`records[]`。
- `Book`：以 `(supplierId, externalId)` 唯一标识，仅保存元数据。
- `RejectedBookRecord`：记录级非法数据审计实体。

## 数据与并发基线
- 业务键：`supplierId/externalId`。
- 页幂等键：`(batchId,pageId)`，其中 `pageId` 由 `supplierId + 请求游标` 稳定派生。
- 事务规则：书目 upsert、页结果持久化与批次累计在同一短事务完成。
- 并发规则：单供应商单批次串行；应用内批次互斥 + 数据库唯一键兜底。
- 重试规则：仅供应商读取失败固定重试 2 次；校验失败不重试；事务冲突仅允许调用方整体重放 1 次。
- 终态规则：末页才终结；终态重放不再次累计。

## 前后端契约基线
- `GET /api/ops/suppliers`：返回可选供应商列表。
- `POST /api/ops/sync/batches`：创建批次并返回 `batchId`。
- `GET /api/ops/sync/batches/{batchId}`：返回批次状态、计数和页摘要。
- `GET /api/ops/sync/batches/{batchId}/books`：返回该批次最终可见的合法书目。
- 统一错误响应拟定：`code/message/traceId`。

## 前端基线
- 页面路由 `/ops/sync`。
- 必备组件：供应商下拉框、开始同步按钮、批次摘要卡片、书目列表表格、错误与空状态区。
- 必备状态：`loading`、`empty`、`error`、`success`。
- 视觉原则：极简舒适、紧凑居中布局；原型来源为“本次拟定，尚未生成/确认原型”。

## 文档与发布基线
- 设计交付至少包含 `ui.md`、`documentation.md`、接口文档、数据结构文档、集成测试文档、发布回滚 Runbook。
- 发布说明必须覆盖前后端产物、数据库迁移/种子、配置项、人工验证步骤。
- 回滚说明必须明确应用版本可回退，但 books upsert 造成的元数据变更不可简单自动逆转，需要受控补偿。

## 边界变化理由
相较提供的概要基线，本次细化了单里程碑 MVP、3 个职责模块、4 组 HTTP 接口、事务幂等规则与页面设计。这样做是为满足“先里程碑、再模块、再模块内任务”的本轮详细设计要求，并让 Wiki 与后续开发拥有可直接落地的统一契约。