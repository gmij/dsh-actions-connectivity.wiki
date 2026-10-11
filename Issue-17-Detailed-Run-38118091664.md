<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118091664) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118091664](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118091664)

# 详细设计

慢读书库 MVP 详细设计：交付一个可独立集成验收与发布的单里程碑版本。运营可在同源 Web 页面选择模拟 Gutendex 供应商并启动同步，系统按页拉取模拟书目元数据，对记录级非法数据做分离处理，将合法书目与页处理结果在短事务内持久化，最终在页面展示批次状态、成功/失败数量与书目列表。未来第二供应商与定时调度明确列入范围外路线图，不阻塞第一版。

## MVP 里程碑

- MS-01 · 模拟 Gutendex 同步管理 MVP：运营可以通过页面启动一次模拟 Gutendex 同步，并直接看到批次状态、成功/失败数量以及同步入库的书目列表，具备真实可操作、可集成验收、可独立发布的第一版能力。

## 模块导航

| 模块 | 职责与边界 | 涉及里程碑 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 供应商接入与同步编排](Issue-17-Detailed-Run-38118091664-MOD-01) | 负责供应商目录、模拟 Gutendex 适配、批次创建、单批次串行执行、分页 DTO 传递以及对持久化模块的页处理编排。；本模块拥有供应商接入协议、批次启动入口和编排流程；不拥有书目主数据、页结果累计或 UI 展示。书目合法性裁剪与批次累计由 MOD-02 负责，页面交互与用户反馈由 MOD-03 承担。 | MS-01 | 无 |
| [MOD-02 · 书目持久化与批次状态](Issue-17-Detailed-Run-38118091664-MOD-02) | 负责记录级持久化校验、书目元数据 upsert、页结果去重落库、批次累计与终态收敛，并提供批次详情与书目查询 API。；本模块拥有 books、batch_pages、rejected_book_records 与批次累计状态的数据所有权；不拥有供应商协议和页面交互。启动批次入口由 MOD-01 提供，用户界面由 MOD-03 承担。 | MS-01 | MOD-01 |
| [MOD-03 · 运营界面与交付文档](Issue-17-Detailed-Run-38118091664-MOD-03) | 负责同步管理页、前端状态与数据流、API 绑定、错误展示、集成验收编排，以及使用/运行/发布/回滚文档交付。；本模块拥有用户可操作入口、页面状态、集成验证说明与交付文档；不拥有供应商协议、批次编排或数据库事务逻辑。后端接口分别由 MOD-01 和 MOD-02 提供。 | MS-01 | MOD-01、MOD-02 |


## 跨模块总体设计

## 已读取事实
- 本轮业务是“慢读书库”演示，不是 agent 基础设施改造。
- 技术基线已指定：ASP.NET Core 8 / C# / PostgreSQL；前端第一版采用同源静态 HTML/CSS/JavaScript。
- 本轮只交付 1 个可独立集成验收和发布的 MVP 里程碑。
- 目标闭环：运营打开同步管理页，选择模拟 Gutendex 供应商，点击同步，看见书目列表、批次状态及成功/失败数量。
- 示例验收数据：模拟一页 3 条记录，2 条合法、1 条缺少 externalId；最终入库 2 条，失败计数 1，末页批次状态为 partial_failed。
- 记录级非法数据不能导致整页提前拒绝；Adapter 必须保留记录级校验所需数据，由持久化校验分离处理。
- 只下载元数据，不下载正文。
- 业务键为 supplierId/externalId；pageId 由 supplierId + 请求游标稳定派生；BookPageDto 必须携带 pageId/hasMore/nextPageToken，且这些信号与 batchId 要在下游 DTO 中完整传递。
- 书目 upsert 与该页结果必须在同一短事务持久化；页唯一键为 batchId/pageId；同页重放应读取已存稳定计数。
- 已应用页去重与批次累计必须在同一事务完成；单供应商单批次串行；末页才终结；终态重放不得再次累计。
- 必须覆盖：正常闭环、混合非法记录、API 失败时界面错误/重试、同页重放不重复计数、页提交后汇总前崩溃恢复。

## 拟定方案总览
本次拟定采用单体三层结构，但以职责拆为 3 个设计模块：
1. **MOD-01 供应商接入与同步编排**：提供模拟 Gutendex 供应商目录、批次创建、逐页同步编排、单批次串行控制与页级处理入口。
2. **MOD-02 书目持久化与批次状态**：负责记录级校验、书目 upsert、页结果落库、批次累计与终态收敛，保证幂等与崩溃恢复。
3. **MOD-03 运营界面与交付文档**：负责同步管理页、用户操作反馈、前后端契约落地、集成验证脚本设计与使用/发布文档。

这样拆分的原因是：
- 外部供应商协议变化与内部持久化规则解耦；
- 同步编排与状态累计是不同数据所有权边界；
- 页面与文档验收单独成面，避免后端设计压过用户可操作入口。

## MVP 用户闭环
运营进入 `/ops/sync` 页面：
1. 页面加载供应商列表，仅显示可用的模拟 Gutendex。
2. 用户选择供应商并点击“开始同步”。
3. 前端调用启动同步接口，获得 `batchId`，进入轮询状态。
4. 后端串行处理该批次的页，同步一页模拟数据，记录 2 成功 / 1 失败。
5. 批次到末页时终结为 `partial_failed`。
6. 前端查询批次详情与书目列表，展示批次状态、成功/失败计数、页计数与书目结果。
7. 若启动失败或查询失败，页面展示错误并支持人工重试查询；若后端发生同页重放，界面结果保持稳定不重复累计。

