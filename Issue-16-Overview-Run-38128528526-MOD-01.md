<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# MOD-01 · 供应商适配与同步服务

职责：模拟供应商适配、同步应用、批次状态机、页账本、书目持久化及同步相关 HTTP API。

边界：负责所有业务数据写入与 API 契约实现；不负责页面布局与交互样式（由 MOD-02 承担）；不负责验收脚本与文档（由 MOD-03 承担）。

里程碑：MS-01

上游模块：无

## 模块整体设计

## 模块整体

本模块是 MVP 的业务核心，包含以下子职责：

1. 供应商目录：读取 suppliers 表，提供启用供应商列表。
2. 模拟适配：ISupplierAdapter 从仓库内 fixture 读取固定页，输出统一的 BookPageDto。Adapter 保留缺失 externalId 的记录，不做整页拒绝。
3. 同步应用：创建或续跑批次，循环请求页、调用持久化，直至 hasMore 为 false 或上游失败。
4. 页持久化：在一个短事务内完成书目 upsert、记录错误写入、页账本插入、批次计数累加与游标推进。
5. 查询：批次摘要与按批次分页的书目列表。

## 数据表（拟定）

- suppliers(id varchar(64) pk, name varchar(120) not null, mode varchar(16) not null check mode in simulated, enabled boolean not null)
- sync_batches(id uuid pk, supplier_id fk, status varchar(16) check in running/paused/succeeded/partial_failed/failed, pages_applied int not null default 0, success_count int not null default 0, failed_count int not null default 0, next_page_token varchar(512) null, lease_until timestamptz null, created_at, updated_at)。部分唯一索引：(supplier_id) where status = running。
- sync_page_applies(batch_id uuid, page_id varchar(40), primary key(batch_id, page_id), success_count int, failed_count int, has_more boolean, next_page_token varchar(512) null, applied_at timestamptz)
- books(id bigserial pk, supplier_id, external_id varchar(64) not null, title varchar(200) not null, authors jsonb not null, language varchar(8) not null, page_id, updated_at, unique(supplier_id, external_id))
- book_batch_links(batch_id uuid, supplier_id, external_id, primary key(batch_id, external_id))
- sync_record_errors(id bigserial pk, batch_id uuid, page_id, record_index int, external_id varchar(64) null, reason varchar(40), unique(batch_id, page_id, record_index))

## 同步与并发规则（拟定，已选定一种）

- 认领：续跑时执行 UPDATE sync_batches SET status='running', lease_until=now()+300s WHERE id=$1 AND status='paused' RETURNING *；0 行则返回 409 BATCH_RUNNING。新建时 INSERT 后同样需依赖部分唯一索引，冲突返回 409。
- 同一供应商存在 paused 批次时，无 resumeBatchId 的新建请求返回 409 BATCH_PAUSED。
- 上游重试：每页最多 3 次尝试，固定间隔 500 毫秒；超时、网络错误、5xx 重试；4xx 不重试。耗尽后批次置为 paused，保留 next_page_token，不自动再跑。
- 租约过期：任何访问批次前，若 running 且 lease_until 小于当前时间，则更新为 paused。
- 页应用事务（READ COMMITTED）：SELECT sync_batches FOR UPDATE；若已终态则回滚并返回摘要；尝试 INSERT sync_page_applies ON CONFLICT DO NOTHING；冲突则读取已存计数并返回，不改动批次；插入成功则 upsert books、写入错误、插入 book_batch_links、累加计数、推进 next_page_token，末页时按状态规则终结，最后 COMMIT。
- pageId 由 supplierId 与请求游标确定派生，同页重放得到相同账本键。

## 失败与恢复

- 页提交前崩溃：无账本行，批次租约过期后转为 paused，续跑从 next_page_token 重新请求同页，仍由账本保证唯一性。
- 页提交后、响应前崩溃：账本与计数已提交，next_page_token 已推进，续跑从下一页开始，不重复计数。
- 陈旧游标重放：账本冲突，返回已存计数。
- 终态重放：直接返回摘要，不请求上游。

## 前端与界面设计

页面由 MOD-02 承担；本模块只提供 JSON API。
本模块无页面职责。UI-01 对本模块的依赖已在 delivery.apis 与 delivery.bindings 中明确；前端不得直接访问数据库。

## 后端设计

本模块承担全部同步业务逻辑、持久化与 API 实现。

