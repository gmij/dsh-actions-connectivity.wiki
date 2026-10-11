<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38127289558) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38127289558](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127289558)

# MOD-02 · 同步应用、批次与持久化

职责：编排一次同步请求（供应商校验、批次打开或续跑、分页调用适配器、页级幂等持久化），维护批次状态机，并提供供应商、批次、书目与记录错误查询接口。

边界：拥有 suppliers、sync_batches、batch_pages、batch_record_errors、books 数据；不实现协议解析（属 MOD-01）；不实现页面（属 MOD-03）；不提供身份认证（MVP 暂定内网）。

里程碑：MS-01

上游模块：MOD-01

## 模块整体设计

## 职责与子能力
1. 同步编排（TASK-02）：POST 同步接口、批次打开或续跑、分页循环（单请求上限 50 页）、错误到 HTTP 状态的映射、组装 ApplyPageCommand。
2. 持久化与状态机（TASK-03）：页级短事务、书目 upsert、记录级校验、批次累计与终态判定，实现 IBatchStore。
3. 查询（TASK-04）：GET 供应商列表、批次快照、本批次书目、记录错误。

## 数据模型（拟定）
- suppliers(id text PK, code text UNIQUE, name text, enabled bool)。
- sync_batches(id uuid PK, supplier_id text FK, status text CHECK IN (running, succeeded, partial_failed, failed), next_page_token text NULL, has_more bool, applied_pages int, success_count int, failed_count int, last_error_code text NULL, created_at timestamptz, finished_at timestamptz NULL)；部分唯一索引 ux_sync_batches_running ON (supplier_id) WHERE status='running'。
- batch_pages(batch_id uuid FK, page_id text, request_cursor text NOT NULL DEFAULT '', success_count int, failed_count int, applied_at timestamptz, PRIMARY KEY(batch_id, page_id))。
- batch_record_errors(batch_id uuid, page_id text, record_index int, external_id text NULL, code text, PRIMARY KEY(batch_id, page_id, record_index))。
- books(supplier_id text, external_id text, PRIMARY KEY(supplier_id, external_id), title text NULL, authors text NULL, languages text NULL, download_count int NULL, last_batch_id uuid, updated_at timestamptz)。

## 种子
suppliers 插入 (gutendex-sim, code=gutendex-sim, name=Gutendex 模拟供应商, enabled=true)。

## 同步请求的业务规则
- 供应商不存在 → 404；enabled=false → 409 SUPPLIER_DISABLED。
- 存在 running 批次则续跑，否则新建。终态批次不被续跑，新请求创建新批次。
- 单请求最多处理 50 页；达到上限且未到末页返回 202（status=running，hasMore=true）。
- 末页提交后按 DEC-03 规则设定终态，返回 200。

## 前端
不适用：界面由 MOD-03 承担，本模块只提供接口契约。

## 后端
适用：ASP.NET Core 最小 API 或 Controller 均可，拟定 Controllers/SuppliersController.cs、SyncBatchesController.cs；应用服务 SyncOrchestrator、PageApplier（事务）、BatchQueries（只读）。

## 前端与界面设计

本模块提供接口，界面由 MOD-03 的 UI-01 承担。
不适用。接口字段与错误码须与 UI-01 绑定一致。

## 后端设计

本模块是同步应用、持久化与查询 API 的所在模块。

## 事务
- 页事务：BEGIN → SELECT sync_batches FOR UPDATE（按 batchId）→ 幂等检查 → 校验记录 → upsert books → 插入 batch_pages 与 batch_record_errors → 更新批次累计与游标 → COMMIT。
- 打开或续跑：SELECT running 批次；若无则 INSERT；23505 时重新 SELECT。

## 并发
- 部分唯一索引保证单供应商单 running 批次。
- 行锁串行同一批次页应用；陈旧游标不写入。

## 重试
- 数据库事务冲突：整笔页事务最多 3 次尝试，固定 100 毫秒间隔。
- 上游瞬时错误：由 MOD-01 完成 3 次尝试后，本模块返回 502，批次保持 running。

## 幂等
- (batch_id, page_id) 主键；重放返回已存计数，replayed=true。

## 可观测性
结构化日志：batchId、supplierId、pageId、cursorWasNull、successCount、failedCount、replayed、errorCode、耗时。

## 前后端与跨模块契约

