<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

# MOD-02 · 同步与持久化

职责：同步应用、批次状态机、页幂等账本、书目 upsert、HTTP API 与同源静态页托管，是 MS-01 唯一的数据所有者。

边界：消费 ISupplierAdapter 输出，不解析供应商协议，不渲染界面；界面只通过本模块 API 交互。

里程碑：MS-01

上游模块：MOD-01

## 模块整体设计

## 模块定位
MOD-02 是后端核心：接收 HTTP 请求，启动或续跑批次，逐页调用适配器并按页事务落库，对外提供查询接口。

## 内部结构（拟定）
- SuppliersController：GET /api/suppliers，GET /api/suppliers/{supplierId}/latest-batch。
- SyncController：POST /api/sync，POST /api/batches/{batchId}/resume，GET /api/batches/{batchId}，GET /api/books。
- SyncApplicationService：StartBatchAsync、ResumeBatchAsync、RunBatchAsync（循环取页）、ApplyPageAsync（页事务）。
- SyncWorker：BackgroundService，内部 Channel<string> 保存待续跑 batchId；启动时扫描 running 批次入队。
- BatchRepository、BookRepository：EF Core 或 Dapper 访问 PostgreSQL。
- PageIdFactory：pageId = SHA-256(supplierId + '|' + (cursor ?? '')) 的前 32 位小写十六进制。
- ErrorMapper：将异常映射为统一错误响应。

## 批次状态机
- running → completed（末页且 failed_count=0）
- running → partial_failed（末页且 failed_count>0）
- running → failed（抓取 3 次均失败，error_code=SUPPLIER_UNAVAILABLE；或 SUPPLIER_PAYLOAD_INVALID）
- failed → running（resume，WHERE status='failed' 原子更新）
- completed/partial_failed 为终态，不可 resume。

## 同步主流程
1. StartBatchAsync：校验 supplierId 存在且 enabled；INSERT sync_batches（status=running，next_page_token=null，pages_applied=0，计数 0）。唯一索引冲突则返回 409 SYNC_BATCH_ACTIVE 并带既有 batchId。
2. 入队 batchId，立即返回 202 与 BatchStatusDto。
3. RunBatchAsync：读取批次；cursor = batch.next_page_token；pageId = PageIdFactory 派生；构造 SupplierPageRequest 调用适配器。
4. 抓取重试：最多 3 次尝试，间隔固定 1 秒、2 秒，单次超时 10 秒；全部失败则 UPDATE 批次为 failed 并停止。
5. ApplyPageAsync 在同一事务内完成第 6 步及计数更新。
6. 若 hasMore=true，继续下一页；若 hasMore=false，同事务已置终态，停止。

## 页事务细节（ApplyPageAsync）
- BEGIN（READ COMMITTED）。
- INSERT sync_pages(batch_id, page_id, request_cursor, record_count, success_count, failed_count, has_more, next_page_token, applied_at)。主键冲突：ROLLBACK，读取已存行，视为重放，返回已存计数，不再写任何表。
- 对每条记录：externalId 为空则 failed，写入 import_errors(reason_code=MISSING_EXTERNAL_ID)；否则 INSERT ... ON CONFLICT (supplier_id, external_id) DO UPDATE 更新 title/authors/language/last_batch_id/updated_at。
- UPDATE sync_batches SET pages_applied=pages_applied+1，success_count+=s，failed_count+=f，next_page_token=page.nextPageToken，has_more=page.hasMore，updated_at=now()，若 hasMore=false 则 status 按终结规则设置，WHERE batch_id=? AND status='running'。影响行数为 0 则 ROLLBACK 并视为终态重放。
- COMMIT。

## 重放与崩溃
- 提交前崩溃：事务未提交，无部分写入；重启后按原游标续跑，pageId 不变。
- 提交后崩溃：游标已在同一事务中推进，续跑请求的是下一页；若因重复投递同一游标，主键冲突将拦截。
- 启动扫描：SyncWorker 启动后查询 status=running 批次全部入队；MS-01 单实例假设下不会有并发 worker。

## 并发
- 同供应商同一时间唯一 running 批次，由部分唯一索引保证。
- 页事务的 UPDATE 带 status='running' 条件，防止终态后仍被累加。
- 书目 upsert 冲突通过 ON CONFLICT 解决，不加应用层锁。

## 查询与分页
- GET /api/books：supplierId 必填，page 默认 1（>=1），pageSize 默认 20（1–100），按 external_id 升序分页；total 为满足 supplier 条件的总数。
- GET /api/batches/{batchId}：返回 BatchStatusDto。

