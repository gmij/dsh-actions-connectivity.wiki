<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# MOD-02 · 同步与持久化

职责：同步批次生命周期、单写者租约、页提交事务、供应商列表、书目与错误查询。

边界：不解析供应商协议；不渲染页面；运营角色鉴权暂不纳入（待确认）。

里程碑：MS-01

上游模块：MOD-01

## 模块整体设计

### 职责
- 提供 API-01 至 API-05 的服务端实现。
- 编排同步循环：启动或恢复批次，逐页调用 MOD-01，逐页提交数据库，直至 has_more=false。
- 维护批次终态与计数。

### 数据所有权
- sync_batches、sync_pages、books、batch_books、record_errors 均由本模块拥有。
- 供应商目录为只读配置，本模块读取。

### 状态规则
- running → succeeded / partial_failed / failed，终态不可回退。
- 同一供应商同一时间最多一个 running 批次（部分唯一索引）。

### 并发与重试
- 租约 30 秒，页提交续期；过期可接管。
- 页事务失败整体回滚；上游失败按 MOD-01 的重试规则，三次失败后释放租约并返回 502。

## 前端与界面设计

页面由 MOD-03 承担；本模块只提供接口。
本模块不包含前端。UI-01 对本模块接口的绑定见 delivery.bindings。

## 后端设计

同步编排、持久化与查询属于后端职责。

- 数据库 PostgreSQL；迁移 V001 创建表与索引。
- 页事务 READ COMMITTED；SELECT ... FOR UPDATE 锁批次行；INSERT ... ON CONFLICT DO NOTHING 判定页重放。
- 续期：页提交成功时 lease_until = now + 30 秒。
- 页数上限 200 页，超过则 status=failed。
- 查询：page 从 1 开始，pageSize 1 至 50；书目按 book_id 升序，错误按 raw_index 升序。
- 可观测性：结构化日志字段 batchId、supplierId、pageId、successCount、failedCount、errorCode。

## 前后端与跨模块契约

- [API-01 · GET /api/suppliers](Issue-17-Detailed-Run-38129771299-API-01)

- [API-02 · POST /api/sync](Issue-17-Detailed-Run-38129771299-API-02)

- [API-03 · GET /api/batches/{batchId}](Issue-17-Detailed-Run-38129771299-API-03)

- [API-04 · GET /api/batches/{batchId}/books](Issue-17-Detailed-Run-38129771299-API-04)

- [API-05 · GET /api/batches/{batchId}/record-errors](Issue-17-Detailed-Run-38129771299-API-05)

[完整接口目录](Issue-17-Detailed-Run-38129771299-APIs) · [页面参数映射](Issue-17-Detailed-Run-38129771299-Bindings)

### 内部程序接口

对外 HTTP 契约以 delivery.apis 为唯一事实来源（API-01 至 API-05）。
内部接口：
- IPageCommitter.CommitPage(PageCommitRequest) → PageCommitDto（TASK-02）。
- ISyncOrchestrator.RunOrResume(supplierId) → 批次摘要（TASK-03）。

## 文档交付

- docs/sync/api.md：五个接口的请求、响应、错误码与示例
- docs/sync/data-ownership.md：表结构、唯一约束、批次状态机与租约规则

验收：
- 按文档调用 API-02 后，可用 API-03、API-04、API-05 复核计数
- 文档中的状态机与 TASK-02、TASK-03 规则一致

## 模块内任务

- TASK-02：页提交事务与书目、错误查询接口；backend；MS-01
- TASK-03：同步编排、批次状态与供应商接口；backend；MS-01

# 任务输入输出与执行契约

## TASK-02 · 页提交事务与书目、错误查询接口

实现幂等页提交与 API-04、API-05 查询，保证计数不重复且与页记录一致。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| bookPage | BookPageDto | TASK-01.bookPage | True | pageId 与 requestCursor 派生一致；records 可为空数组 |
| commitRequest | PageCommitRequest | 外部：同步编排调用方在调用时构造的包装请求，含 batchId 与 leaseOwner（非上游任务输出） | True | batchId 符合 bat_ 加 32 位小写十六进制；leaseOwner 为非空 GUID 字符串 |
| dbConnection | PostgresConnectionConfig | 外部：ConnectionStrings:Default，且迁移 V001 已执行 | True | 数据库可连接，表与唯一索引存在 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| pageCommit | PageCommitDto | TASK-03 循环控制；TASK-05 集成验证 | 返回 batchId、pageId、applied、replayed、successCount、failedCount、hasMore、nextPageToken、batchStatus；重放时计数与首次一致 |
| booksApi | BooksApiContract | TASK-04 书目与错误展示 | API-04 与 API-05 的分页契约在 delivery.apis 中完整定义，字段与响应示例一致 |

### 处理步骤