HTTP 接口（同源 /api，JSON，UTF-8）：
1. GET /api/suppliers → 200 SupplierDto[]{id, code, name, enabled}。
2. POST /api/suppliers/{supplierId}/sync-batches（无请求体）→ 200 BatchDto（终态）｜202 BatchDto（未终态，可继续）｜404 ErrorDto SUPPLIER_NOT_FOUND｜409 ErrorDto SUPPLIER_DISABLED｜502 ErrorDto UPSTREAM_UNAVAILABLE（retryable=true，含 batchId）｜500 ErrorDto DB_UNAVAILABLE（retryable=true）。
3. GET /api/sync-batches/{batchId} → 200 BatchDto｜404 BATCH_NOT_FOUND。
4. GET /api/sync-batches/{batchId}/books?page=1&pageSize=20 → 200 BookPageResult{items: BookDto[], page, pageSize, total}；pageSize 默认 20、上限 100；page 小于 1 返回 400 INVALID_QUERY。
5. GET /api/sync-batches/{batchId}/record-errors?page=1&pageSize=20 → 200 RecordErrorPageResult{items: RecordErrorDto[], page, pageSize, total}。

BatchDto{batchId: uuid string, supplierId: string, status: running|succeeded|partial_failed|failed, hasMore: bool, nextPageToken: string|null, appliedPages: int, successCount: int, failedCount: int, lastErrorCode: string|null, createdAt: string(ISO8601), finishedAt: string|null}。
BookDto{supplierId, externalId, title, authors, languages, downloadCount}。
RecordErrorDto{pageId, recordIndex: int, externalId: string|null, code: MISSING_EXTERNAL_ID|DUPLICATE_IN_PAGE}。
ErrorDto{code: string, message: string, retryable: bool, batchId: string|null}。

示例 200 响应（验收数据）：
{"batchId":"3f2a6c1e-8b7d-4f0a-9c21-5e6d7a8b9c01","supplierId":"gutendex-sim","status":"partial_failed","hasMore":false,"nextPageToken":null,"appliedPages":1,"successCount":2,"failedCount":1,"lastErrorCode":null,"createdAt":"2026-10-11T09:00:00Z","finishedAt":"2026-10-11T09:00:01Z"}

示例 502 响应：
{"code":"UPSTREAM_UNAVAILABLE","message":"供应商暂时不可用，请稍后重试同步","retryable":true,"batchId":"3f2a6c1e-8b7d-4f0a-9c21-5e6d7a8b9c01"}

## 权限（暂定）
MVP 无登录，接口仅面向内网同源访问；待确认是否需要运营角色限制 POST 同步接口。

## 文档交付

- docs/sync-api.md：接口列表、请求响应示例、错误码表、状态码语义
- docs/data-model.md：表结构、唯一约束、部分唯一索引与种子数据说明

验收：
- 按 sync-api.md 中的 curl 示例可在测试环境得到与示例字段一致的响应
- data-model.md 中的唯一约束与迁移脚本一致，文档指出 running 唯一索引的作用

## 模块内任务

- TASK-02：同步编排与 POST 同步接口；backend；MS-01
- TASK-03：页级幂等持久化与批次状态机；backend；MS-01
- TASK-04：供应商、批次、书目与错误查询接口；backend；MS-01

# 任务输入输出与执行契约

## TASK-02 · 同步编排与 POST 同步接口

实现 POST /api/suppliers/{supplierId}/sync-batches 的编排：校验供应商、打开或续跑批次、分页调用适配器、调用持久化、按状态机返回 200/202/502。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| bookPage | BookPageDto | TASK-01.bookPage | True | pageId、hasMore、nextPageToken、records 均存在；records 可包含 externalId 为 null 的记录 |
| httpRequest | SyncStartRequest | HTTP 请求 POST /api/suppliers/{supplierId}/sync-batches 的路径参数 supplierId，无请求体 | True | supplierId 为非空字符串；不存在返回 404；enabled=false 返回 409 |
| batchStore | IBatchStore | 本设计拟定的跨任务接口基线（由 TASK-03 实现，非 TASK-03 运行时输出）：OpenOrResume(supplierId)、ApplyPage(ApplyPageCommand)、FailBatch(batchId, code) | True | OpenOrResume 返回 running 批次；ApplyPage 返回 BatchDto；FailBatch 仅作用于 running 批次 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncApi | SyncApiContract | TASK-05 同步页面的 POST 绑定，TASK-07 文档与 TASK-06 集成场景 | POST 同步接口的状态码、BatchDto 与 ErrorDto 字段、示例响应与错误码固定；200 仅用于终态，202 仅用于未终态且可继续 |
| applyPageCommand | ApplyPageCommand | TASK-03 持久化实现的输入 | 包含 batchId、supplierId、pageId、requestCursor（null 或字符串）、hasMore、nextPageToken、records 原样；由 BookPageDto 直接派生，不添加猜测字段 |