ASP.NET Core 8 控制器：SuppliersController（API-01）、SyncController（API-02）、BatchesController（API-03）、BooksController（API-04）。统一错误结构 ErrorBody。

事务：页应用单事务，隔离级别 READ COMMITTED，批次行 FOR UPDATE 串行化同一批次。

并发：同一批次串行；同一供应商同时最多一个 running 批次，由部分唯一索引兜底。

重试：上游每页最多 3 次尝试，固定间隔 500 毫秒，单次超时 5 秒；数据库事务不做自动重试，失败直接返回 500 INTERNAL_ERROR 并保留 paused 状态（若已有页提交则以账本为准）。

幂等：页账本主键 (batch_id, page_id)；书目 upsert 键 (supplier_id, external_id)；终态批次只读。

可观测性：每次页应用记录 batchId、pageId、attempt、成功/失败计数、耗时；错误码与 HTTP 状态一一对应，不输出 token 或上游原文。

权限（暂定）：第一版同源内网无登录；POST /api/sync 的运营身份校验列为待确认项，接入前不得对外暴露。

## 前后端与跨模块契约

- [API-01 · GET /api/suppliers](Issue-16-Overview-Run-38128528526-API-01)

- [API-02 · POST /api/sync](Issue-16-Overview-Run-38128528526-API-02)

- [API-03 · GET /api/batches/{batchId}](Issue-16-Overview-Run-38128528526-API-03)

- [API-04 · GET /api/books](Issue-16-Overview-Run-38128528526-API-04)

[完整接口目录](Issue-16-Overview-Run-38128528526-APIs) · [页面参数映射](Issue-16-Overview-Run-38128528526-Bindings)

### 内部程序接口

内部接口（不对外暴露）：

- ISupplierAdapter.FetchPage(supplierId, cursor) → BookPageDto；cursor 为空表示首页。
- ISyncApplicationService.Start(supplierId, resumeBatchId?) → BatchSummary；由 API-02 调用。
- IBatchRepository.ApplyPage(batchId, BookPageDto) → BatchSummary；事务边界在仓储内部。
- IBatchQuery.GetSummary(batchId) 与 IBookQuery.ListByBatch(batchId, limit, offset)；分别支撑 API-03 与 API-04。

对外 HTTP 契约仅由 delivery.apis 定义，本段不重复 DTO 细节。

## 文档交付

- docs/sync-api.md：API-01 至 API-04 的请求、响应、错误码与示例，与 delivery.apis 一致
- docs/sync-config.md：数据库连接串、迁移命令、种子数据、租约 300 秒与上游超时 5 秒等运行配置
- docs/sync-recovery.md：批次状态机、续跑方法、崩溃恢复与人工撤销批次的步骤

验收：
- 按 docs/sync-config.md 可在空库中完成迁移与种子，无需改代码
- 按 docs/sync-api.md 的示例调用四个接口，状态码与字段与契约一致
- 按 docs/sync-recovery.md 能复现续跑与终态重放的预期

## 模块内任务

- TASK-01：模拟 Gutendex 适配与记录级校验输入；backend；MS-01
- TASK-02：同步应用、页持久化与 HTTP 契约实现；backend；MS-01

# 任务输入输出与执行契约

## TASK-01 · 模拟 Gutendex 适配与记录级校验输入

实现 ISupplierAdapter 的模拟实现，按游标返回固定页，保留全部记录并标注缺失 externalId 的记录，供同步应用使用。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| supplierId | string | 外部：API-02 请求体 body.supplierId，经同步应用传入 | True | 非空，长度 1 至 64，且存在于 suppliers 且 enabled 为 true |
| cursor | string | 外部：MOD-01 内部 sync_batches.next_page_token（TASK-02 持有，此处作为包装请求输入） | False | 为空时表示首页；非空时长度不超过 512，且必须是 fixture 中存在的游标 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| bookPage | BookPageDto | TASK-02 同步应用与持久化 | BookPageDto 包含 supplierId、pageId（确定性派生）、records（每条含 index、externalId 可空、title、authors、language）、hasMore 与 nextPageToken；即使存在非法记录也完整返回整页 |

### 处理步骤

