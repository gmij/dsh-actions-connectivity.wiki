<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118595375) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118595375](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118595375)

# MOD-01 · 供应商同步服务

职责：管理模拟供应商适配、同步批次编排、页级幂等落库与书目/批次查询 API。

边界：负责供应商协议适配、同步状态机、数据库写入与对外 HTTP API；不负责页面渲染与运营交互样式。外部真实供应商不在本轮范围。

里程碑：MS-01

上游模块：无

## 模块整体设计

## 职责与模块结构
- 适配层：ISupplierAdapter 与 GutendexSimAdapter，读取模拟 fixture 或配置的模拟 HTTP 响应，输出 BookPageDto。
- 应用层：SyncApplicationService 负责启动、续跑、单页应用与终结判定。
- 持久化层：Npgsql 仓储，封装 suppliers、sync_batches、sync_pages、sync_record_failures、books 的读写与唯一约束。
- API 层：ASP.NET Core Minimal API 或 Controller，暴露供应商、同步、续跑、批次与书目查询接口。

## 数据所有权
本模块独占上述五张表。前端仅通过 API 读写。

## 状态规则
- 批次状态：running → succeeded | partial_failed（终态）；running → paused（外部重试耗尽或超过 50 页）；paused/过期 running → running（续跑）。
- 同一供应商同时仅允许一个开放批次（running/paused）。

## 关键流程
启动：校验 supplierId 存在且 enabled → 检查开放批次（有则 409）→ 插入 sync_batches（status=running，next_page_token 为空表示首页）→ 进入页循环。
页循环：按 cursor 调用适配器（超时 5 秒，最多 3 次总尝试，间隔固定 1 秒）→ ApplyPage（单事务，见 DEC-02）→ 若 hasMore=false 则终结，否则以 nextPageToken 继续，最多 50 页。
续跑：获取批次行锁，若状态 paused 或 running 且 lease 过期则接管，从 next_page_token 继续；终态直接返回。

## 批次计数口径
valid_count 为累计成功书目数（本批次新 upsert 的合法记录数，以 sync_pages 的 valid_count 累加）；failed_count 为累计非法记录数；page_count 为已应用页数。

## 前端与界面设计

同步页面 UI-01 由 MOD-02 承担；本模块只提供 API 契约。
本模块无前端职责。前端绑定的 API 契约在 interfaces_markdown 中明确定义，由 MOD-02 消费。

## 后端设计

本模块承担适配、同步编排、持久化与 API。

## 技术与结构
ASP.NET Core 8、C#、Npgsql；数据库 PostgreSQL。

## 存储与约束
- suppliers(supplier_id varchar pk, name varchar not null, enabled boolean not null)。
- sync_batches(batch_id uuid pk, supplier_id fk, status varchar not null, page_count int not null default 0, valid_count int not null default 0, failed_count int not null default 0, has_more boolean not null, next_page_token varchar null, last_page_id varchar null, lease_owner varchar null, lease_until timestamptz null, error_message text null, created_at, updated_at)；部分唯一索引 unique(supplier_id) where status in ('running','paused')。
- sync_pages(batch_id uuid fk, page_id varchar(32), cursor varchar, valid_count int, failed_count int, has_more boolean, next_page_token varchar null, created_at)；唯一键 (batch_id, page_id)。
- sync_record_failures(id bigserial pk, batch_id, page_id, record_index int, reason varchar)。
- books(supplier_id, external_id, title, authors text[], last_batch_id uuid, updated_at)；唯一键 (supplier_id, external_id)。

## 事务与并发
- 页应用在单事务中执行：SELECT sync_batches FOR UPDATE → 检查 sync_pages 唯一键 → upsert books → 插入 sync_record_failures 与 sync_pages → 更新 sync_batches 计数与 next_page_token。
- 单供应商单批次通过部分唯一索引与启动事务保证；并发启动第二个请求将因唯一冲突返回 409。
- 续跑通过批次行锁与 lease（30 秒）接管，防止两个工作者同时推进同一批次。