### 处理步骤

1. 读取路径 supplierId：不存在返回 404 SUPPLIER_NOT_FOUND；enabled=false 返回 409 SUPPLIER_DISABLED
2. 调用 IBatchStore.OpenOrResume(supplierId) 得到 running 批次（存在则续跑，否则新建）
3. 循环最多 50 页：requestCursor 取批次当前 nextPageToken（首页为 null）；调用 ISupplierAdapter 得到 BookPageDto
4. 由 BookPageDto 与 batchId 组装 ApplyPageCommand，调用 IBatchStore.ApplyPage；若返回快照的 nextPageToken 与本次 requestCursor 不一致（陈旧）则停止循环，返回当前快照
5. 若 ApplyPage 返回快照的 status 为终态则结束循环并返回 200 BatchDto
6. 若循环达到 50 页且未终态，返回 202 BatchDto（status=running，hasMore=true）
7. 捕获 SupplierProtocolError：调用 FailBatch(batchId, SUPPLIER_PROTOCOL)，返回 200 BatchDto（status=failed）
8. 捕获 UpstreamTransientError：不修改批次，返回 502 ErrorDto（code=UPSTREAM_UNAVAILABLE，retryable=true，batchId 填写）

### 验收条件

1. 正常两页（第一页 hasMore=true，第二页 hasMore=false）时第一次请求返回 202，第二次返回 200 且 status 为终态
2. 供应商不存在返回 404 ErrorDto；enabled=false 返回 409 SUPPLIER_DISABLED
3. 上游 3 次尝试失败时返回 502，retryable=true，batchId 非空，批次仍为 running
4. 协议错误时批次变为 failed，返回 200 且 lastErrorCode=SUPPLIER_PROTOCOL

### 测试场景

1. 单元（使用 IBatchStore 假实现）：OpenOrResume 在已有 running 批次时返回同一 batchId
2. 单元：陈旧游标导致 ApplyPage 快照的 nextPageToken 不匹配时循环停止
3. 单元：FailBatch 只作用于 running 批次，对终态批次无效
4. 集成（配合 TASK-03）：FailAttempts=3 时 POST 返回 502，第二次 POST 返回 200 且 batchId 相同

### 异常、重试与幂等

- 场景：两个并发 POST 同时打开同一供应商的批次；行为：唯一索引冲突的一方重新读取 running 批次并续跑；两方都可能抓取同一游标，但 ApplyPage 以行锁与页主键保证只累计一次；重试：OpenOrResume 冲突后最多重新读取 1 次，仍无 running 批次则返回 500 DB_UNAVAILABLE（retryable=true）；幂等：同一 (batchId, pageId) 重复应用返回已存计数，不重复累计
- 场景：抓取后、持久化前进程崩溃；行为：数据库无该页记录，游标未前移；下次请求从同一游标重新抓取，得到相同 pageId 并正常应用；重试：由下一次用户点击或界面重试触发，无自动后台重试；幂等：pageId 由游标派生，同游标重复抓取不会产生重复书目
- 场景：页提交后、响应返回前崩溃；行为：数据库中游标已前移且计数已提交；下次请求从新游标续跑，不重新抓取已应用页；重试：由用户再次点击同步触发；幂等：终态与游标由持久化层保证，已提交页不会被二次累计
- 场景：上游瞬时错误耗尽重试；行为：返回 502 ErrorDto，批次保持 running，界面可重试；已提交的页保留；重试：由 TASK-01 固定 3 次尝试；本任务不再追加重试，界面重试由用户点击触发；幂等：重试同一批次与游标得到一致结果
- 场景：达到单请求 50 页上限；行为：返回 202，界面提供继续同步按钮；不丢失进度；重试：用户主动再次请求，不自动循环；幂等：批次游标持久化，续跑结果一致

