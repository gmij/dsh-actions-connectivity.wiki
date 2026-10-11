<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118093929) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118093929](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118093929)

# MOD-01 · 供应商同步与持久化服务

职责：负责供应商目录、启动同步、模拟 Gutendex 页获取与适配、记录级校验分离、书目 upsert、批次与页持久化、幂等与并发控制，以及供前端查询的批次和书目 API。

边界：本模块拥有领域对象 Supplier、SyncBatch、SyncPage、Book、SyncRecordFailure 的后端数据规则与存储契约；不负责页面布局与浏览器交互，这些由 MOD-02 承担；不负责最终运行/发布手册编排，这些由 MOD-03 承担。

里程碑：MS-01

上游模块：无

## 模块整体设计

### 模块目标
以最小单体复杂度交付一个真实可验收的同步闭环。模块内部必须满足：单供应商单批次串行、页唯一键幂等、记录级非法数据不拖垮整页、末页才终结批次、终态重放不重复累计。

### 后端内部职责分层（拟定）
- `SupplierCatalogService`：返回可见供应商列表，第一版内置 gutendex-mock。
- `SyncBatchCommandService`：创建批次、校验同供应商运行中约束、驱动串行分页处理。
- `GutendexMockAdapter`：将 mock 原始响应映射为 `BookPageDto`，保留 `pageId/hasMore/nextPageToken/batchId` 与记录原始字段。
- `PagePersistenceService`：单页短事务，完成页去重、记录级校验、书目 upsert、失败明细写入、批次累计更新。
- `SyncBatchQueryService`：提供批次详情查询。
- `BookQueryService`：按 batchId 返回成功入库书目列表。

### 数据流
1. `POST /api/sync-batches` 接收 `supplierId`。
2. 服务在事务中写入 `SyncBatch(status=running)`，若同供应商已存在运行中批次则返回 409。
3. 适配器读取 mock 首页，生成 `BookPageDto(pageId, hasMore, nextPageToken, records[])`。
4. 持久化服务开启短事务：
   - 检查 `(batchId,pageId)` 是否已存在且已应用；若已存在则直接返回稳定结果；
   - 对 records 逐条校验：`externalId` 必填；
   - 合法记录执行 `books` upsert，键为 `(supplierId, externalId)`；
   - 非法记录写入失败明细；
   - 写入/更新 `sync_pages` 及其 success/failure 计数；
   - 若本页首次应用，则在同一事务更新 `sync_batches` 累计计数；
   - 若 `hasMore=false`，在同一事务将批次终态设为 `succeeded` 或 `partial_failed`。
5. 前端通过查询 API 读取结果。

### 存储拟定
- `suppliers`：内置或种子表，`supplier_id` 主键。
- `sync_batches`：`batch_id` 主键；含 `supplier_id`、`status`、`success_count`、`failure_count`、`started_at`、`finished_at`、`last_error`。
- `sync_pages`：复合唯一键 `(batch_id, page_id)`；含 `next_page_token`、`has_more`、`status`、`success_count`、`failure_count`、`applied_at`。
- `books`：复合唯一键 `(supplier_id, external_id)`；仅存元数据，如 title、authors、languages、updated_at、last_batch_id。
- `sync_record_failures`：按批次与页保存记录级失败明细。

### 权限与安全暂定
当前拟定所有 API 仅面向受控运营环境；不开放匿名公网写接口。若未接入正式认证，可通过部署层网络限制与同源访问控制降低暴露面。该点待确认。

## 前端与界面设计

真实页面由 MOD-02 统一承担，本模块只提供 UI 所需 API 与状态语义。
虽然本模块不拥有页面，但需保证向 MOD-02 提供稳定的 UI 契约：启动同步返回 batchId；批次查询返回状态、计数、页摘要；书目查询返回当前批次成功记录；错误响应包含 code/message/traceId 以便界面展示与重试。

## 后端设计

本模块是 MVP 后端核心。

### 拟定实现落点
- `Controllers/SuppliersController.cs`：`GET /api/suppliers`
- `Controllers/SyncBatchesController.cs`：`POST /api/sync-batches`、`GET /api/sync-batches/{batchId}`
- `Controllers/BooksController.cs`：`GET /api/books`
- `Application/SyncBatchCommandService.cs`
- `Application/PagePersistenceService.cs`
- `Application/SyncBatchQueryService.cs`
- `Suppliers/GutendexMockAdapter.cs`
- `Infrastructure/AppDbContext.cs`

