<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118091664) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118091664](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118091664)

# MOD-02 · 书目持久化与批次状态

职责：负责记录级持久化校验、书目元数据 upsert、页结果去重落库、批次累计与终态收敛，并提供批次详情与书目查询 API。

边界：本模块拥有 books、batch_pages、rejected_book_records 与批次累计状态的数据所有权；不拥有供应商协议和页面交互。启动批次入口由 MOD-01 提供，用户界面由 MOD-03 承担。

里程碑：MS-01

上游模块：MOD-01

## 模块整体设计

## 模块职责
本模块决定“哪些记录可以入库、如何累计计数、如何保证重复处理不重复累计”。这是本轮 MVP 最核心的数据正确性模块。

## 数据模型拟定
### sync_batches
- `batch_id varchar(64) primary key`
- `supplier_id varchar(64) not null`
- `status varchar(32) not null`，枚举：`running|succeeded|partial_failed|failed`
- `started_at_utc timestamptz not null`
- `finished_at_utc timestamptz null`
- `success_count integer not null default 0`
- `failure_count integer not null default 0`
- `processed_page_count integer not null default 0`
- `terminal_reason varchar(64) null`
- `last_updated_at_utc timestamptz not null`
索引：`idx_sync_batches_supplier_started`。

### batch_pages
- `batch_id varchar(64) not null`
- `page_id varchar(64) not null`
- `page_token varchar(256) null`
- `has_more boolean not null`
- `next_page_token varchar(256) null`
- `status varchar(32) not null`，枚举：`applied|applied_with_failures`
- `success_count integer not null`
- `failure_count integer not null`
- `checksum varchar(128) not null`
- `processed_at_utc timestamptz not null`
主键：`(batch_id, page_id)`。

### books
- `supplier_id varchar(64) not null`
- `external_id varchar(128) not null`
- `title varchar(512) not null`
- `authors_json jsonb not null`
- `languages_json jsonb not null`
- `download_count integer not null`
- `source_updated_at_utc timestamptz null`
- `last_seen_batch_id varchar(64) not null`
- `updated_at_utc timestamptz not null`
主键或唯一键：`(supplier_id, external_id)`。

### rejected_book_records
- `id bigserial primary key`
- `batch_id varchar(64) not null`
- `page_id varchar(64) not null`
- `record_index integer not null`
- `reason_code varchar(64) not null`
- `raw_external_id varchar(128) null`
- `raw_title varchar(512) null`
- `details_json jsonb not null`
- `created_at_utc timestamptz not null`
索引：`idx_rejected_by_batch_page`。

## 记录级校验
本轮仅定义持久化必需校验：
- `externalId` 必填且非空白。
- `title` 必填且非空白。
- `downloadCount` 必须 >= 0；若供应商缺失则以 0 入库。
- `authors`、`languages` 可为空集合，但必须序列化为数组而非 null。

缺失 `externalId` 的记录记为 `missing_external_id` 并写入拒绝表，不影响同页其他合法记录继续 upsert。

## 页应用事务
方法建议：`PageApplyService.ApplyPageAsync(BookPageDto page)`。
事务内顺序固定：
1. `SELECT ... FOR UPDATE` 锁定 `sync_batches` 对应批次，确保累计与终态串行。
2. 查询 `batch_pages` 是否已存在 `(batchId,pageId)`。
3. 若存在：直接返回已存页结果与当前批次快照，事务内不再改计数。
4. 若不存在：遍历记录，分为合法记录与拒绝记录。
5. 对合法记录执行 `INSERT ... ON CONFLICT (supplier_id, external_id) DO UPDATE`。
6. 插入拒绝记录。
7. 插入 `batch_pages`。
8. 更新 `sync_batches.success_count += page.successCount`，`failure_count += page.failureCount`，`processed_page_count += 1`。
9. 若 `hasMore=false`，根据累计值计算终态：
   - success>0 且 failure=0 -> `succeeded`
   - success>0 且 failure>0 -> `partial_failed`
   - success=0 且 failure>0 -> `failed`
   同时写 `finished_at_utc`。
10. 提交事务并返回页结果与批次摘要。