设计决策：DEC-03

## TASK-03 · 页级幂等持久化与批次状态机

实现 IBatchStore：在一个短事务内完成记录校验、书目 upsert、页记录写入、批次累计与状态迁移，并保证重放与崩溃后不重复计数。

依赖：TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| applyPageCommand | ApplyPageCommand | TASK-02.applyPageCommand | True | batchId 为 uuid；pageId 非空；requestCursor 可为 null；records 按 index 有序；hasMore 为布尔值 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| batchSnapshot | BatchDto | TASK-04 查询接口的批次快照，TASK-06 集成断言 | 返回与库内一致的 status、hasMore、nextPageToken、appliedPages、successCount、failedCount；重放时 replayed 语义对调用方可见但不改变计数 |

### 处理步骤

1. 执行迁移 V1：建表 suppliers、sync_batches、batch_pages、batch_record_errors、books；创建 CHECK 约束、部分唯一索引 ux_sync_batches_running 与种子 gutendex-sim
2. OpenOrResume：SELECT status=running 的批次；不存在则 INSERT（status=running，新 UUID）；23505 时重新 SELECT
3. ApplyPage 开始事务：SELECT sync_batches WHERE id=batchId FOR UPDATE；批次不存在或 supplier 不一致则回滚并返回错误
4. 若 batch_pages 已存在 (batchId, pageId)，提交空事务并返回当前快照（replayed=true）
5. 若批次已为终态，提交空事务并返回快照；若 next_page_token 与 requestCursor 规范化后不一致（null 与空串视为相同）则提交空事务并返回快照（陈旧）
6. 逐条校验记录：externalId 为 null 或空白记为 failed，错误码 MISSING_EXTERNAL_ID；同页内同一 externalId 第二次出现记为 failed，错误码 DUPLICATE_IN_PAGE
7. 合法记录执行 INSERT ... ON CONFLICT (supplier_id, external_id) DO UPDATE 更新 title、authors、languages、download_count、last_batch_id、updated_at
8. 插入 batch_record_errors 行（失败记录）与 batch_pages 行（success_count、failed_count、request_cursor 规范化为空串或原值）
9. 更新 sync_batches：applied_pages+1，success_count 与 failed_count 累加，next_page_token=nextPageToken，has_more=hasMore；若 hasMore=false 则按 DEC-03 规则判定终态并写 finished_at
10. COMMIT 并返回 BatchDto

### 验收条件

1. 混合页（2 合法、1 缺 externalId）提交后 books 新增 2 行，batch_record_errors 1 行，success=2，failed=1
2. 同一 (batchId, pageId) 重放后计数不变，batch_pages 仅 1 行
3. 终态批次收到新页时无任何写入
4. 两个并发 OpenOrResume 只产生一个 running 批次

### 测试场景

1. 集成（PostgreSQL 测试库）：混合页事务后计数与书目行数符合预期
2. 集成：同页重放两次，第二次 replayed=true，计数与书目不变
3. 集成：模拟 40001 冲突两次后成功，最终只累计一次
4. 集成：并发 10 个 OpenOrResume 仅一个 running 批次，其余读取同一 batchId

### 异常、重试与幂等

- 场景：事务冲突（SQLSTATE 40001 或 40P01）；行为：回滚整笔页事务，重新执行完整事务；仍失败则返回 DB_UNAVAILABLE，批次未前移；重试：最多 3 次尝试，固定间隔 100 毫秒；幂等：页主键保证重试不重复累计
- 场景：事务中途数据库断开或进程崩溃；行为：PostgreSQL 回滚未提交事务；书目、页记录、批次计数全部不生效，下次请求重新抓取同一游标；重试：由下一次用户请求触发；幂等：同一 pageId 不会出现部分写入
- 场景：同一页被并发重放；行为：行锁串行化；后到事务发现 batch_pages 已存在，返回快照，计数不变；重试：无需重试；幂等：(batch_id, page_id) 主键唯一约束与 FOR UPDATE 共同保证
- 场景：终态批次收到页提交；行为：不修改任何计数与书目，返回终态快照；重试：无需重试；幂等：终态不可再累计，状态机只允许 running 向终态迁移
- 场景：书目 upsert 与页计数不一致风险；行为：二者在同一事务提交，任一失败整笔回滚，不存在只写书目不写页记录的状态；重试：按事务冲突规则处理；幂等：同上

