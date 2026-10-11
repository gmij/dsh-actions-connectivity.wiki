<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118091664) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118091664](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118091664)

# MOD-01 · 供应商接入与同步编排

职责：负责供应商目录、模拟 Gutendex 适配、批次创建、单批次串行执行、分页 DTO 传递以及对持久化模块的页处理编排。

边界：本模块拥有供应商接入协议、批次启动入口和编排流程；不拥有书目主数据、页结果累计或 UI 展示。书目合法性裁剪与批次累计由 MOD-02 负责，页面交互与用户反馈由 MOD-03 承担。

里程碑：MS-01

上游模块：无

## 模块整体设计

## 模块职责
本模块是“从启动同步到得到可持久化页 DTO”的入口层，核心目标是让运营的一次页面点击转化为一个受控的同步批次执行过程。考虑到本轮只有单供应商、单页数据和单体部署，本模块不引入队列或分布式调度，而是采用应用内同步编排服务。

## 核心对象
- `SupplierCatalogEntryDto`：供应商列表展示对象。
- `StartSyncBatchCommand`：启动批次请求，包含 `supplierId`。
- `SyncBatchCreatedDto`：启动结果，包含 `batchId`、`status`、`startedAtUtc`。
- `BookRecordRawDto`：适配器保留的原始记录 DTO，允许 `externalId` 为空，保留记录级校验所需字段。
- `BookPageDto`：分页传输对象，包含 `batchId`、`pageId`、`pageToken`、`hasMore`、`nextPageToken`、`records[]`。

## 编排规则
1. 启动批次时先验证供应商存在、已启用、当前没有同批次重复启动请求。
2. 生成 `batchId`，插入 `sync_batches` 初始记录后进入 `running`。
3. 通过 `ISupplierAdapter` 拉取第一页模拟数据。
4. 将 `BookPageDto` 原样传入 MOD-02 的页应用服务，不在本模块提前做整页拒绝。
5. 如果 `hasMore=true`，本模块继续串行拉取下一页；本次 MVP 种子只有一页，但流程上保留分页能力。
6. 若读取供应商页失败，则按固定规则最多重试 2 次；第 3 次仍失败则将批次终结为 `failed`，并记录 `terminalReason=provider_fetch_failed`。

## 单批次串行与互斥
- 拟定实现 `BatchExecutionCoordinator`，以 `batchId` 为 key 在应用进程内持有互斥执行。
- 同一批次不允许并发处理多页；由于当前没有后台并行 worker，只需保证应用服务内部顺序执行。
- 为避免未来代码误调用造成并发，页应用阶段还依赖 MOD-02 的 `(batchId,pageId)` 唯一键进行数据库级兜底。

## pageId 派生
- 规则固定：`pageId = sha256(lower(supplierId) + ":" + coalesce(pageToken,"FIRST"))` 的 64 位十六进制字符串。
- `pageToken` 首页面使用空值，但派生时固定转成 `FIRST`，确保首个 pageId 稳定。
- 该规则必须在适配器输出与持久化入参中原样传递，不允许由下游重新发明 pageId。

## 适配器设计
- `IGutendexSimAdapter.FetchPageAsync(FetchPageRequest request)` 返回 `BookPageDto`。
- 模拟响应字段保留：`externalId`、`title`、`authors[]`、`languages[]`、`downloadCount`、`sourceUpdatedAtUtc`。
- 示例脏数据中的缺失 `externalId` 记录必须完整返回到下游，不能在适配器中丢弃。
- 适配器不访问真实网络；实现从本地拟定种子提供固定一页 3 条记录。

## 错误处理
- 供应商不存在或禁用：返回 400/409，不创建批次。
- 启动成功但后续同步失败：启动接口仍返回 202，失败体现在批次详情接口里。
- 供应商读取失败：固定最多 2 次重试，间隔可采用 500ms 常量退避；超过上限终结批次。
- 对于来自 MOD-02 的“页已存在”稳定响应，本模块视为幂等成功，继续根据 `hasMore` 与批次状态决定是否结束。