### 并发与事务细节
- 启动批次：数据库事务内校验并创建运行中批次；若唯一约束冲突，返回 409。
- 页处理：每页单独短事务；同一事务内完成 `books` upsert、`sync_record_failures` 写入、`sync_pages` 状态写入、`sync_batches` 累计与终态更新。
- 重试：上游 mock 调用失败固定重试 2 次；数据库事务失败按请求失败返回，不在应用层做无限重试。
- 幂等：`(batchId,pageId)` 决定页是否已应用；`(supplierId,externalId)` 决定书目 upsert；终态批次不重复累计。

### 状态规则
- 新批次创建即 `running`。
- 页首次应用且全成功：页 `applied`。
- 页首次应用且存在记录级失败：页 `partial_failed`。
- 批次在最后一页完成前保持 `running`。
- 最后一页完成后：失败数为 0 则 `succeeded`，否则 `partial_failed`。
- 若启动阶段即不可恢复失败，可置批次 `failed` 并返回错误摘要。

## 前后端与跨模块契约

### API 契约（拟定）

#### 1. GET /api/suppliers
响应 200 示例：
```json
{
  "items": [
    {
      "supplierId": "gutendex-mock",
      "displayName": "Gutendex（模拟）",
      "enabled": true
    }
  ]
}
```

#### 2. POST /api/sync-batches
请求体：
```json
{
  "supplierId": "gutendex-mock"
}
```
响应 202 示例：
```json
{
  "batchId": "bat_20261011_001",
  "supplierId": "gutendex-mock",
  "status": "running",
  "startedAt": "2026-10-11T10:00:00Z"
}
```
响应 409 示例：
```json
{
  "code": "SUPPLIER_BUSY",
  "message": "gutendex-mock 已存在运行中的同步批次",
  "traceId": "00-abc-xyz"
}
```
响应 400 示例：
```json
{
  "code": "INVALID_SUPPLIER_ID",
  "message": "supplierId 不存在或不可用",
  "traceId": "00-abc-123"
}
```

#### 3. GET /api/sync-batches/{batchId}
响应 200 示例：
```json
{
  "batchId": "bat_20261011_001",
  "supplierId": "gutendex-mock",
  "status": "partial_failed",
  "startedAt": "2026-10-11T10:00:00Z",
  "finishedAt": "2026-10-11T10:00:03Z",
  "successCount": 2,
  "failureCount": 1,
  "pages": [
    {
      "pageId": "pg_001",
      "status": "partial_failed",
      "hasMore": false,
      "nextPageToken": null,
      "successCount": 2,
      "failureCount": 1
    }
  ],
  "lastError": null
}
```
响应 404：批次不存在。

#### 4. GET /api/books?batchId={batchId}&page=1&pageSize=20
响应 200 示例：
```json
{
  "batchId": "bat_20261011_001",
  "items": [
    {
      "supplierId": "gutendex-mock",
      "externalId": "g-1001",
      "title": "Book A",
      "authors": ["Author One"],
      "languages": ["en"],
      "lastBatchId": "bat_20261011_001"
    },
    {
      "supplierId": "gutendex-mock",
      "externalId": "g-1002",
      "title": "Book B",
      "authors": ["Author Two"],
      "languages": ["en"]
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 2
}
```

### DTO 关键约束
- `BookPageDto`：`batchId:string`、`supplierId:string`、`pageId:string`、`hasMore:boolean`、`nextPageToken:string|null`、`records:BookRecordDto[]`
- `BookRecordDto` 至少保留：`externalId:string|null`、`title:string|null`、`authors:string[]`、`languages:string[]`、`rawCursor:string|null`
- 下游任何处理对象不得丢失 `batchId/pageId/hasMore/nextPageToken` 信号。

## 文档交付

- docs/api/sync-api.md：供应商列表、启动同步、批次查询、书目查询接口说明与示例
- docs/domain/sync-model.md：批次、页、书目、失败明细、幂等键与状态机说明
- docs/runbook/replay-and-recovery.md：同页重放、事务边界、崩溃恢复说明