1. 读取仓库内 fixtures/gutendex-sim/pages.json，按 cursor 选择页；无 cursor 则取首页
2. 计算 pageId = 'pg_' + SHA-256(supplierId + '|' + (cursor 或 'first')) 的前 16 位十六进制
3. 将每个 fixture 记录映射为 record：externalId 由 fixture 的 id 转字符串，缺失则为 null；title 与 authors 原样保留并截断到 200 字符
4. 不做整页过滤；record.index 为页内从 0 开始的序号
5. hasMore 与 nextPageToken 由 fixture 的 next 字段给出，末页为 false 与 null
6. 模拟上游超时与 5xx 由测试替身注入，仅在测试环境启用

### 验收条件

1. 模拟页 3 条记录（2 合法、1 缺失 externalId）全部出现在 records 中，合法记录 externalId 分别为 1342 与 84
2. hasMore=false 且 nextPageToken=null
3. 相同 cursor 两次调用 pageId 与 records 完全一致

### 测试场景

1. 单元：fixture 首页 → records 长度 3，index 连续，第 2 条 externalId 为 null
2. 单元：相同 cursor 两次调用，pageId 相等
3. 单元：非法游标 → CURSOR_INVALID

### 异常、重试与幂等

- 场景：上游超时或 5xx；行为：抛出可重试异常，由同步应用处理；本适配器不做重试；重试：由同步应用统一执行，每页最多 3 次，固定间隔 500 毫秒；幂等：同一 cursor 多次调用返回相同 BookPageDto
- 场景：游标不存在；行为：返回不可重试错误 CURSOR_INVALID，同步应用将批次置为 paused 并返回 502；重试：不重试；幂等：同一非法游标每次返回相同错误
- 场景：记录缺失 externalId；行为：保留该记录，externalId 为 null，由持久化层记为错误；重试：不重试；幂等：相同 fixture 输出相同 records

设计决策：DEC-01

## TASK-02 · 同步应用、页持久化与 HTTP 契约实现

实现批次启动、续跑、页幂等应用、终态规则与 API-01 至 API-04 的全部后端接口，使前端可通过同一 SyncApiContract 完成 MS-01 闭环。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| bookPage | BookPageDto | TASK-01.bookPage | True | pageId 非空；records 非空数组可为空页；hasMore 为布尔；nextPageToken 与 hasMore 一致 |
| batchRow | SyncBatchRow | 外部：MOD-01 内部 sync_batches 与 sync_page_applies 表（本任务自有仓储，非上游输出） | False | 新建时为空；续跑时必须存在、属于同一 supplierId 且状态为 paused 或 running（租约过期） |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncApi | SyncApiContract | TASK-03 同步管理页、TASK-04 集成验证、TASK-05 文档 | API-01 至 API-04 的路径、方法、请求、响应与错误结构与 delivery.apis 完全一致，并已通过示例调用验证 |

### 处理步骤

1. API-02 进入 Start：先执行租约检查；若存在 running 批次返回 409 BATCH_RUNNING；若存在 paused 批次且 resumeBatchId 为空返回 409 BATCH_PAUSED
2. 新建批次：INSERT sync_batches（status=running，lease_until=now+300s）；依赖部分唯一索引防止并发新建
3. 续跑：UPDATE sync_batches SET status='running', lease_until=now+300s WHERE id=$1 AND status='paused'，影响 0 行则返回 409 BATCH_RUNNING
4. 循环：cursor 取 next_page_token；调用 TASK-01 FetchPage，每页最多 3 次尝试、固定间隔 500 毫秒
5. 页应用事务：SELECT sync_batches FOR UPDATE；若终态直接返回摘要；INSERT sync_page_applies ON CONFLICT DO NOTHING；冲突则返回已存计数
6. 插入成功则：记录级校验，合法记录 upsert books（键 supplier_id+external_id）并写 book_batch_links；非法记录写 sync_record_errors；累加 success_count 与 failed_count；pages_applied 加 1；更新 next_page_token；lease_until 续期
7. 末页（hasMore=false）：按终态规则设置 status；成功为 succeeded，部分失败为 partial_failed，全失败为 failed；COMMIT
8. 上游重试耗尽：将批次置为 paused，保留 next_page_token，返回 502 UPSTREAM_UNAVAILABLE 并携带 batchId
9. API-03 返回批次摘要；API-04 按 batchId 与 limit、offset 通过 book_batch_links 连接 books 分页返回

### 验收条件

