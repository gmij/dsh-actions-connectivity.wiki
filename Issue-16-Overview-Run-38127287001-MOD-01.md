<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38127287001) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38127287001](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127287001)

# MOD-01 · 同步服务

职责：供应商适配、同步应用与持久化、批次与书目查询 API。

边界：负责后端数据与 HTTP 契约；不负责页面渲染与运营文档正文，界面由 MOD-02 承担，使用文档由 MOD-02 汇编。

里程碑：MS-01

上游模块：无

## 模块整体设计

模块拆分为 Adapter（外部协议映射）、SyncApplicationService（页提交、批次状态机、重试与恢复）、Persistence（PostgreSQL 仓储与迁移）和 Api（HTTP 控制器）。数据所有权归本模块。同步在后台 worker 中按页推进，HTTP 层只做启动与查询。

## 前端与界面设计

页面由 MOD-02 承担。
本模块无前端职责；前端通过 MOD-01 的 HTTP 契约访问。

## 后端设计

同步、持久化与 API 均由本模块承担。

事务：每页在一个短事务内提交书目 upsert、sync_page_results 插入与批次累计；隔离级别 READ COMMITTED。唯一约束：books(supplier_id, external_id)、sync_page_results(batch_id, page_id)、部分唯一索引 sync_batches(supplier_id) WHERE status='running'。并发：启动同步时依靠部分唯一索引插入冲突保证单运行批次。重试：远端超时或 5xx 同页固定最多 3 次，间隔 1 秒与 2 秒。幂等：POST /api/sync 在已有运行批次时返回原 batchId；页重放由账本去重。可观测性：每页记录 batchId、pageId、耗时与计数结构化日志。权限：MVP 无登录，待确认。

## 前后端与跨模块契约

GET /api/suppliers → 200 [{supplierId,name,status}]。POST /api/sync 请求 {supplierId:string} → 202 {batchId,status:"running"}；若已有运行批次返回 200 同一 batchId。GET /api/batches/{batchId} → 200 {batchId,supplierId,status,successCount,failedCount,hasMore,pagesApplied}。GET /api/batches/{batchId}/books?page=1&pageSize=20 → 200 {items:[{externalId,title,authors}],total}。错误统一 {code,message,fields[]}，常见 400/404/409/500。

## 文档交付

- docs/sync-backend.md：接口清单、字段说明与错误码
- docs/config.md：连接串、模拟供应商配置与迁移命令

验收：
- 按 docs/sync-backend.md 能调用全部接口并核对示例响应
- 按 docs/config.md 能完成迁移与种子初始化

## 模块内任务

- TASK-01：模拟供应商适配与记录级校验；backend；MS-01
- TASK-02：同步应用与幂等页账本持久化；backend；MS-01
- TASK-03：同步与查询 HTTP 接口；backend；MS-01

# 任务输入输出与执行契约

## TASK-01 · 模拟供应商适配与记录级校验

实现 Gutendex 模拟供应商 Adapter，返回保留记录级校验结果的页数据，不因单条非法拒绝整页。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| fetchRequest | PageFetchRequest | 外部输入：同步 worker 按 supplierId 与当前游标构造的请求包装对象（非上游任务输出） | True | supplierId 非空；cursor 为空串或由上一已提交页的 nextPageToken 得到 |
| supplierHttpPage | GutendexPage | 外部输入：模拟 Gutendex 供应商 JSON 样本（非任务输出） | True | results 数组存在；next 为空或可解析出游标 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| normalizedPage | BookPageDto | TASK-02 同步应用 | 包含 supplierId、pageId（SHA-256 派生）、hasMore、nextPageToken，records 中每条带 status=valid 或 invalid 与错误码；不含 batchId |

### 处理步骤