## 崩溃恢复与重放
- 若事务已提交，`batch_pages` 已存在，任何重放都由步骤 3 返回稳定结果。
- 批次终态后再次重放同页或再次查询，不得修改累计。
- 本模块不使用“可能重试 1-2 次”的模糊策略，明确：数据库事务冲突只允许调用方重新发起整个页应用 1 次；仓储层内部不做无限重试。对本轮单体串行实现，预期几乎不会出现此冲突，唯一键与行锁主要是兜底。

## 查询接口
### 批次详情
返回批次状态、成功/失败数、处理页数、终态时间、最近页摘要。

### 书目列表
仅返回某批次最终可见的合法书目集合。本轮可通过 `books.last_seen_batch_id=batchId` 过滤得到；若未来同一本书跨批次存在覆盖，可改为批次-书目关联表，但本轮为简化不引入。

## 数据所有权说明
- 批次记录由 MOD-01 创建，但累计数字与终态由本模块独占修改。
- 书目元数据只在本模块定义结构与 upsert 规则。
- 页面不可直接推导计数，必须以本模块输出为准。

## 可观测性
- 结构化日志事件：`PageApplyStarted`、`PageApplyDeduplicated`、`PageApplyCommitted`、`BatchFinalized`。
- 指标建议：`sync_page_apply_duration_ms`、`sync_page_success_records_total`、`sync_page_failed_records_total`。本轮只做设计，不要求埋点代码已实现。

## 前端与界面设计

本模块只负责数据正确性和查询接口，不直接提供页面；批次状态和书目展示由 MOD-03 页面消费这些接口实现。
虽无独立页面职责，本模块仍需为 UI 提供可直接渲染的稳定字段：批次状态、成功/失败数量、处理页数、终态时间、页结果列表与书目列表。错误响应应是结构化 JSON，便于 MOD-03 做用户可读错误提示。

## 后端设计

本模块承担 PostgreSQL 模型、事务、幂等、查询 API 与崩溃恢复规则，是后端核心数据层。

拟定仓储与服务分层：`SyncBatchRepository` 管理批次查询和行锁；`BookRepository` 负责 upsert；`RejectedRecordRepository` 负责拒绝记录；`PageApplyService` 承载事务编排；`BatchQueryService` 与 `BatchBooksQueryService` 提供读取模型；`BatchStatusEndpoints` 暴露查询 API。必须使用 PostgreSQL 事务保证“页面结果 + 书目 upsert + 批次累计”原子提交。页唯一键 `(batch_id,page_id)` 和书目唯一键 `(supplier_id,external_id)` 为必须约束。对前端 503 错误场景，接口返回结构化错误体：`code`、`message`、`traceId`。

## 前后端与跨模块契约

## HTTP 接口
### GET /api/ops/sync/batches/{batchId}
- 权限：要求请求头 `X-Internal-Operator` 非空。
- 200 响应示例：
```json
{
  "batchId": "bth_20261011_0001",
  "supplierId": "gutendex-sim",
  "status": "partial_failed",
  "startedAtUtc": "2026-10-11T10:00:00Z",
  "finishedAtUtc": "2026-10-11T10:00:02Z",
  "successCount": 2,
  "failureCount": 1,
  "processedPageCount": 1,
  "terminalReason": null,
  "pages": [
    {
      "pageId": "9f3c...",
      "pageToken": null,
      "hasMore": false,
      "nextPageToken": null,
      "status": "applied_with_failures",
      "successCount": 2,
      "failureCount": 1,
      "processedAtUtc": "2026-10-11T10:00:01Z"
    }
  ]
}
```
- 404：批次不存在。
- 503：读取侧瞬时不可用，可由前端重试。

### GET /api/ops/sync/batches/{batchId}/books
- 权限：要求请求头 `X-Internal-Operator` 非空。
- 查询参数：`page` 默认 1，`pageSize` 默认 20，最大 100。
- 200 响应示例：
```json
{
  "batchId": "bth_20261011_0001",
  "items": [
    {
      "supplierId": "gutendex-sim",
      "externalId": "bk-001",
      "title": "Pride and Prejudice",
      "authors": ["Jane Austen"],
      "languages": ["en"],
      "downloadCount": 120,
      "lastSeenBatchId": "bth_20261011_0001"
    },
    {
      "supplierId": "gutendex-sim",
      "externalId": "bk-002",
      "title": "Frankenstein",
      "authors": ["Mary Shelley"],
      "languages": ["en"],
      "downloadCount": 98,
      "lastSeenBatchId": "bth_20261011_0001"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 2
}
```
- 404：批次不存在。