## 幂等与重放
- 同一 (batchId,pageId) 重复提交返回已存计数，不修改 books 与批次计数。
- 终态批次拒绝再次累计，续跑返回终态对象。

## 重试与上限
- 外部请求：超时 5 秒，最多 3 次总尝试，间隔固定 1 秒；耗尽后批次进入 paused 并写入 error_message。
- 单批最多 50 页。

## 可观测性
结构化日志字段：batchId、supplierId、pageId、attempt、durationMs、valid、failed、status。不记录外部响应正文。

## 前后端与跨模块契约

GET /api/suppliers → 200 [{supplierId, name, enabled}]。
POST /api/sync，请求 {supplierId: string}；202 {batchId, status: "running"}；404 {error:"supplier_not_found"}；409 {error:"batch_open", batchId, message}。
POST /api/batches/{batchId}/resume → 200 批次状态对象；404 {error:"batch_not_found"}；409 {error:"batch_terminal"}。
GET /api/batches/{batchId} → 200 {batchId: string, supplierId: string, status: "running"|"paused"|"succeeded"|"partial_failed", pageCount: int, validCount: int, failedCount: int, hasMore: boolean, nextPageToken: string|null, lastPageId: string|null, errorMessage: string|null}。
GET /api/batches/{batchId}/books?page=1&pageSize=20 → 200 {items: [{supplierId: string, externalId: string, title: string, authors: string[]}], total: int}；pageSize 上限 100。
错误统一结构：{error: string, message: string, fields?: [{field, reason}]}。

## 文档交付

- docs/sync-api.md：五个接口的请求/响应示例与错误码
- docs/sync-config.md：数据库连接、模拟供应商开关、超时/重试/页上限等配置项说明
- migrations/001_sync_mvp.sql 与 seed/gutendex_sim.sql：表结构与种子说明（设计产物，尚未执行）

验收：
- 按 docs/sync-api.md 可构造请求并得到与示例一致的字段结构
- 按 docs/sync-config.md 可在测试环境切换模拟故障开关并观察 paused 状态

## 模块内任务

- TASK-01：模拟 Gutendex 适配与页归一化；backend；MS-01
- TASK-02：同步批次编排、页幂等落库与对外 API；backend；MS-01

# 任务输入输出与执行契约

## TASK-01 · 模拟 Gutendex 适配与页归一化

实现 ISupplierAdapter 与 GutendexSimAdapter，将模拟页映射为 BookPageDto，保留记录级数据供持久化校验，并派生稳定 pageId。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| gutendexSimFixture | GutendexPageFixture | 外部模拟供应商 fixture（仓库内 JSON 样例，非 TASK 输出） | True | 包含 results 数组与 next 字段；每条记录保留原始索引 |
| requestCursor | string | 外部 HTTP 调用参数：POST /api/sync 或续跑时由 MOD-01 应用层传入，首页为空字符串 | True | 长度不超过 512；可为空字符串表示首页 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| bookPage | BookPageDto | TASK-02 页应用与持久化 | 携带 supplierId、pageId（SHA-256(supplierId\|cursor) 前 32 字符）、hasMore、nextPageToken 与 records；records 包含 index、supplierId、externalId（可空）、title、authors；不因单条非法而拒绝整页；不下载正文 |

### 处理步骤

1. 解析 fixture 的 results，逐条记录原始索引
2. externalId 取 Gutendex 原始 id 的字符串形式；缺失则置空，不在此层拒绝
3. title 与 authors 归一化为字符串与字符串数组
4. pageId = 小写十六进制 SHA-256(supplierId + "|" + requestCursor) 前 32 字符
5. hasMore 取 next 是否非空，nextPageToken 取 next 对应的游标值
6. 组装 BookPageDto 并返回，保留所有记录而不过滤

### 验收条件