## 模块文档要求
本模块需输出接口文档、适配器行为说明、pageId 派生规则与重试边界，供集成验证与后续第二供应商扩展复用。

## 前端与界面设计

本模块不直接承载页面，所有用户可见的操作入口与结果反馈由 MOD-03 的同步管理页承担。
虽然本模块无页面实现职责，但其接口必须支持 MOD-03 的页面体验：供应商列表应足够驱动下拉框渲染，启动批次应立即返回 `batchId` 供前端进入轮询，错误码需可映射为清晰的表单或页面提示。

## 后端设计

本模块负责 Web API 入口、适配器与编排应用服务，属于后端核心能力。

拟定 ASP.NET Core 8 最小 API 或控制器均可，但需明确类职责：`SuppliersController` 或 `OpsSuppliersEndpoints` 提供供应商列表；`SyncBatchesController` 或 `OpsSyncEndpoints` 负责启动批次；`GutendexSimAdapter` 输出 `BookPageDto`；`BatchExecutionCoordinator` 保证单批次串行；`SyncBatchOrchestrator` 负责分页循环。数据库只在创建批次初始记录时写 `sync_batches`，页处理结果交给 MOD-02。日志字段固定包含 `batchId`、`supplierId`、`pageId`、`retryAttempt`。供应商读取失败只重试 2 次，校验失败和数据库唯一键冲突不在本模块重试。

## 前后端与跨模块契约

## HTTP 接口
### GET /api/ops/suppliers
- 权限：要求请求头 `X-Internal-Operator` 非空。
- 200 响应示例：
```json
{
  "items": [
    {
      "supplierId": "gutendex-sim",
      "displayName": "模拟 Gutendex",
      "mode": "simulation",
      "isEnabled": true
    }
  ]
}
```
- 仅返回前端可选供应商，不返回敏感配置。

### POST /api/ops/sync/batches
- 权限：要求请求头 `X-Internal-Operator` 非空。
- 请求体：
```json
{
  "supplierId": "gutendex-sim"
}
```
- 字段约束：`supplierId` 必填，长度 3-64，仅允许小写字母、数字、连字符。
- 202 响应示例：
```json
{
  "batchId": "bth_20261011_0001",
  "supplierId": "gutendex-sim",
  "status": "running",
  "startedAtUtc": "2026-10-11T10:00:00Z"
}
```
- 400：请求字段非法。
- 404：供应商不存在。
- 409：供应商当前不可启动，例如被禁用。

## 模块间接口
### ISupplierAdapter.FetchPageAsync
输入：`FetchPageRequest { batchId: string, supplierId: string, pageToken: string? }`
输出：`BookPageDto { batchId: string, supplierId: string, pageId: string, pageToken: string?, hasMore: bool, nextPageToken: string?, records: BookRecordRawDto[] }`

### IPageSyncOrchestrator.RunBatchAsync
输入：`RunBatchRequest { batchId: string, supplierId: string }`
输出：`RunBatchResult { batchId: string, finalKnownStatus: string }`

### IPageApplyService.ApplyPageAsync
由 MOD-02 提供。输入必须完整包含 `batchId/pageId/hasMore/nextPageToken/records`，本模块仅消费，不定义其内部落库实现。

## 文档交付

- docs/api/suppliers-and-sync-batches.md：供应商列表与启动批次接口说明、状态码、示例
- docs/modules/provider-orchestration.md：模拟 Gutendex 适配器、pageId 派生、重试与串行规则
- docs/configuration/sync-provider-settings.md：模拟供应商配置项与种子模式说明

验收：
- 文档明确写出 pageId 稳定派生公式、供应商重试固定上限 2 次、批次启动 202 响应示例
- 开发与测试人员仅阅读文档即可构造合法启动请求并理解为何混合非法记录不应在适配器层被整页拒绝

## 模块内任务

- TASK-101：定义供应商目录与启动同步 API 契约；backend；MS-01
- TASK-102：设计模拟 Gutendex 适配器与批次串行编排；backend；MS-01