1. 根据 fetchRequest 的 supplierId 与 cursor 计算 pageId = SHA-256(supplierId + "|" + cursor)，首页 cursor 为空串
2. 解析 supplierHttpPage.results 每条：externalId 缺失或为空则 status=invalid，错误码 MISSING_EXTERNAL_ID；title 缺失记录为 invalid 并附 MISSING_TITLE
3. 合法记录映射为 records 中的 valid 项，字段 externalId、title、authors 原样保留
4. hasMore 由 supplierHttpPage.next 是否非空决定；nextPageToken 取 next 中的 page 游标

### 验收条件

1. 示例页 3 条返回中 2 条 valid、1 条 invalid（MISSING_EXTERNAL_ID）
2. pageId 对相同输入稳定，hasMore 与 nextPageToken 正确

### 测试场景

1. 单元：缺少 externalId 的记录 status=invalid 且整页仍返回 3 条
2. 单元：相同 supplierId 与游标两次调用 pageId 相同

### 异常、重试与幂等

- 场景：供应商超时或 5xx；行为：返回可区分的远端错误，由 TASK-02 的 worker 决定重试；重试：本任务不自行重试，交由 TASK-02 固定规则：同页最多 3 次，间隔 1 秒、2 秒；幂等：相同 supplierId 与游标得到相同 pageId 与相同记录映射
- 场景：记录缺少 externalId；行为：该记录标记 invalid，整页继续返回；重试：不重试校验失败；幂等：相同输入得到相同 invalid 标记

设计决策：DEC-01

## TASK-02 · 同步应用与幂等页账本持久化

实现批次状态机、单运行批次约束、页原子提交、账本去重与崩溃恢复。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| normalizedPage | BookPageDto | TASK-01.normalizedPage | True | pageId 非空；records 中 valid 项具备 externalId 与 title |
| batchContext | BatchRequestContext | 外部输入：worker 持有的 batchId 与 supplierId，由 StartOrGetRunningBatch 返回（非上游任务输出） | True | batchId 对应 status=running 的批次，supplierId 与批次一致 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncStore | BatchStoreContract | TASK-03 HTTP 查询与启动接口 | 提供 StartOrGetRunningBatch、ApplyPage、GetBatch、ListBooks 的一致持久化语义 |

### 处理步骤

1. StartOrGetRunningBatch：事务内查询 supplierId 对应 status=running 的批次，存在则返回；否则插入新批次。部分唯一索引冲突时回读运行批次并返回
2. ApplyPage 在单事务内：INSERT sync_page_results (batch_id,page_id,...) ON CONFLICT DO NOTHING；若插入 0 行则读取已存计数并返回，不累计
3. 未冲突时：对 valid 记录执行 books upsert，唯一键 (supplier_id, external_id)；对 invalid 记录只计入 failedCount，不写 books
4. 同事务内累加 batch.success_count、failed_count，更新 cursor_token 为 nextPageToken；若 hasMore=false，将 status 置为 succeeded（failedCount=0）或 partial_failed，并写 finished_at
5. 远端重试由 worker 执行：同页最多 3 次，间隔 1 秒、2 秒；耗尽后置 batch.status=failed 并释放 running 约束

### 验收条件

1. 示例页提交后 success_count=2、failed_count=1，末页后 status=partial_failed
2. 同一 pageId 重复 ApplyPage 后计数不变
3. 提交前后崩溃恢复后书目与计数与单次应用一致

### 测试场景

1. 集成：示例页应用一次得到 2 条书目与 failed=1
2. 集成：同 pageId 重放两次计数不变
3. 集成：模拟提交后中断，重启后 GET 批次返回已存计数

### 异常、重试与幂等