1. 3 条记录的样例输出 records 长度为 3，其中第 3 条 externalId 为 null
2. 同一 supplierId 与 cursor 多次映射得到相同 pageId
3. 结构缺失样例返回 supplier_payload_invalid 且不产生 BookPageDto

### 测试场景

1. 单元：缺少 externalId 的记录保留为 null 且不抛异常
2. 单元：相同 supplierId+cursor 的 pageId 稳定
3. 单元：results 缺失时返回结构错误
4. 单元：超时异常在 3 次总尝试后向上抛出

### 异常、重试与幂等

- 场景：模拟供应商 HTTP 超时或 5xx；行为：适配器抛出可重试异常，由应用层统一处理；重试：单次超时 5 秒；最多 3 次总尝试（首次 + 2 次重试），间隔固定 1 秒；耗尽后向上抛出；幂等：同一 cursor 重取结果相同，不产生副作用
- 场景：记录缺少 externalId；行为：保留该记录并将 externalId 置为 null，由 TASK-02 分离为失败记录；重试：不重试；幂等：相同输入产生相同 BookPageDto
- 场景：fixture 结构缺失 results；行为：返回 supplier_payload_invalid 错误，不生成 BookPageDto；重试：不重试结构错误；幂等：相同输入重复失败，无副作用

设计决策：DEC-01

## TASK-02 · 同步批次编排、页幂等落库与对外 API

实现同步启动、续跑、单页事务落库、批次状态机及书目/批次查询接口，使同步结果可被界面展示且支持崩溃恢复。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| bookPage | BookPageDto | TASK-01.bookPage | True | 包含 supplierId、pageId、hasMore、nextPageToken、records；pageId 为 32 位十六进制 |
| dbConnectionOptions | DbConnectionOptions | 外部运行配置（环境变量或 appsettings，非 TASK 输出） | True | PostgreSQL 连接串存在且可连接 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncApi | SyncApiContract | TASK-03 同步页面、TASK-04 集成验收、TASK-05 文档 | 提供 GET /api/suppliers、POST /api/sync、POST /api/batches/{batchId}/resume、GET /api/batches/{batchId}、GET /api/batches/{batchId}/books 的请求与响应字段；错误结构统一；batchId 在所有下游 DTO 中完整传递 |

### 处理步骤

1. 启动：校验 supplierId 存在且 enabled；在一个事务中检查开放批次，若存在返回 409 batch_open；否则插入 sync_batches（running，page_count=0）
2. 页循环：按 cursor 调用 TASK-01 适配器（最多 3 次总尝试），得到 BookPageDto
3. ApplyPage 单事务：SELECT sync_batches FOR UPDATE；若 sync_pages 已存在 (batch_id, page_id) 则读取已存计数直接返回；否则对 records 中 externalId 非空且合法的记录执行 books upsert（唯一键 supplier_id+external_id），externalId 为空的记录写入 sync_record_failures（reason=missing_external_id）
4. 同一事务内插入 sync_pages（valid_count、failed_count、has_more、next_page_token），并累加 sync_batches 的 valid_count、failed_count、page_count，更新 last_page_id 与 next_page_token
5. 终结：若本页 hasMore=false，则在同一事务内将状态设为 succeeded（failed_count=0）或 partial_failed（failed_count>0）；否则继续下一页
6. 页循环最多 50 页；超出则状态设为 paused 并写入 error_message
7. 续跑：锁定批次行，状态为 paused 或 running 且 lease_until 早于当前时间 30 秒以上时接管，写入 lease_owner 与 lease_until，从 next_page_token 继续页循环；终态直接返回
8. 查询：批次与书目接口只读，书目按 external_id 排序，pageSize 上限 100

### 验收条件

1. 混合页（2 合法 1 非法）提交后 books 新增 2 行、sync_record_failures 新增 1 行、批次 failed_count=1、status=partial_failed（hasMore=false 时）
2. 同页重放返回相同计数，books 与批次计数不变
3. 续跑终态批次返回终态且不累计
4. 页提交后崩溃续跑不重复计数
5. 409 batch_open 响应包含现有 batchId