## 静态页
- 在 Program 中 UseStaticFiles 托管 wwwroot；GET /sync 返回 wwwroot/sync/index.html（由 MOD-03 提供）。

## 前后端
- 前端：不适用，页面由 MOD-03 承担；本模块仅负责静态文件宿主配置。
- 后端：适用。

## 种子
- 迁移脚本插入 suppliers(supplier_id='gutendex-mock', name='模拟 Gutendex 供应商', kind='gutendex-mock', enabled=true)。

## 前端与界面设计

页面由 MOD-03 承担；本模块仅托管其静态文件。
本模块不设计页面交互。托管路径为 /sync 与 /static，页面文件由 MOD-03 产出。

## 后端设计

承担同步应用、持久化、API 与状态机的全部后端职责。

## 存储设计
- suppliers(supplier_id varchar(64) PK, name varchar(128) not null, kind varchar(32) not null, enabled boolean not null)
- sync_batches(batch_id uuid PK, supplier_id varchar(64) FK not null, status varchar(20) not null check in ('running','completed','partial_failed','failed'), next_page_token varchar(64) null, has_more boolean not null default true, pages_applied int not null default 0, success_count int not null default 0, failed_count int not null default 0, error_code varchar(64) null, created_at timestamptz not null, updated_at timestamptz not null, version int not null default 0)
- 唯一约束：UNIQUE(supplier_id) WHERE status='running'（部分唯一索引）
- sync_pages(batch_id uuid FK, page_id varchar(32), request_cursor varchar(64) null, record_count int, success_count int, failed_count int, has_more boolean, next_page_token varchar(64) null, applied_at timestamptz, PRIMARY KEY(batch_id, page_id))
- books(supplier_id varchar(64) FK, external_id varchar(64), title varchar(512) null, authors jsonb not null default '[]', language varchar(16) null, last_batch_id uuid FK, updated_at timestamptz, PRIMARY KEY(supplier_id, external_id))
- import_errors(id bigserial PK, batch_id uuid FK, page_id varchar(32), record_index int, reason_code varchar(64), created_at timestamptz, UNIQUE(batch_id, page_id, record_index))

## 事务与并发
- 页事务按 DEC-02 同事务提交；事务隔离级别 READ COMMITTED；页事务时长目标低于 200 毫秒。
- resume 使用 UPDATE ... WHERE status='failed'，影响行数 0 时返回 BATCH_NOT_RESUMABLE；部分唯一索引冲突返回 SYNC_BATCH_ACTIVE。
- 不使用应用层内存锁作为唯一互斥手段。

## 重试与上限
- 供应商抓取：最多 3 次尝试，固定间隔 1 秒、2 秒，单次超时 10 秒。
- 数据库瞬时错误（serialization/deadlock 类）：整页事务最多重试 3 次，间隔固定 200 毫秒。
- 人工 resume：每次点击一轮，不自动循环。

## 可观测性
- 结构化日志字段：batchId、supplierId、pageId、attempt、status、successCount、failedCount、errorCode、durationMs。
- 计数指标：sync_pages_applied_total、sync_pages_replayed_total、sync_fetch_failures_total。

## 错误码
SUPPLIER_NOT_FOUND、SYNC_BATCH_ACTIVE、BATCH_NOT_FOUND、BATCH_NOT_RESUMABLE、SUPPLIER_UNAVAILABLE、SUPPLIER_PAYLOAD_INVALID、VALIDATION_FAILED。

## 幂等
- POST /api/sync 不以请求键幂等，由部分唯一索引与按钮禁用共同防止重复启动。
- 页级幂等由 sync_pages 主键保证。

## 配置
- ConnectionStrings:Default、Suppliers:GutendexMock:FixtureSet、Sync:Worker:Enabled（默认 true）。

## 前后端与跨模块契约

统一错误响应：{"error":{"code":"字符串","message":"中文说明","batchId":"可空","fieldErrors":[{"field":"字符串","message":"字符串"}]}}

1. GET /api/suppliers
- 200：[{"supplierId":"gutendex-mock","name":"模拟 Gutendex 供应商","enabled":true}]
- 权限：无（MS-01 内网）

2. GET /api/suppliers/{supplierId}/latest-batch
- 200：BatchStatusDto；404 SUPPLIER_NOT_FOUND；无批次时 204。