1. 执行迁移 V001：创建 sync_batches、sync_pages、books、batch_books、record_errors；创建 uq_batch_running 部分唯一索引与 books(supplier_id,external_id) 唯一索引
2. PageCommitter 开启事务，SELECT sync_batches WHERE id=batchId FOR UPDATE；若 lease_owner 不等于 commitRequest.leaseOwner 或租约已过期，回滚并返回 LEASE_LOST
3. 若批次状态已为终态，提交只读事务并返回已存计数，replayed=true、applied=false
4. INSERT sync_pages(batch_id,page_id,request_cursor,next_page_token,has_more) ON CONFLICT (batch_id,page_id) DO NOTHING；若影响行数为 0，读取该页已存 success_count、failed_count，返回 replayed=true、applied=false
5. 若插入成功：逐条校验 records；externalId 为空 → MISSING_EXTERNAL_ID；title 为空 → INVALID_TITLE；合法记录 upsert books（ON CONFLICT (supplier_id,external_id) DO UPDATE title、author_name、language、updated_at）并 INSERT batch_books ON CONFLICT DO NOTHING；非法记录 INSERT record_errors
6. 计算本页 success_count、failed_count；UPDATE sync_pages 计数；UPDATE sync_batches：pages_applied+1、success_count 与 failed_count 累加、has_more、next_page_token、last_page_id=pageId、lease_until=now+30 秒、version+1
7. 若 has_more=false：failed_count=0 → succeeded；success_count>0 且 failed_count>0 → partial_failed；success_count=0 且 failed_count>0 → failed；否则保持 running
8. COMMIT；返回 PageCommitDto
9. 实现 API-04：JOIN batch_books 与 books，按 book_id 升序，按 page 与 pageSize 分页，返回 total
10. 实现 API-05：查询 record_errors，按 raw_index 升序分页，返回 total

### 验收条件

1. 同一 pageId 第二次提交不改变 sync_batches 计数
2. 合法记录与非法记录分离：合法书目入库，非法记录进入 record_errors 并计入 failed_count
3. 终态后提交返回已存结果，不再累计
4. API-04、API-05 在示例数据下分别返回 2 条书目与 1 条错误

### 测试场景

1. 集成：两次提交同一页，第二次 applied=false、replayed=true，计数不变
2. 集成：page-1 提交后 success_count=2、failed_count=1、has_more=true
3. 集成：租约不匹配返回 LEASE_LOST 且无行变化
4. 集成：模拟事务中途异常，验证 sync_pages 与计数均未变化
5. 集成：API-04 与 API-05 以 page=1、pageSize=20 返回示例结构

### 异常、重试与幂等

- 场景：页事务中途数据库错误；行为：整体回滚，不更新计数，不写 sync_pages；返回 DB_WRITE_FAILED 给 TASK-03；重试：由 TASK-03 发起整页重试，最多 2 次（共 3 次），退避固定 200ms、400ms；幂等：事务未提交，重试等价于首次提交，(batch_id,page_id) 唯一键防重复
- 场景：页提交后、响应前进程终止；行为：sync_pages 与批次游标已一起提交；恢复时 TASK-03 读取 next_page_token 继续；重试：恢复请求进入同一流程；幂等：已提交页不会再次累加计数
- 场景：并发重放同一页；行为：行锁串行化；后到事务命中 ON CONFLICT，返回已存计数并标记 replayed=true；重试：无需重试；幂等：(batch_id,page_id) 唯一键保证只累计一次
- 场景：租约已被其他请求接管；行为：返回 LEASE_LOST，不写入任何数据；重试：不自动重试；由 TASK-03 转为 409 BATCH_RUNNING；幂等：未写入即无副作用

设计决策：DEC-02、DEC-03

## TASK-03 · 同步编排、批次状态与供应商接口

实现 API-01、API-02、API-03：启动或恢复批次，循环调用适配器与页提交，返回批次摘要与供应商列表。

依赖：TASK-01、TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| bookPage | BookPageDto | TASK-01.bookPage | True | hasMore 与 nextPageToken 驱动循环；hasMore=true 时 nextPageToken 非空 |
| pageCommit | PageCommitDto | TASK-02.pageCommit | True | batchStatus 为合法枚举；replayed 与 applied 互斥 |
| supplierConfig | SupplierConfig | 外部：appsettings Suppliers 配置节 | True | 供应商列表至少一个；supplierId 唯一 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncApi | SyncApiContract | TASK-04 页面绑定；TASK-06 文档 | API-01、API-02、API-03 的请求与响应契约与 delivery.apis 一致；API-02 返回的 batchId 可用于 API-03、API-04、API-05 |

### 处理步骤

