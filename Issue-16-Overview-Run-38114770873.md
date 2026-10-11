<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38114770873) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38114770873](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38114770873)

# 概要设计

# 概要设计：多供应商书目同步

## 目标
为“慢读书库”设计一个可扩展的书目元数据同步方案：当前接入第一家供应商 Gutendex，未来可接入协议不同的第二家及更多供应商。系统需支持定期分页同步、按 `supplierId + externalId` 幂等更新、记录批次状态与成功/失败数量；不下载正文、不接入真实 API、不写实现代码。

## 范围
### 本轮纳入
- 书目元数据同步的概要架构
- 领域模型与模块边界
- 供应商适配层与策略选择的必要性分析
- 同步批次、分页、幂等与状态统计的关键流程
- 模块接口的概要级输入输出
- 3–4 个里程碑任务及依赖
- 假设与待确认问题

### 明确不纳入
- 真实 HTTP 客户端、API 密钥、网络重试的实现
- 正文下载与全文处理
- UI、管理后台、报表
- 消息队列、CQRS、微服务拆分
- 具体数据库迁移脚本与代码实现

## 现状与约束
- 技术栈固定为 .NET 8 / C# / PostgreSQL。
- 供应商协议未来会变化，至少存在“同为分页同步但协议不同”的情形。
- 业务核心是元数据同步与幂等落库，不是搜索、推荐或全文解析。
- 由于本轮是概要设计，以下细节先采用暂定假设：
  - 批次由定时任务发起。
  - 每次批次只同步一个 supplier。
  - 供应商分页结果中可获得稳定外部主键 `externalId`。
  - 元数据以“覆盖式更新”为主，但不会删除本地已存在书目。

## 待确认问题
1. 供应商分页协议是否都能提供稳定总页数/游标？若不能，是否接受“直到空页结束”的模式。
2. 书目元数据字段的最小集是什么，哪些字段允许为空。
3. 同一 `externalId` 在供应商侧发生标题/作者等字段变化时，是否需要保留变更历史。
4. 批次失败后是否需要人工重跑、自动重跑，或两者都支持。
5. 是否需要供应商级别的禁用/启用开关。

## 里程碑
- **M1**：定义领域模型、批次状态与幂等约束。
- **M2**：定义供应商适配接口与分页同步流程。
- **M3**：定义批次编排与统计落库接口。
- **M4**：明确未来新增供应商的接入边界与扩展点。

# 概要设计正文

## 1. 问题与设计原则
本需求的核心是：在不绑定单一供应商协议的前提下，稳定地把外部书目元数据同步进本地 PostgreSQL，并且保证重复运行、重复页、重复书目不会导致重复数据或状态错乱。

设计原则：
1. **领域优先，基础设施后置**：先定义书目、供应商、同步批次、同步条目的领域概念，再定义接口与存储。
2. **单体内模块化**：在当前仓库与技术栈下，先用模块化设计，不引入微服务与事件总线。
3. **幂等优先**：以 `supplierId + externalId` 作为书目唯一性约束，批次与分页也需可重放。
4. **供应商协议隔离**：供应商差异通过适配层隔离，业务同步流程只面对统一 DTO。
5. **简单优先**：如果后续只接入少量供应商，优先接口 + 显式映射，而不是上复杂 CQRS 或插件框架。

## 2. 现状与边界
### 业务边界
- 输入：供应商分页书目数据、定时触发、供应商配置。
- 输出：本地书目记录、同步批次记录、每页/每条的处理结果统计。
- 不处理：书籍正文下载、在线展示、检索索引、用户收藏。

### 仓库基础设施边界
本题不是设计调度系统本身，因此仓库已有的 agent / GitHub Actions / Issue 自动化只作为背景，不纳入业务范围。

## 3. 领域模型
### 3.1 核心实体/值对象
#### Supplier
表示一个外部数据源。
- `SupplierId`
- `Code`：如 `gutendex`
- `Name`
- `Enabled`
- `SyncPolicy`：分页方式、是否支持增量等配置

#### Book
本地书目主实体。
- `BookId`
- `SupplierId`
- `ExternalId`
- `Title`
- `Authors`
- `Language`
- `Subjects`
- `PublishedYear`
- `RawPayload`：保留外部原始片段以便排查（可选）
- `UpdatedAt`

约束：
- `SupplierId + ExternalId` 唯一。
- 元数据更新为覆盖式 upsert。
- 不在本轮设计删除语义。

#### SyncBatch
一次供应商同步批次。
- `BatchId`
- `SupplierId`
- `Status`：`Pending / Running / Succeeded / Failed / PartiallySucceeded`
- `StartedAt`
- `FinishedAt`
- `TotalFetched`
- `TotalUpserted`
- `TotalFailed`
- `CursorState` / `PageNumberState`：记录分页进度
- `ErrorSummary`

#### SyncItemResult
单条书目处理结果。
- `ExternalId`
- `Succeeded`
- `Reason`

### 3.2 领域关系
```mermaid
classDiagram
    Supplier "1" --> "many" SyncBatch
    Supplier "1" --> "many" Book
    SyncBatch "1" --> "many" SyncItemResult
    SyncBatch "1" --> "many" SyncPageState
```

## 4. 模块边界与职责
### 4.1 Supplier Integration Module
职责：把不同供应商的协议转换为统一的同步输入。
- 输入：供应商配置、分页参数
- 输出：统一的 `SupplierPageDto`
- 内部包含：
  - `ISupplierClient`：供应商访问抽象
  - `ISupplierAdapter`：协议转换器
  - 具体供应商适配器，如 `GutendexAdapter`