3. POST /api/sync
- 请求：{"supplierId":"gutendex-mock"}，supplierId 必填，字符串 1–64。
- 202：BatchStatusDto（status=running）。
- 404：SUPPLIER_NOT_FOUND。
- 409：SYNC_BATCH_ACTIVE，error.batchId 为当前运行批次。
- 422：字段错误。

4. POST /api/batches/{batchId}/resume
- 请求体为空。
- 202：BatchStatusDto（status=running）。
- 404：BATCH_NOT_FOUND。
- 409：BATCH_NOT_RESUMABLE（非 failed）或 SYNC_BATCH_ACTIVE（同供应商已有 running）。

5. GET /api/batches/{batchId}
- 200：BatchStatusDto；404 BATCH_NOT_FOUND。

6. GET /api/books?supplierId=gutendex-mock&page=1&pageSize=20
- 200：{"items":[BookDto],"total":整数,"page":整数,"pageSize":整数}
- 422：supplierId 缺失或 pageSize 超范围。

BatchStatusDto：
- batchId: string(uuid)，非空
- supplierId: string，非空
- status: string，取值 running/completed/partial_failed/failed
- pagesApplied: int，>=0
- successCount: int，>=0
- failedCount: int，>=0
- hasMore: bool
- nextPageToken: string 可空
- errorCode: string 可空
- updatedAt: string(ISO 8601 UTC)

BookDto：
- supplierId: string
- externalId: string
- title: string 可空
- authors: string[]
- language: string 可空
- lastBatchId: string(uuid)
- updatedAt: string(ISO 8601 UTC)

## 文档交付

- docs/api-sync.md：六个接口的请求/响应示例、错误码表、字段可空性与状态机图。
- docs/config-and-migration.md：连接串、FixtureSet、迁移顺序、suppliers 种子、启动续跑说明。

验收：
- 依据 API 文档可用 curl 完成启动、查询批次与书目，并核对错误码。
- 文档明确部分唯一索引与 sync_pages 主键的作用，并与 DEC-02 一致。

## 模块内任务

- TASK-02：同步应用、批次状态机与页幂等落库；backend；MS-01
- TASK-03：同步与查询 HTTP API 及静态页托管；backend；MS-01

# 任务输入输出与执行契约

## TASK-02 · 同步应用、批次状态机与页幂等落库

实现批次启动、续跑、逐页抓取、页事务落库、终态判定与启动续跑，满足 DEC-02 的恰好一次效果。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| bookPage | BookPageDto | TASK-01.bookPage | True | supplierId/batchId/pageId 非空；records 为非空数组或空数组；hasMore=false 时 nextPageToken 为 null |
| startRequest | SyncStartRequest | 本任务包装请求：POST /api/sync 的请求体，为 MOD-02 自身 HTTP 输入，不是上游输出 | True | supplierId 必填，长度 1–64，且 suppliers 中存在且 enabled=true |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| batchStatus | BatchStatusDto | TASK-03 查询与启动接口，以及 MS-01 集成测试 | 任一时刻同供应商至多一个 running 批次；终态批次计数不再变化；pagesApplied/successCount/failedCount 与 sync_pages 累计一致 |

### 处理步骤

1. 新增迁移：建 suppliers、sync_batches、sync_pages、books、import_errors；创建 sync_batches 部分唯一索引 UNIQUE(supplier_id) WHERE status='running'；插入 gutendex-mock 种子
2. StartBatchAsync：校验 supplier；INSERT sync_batches（status=running，next_page_token=null，has_more=true，计数为 0）；唯一索引冲突则返回 SYNC_BATCH_ACTIVE 并带既有 batchId
3. 将 batchId 写入进程内 Channel 并由 SyncWorker 消费；SyncWorker 启动时查询所有 status=running 批次并入队
4. RunBatchAsync：读取批次；cursor=next_page_token（首页为 null）；pageId=SHA-256(supplierId+'|'+(cursor??''))前 32 位小写十六进制；构造 SupplierPageRequest 调用 ISupplierAdapter
5. 抓取失败处理：SupplierUnavailableException 时固定最多 3 次尝试，间隔 1 秒、2 秒，单次超时 10 秒；3 次均失败则 UPDATE 批次 status=failed、error_code=SUPPLIER_UNAVAILABLE WHERE status='running' 并停止；SupplierPayloadException 直接置 failed、error_code=SUPPLIER_PAYLOAD_INVALID
6. ApplyPageAsync：开启 READ COMMITTED 事务；INSERT sync_pages(batch_id,page_id,...)；主键冲突则 ROLLBACK 并读取已存行，视为重放，返回已存计数且不再累加
7. 对每条记录：externalId 为空则计为失败并写 import_errors(reason_code=MISSING_EXTERNAL_ID)；否则 INSERT books ON CONFLICT (supplier_id, external_id) DO UPDATE SET title, authors, language, last_batch_id, updated_at
8. UPDATE sync_batches：pages_applied+1、success_count+=、failed_count+=、next_page_token=page.nextPageToken、has_more=page.hasMore、updated_at=now()；若 hasMore=false 则 status 设为 failed_count=0 ? completed : partial_failed；条件 WHERE status='running'，影响行数为 0 则 ROLLBACK 并按终态重放处理
9. COMMIT；若 hasMore=true 则继续下一页，否则停止并释放批次
10. ResumeBatchAsync：UPDATE sync_batches SET status='running', error_code=NULL WHERE batch_id=? AND status='failed'；影响行数 0 返回 BATCH_NOT_RESUMABLE；唯一索引冲突返回 SYNC_BATCH_ACTIVE；成功后入队