# 任务输入输出与执行契约

## TASK-101 · 定义供应商目录与启动同步 API 契约

提供运营页面可直接使用的供应商列表与启动批次接口契约，并明确供应商可用性校验、权限要求和启动响应字段。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| mvpRequirements | SyncMvpRequirements | Issue #17 已确认需求 | True | 必须包含单供应商模拟 Gutendex、页面入口、批次状态和书目结果闭环要求 |
| techBaseline | TechnologyBaseline | Issue #17 技术约束 | True | 必须明确 ASP.NET Core 8、C#、PostgreSQL、同源静态前端 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncApiContract | SyncApiContract | MOD-03 前端页面设计、集成测试与文档任务 | 供应商列表和启动批次接口路径、字段、状态码、错误体和权限要求完整一致 |

### 处理步骤

1. 拟定 `SupplierCatalogEntryDto`、`StartSyncBatchRequest`、`SyncBatchCreatedDto` 和统一错误响应 DTO 字段清单
2. 明确 `GET /api/ops/suppliers` 与 `POST /api/ops/sync/batches` 的 HTTP 方法、路径、状态码和示例
3. 定义供应商校验规则：supplierId 必填、供应商存在、已启用、仅支持 gutendex-sim
4. 定义权限暂定方案：所有 `/api/ops/*` 需校验 `X-Internal-Operator` 请求头
5. 在拟定实现中约束启动成功返回 202 Accepted，并包含 `batchId/supplierId/status/startedAtUtc`
6. 补充 API 文档落点 `docs/api/suppliers-and-sync-batches.md`，供后续前端和文档任务引用

### 验收条件

1. 接口契约能支持页面加载供应商和点击启动同步
2. 启动成功响应包含前端轮询必需的 batchId
3. 错误体具备 code/message/traceId 三字段或等效稳定结构

### 测试场景

1. 契约测试：GET /api/ops/suppliers 返回 gutendex-sim 可用项
2. 契约测试：POST /api/ops/sync/batches 使用合法 supplierId 返回 202 和 batchId
3. 契约测试：POST 缺少 supplierId 返回 400
4. 契约测试：POST 使用禁用供应商返回 409

### 异常、重试与幂等

- 场景：请求缺少 supplierId 或格式非法；行为：返回 400 和结构化字段错误，不创建批次；重试：不重试，需调用方修正输入后重新提交；幂等：相同非法输入始终得到相同校验失败类型，不产生副作用
- 场景：供应商不存在或被禁用；行为：分别返回 404 或 409，且不触发任何同步编排；重试：不自动重试，由运营修正选择或启用配置后再发起；幂等：多次相同请求均不创建批次，不产生新数据

设计决策：直接实现，无额外设计模式

## TASK-102 · 设计模拟 Gutendex 适配器与批次串行编排

定义模拟 Gutendex 数据读取、pageId 稳定派生、分页 DTO 传递、单批次串行执行和供应商读取失败重试规则。

依赖：TASK-101

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApiContract | SyncApiContract | TASK-101.syncApiContract | True | 必须包含启动批次的 batchId 输出和供应商标识 |
| sampleProviderPage | GutendexSimPageSeed | Issue #17 示例验收数据 | True | 必须含 3 条记录，其中 2 条合法、1 条 externalId 缺失 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| pageSyncContract | PageSyncContract | MOD-02 页持久化设计、集成测试与文档任务 | BookPageDto、pageId 规则、串行与重试边界定义完整 |

### 处理步骤