验收：
- 接口文档能支持前端按字段直接绑定，无未定义必需字段
- 领域文档明确 pageId 生成、唯一键、事务边界、终态规则与重试上限
- 恢复文档能解释为何同页重放不重复累计以及崩溃后如何得到稳定结果

## 模块内任务

- TASK-01：定义同步 API 与领域契约；backend；MS-01
- TASK-02：定义串行同步、幂等持久化与崩溃恢复方案；backend；MS-01

# 任务输入输出与执行契约

## TASK-01 · 定义同步 API 与领域契约

确定供应商列表、启动同步、批次查询、书目查询的 API、DTO、状态枚举和错误响应，并固定 pageId、batchId、hasMore、nextPageToken 等必需信号的传递契约。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| issueRequirements | IssueRequirements | Issue #16 已确认需求正文 | True | 必须包含单供应商 gutendex-mock、页面闭环、supplierId/externalId 键、BookPageDto 信号传递与 2 成功 1 失败示例约束 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncApiContract | SyncApiContract | MOD-02 前端页面绑定、MOD-03 接口文档与集成验收 | 四个 API 的请求响应、状态码、错误格式、批次状态枚举与查询字段完整且可直接用于后续任务 |
| syncDomainContract | SyncDomainContract | TASK-02 持久化与同步流程设计 | 领域对象、唯一键、pageId 规则、状态流转与幂等约束完整 |

### 处理步骤

1. 拟定 `SupplierDto`、`StartSyncBatchRequest`、`StartSyncBatchResponse`、`SyncBatchDetailDto`、`BookListItemDto`、`ApiErrorDto` 结构
2. 定义批次与页状态枚举，明确 `partial_failed` 触发条件
3. 定义 `BookPageDto` 与 `BookRecordDto`，保证 `batchId/pageId/hasMore/nextPageToken` 在下游完整传递
4. 为 400/404/409/500 错误建立统一响应结构，包含 `code/message/traceId`
5. 在设计文档中给出 JSON 示例并标注字段必填/可空性

### 验收条件

1. API 契约覆盖 `/api/suppliers`、`/api/sync-batches`、`/api/sync-batches/{batchId}`、`/api/books`
2. 所有前端需要展示的字段在响应中有明确定义
3. DTO 中未丢失 `batchId/pageId/hasMore/nextPageToken` 等关键同步信号

### 测试场景

1. 设计校对：逐一核对页面展示字段是否都能在 API 响应中找到来源
2. 设计校对：检查错误响应是否足够支持界面展示与重试逻辑

### 异常、重试与幂等

- 场景：需求中存在未确认的权限与失败明细展示边界；行为：在契约中采用明确暂定方案并在设计正文标注待确认，不因缺少确认而留空核心接口字段；重试：不适用，不通过重试解决需求空缺；幂等：同一需求输入得到同一版契约定义，不生成互相冲突的字段

设计决策：直接实现，无额外设计模式

## TASK-02 · 定义串行同步、幂等持久化与崩溃恢复方案

把模拟 Gutendex 单页同步流程、记录级校验分离、短事务落库、同页重放幂等、单供应商单批次串行与终态规则设计成可实现的后端方案。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncDomainContract | SyncDomainContract | TASK-01.syncDomainContract | True | 必须包含领域对象、唯一键、pageId 生成规则与状态枚举 |
| syncApiContract | SyncApiContract | TASK-01.syncApiContract | True | 必须支持启动批次和查询结果的最小闭环 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncFlowDesign | SyncFlowDesign | TASK-03 前端状态绑定、TASK-04 集成验证、TASK-05 文档编排 | 串行处理、重试上限、短事务、页去重、批次累计和终态规则完整 |
| persistenceContract | PersistenceContract | MOD-03 运行与回滚文档 | 表结构、唯一键、事务边界、幂等规则和崩溃恢复口径完整 |

### 处理步骤