### 验收条件

1. POST 同供应商第二次启动返回 409 SYNC_BATCH_ACTIVE，数据库仅一条 running 批次
2. mixed-3 同步结束：pagesApplied=1、successCount=2、failedCount=1、status=partial_failed、hasMore=false
3. 同一游标重放后批次计数与 books 行数均不变
4. resume 对非 failed 批次返回 BATCH_NOT_RESUMABLE
5. 启动扫描可续跑残留 running 批次

### 测试场景

1. 集成（Testcontainers PostgreSQL）：mixed-3 同步后计数与 books 行数符合预期
2. 集成：同游标两次 ApplyPageAsync，第二次不改变计数
3. 集成：并发两次 StartBatchAsync，仅一个成功
4. 集成：注入提交前崩溃，重启后无半写入且最终计数一致
5. 集成：注入提交后崩溃，重启后不重复计数
6. 单元：三次抓取失败后批次为 failed 且未写入页

### 异常、重试与幂等

- 场景：页内部分记录失败（缺少 externalId）；行为：合法记录 upsert，非法记录写入 import_errors 并计入 failed_count，整页仍同事务提交；重试：不重试记录级校验失败；幂等：同一页重放因 sync_pages 主键命中而不重复写入 books 或 import_errors
- 场景：供应商抓取连续失败；行为：批次置 failed，error_code=SUPPLIER_UNAVAILABLE，不写入该页，next_page_token 保持不变；重试：每轮最多 3 次尝试，间隔固定 1 秒、2 秒；resume 由人工触发，每次点击一轮；幂等：失败轮次未写任何行，resume 后 pageId 不变
- 场景：页事务提交前进程崩溃；行为：数据库回滚，无 sync_pages、books、import_errors 写入；批次仍为 running；重试：启动扫描将 running 批次重新入队，从原游标续跑，最多重新抓取该页 1 次即进入正常路径；幂等：pageId 由游标确定，重新提交与首次提交结果一致
- 场景：页事务提交后、响应前进程崩溃；行为：已提交的 sync_pages、books 与批次游标推进均持久化；批次下一页继续；重试：启动扫描续跑下一页；若同一游标被重复投递则命中 sync_pages 主键，返回已存计数；幂等：sync_pages 主键 (batch_id,page_id) 保证同页不二次累计
- 场景：同一游标被并发重放；行为：先提交事务成功；后到事务插入 sync_pages 主键冲突，回滚并读取已存计数；重试：不做额外重试；幂等：以数据库唯一主键裁决，不依赖应用层锁
- 场景：终态后收到续跑或重放；行为：UPDATE 条件 status='running' 影响 0 行，ROLLBACK，不累加计数；重试：不重试；幂等：终态批次计数恒定
- 场景：数据库瞬时冲突（死锁或序列化失败）；行为：整页事务回滚后重试；重试：整页事务最多重试 3 次，间隔固定 200 毫秒；超出则批次置 failed、error_code=DB_TRANSIENT_FAILURE；幂等：事务整体回滚，重试不产生部分写入

设计决策：DEC-02

## TASK-03 · 同步与查询 HTTP API 及静态页托管

暴露供应商列表、启动同步、续跑、批次查询与书目查询接口，并在同源托管 /sync 静态页。