1. API-02 对模拟 3 条记录页返回 200，status 为 partial_failed，successCount 为 2，failedCount 为 1
2. 崩溃恢复场景中续跑后 successCount 为 4，failedCount 为 1，books 无重复
3. API-04 按 batchId 返回的 total 与 items 与摘要计数一致
4. 所有错误响应使用统一 ErrorBody 结构

### 测试场景

1. 集成：正常页 → API-02 返回 200 与计数 2/1，books 2 条
2. 集成：同页重放 → 返回已存计数，批次计数不变
3. 集成：第 1 页提交后模拟崩溃 → 续跑只请求第 2 页，最终计数 4/1
4. 集成：上游连续 3 次 503 → 502 且批次为 paused；续跑成功
5. 集成：并发两个新建请求 → 一个 200 或 409，批次不重复 running

### 异常、重试与幂等

- 场景：页提交前进程崩溃；行为：无账本行，租约过期后批次转为 paused，续跑从 next_page_token 重新请求同一页；重试：续跑由用户点击重试触发，不做后台自动重试；幂等：页账本主键 (batch_id, page_id) 保证不重复计数
- 场景：页提交后、响应前崩溃；行为：账本与计数已提交，next_page_token 已推进；续跑从下一页开始；重试：同上，不重试已提交页；幂等：账本与计数同事务提交，续跑不会重复累计
- 场景：陈旧游标重放或并发重复提交；行为：账本插入冲突，返回已存计数，不修改批次行；重试：调用方无需重试；幂等：ON CONFLICT DO NOTHING 与批次行 FOR UPDATE 串行化
- 场景：终态批次再次请求；行为：直接返回摘要，不请求上游，不写库；重试：不重试；幂等：终态只读
- 场景：数据库异常；行为：回滚当前页事务，返回 500 INTERNAL_ERROR，批次保持 paused 或已提交状态；重试：不做自动数据库重试，由用户再次点击重试；幂等：页未提交则无副作用；已提交页由账本保证

设计决策：DEC-02、DEC-03


# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

不同供应商的页结构、字段名与游标规则不同，同步应用不应直接依赖每个供应商协议。

### 为什么采用

将外部协议转换为统一的 BookPageDto，保留记录级数据供持久化校验，使第二供应商可在不改同步应用的前提下接入。

### 替代方案及取舍

直接在同步应用中按供应商分支解析，实现更少但协议细节扩散到业务层。

### 代价与适用边界

增加一个接口与映射层；MVP 仅有一个模拟实现，维护成本可控。仅在多供应商或协议差异明确时采用。

### 具体落点

ISupplierAdapter.FetchPage(supplierId, cursor) → BookPageDto；MVP 实现类 GutendexSimAdapter 读取 fixtures；pageId 由 supplierId 与 cursor 派生。

关联任务：TASK-01

## DEC-02 · Idempotent Receiver（页账本）

### 解决的问题

页提交后崩溃、陈旧游标重放或重试会导致同一页被重复计数。

### 为什么采用

以 (batch_id, page_id) 作为页账本主键，同一事务内写账本、书目与计数，冲突时返回已存结果，保证重放安全。

### 替代方案及取舍

仅依赖上游游标推进而不记账，实现简单但无法防止陈旧游标或并发重放造成重复计数。

### 代价与适用边界

每页多一行账本记录与一次插入；换取可证明的幂等与可审计性。适用于会累计计数的同步场景。

### 具体落点

sync_page_applies 主键 (batch_id, page_id)；INSERT ON CONFLICT DO NOTHING；冲突时读取已存 success_count 与 failed_count 返回。

关联任务：TASK-02

## DEC-03 · 批次状态机与租约

### 解决的问题

同一供应商不能并发同步，且进程崩溃后批次不能永久停留在 running。

### 为什么采用

用显式状态 running、paused、succeeded、partial_failed、failed 约束转换；running 由租约保护，过期后转为 paused，续跑通过条件更新认领批次。

### 替代方案及取舍

使用分布式锁或后台任务队列，能力更强，但对单体 MVP 引入额外组件，且不满足当前只需一个供应商的场景。

### 代价与适用边界

需要维护状态转换与租约检查；不依赖外部锁服务，单进程内规则清晰。多实例部署时需依赖数据库条件更新，本轮按单实例设计。

### 具体落点

sync_batches.status 与 lease_until；UPDATE ... WHERE status='paused' 认领续跑；部分唯一索引 (supplier_id) WHERE status='running'。

关联任务：TASK-02