设计决策：DEC-02、DEC-03

## TASK-04 · 供应商、批次、书目与错误查询接口

实现 GET 供应商列表、批次快照、本批次书目与记录错误查询，供页面绑定与集成断言使用。

依赖：TASK-03

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| batchSnapshot | BatchDto | TASK-03.batchSnapshot | True | batchId 与 status 非空；计数为非负整数 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| queryApi | QueryApiContract | TASK-05 页面绑定，TASK-07 文档 | GET 接口的路径、分页参数、响应结构、错误码与示例固定；分页上限 100，默认 20 |

### 处理步骤

1. GET /api/suppliers：查询 suppliers 全表（MVP 仅一条）按 code 排序，映射 SupplierDto
2. GET /api/sync-batches/{batchId}：调用 TASK-03 的批次快照查询，不存在返回 404 BATCH_NOT_FOUND
3. GET /api/sync-batches/{batchId}/books：校验 page、pageSize（默认 20，上限 100，小于 1 返回 400 INVALID_QUERY）；查询 books WHERE last_batch_id=batchId ORDER BY external_id，OFFSET/LIMIT 分页并返回 total
4. GET /api/sync-batches/{batchId}/record-errors：同样分页，查询 batch_record_errors 并按 page_id、record_index 排序

### 验收条件

1. 混合页同步后，books 查询返回 2 条，total=2，按 externalId 排序
2. record-errors 返回 1 条，recordIndex=2，code=MISSING_EXTERNAL_ID
3. 非法 pageSize=0 返回 400 INVALID_QUERY
4. 不存在的 batchId 返回 404 BATCH_NOT_FOUND

### 测试场景

1. 集成：混合页同步后调用 books 与 record-errors，断言 total 与字段
2. 单元：pageSize 超过 100 时被截断为 100 或返回 400（以本设计规定的 400 为准并断言）
3. 单元：批次不存在返回 404 ErrorDto

### 异常、重试与幂等

- 场景：数据库暂时不可用；行为：返回 500 ErrorDto DB_UNAVAILABLE，retryable=true，不返回部分数据；重试：服务端不自动重试；界面 GET 最多重试 2 次，固定 500 毫秒；幂等：纯查询无副作用，重复请求结果一致
- 场景：批次不存在或书目分页越界；行为：批次不存在返回 404；分页越界返回空 items 与真实 total；重试：无需重试；幂等：只读

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

## DEC-02 · Idempotent Receiver（页级幂等键 + 同事务计数）

### 解决的问题

网络重放、崩溃续跑可能导致同一页被重复应用，造成书目或批次计数重复累计。

### 为什么采用

以 (batchId, pageId) 作为页唯一键，在与书目 upsert 同一事务中写入页记录并累计批次计数，重放时直接返回已存计数，既幂等又保证原子性。

### 替代方案及取舍

仅依赖书目 upsert 的幂等而不记录页。书目可幂等，但批次累计计数无法区分重放，会重复累计失败与成功数。

### 代价与适用边界

每页多一张表与一次插入；页事务需要行锁。适用于需要精确计数与断点续跑的同步场景。

### 具体落点

batch_pages 主键 (batch_id, page_id)；PageApplier.ApplyPage 在 FOR UPDATE 锁定批次行后检查页记录，存在则返回快照。

关联任务：TASK-03

## DEC-03 · State Machine（批次状态机）

### 解决的问题

批次需要在 running、succeeded、partial_failed、failed 之间明确迁移，并防止终态被重新打开或重复累计。

### 为什么采用

将状态迁移集中在持久化层与编排层的明确规则中，终态不可回退，末页才判定终态，便于测试与界面展示。

### 替代方案及取舍

用布尔字段 isFinished 与失败计数拼接判断。实现简单，但状态含义分散，难以表达 failed 与 partial_failed 的区别。

### 代价与适用边界

需要编写迁移规则与测试矩阵；收益是界面和集成验收的状态一致。

### 具体落点

sync_batches.status 检查约束；OpenOrResume 只续跑 running；ApplyPage 在 has_more=false 时按累计计数设定终态；FailBatch 仅作用于 running。

关联任务：TASK-02、TASK-03