依赖：TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| batchStatus | BatchStatusDto | TASK-02.batchStatus | True | batchId、supplierId、status 非空；status 为 running/completed/partial_failed/failed 之一；计数均非负 |
| bookQuery | BookQueryRequest | 本任务包装请求：GET /api/books 查询参数，为本模块自身 HTTP 输入，不是上游输出 | True | supplierId 必填；page 默认 1 且不小于 1；pageSize 默认 20 且位于 1–100 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| apiContract | SyncApiContract | TASK-04 页面绑定、TASK-05 集成测试、TASK-06 接口文档 | 六个接口的方法、路径、字段、可空性、状态码与错误码与 MOD-02 interfaces_markdown 一致；静态页 /sync 可由同源访问 |

### 处理步骤

1. 新增 SuppliersController：GET /api/suppliers 返回已启用供应商；GET /api/suppliers/{supplierId}/latest-batch 按 created_at 倒序取一条，无则 204
2. 新增 SyncController：POST /api/sync 校验请求体，调用 StartBatchAsync，返回 202 BatchStatusDto；409 时使用统一错误结构并填写 error.batchId
3. POST /api/batches/{batchId}/resume 调用 ResumeBatchAsync，返回 202 或 BATCH_NOT_RESUMABLE/SYNC_BATCH_ACTIVE 的 409
4. GET /api/batches/{batchId} 查询 sync_batches 并映射为 BatchStatusDto；不存在返回 404 BATCH_NOT_FOUND
5. GET /api/books 按 supplierId 过滤，按 external_id 升序分页，返回 items/total/page/pageSize；无数据时 items 为空数组且 total=0
6. ErrorMapper 统一输出 error.code/message/batchId/fieldErrors；字段校验失败返回 422 VALIDATION_FAILED
7. Program 中配置 UseStaticFiles，将 wwwroot/sync 映射到 /sync；确认 TASK-04 产物可直接访问

### 验收条件

1. GET /api/suppliers 返回 gutendex-mock 且 enabled=true
2. POST /api/sync 返回 202 与 batchId；重复调用返回 409 并带同一 batchId
3. GET /api/books?supplierId=gutendex-mock 在 mixed-3 同步后返回 2 条，total=2
4. GET /sync 同源返回页面文件

### 测试场景

1. 集成：POST /api/sync 首次 202、再次 409 且 batchId 一致
2. 集成：GET /api/books pageSize=0 返回 422
3. 集成：resume 对 completed 批次返回 409 BATCH_NOT_RESUMABLE
4. 契约：以 OpenAPI 快照比对字段与可空性

### 异常、重试与幂等

- 场景：重复 POST /api/sync；行为：部分唯一索引冲突，返回 409 SYNC_BATCH_ACTIVE 与既有 batchId，不创建第二批次；重试：客户端不得自动重试 POST；由页面显示横幅并转为轮询既有批次；幂等：同供应商同一时间仅一次创建成功，结果确定
- 场景：resume 时批次已是终态或不存在；行为：返回 409 BATCH_NOT_RESUMABLE 或 404 BATCH_NOT_FOUND；重试：不重试；幂等：状态检查与 UPDATE 条件一致，重复调用结果一致
- 场景：书目查询参数非法；行为：返回 422 VALIDATION_FAILED 与 fieldErrors；重试：不重试；幂等：只读，无副作用
- 场景：数据库不可用；行为：返回 503 SERVICE_UNAVAILABLE，不泄露堆栈；重试：客户端手动重试，服务端不自动重试读请求；幂等：读请求天然幂等；写请求由 DEC-02 与部分唯一索引保证

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

## DEC-02 · Idempotent page ledger（同事务页账本）

### 解决的问题

页面重放、进程在提交前后崩溃、以及同一游标的重复投递都可能导致书目重复计数或批次计数被多次累加。

### 为什么采用

以 sync_pages 的 (batch_id, page_id) 主键作为页账本，与书目 upsert、计数累加、游标推进处于同一事务；重放命中账本即只读已存结果，满足恰好一次的业务效果。

### 替代方案及取舍

仅在内存中累加计数并在批次结束时写入，进程崩溃即丢失且无法判重；引入分布式幂等键服务，对单库单实例 MVP 过度设计。

### 代价与适用边界

每页多一次插入与主键检查，批次行存在更新竞争；适用于单库单实例，多实例需要额外租约。

### 具体落点

SyncApplicationService.ApplyPageAsync(BookPageDto)：开启事务→插入 sync_pages（冲突则回滚并读取已存行）→批量 upsert books→写 import_errors→UPDATE sync_batches 的计数与游标 WHERE status='running'→提交。

关联任务：TASK-02