### 测试场景

1. 集成：POST /api/sync 后 GET /api/batches/{id} 与数据库计数一致
2. 集成：同页 ApplyPage 两次结果相同，计数不翻倍
3. 集成：模拟页事务后进程终止，续跑后 pageCount 正确
4. 集成：并发两次 POST /api/sync 只创建一个开放批次
5. 单元：状态机从 paused 续跑与终态拒绝累计

### 异常、重试与幂等

- 场景：外部重试耗尽；行为：批次置为 paused，保留已提交页，error_message 记录最后错误，接口返回 paused 状态；重试：由运营在界面触发续跑；每次续跑对同一 cursor 最多 3 次总尝试，间隔固定 1 秒；幂等：已提交页不会重复计数；续跑从 next_page_token 继续
- 场景：页事务提交前进程崩溃；行为：事务回滚，无 books、sync_pages、批次计数副作用；批次保持 running，lease 过期后可接管；重试：续跑按原 next_page_token 重新获取同一页；幂等：同一 (batch_id, page_id) 在提交前不存在记录，重新应用结果一致
- 场景：页事务提交后、响应前进程崩溃；行为：页结果与 next_page_token 已持久化；续跑读取已推进的游标，不重复计入该页；重试：续跑时请求下一页，若遇到已存在的 (batch_id, page_id) 则直接读取已存计数；幂等：唯一键 (batch_id, page_id) 保证该页只累计一次
- 场景：并发启动同一供应商；行为：第二个请求因部分唯一索引冲突或开放批次检查返回 409 batch_open 并携带现有 batchId；重试：不自动重试；由界面引导继续同步；幂等：不创建第二个开放批次
- 场景：并发续跑同一批次；行为：第二个续跑在行锁等待后看到已更新的 next_page_token 或终态，只返回当前状态；重试：不重试；幂等：行锁与 sync_pages 唯一键共同保证不重复累计
- 场景：数据库连接失败；行为：返回 503 {error:"database_unavailable"}，批次状态不变；重试：由界面手动重试，不做自动循环；幂等：未提交事务无副作用

设计决策：DEC-02


# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

模拟 Gutendex 的分页与字段协议不同于内部 BookPageDto，且需保留记录级数据供持久化校验。

### 为什么采用

将外部协议隔离在适配器内，同步应用只消费统一的 BookPageDto，后续新增供应商只需新增适配器。

### 替代方案及取舍

直接在同步服务中解析外部 JSON 更简单，但字段转换与分页逻辑会分散到应用层，第二供应商接入时需大面积改动。

### 代价与适用边界

增加一层映射类与测试成本。MVP 仅一个供应商时收益有限，但能保持概要中的供应商适配职责边界。

### 具体落点

ISupplierAdapter.FetchPage(supplierId, cursor) 返回 BookPageDto；GutendexSimAdapter 实现 Map 与 pageId 派生。

关联任务：TASK-01

## DEC-02 · Idempotent page apply（唯一键 + 单事务工作单元）

### 解决的问题

页面重放、崩溃恢复与并发续跑可能导致书目重复写入或批次计数重复累计。

### 为什么采用

以 (batch_id, page_id) 唯一键标识已应用页，并在同一短事务内完成书目 upsert、页结果写入与批次累计，使幂等判断与副作用原子生效。

### 替代方案及取舍

仅依赖内存标记或外部消息去重更复杂，且崩溃后不可靠；仅靠书目 upsert 无法正确处理批次计数。

### 代价与适用边界

单事务内需要行锁，同批次吞吐受串行化限制；但 MVP 单供应商单批次串行，该代价可接受。

### 具体落点

SyncApplicationService.ApplyPage(batchId, BookPageDto)：锁定 sync_batches 行，检查 sync_pages 唯一键，未命中则 upsert books、写 sync_record_failures、插入 sync_pages 并更新批次计数与 next_page_token。

关联任务：TASK-02