## 模块间接口
### IPageApplyService.ApplyPageAsync
输入：
`BookPageDto { batchId:string, supplierId:string, pageId:string, pageToken:string?, hasMore:bool, nextPageToken:string?, records: BookRecordRawDto[] }`
输出：
`PageApplyResultDto { batchId:string, pageId:string, pageStatus:string, successCount:int, failureCount:int, hasMore:bool, nextPageToken:string?, batchStatus:string, batchSuccessCount:int, batchFailureCount:int, processedPageCount:int, finishedAtUtc:string? }`
保证：若 `(batchId,pageId)` 已存在，则输出读取已提交稳定结果，不做重复累计。

### Batch query read model
供 MOD-03 前端消费：`BatchDetailDto` 与 `BatchBooksDto`，字段必须与 HTTP 响应一致，避免前端自行猜测。

## 文档交付

- docs/api/batch-status-and-books.md：批次详情与书目列表接口、分页字段、错误体
- docs/data/sync-schema.md：表结构、唯一键、事务边界、幂等规则
- docs/runbooks/replay-and-recovery.md：同页重放、终态重放、提交后崩溃恢复说明

验收：
- 文档明确写出 `(batch_id,page_id)` 与 `(supplier_id,external_id)` 两个关键唯一键
- 文档能解释为何记录级非法数据会进入 rejected_book_records 而不是导致整页失败
- 文档包含提交后崩溃恢复和终态重放不重复累计的操作说明

## 模块内任务

- TASK-103：设计页级持久化事务与批次累计幂等规则；backend；MS-01
- TASK-104：定义批次详情与书目查询 API；backend；MS-01

# 任务输入输出与执行契约

## TASK-103 · 设计页级持久化事务与批次累计幂等规则

定义 batch_pages、books、rejected_book_records 和 sync_batches 的事务写入规则，保证记录级非法数据分离、同页重放不重复累计、终态重放稳定。

依赖：TASK-102

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| pageSyncContract | PageSyncContract | TASK-102.pageSyncContract | True | 必须包含 BookPageDto、pageId 派生规则以及 hasMore/nextPageToken 字段 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| persistenceContract | PersistenceContract | 查询 API、集成测试与发布文档任务 | 表结构、唯一键、事务边界、页应用输出 DTO 和幂等行为完整明确 |

### 处理步骤

1. 拟定 PostgreSQL 表结构：sync_batches、batch_pages、books、rejected_book_records
2. 定义唯一键 `(batch_id,page_id)` 与 `(supplier_id,external_id)` 以及必要索引
3. 定义 `PageApplyService.ApplyPageAsync(BookPageDto page)` 事务顺序：锁批次、查页幂等、记录级校验、书目 upsert、拒绝记录写入、页结果插入、批次累计、末页终态收敛
4. 明确记录级校验规则：externalId/title 必填，downloadCount 不小于 0，authors/languages 序列化为数组
5. 定义 `PageApplyResultDto` 输出，要求返回 pageId、pageStatus、successCount、failureCount、batchStatus、batchSuccessCount、batchFailureCount、processedPageCount、finishedAtUtc
6. 拟定崩溃恢复语义：若事务已提交，重放根据 `(batchId,pageId)` 返回已存稳定结果；终态批次重放不再次累计
7. 补充数据与恢复文档落点，供文档和集成测试任务引用

### 验收条件

1. 示例页处理后 books 恰好 2 条、rejected_book_records 恰好 1 条、batch_pages 恰好 1 条
2. sync_batches 的 successCount=2、failureCount=1、processedPageCount=1
3. 同页重放不会改变任一累计数字
4. 末页终态能根据累计结果收敛为 partial_failed

### 测试场景

1. 单元：1 页 3 记录混合数据处理后产生 2 成功 1 失败
2. 单元：相同 batchId/pageId 二次应用返回已存稳定结果
3. 单元：终态批次再重放同页不再次累计
4. 事务测试：书目 upsert 与页结果持久化在同一事务内，要么都成功要么都回滚

### 异常、重试与幂等