- 场景：页提交前进程崩溃；行为：事务未提交，无计数与书目变化；重试：恢复扫描在 lease_until 过期后续跑，使用相同 pageId 重取一次；幂等：账本唯一键保证只应用一次
- 场景：页提交后、响应前崩溃；行为：数据已提交；重试：客户端 GET 批次读取已存计数；恢复扫描不会重复应用该页；幂等：同 (batchId,pageId) 重放直接返回已存计数
- 场景：两个请求并发启动同一供应商同步；行为：部分唯一索引只允许一个 running 批次；重试：失败方回读运行批次并返回其 batchId，不重复写入；幂等：同一供应商同时启动返回同一 batchId
- 场景：终态批次收到重放页；行为：账本命中，计数不变，批次不再变更；重试：不重试；幂等：终态后 ApplyPage 直接返回已存结果

设计决策：DEC-02

## TASK-03 · 同步与查询 HTTP 接口

实现供应商列表、启动同步、批次查询与书目查询四个 API，并统一错误结构。

依赖：TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncStore | BatchStoreContract | TASK-02.syncStore | True | 提供启动、页应用、批次查询与书目查询方法 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| apiContract | SyncApiContract | TASK-04、TASK-05、TASK-06 | 接口路径、请求响应字段、状态码与错误结构与 interfaces_markdown 一致 |

### 处理步骤

1. GET /api/suppliers 从 suppliers 表读取启用供应商
2. POST /api/sync 校验 supplierId 存在，调用 StartOrGetRunningBatch，新建时返回 202，已有运行批次返回 200
3. 后台 worker 按 cursor 逐页调用 TASK-01 的 Adapter 与 TASK-02 的 ApplyPage，直到终态
4. GET /api/batches/{batchId} 返回批次字段；不存在返回 404
5. GET /api/batches/{batchId}/books 校验 pageSize 1–100，默认 20，返回 items 与 total

### 验收条件

1. 四个接口响应字段与 interfaces_markdown 一致
2. 示例同步后 GET 批次与书目接口返回 partial_failed、2 条书目

### 测试场景

1. 接口：POST 新建返回 202，重复 POST 返回 200 同一 batchId
2. 接口：pageSize=101 返回 400

### 异常、重试与幂等

- 场景：supplierId 不存在或未启用；行为：返回 400，fields 指明 supplierId；重试：不重试；幂等：无副作用
- 场景：数据库不可用；行为：返回 500，结构化错误码 DB_UNAVAILABLE；重试：客户端可手动重试；服务端不对 HTTP 请求自动重试；幂等：启动同步在已有运行批次时幂等返回同一 batchId

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

供应商字段与分页协议不一致，需要隔离外部协议并保留记录级校验信息。

### 为什么采用

Adapter 将 Gutendex 样式的外部页映射为统一 BookPageDto，使同步应用不依赖外部协议。

### 替代方案及取舍

直接在同步服务内解析外部 JSON 较简单，但字段转换分散，第二供应商时难以扩展。

### 代价与适用边界

增加一层映射与维护成本；MS-01 只有一个供应商，但接口形态为后续扩展保留。

### 具体落点

ISupplierAdapter.FetchPage(supplierId, cursor) 返回 BookPageDto；SupplierAdapter 为模拟 Gutendex 实现，在 TASK-01 中实现。

关联任务：TASK-01

## DEC-02 · 幂等页账本（Idempotent Page Ledger）

### 解决的问题

页提交后、响应前崩溃或并发重放时，需要防止书目与计数重复累计。

### 为什么采用

以 (batchId, pageId) 唯一键记录已应用页，并与书目 upsert、批次计数同事务提交，重放时直接读取已存计数。

### 替代方案及取舍

仅依赖书目唯一键去重无法修正批次计数；使用消息队列或分布式协调的方案复杂度更高，超出 MVP。

### 代价与适用边界

每页多一条账本记录；单供应商串行时竞争低，维护成本可接受。

### 具体落点

SyncApplicationService.ApplyPage(batchContext, BookPageDto) 在单事务内执行 INSERT sync_page_results ON CONFLICT DO NOTHING，并据此决定是否累计；部分唯一索引限制单供应商单运行批次。

关联任务：TASK-02