### 4.2 Catalog Sync Module
职责：负责批次编排、分页消费、幂等判定、统计汇总。
- 输入：`SupplierPageDto`
- 输出：批次状态更新、书目 upsert 命令
- 职责落点：同步控制流，不关心供应商 HTTP 细节

### 4.3 Catalog Persistence Module
职责：负责 PostgreSQL 落库与唯一约束。
- 输入：书目 upsert 请求、批次状态请求
- 输出：持久化后的实体状态
- 约束：唯一索引、事务边界、并发更新策略

## 5. 是否需要 Adapter / Strategy
### 结论
**需要，但保持轻量。**

### 原因
- 题目已明确“第一家 Gutendex，但未来要接第二家协议不同的供应商”。
- 不同供应商在分页、字段命名、内容层级、下一页表示方式上通常差异较大。
- 若直接在同步流程里写分支，会把协议差异污染到业务编排层。

### 设计选择
- **Adapter**：将各供应商原生响应适配为统一 `SupplierPageDto` 和 `SupplierBookDto`。
- **Strategy**：用于选择不同供应商的分页拉取策略或游标解释策略。

### 更简单替代方案
- 仅用一个 `ISupplierReader` 接口，由每个供应商实现读页与映射，省略显式 Strategy。
- 适用场景：供应商数量很少、分页语义一致、未来变化有限。

### 取舍
- 采用 Adapter/轻量 Strategy 的代价是增加接口与映射层，但好处是将协议变化隔离，便于新增供应商。
- 不采用时，短期实现更简单，但后续第二供应商接入会让同步主流程膨胀。

## 6. 关键流程
### 6.1 定时同步批次
1. 定时器选择一个启用的供应商。
2. 创建 `SyncBatch`，状态置为 `Running`。
3. 根据供应商适配器拉取第一页。
4. 遍历每页：
   - 解析为统一书目 DTO。
   - 对每条执行 `supplierId + externalId` 幂等 upsert。
   - 更新批次统计。
   - 决定下一页。
5. 无下一页后，批次置为 `Succeeded`；若存在失败条目可记为 `PartiallySucceeded`。
6. 写回最终统计与结束时间。

### 6.2 单条书目幂等更新
1. 以 `SupplierId + ExternalId` 查找本地书目。
2. 若存在则覆盖更新可变字段。
3. 若不存在则新增。
4. 同一条重复进入时，应得到相同最终结果。

### 6.3 失败与重放
- 页级失败：该页可重试，前提是不会重复破坏统计。
- 条目级失败：记录失败原因，继续处理后续条目。
- 批次重跑：依赖唯一约束保证不会插入重复书目。

## 7. 模块间接口
### 7.1 供应商适配器输入输出
- 输入：
  - `SupplierSyncRequest`：supplierId、cursor/page、pageSize、auth context（若有）
- 输出：
  - `SupplierPageDto`：统一页结构

统一页结构建议字段：
- `Items: List<SupplierBookDto>`
- `NextCursor` / `HasNextPage`
- `PageNumber` / `TotalPages`（如供应商支持）
- `SourceSupplierCode`

### 7.2 同步服务接口
- 输入：`StartSupplierSyncCommand`
- 输出：`SyncBatchResult`

### 7.3 仓储接口
- `IBookRepository.UpsertBySupplierExternalId(...)`
- `ISyncBatchRepository.Create/Update/Complete(...)`

## 8. 数据所有权
- **Book** 的唯一事实源是本地数据库；供应商只提供外部事实输入。
- **SyncBatch** 完全由同步模块拥有，用于记录过程与统计。
- **Supplier** 配置由供应商管理模块拥有，但在本次设计中可先视为静态配置表。

## 9. 部署与非功能需求
### 部署
- 单体服务内的后台任务或定时作业。
- PostgreSQL 存储状态与书目。
- 无需独立消息队列。

### 非功能
- **一致性**：唯一索引 + 事务保证书目幂等。
- **可观测性**：批次维度日志、统计、失败原因。
- **可扩展性**：通过新增适配器支持更多供应商。
- **可维护性**：统一 DTO 降低编排层复杂度。
- **性能**：按页处理，避免一次性加载过大数据集。

## 10. 里程碑任务规划
### TASK-01：领域模型与约束定义
目标：明确 Supplier、Book、SyncBatch 的实体边界、字段与唯一约束。
输入：业务需求、供应商分页与幂等要求。
输出：领域模型草案、数据库约束草案。
依赖：无。

### TASK-02：供应商适配层设计
目标：定义统一页 DTO、供应商适配器接口及 Gutendex 适配方式。
输入：各供应商原始分页响应假设。
输出：`SupplierPageDto`、`ISupplierAdapter`、映射规则。
依赖：TASK-01。

### TASK-03：同步编排与批次状态设计
目标：设计定时同步、分页循环、批次统计与失败处理。
输入：统一页 DTO、领域模型。
输出：同步流程图、批次状态机、服务接口。
依赖：TASK-01, TASK-02。

### TASK-04：存储与幂等落库设计
目标：设计 PostgreSQL 表结构、唯一索引、upsert 规则与事务边界。
输入：书目 DTO、批次状态 DTO。
输出：表结构草案、仓储接口草案、幂等策略。
依赖：TASK-01, TASK-03。

## 11. 后续详细设计需细化的内容
- `SupplierPageDto` 的确切字段定义，特别是分页游标与终止条件。
- Gutendex 的字段映射到本地 `Book` 的细节。
- 批次状态转换规则：何时为 `PartiallySucceeded`。
- upsert 的事务粒度：逐条、逐页或整批。
- 失败重试次数上限与告警阈值。


## 阅读导航

- [task-contracts](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38114770873-Tasks)
- [decisions](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38114770873-Decisions)