- 场景：记录缺失 externalId；行为：该记录写入 rejected_book_records，计入 failureCount，合法记录继续 upsert，整页不回滚为失败；重试：不重试数据校验失败；幂等：同页重放因 batch_pages 已存在，不会再次累计该失败记录
- 场景：页事务提交后应用在响应前崩溃；行为：恢复后再次应用同一 pageId 时读取 batch_pages 已存结果，直接返回稳定计数，不重复插入书目和拒绝记录；重试：允许调用方整体重放 1 次页应用入口，但服务内部不重复累计；幂等：以 `(batchId,pageId)` 为幂等键保证一次性累计
- 场景：数据库唯一键冲突或行锁冲突；行为：若冲突源于已存在 batch_pages，则返回稳定结果；若为瞬时事务冲突，则允许调用方整体重试 1 次并记录日志；重试：固定最多 1 次调用方层级重试，服务内部不无限重试；幂等：唯一键与行锁保证重试不会重复累计

设计决策：DEC-103

## TASK-104 · 定义批次详情与书目查询 API

向前端提供可直接渲染的批次摘要与书目列表接口，并统一结构化错误响应以支撑页面错误展示与重试。

依赖：TASK-103

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| persistenceContract | PersistenceContract | TASK-103.persistenceContract | True | 必须包含 sync_batches、batch_pages、books 的查询字段和终态定义 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| batchQueryContract | BatchQueryContract | 前端页面设计、集成测试与文档任务 | 批次详情和书目列表接口路径、响应字段、分页、错误体定义完整 |

### 处理步骤

1. 定义 `GET /api/ops/sync/batches/{batchId}` 响应 DTO，包含批次摘要和 pages[]
2. 定义 `GET /api/ops/sync/batches/{batchId}/books` 的分页参数与响应 DTO
3. 约束 books 查询仅返回 `lastSeenBatchId=batchId` 的合法书目记录
4. 定义 404 和 503 的结构化错误响应格式，统一 `code/message/traceId`
5. 明确查询 API 的权限要求与前端使用方式
6. 在接口文档中加入示例：partial_failed 批次、2 本书结果、1 页摘要

### 验收条件

1. 前端无需二次推导即可直接渲染批次状态、计数和页摘要
2. 书目列表接口示例数据能返回 2 条合法书目
3. 错误体稳定包含 message，支持页面做用户友好提示

### 测试场景

1. 契约测试：批次存在时 GET /api/ops/sync/batches/{batchId} 返回 partial_failed 和 1 页摘要
2. 契约测试：GET /api/ops/sync/batches/{batchId}/books 返回 total=2 和两条书目
3. 契约测试：不存在的 batchId 返回 404
4. 契约测试：注入读取侧失败时返回 503 和结构化错误体

### 异常、重试与幂等

- 场景：batchId 不存在；行为：返回 404 和结构化错误体，不泄露数据库内部信息；重试：不自动重试，由前端提示批次不存在或上下文已失效；幂等：重复查询同一不存在 batchId 均返回相同类型错误
- 场景：读取侧临时失败；行为：返回 503 和 `batch_query_failed` 或 `batch_books_query_failed` 错误码，供前端展示重试按钮；重试：由前端人工触发重试；后端本接口不做隐式无限重试；幂等：重试查询不影响任何写数据，也不创建新批次

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

## DEC-103 · Transactional Idempotent Page Apply

### 解决的问题

需要同时满足书目 upsert、页处理结果落库、批次累计和同页重放不重复计数，还要覆盖提交后崩溃恢复。

### 为什么采用

以 `(batchId,pageId)` 作为页幂等键，在单个短事务内完成页结果、书目、拒绝记录和批次累计，可确保要么全部提交，要么全部回滚；事务提交后再重放能读到稳定结果。

### 替代方案及取舍

更简单的替代是先写 books 再异步累计批次，但会在崩溃或重放场景下产生双计数或中间态不一致，无法满足本轮验收要求。

### 代价与适用边界

事务粒度更集中，要求明确的表结构和锁顺序，增加实现复杂度；但本轮单页、单批次串行的负载较轻，适合优先换取正确性。若未来页数和吞吐量显著提高，再评估拆分读模型或事件化处理。

### 具体落点

拟定 `PageApplyService.ApplyPageAsync` 使用 PostgreSQL 事务，锁定 `sync_batches` 行，检查 `batch_pages` 幂等键，再执行 upsert 与累计。

关联任务：TASK-103