## 范围与非目标
### 范围内
- 单供应商：模拟 Gutendex。
- 单页面同步数据源，保留分页 DTO 能力但本次只需一页即可完成验收。
- 批次创建、逐页处理、结果持久化、批次状态查询、书目列表查询。
- 运营页面、接口契约、集成验证设计、发布与回滚文档。

### 明确非目标
- 真实 Gutendex 网络访问。
- 第二供应商接入。
- 定时调度 / Cron / 后台任务中心。
- 书籍正文下载、封面抓取、全文索引。
- 用户体系细化与复杂 RBAC；权限只给出本轮暂定方案。

## 领域模型与数据所有权
### SupplierCatalogEntry
由 MOD-01 所有。代表可被同步的供应商配置。
关键字段：`supplierId`、`displayName`、`mode`、`isEnabled`。

### SyncBatch
主数据由 MOD-01 创建，累计与终态由 MOD-02 维护。
关键字段：`batchId`、`supplierId`、`status`、`startedAtUtc`、`finishedAtUtc`、`successCount`、`failureCount`、`processedPageCount`、`terminalReason`。

### BatchPage
由 MOD-02 所有。代表批次内某页的稳定处理结果。
关键字段：`batchId`、`pageId`、`pageToken`、`hasMore`、`nextPageToken`、`status`、`successCount`、`failureCount`、`checksum`、`processedAtUtc`。
唯一键：`(batch_id, page_id)`。

### Book
由 MOD-02 所有。书目主表，仅持久化元数据。
关键字段：`supplierId`、`externalId`、`title`、`authorsJson`、`languagesJson`、`downloadCount`、`sourceUpdatedAtUtc`、`lastSeenBatchId`。
唯一键：`(supplier_id, external_id)`。

### RejectedBookRecord
由 MOD-02 所有。记录级非法数据审计。
关键字段：`batchId`、`pageId`、`recordIndex`、`reasonCode`、`rawTitle`、`rawExternalId`、`createdAtUtc`。

## 核心流程
### 启动同步
- `POST /api/ops/sync/batches` 创建批次，状态初始为 `running`。
- 启动后立即由应用内同步编排器按单批次串行规则执行第一页。
- 本次拟定为同请求内调用应用服务触发第一页处理，不引入消息队列。

### 页处理
- MOD-01 从模拟 Gutendex 适配器拿到 `BookPageDto`。
- DTO 中必须含 `batchId/pageId/hasMore/nextPageToken/records[]`。
- MOD-02 在单个数据库短事务中完成：
  1. 检查 `(batchId,pageId)` 是否已处理；若已存在，返回稳定页结果，不重复累计。
  2. 对每条记录做持久化前校验；缺 `externalId` 的记录写入 `rejected_book_records`。
  3. 合法书目做 upsert。
  4. 插入 `batch_pages`。
  5. 同事务更新 `sync_batches.success_count/failure_count/processed_page_count`。
  6. 若 `hasMore=false`，同事务将批次收敛到终态：`succeeded` 或 `partial_failed` 或 `failed`。

### 崩溃恢复
- 明确规则：**固定重试上限 2 次，仅针对供应商读取失败或事务提交前应用崩溃恢复后的人工重放；校验失败与唯一键冲突不重试。**
- 若页事务已提交，但应用在批次汇总响应返回前崩溃，重放同页时根据 `(batchId,pageId)` 读取已存稳定结果，不再重复累计。
- 若批次已终态，任何重放只返回终态快照，不再次修改计数。

## 前后端共享接口
- `GET /api/ops/suppliers`：查询供应商列表。
- `POST /api/ops/sync/batches`：启动批次。
- `GET /api/ops/sync/batches/{batchId}`：查询批次状态与页摘要。
- `GET /api/ops/sync/batches/{batchId}/books`：查询该批次可见的书目结果列表。

## 权限暂定方案
- 假设部署在仅内部运营可访问的环境。
- 本轮暂定所有 `/api/ops/*` 与 `/ops/*` 入口均要求上游网关注入已认证内网身份；应用内仅校验 `X-Internal-Operator` 请求头存在且非空。
- 待确认：后续是否改为 ASP.NET Core Cookie/Entra ID/OIDC。当前 MVP 不细化多角色。

## 非功能要求
- **幂等性**：以 `(batchId,pageId)` 作为页处理幂等键，以 `(supplierId,externalId)` 作为书目 upsert 主键。
- **并发控制**：同一批次在应用层用批次级互斥执行器串行处理，数据库侧用页唯一键兜底。
- **事务**：页结果、书目 upsert、批次累计在同一短事务完成。
- **可观测性**：日志必须带 `batchId`、`pageId`、`supplierId`、`retryAttempt`。
- **UI 反馈**：页面必须覆盖 loading/empty/error/success 四态。
- **发布性**：前端为同源静态文件，后端单体 API，PostgreSQL 迁移与种子文档化。

## 待确认事项
- 权限接入方式当前为暂定的内网请求头方案，需业务或平台确认是否接受。
- 批次启动后立即同步第一页采用请求内触发，若未来页面数据量增长，可能需迁移到后台作业机制；本轮不阻塞 MVP。

## 阅读导航

- [MVP 里程碑、集成验收与发布](Issue-17-Detailed-Run-38118091664-Milestones)
- [界面与交互](Issue-17-Detailed-Run-38118091664-UI)
- [文档交付](Issue-17-Detailed-Run-38118091664-Documentation)
- [按模块的任务索引](Issue-17-Detailed-Run-38118091664-Tasks)
- [设计决策](Issue-17-Detailed-Run-38118091664-Decisions)
- [同步后的概要模块章节](Issue-17-Detailed-Run-38118091664-Overview-Update)
