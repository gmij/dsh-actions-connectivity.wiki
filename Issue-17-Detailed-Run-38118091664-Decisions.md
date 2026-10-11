<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118091664) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118091664](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118091664)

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