1. 拟定 `sync_batches`、`sync_pages`、`books`、`sync_record_failures` 的字段与唯一键
2. 明确启动批次时的数据库并发控制：同供应商运行中批次唯一约束，冲突返回 409
3. 定义 `GutendexMockAdapter` 只负责协议映射，不因单条非法记录拒绝整页
4. 定义 `PagePersistenceService` 的短事务顺序：检查页唯一键→逐条校验→合法 upsert→非法失败明细→页结果→批次累计/终态
5. 固定上游失败重试为 2 次，说明仅对暂时错误生效
6. 定义崩溃恢复口径：同事务提交保证全有或全无；已提交页靠 `(batchId,pageId)` 防双计数

### 验收条件

1. 方案明确单供应商单批次串行，无二选一并发策略
2. 方案明确页去重、批次累计与末页终结在事务中的处理位置
3. 方案能够解释混合合法/非法记录、同页重放与崩溃恢复三个关键场景

### 测试场景

1. 设计校对：以示例 3 条记录验证结果应为 success=2 failure=1 batch=partial_failed
2. 设计校对：检查页唯一键、书目唯一键与批次终态规则是否互相一致

### 异常、重试与幂等

- 场景：同一供应商被重复点击启动同步；行为：后端拒绝创建第二个运行中批次并返回 409，原运行中批次不受影响；重试：客户端不自动重试启动，需用户明确再次操作；幂等：运行中唯一约束保证不会生成多个并行批次
- 场景：同一页在提交后被重放；行为：读取已有页记录并返回稳定 success/failure 计数，不再次更新批次累计；重试：可安全重复执行读取逻辑，不触发新的累计；幂等：由 `(batchId,pageId)` 唯一键与已应用状态保证
- 场景：上游模拟供应商临时失败；行为：按固定规则最多重试 2 次，仍失败则将批次置为 failed 或保留错误摘要；重试：固定重试 2 次，总尝试 3 次；幂等：重试只影响取页调用，不改变已提交页结果

设计决策：DEC-01、DEC-02


# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

模拟 Gutendex 供应商返回的原始字段与内部书目领域模型不一致，且需要保留记录级校验所需原始数据与页级信号，不能把协议转换散落在控制器和持久化逻辑中。

### 为什么采用

采用 `GutendexMockAdapter` 统一完成协议解析与映射，可集中保留 `pageId/hasMore/nextPageToken/batchId` 以及原始记录字段，同时避免因单条非法数据在适配层直接拒绝整页，符合记录级校验分离要求。

### 替代方案及取舍

更简单的替代方案是在应用服务中直接手写字段映射，不单独建立 Adapter。这样初期文件更少，但会让协议差异、信号保留和后续第二供应商扩展分散在多处。

### 代价与适用边界

引入 Adapter 会增加一个抽象层和维护成本；但当前即使只有一个供应商，也能把协议映射与业务校验边界明确分开。适用边界是存在外部协议转换和未来多供应商扩展的同步场景。

### 具体落点

`Suppliers/GutendexMockAdapter.cs` 输出 `BookPageDto` 与 `BookRecordDto`，仅负责映射不做记录级业务拒绝。

关联任务：TASK-02

## DEC-02 · Transactional Idempotency

### 解决的问题

同步页处理既要支持书目 upsert 与页结果累计的一致性，又要处理同页重放、崩溃恢复和终态重复查询，避免 success/failure 被重复累计。

### 为什么采用

采用“页唯一键 + 短事务累计”方案：以 `(batchId,pageId)` 识别已应用页，在一个短事务中完成书目 upsert、失败明细、页状态和批次累计。这样可以同时满足幂等、防双计数和崩溃后稳定恢复。

### 替代方案及取舍

更简单的替代方案是先逐表写入，再由异步汇总任务更新批次计数。该方案实现上看似拆分清晰，但会引入额外调度、最终一致性延迟以及恢复逻辑复杂度，不适合当前单里程碑 MVP。

### 代价与适用边界

短事务方案要求谨慎设计事务边界与索引，会增加数据库约束设计成本；但换来更直接的可验证一致性。适用边界是单体、低并发、页级同步场景。若未来需要高吞吐多供应商并行，可再评估事件驱动或异步汇总。

### 具体落点

`Application/PagePersistenceService.cs` 以内聚事务处理 `(batchId,pageId)` 去重、`books` upsert、`sync_record_failures` 写入、`sync_pages` 与 `sync_batches` 更新。

关联任务：TASK-02