1. 定义 `BookRecordRawDto`，要求保留 externalId 可空、title、authors、languages、downloadCount、sourceUpdatedAtUtc 等原始字段
2. 定义 `BookPageDto`，字段必须含 `batchId/supplierId/pageId/pageToken/hasMore/nextPageToken/records`
3. 固定 `pageId = sha256(lower(supplierId)+":"+coalesce(pageToken,"FIRST"))` 派生规则
4. 拟定 `IGutendexSimAdapter.FetchPageAsync` 以本地种子返回固定第一页，且 `hasMore=false`
5. 拟定 `SyncBatchOrchestrator.RunBatchAsync` 串行处理页，逐页把 `BookPageDto` 交给 MOD-02 的页应用服务
6. 定义重试规则：仅供应商读取失败可重试，固定上限 2 次，间隔 500ms；校验失败和持久化唯一键冲突不在本模块重试
7. 拟定 `BatchExecutionCoordinator` 以 batchId 维度做应用内互斥，避免同批次并行处理

### 验收条件

1. BookPageDto 下游完整携带 batchId/pageId/hasMore/nextPageToken
2. 适配器不会因单条记录缺失 externalId 而丢弃整页
3. 串行和重试规则唯一明确，不存在“或/二选一/1-2 次”模糊表述

### 测试场景

1. 单元：首页面 token 为空时 pageId 派生稳定且重复一致
2. 单元：模拟种子 3 条记录原样进入 BookPageDto.records
3. 单元：供应商读取失败时仅重试 2 次，第三次失败终结批次
4. 单元：并发调用同一 batchId 时仅允许一个执行流程进入

### 异常、重试与幂等

- 场景：模拟供应商读取第一页失败；行为：记录带 batchId/pageId/retryAttempt 的错误日志并在 500ms 后重试，最多 2 次；超过上限后终结批次为 failed；重试：固定最多 2 次，第三次失败后停止；幂等：重试使用相同 batchId 与相同 pageToken，pageId 派生保持稳定
- 场景：同一批次被重复触发执行；行为：应用内互斥执行器拒绝并发进入，后到达调用读取当前执行状态或等待已存在执行结果；重试：不额外重试并发进入，调用方只消费现有状态；幂等：同一 batchId 不会生成第二套分页处理过程

设计决策：DEC-101、DEC-102


# 设计决策与模式选择

## DEC-101 · Adapter

### 解决的问题

供应商原始协议与内部书目页处理契约不同，且本轮要求保留记录级非法数据，不能在接入层整页拒绝。

### 为什么采用

通过适配器把模拟 Gutendex 响应统一映射为 `BookPageDto` 与 `BookRecordRawDto`，可隔离供应商协议差异，同时保留持久化校验所需原始字段。

### 替代方案及取舍

更简单的替代方案是直接在编排服务中拼接供应商响应并传给持久化层，但字段映射和脏数据保留规则会分散在流程代码中，未来接第二供应商时更易失控。

### 代价与适用边界

引入适配器接口会增加一层抽象和少量维护成本，但它为未来第二供应商扩展提供清晰边界；本模式适用于多协议接入场景，不要求在单纯内部 DTO 传递的每层都继续包装。

### 具体落点

拟定 `IGutendexSimAdapter.FetchPageAsync` 与 `GutendexSimAdapter`，输出 `BookPageDto`，保留 externalId 可空记录。

关联任务：TASK-102

## DEC-102 · Single-flight Coordinator

### 解决的问题

同一批次页处理必须串行，且本轮不引入队列或分布式锁，仍需防止应用内重复执行造成并发问题。

### 为什么采用

使用批次级互斥执行器可以在单体进程内确保同一 `batchId` 的流程只进入一次，满足单供应商单批次串行要求，并减少数据库冲突。

### 替代方案及取舍

更简单的替代是完全依赖数据库唯一键 `(batchId,pageId)` 处理并发，但这样会让重复执行在数据库层才暴露，流程日志与错误体验更差，也不利于后续分页扩展。

### 代价与适用边界

应用内互斥无法覆盖多实例分布式部署，但本轮 MVP 以单体单实例为默认发布基线，数据库唯一键仍作为兜底。未来若扩展多实例，可再演进为数据库 advisory lock 或作业系统。

### 具体落点

拟定 `BatchExecutionCoordinator` 在 `SyncBatchOrchestrator.RunBatchAsync` 外层按 `batchId` 控制进入。

关联任务：TASK-102