1. API-01：读取 supplierConfig，返回 items（supplierId、displayName、mode）
2. API-02：校验 body.supplierId 非空且存在于配置，否则 400 VALIDATION_FAILED 或 404 SUPPLIER_NOT_FOUND
3. API-02：在事务中查询该供应商 status=running 的批次；若存在、租约未过期且 lease_owner 不是本次请求，返回 409 BATCH_RUNNING 并附 batchId
4. API-02：若存在且租约过期，接管：lease_owner=本次请求 GUID，lease_until=now+30 秒；若不存在，INSERT 新批次 status=running、pages_applied=0，生成 batchId
5. API-02：若 INSERT 命中部分唯一索引冲突，重新执行上一步一次；仍冲突则返回 409 BATCH_RUNNING
6. API-02：循环：cursor = pages_applied=0 ? null : sync_batches.next_page_token；调用 ISupplierAdapter.FetchPage（按 TASK-01 规则）；调用 PageCommitter（按 TASK-02 规则）；若返回 LEASE_LOST，返回 409 BATCH_RUNNING；若 has_more=false 结束循环
7. API-02：若 pages_applied 超过 200，将批次标记 failed，释放租约，返回 502 SYNC_PAGE_LIMIT
8. API-02：返回 200，响应体为读取 sync_batches 当前行得到的批次摘要
9. API-02：上游三次失败后释放租约（lease_until=now），返回 502 UPSTREAM_UNAVAILABLE 与当前 batchId
10. API-03：按 batchId 读取批次摘要；不存在返回 404 BATCH_NOT_FOUND

### 验收条件

1. POST /api/sync 对 gutendex-sim 返回 200，status=partial_failed、successCount=2、failedCount=1、pagesApplied=2、hasMore=false
2. 同一供应商存在 running 批次时，另一并发 POST 返回 409 BATCH_RUNNING 且附 batchId
3. 上游失败后返回 502 UPSTREAM_UNAVAILABLE，再次 POST 同一批次恢复成功
4. API-03 返回的计数与 API-02 最终响应一致

### 测试场景

1. API 集成：正常同步返回 200 与示例计数
2. API 集成：supplierId 缺失返回 400，未知 supplierId 返回 404
3. API 集成：并发两次 POST 仅一次进入运行，另一返回 409
4. API 集成：故障注入三次 503 后返回 502，批次 running、pages_applied=0；关闭故障后 POST 恢复为 200 且 batchId 不变
5. API 集成：GET /api/batches/{batchId} 未知 ID 返回 404 BATCH_NOT_FOUND

### 异常、重试与幂等

- 场景：上游三次失败；行为：释放租约，保持批次 running 与已提交页计数，返回 502 UPSTREAM_UNAVAILABLE；重试：由用户再次点击同步触发恢复；服务端不自动循环重试；幂等：恢复使用同一 batchId 与 next_page_token，不新建批次
- 场景：页提交返回 LEASE_LOST（另一请求已接管）；行为：停止本次循环，返回 409 BATCH_RUNNING 与 batchId；重试：不重试；幂等：不写入任何数据
- 场景：两个请求同时启动同一供应商；行为：部分唯一索引与行锁保证只有一个批次运行；另一请求收到 409；重试：创建冲突时最多重新查询 1 次；幂等：重复启动不会产生第二个 running 批次
- 场景：进程在页提交后终止；行为：租约过期后，下次 POST 接管同一批次并从已推进的 next_page_token 继续；重试：由用户再次点击同步；幂等：已提交页不重复计数
- 场景：达到 200 页上限；行为：批次标记 failed，返回 502 SYNC_PAGE_LIMIT；重试：不自动重试；需运营确认后新建同步；幂等：终态不回退

设计决策：DEC-03


# 设计决策与模式选择

## DEC-02 · 幂等页提交（唯一键去重 + 短事务）

### 解决的问题

页提交后崩溃、并发重放与网络重试可能导致同一页被重复计数。

### 为什么采用

以 (batch_id, page_id) 唯一键作为幂等门，页记录插入与计数更新同一事务提交，保证计数与页记录一致。

### 替代方案及取舍

仅依赖应用内去重集合：进程重启即失效，且无法防并发。

### 代价与适用边界

每页写入多行，需控制单页大小；需要 ON CONFLICT 处理。

### 具体落点

PageCommitter.CommitPage 使用 INSERT ... ON CONFLICT (batch_id,page_id) DO NOTHING，冲突时读取已存计数。

关联任务：TASK-02

## DEC-03 · 单写者租约（Lease + 部分唯一索引）

### 解决的问题

同一供应商的两个同步请求可能同时推进同一批次，导致游标错乱与重复计数。

### 为什么采用

部分唯一索引保证同一供应商只有一个 running 批次；lease_owner 与 lease_until 支持崩溃后接管，页提交时校验租约所有权。

### 替代方案及取舍

应用内 Mutex：多实例或进程重启后失效；数据库建议锁（advisory lock）：可行，但恢复语义不如租约字段直观。

### 代价与适用边界

需维护租约续期与过期接管逻辑；过期时间需大于单页最长耗时。

### 具体落点

部分唯一索引 uq_batch_running；SELECT ... FOR UPDATE 锁批次行；租约 30 秒，页提交续期；lease_owner 不匹配返回 LEASE_LOST。

关联任务：TASK-02、TASK-03
