<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38115050536](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38115050536)

# MOD-03 · 批次汇总

职责：根据页级持久化结果更新同步批次累计计数、已应用页记录与终态状态，防止并发重复累计。

边界：不负责供应商读取、不负责书目 upsert；只处理批次级状态与计数。

上游模块：MOD-02

### 模块目标

本模块消费页级持久化结果，按 `batchId + pageId` 维护批次级幂等汇总，并在最后一页到达时给出终态。它必须能够处理提交后崩溃、提交后确认前崩溃以及并发重放。

### 存储与约束

- `sync_batches` 表：批次状态、累计 inserted/updated/failed、终态时间。
- `applied_batch_pages` 表：唯一约束 `(batch_id, page_id)`，用于页级去重。
- 建议在批次行上使用行级锁或乐观锁版本列，确保累计更新一致。

### 拟定接口

- `IBatchRepository`
  - `Task<SyncBatchEntity> GetAsync(string batchId, DbTransaction tx, CancellationToken ct)`
  - `Task UpdateAsync(SyncBatchEntity batch, DbTransaction tx, CancellationToken ct)`
- `IAppliedPageRepository`
  - `Task<bool> ExistsAsync(string batchId, string pageId, DbTransaction tx, CancellationToken ct)`
  - `Task AddAsync(AppliedBatchPageEntity entity, DbTransaction tx, CancellationToken ct)`
- `BatchSummaryService`
  - `Task<BatchProgressDto> ApplyPageResultAsync(PersistResultPageDto result, CancellationToken ct)`

### 输入契约

- `persistResultPage:PersistResultPageDto`：必须包含 `batchId`、`pageId`、`insertedCount`、`updatedCount`、`failedCount`、`hasMore`。
- `batchRepository`、`appliedPageRepository`：必须参与同一短事务。

### 输出契约

- `batchProgress:BatchProgressDto`
  - `batchId:string`
  - `currentStatus:string`
  - `insertedTotal:int`
  - `updatedTotal:int`
  - `failedTotal:int`
  - `appliedPageCount:int`
  - `isTerminal:boolean`

成功保证：同一页重放不会二次累计；当 `hasMore=false` 时，批次终态会固定为 `succeeded` 或 `partial_failed`。

### 处理与恢复

- 先检查 `(batchId, pageId)` 是否已应用；若已应用则直接返回当前状态，不再修改累计计数。
- 未应用时在同一事务中写入已应用记录并更新批次累计字段。
- 若 `hasMore=false` 且 `failedCount=0`，终态置为 `succeeded`；若 `failedCount>0`，终态置为 `partial_failed`。
- 若终态已存在，再次重放只能返回当前状态，不能倒退或重复累计。

### 模块依赖

- 依赖 MOD-02 输出的 `PersistResultPageDto`。
- 输出 `BatchProgressDto` 给编排器或上层调用方。

### 里程碑

- M3 完成批次状态汇总与终态切换。
- M3 完成提交后崩溃恢复与并发重放的幂等验证。

# 任务输入输出与执行契约

## TASK-03 · 汇总 TASK-02 的结果更新同步批次状态

接收单页持久化结果并在短事务内更新同步批次的累计计数、页面应用记录与终态，防止并发重复累计；不负责拉取或写入书目本身。

依赖：TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| persistResultPage | PersistResultPageDto | TASK-02.persistResultPage | True | 必须包含 `batchId`、`pageId`、`insertedCount`、`updatedCount`、`failedCount`、`hasMore`；`pageId` 必须与已持久化页结果完全一致。 |
| batchRepository | IBatchRepository | 依赖注入的批次仓储接口 | True | 必须支持读取批次当前状态、累计计数与写回终态。 |
| appliedPageRepository | IAppliedPageRepository | 依赖注入的已应用页仓储接口 | True | 必须支持按 `batchId + pageId` 唯一记录已应用页，并在重放时判断是否已累计。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| batchProgress | BatchProgressDto | 批次状态存储与上游编排器/调用方 | 成功时返回当前批次状态、累计计数与终态信息；同一页结果重放不会改变总数。 |

### 处理步骤

1. 在事务外先读取批次现状，用于判断当前页是否已终结；若已终态且当前页已应用，则直接返回当前状态。
2. 开启短事务，按 `batchId + pageId` 尝试写入已应用页记录；若已存在则视为重放，读取批次当前状态后直接返回。
3. 若本页尚未应用，则将 `insertedCount/updatedCount/failedCount` 累加到批次统计字段。
4. 依据 `hasMore` 与当前错误计数更新批次状态：`hasMore=false` 时若失败数为 0 则置为 `succeeded`，否则置为 `partial_failed`；若仍有下一页则维持 `running`。
5. 若批次已终态且再次收到重放结果，仅返回当前状态，不再更改累计计数。
6. 提交事务后返回 `BatchProgressDto`，并记录批次状态变更日志与唯一应用指标。

### 验收条件

1. 同一页结果重复汇总时，批次累计计数必须保持不变。
2. 当 `hasMore=false` 且无失败记录时，批次最终状态必须为 `succeeded`。
3. 当 `hasMore=false` 且存在失败记录时，批次最终状态必须为 `partial_failed`。
4. 在并发重放下，批次累计计数与终态不能出现重复加总或倒退。

### 测试场景

1. Given 已应用过的页结果再次提交；When 执行汇总；Then 返回当前批次状态且不增加累计计数。
2. Given 最后一页 `hasMore=false` 且失败数为 0；When 汇总；Then 批次状态变为 `succeeded`。
3. Given 最后一页 `hasMore=false` 且失败数大于 0；When 汇总；Then 批次状态变为 `partial_failed`。
4. Given TASK-02 提交后 TASK-03 前崩溃再重放；When 再次汇总同一页；Then 只累计一次并恢复正确状态。

### 异常、重试与幂等

- 场景：同一 `batchId + pageId` 被重复汇总；行为：识别已应用记录后不再累计，直接返回当前批次状态，确保重放幂等。；重试：不重试；该场景属于正常重放或并发重复触发。；幂等：依赖唯一约束与已应用记录保证只累计一次。
- 场景：TASK-02 提交后、TASK-03 提交前崩溃；行为：下次收到同一页结果时先查已应用记录；若尚未写入则安全补累计，若已写入则直接返回，恢复批次状态一致性。；重试：可按编排器再次投递同一页结果；重复执行不会重复加总。；幂等：通过事务内写入已应用记录与累计计数确保恢复路径可重复执行。
- 场景：TASK-03 提交后、确认前崩溃；行为：下次重放同一页结果时读取批次与已应用页状态并返回当前终态，不再重复更新。；重试：允许上游重试确认；不会改变批次统计。；幂等：终态与累计计数在持久层中已固定。
- 场景：并发处理同一批次的不同页；行为：批次仓储使用行级锁或乐观锁控制累计写入，保证计数一致；同一批次仍要求逻辑串行，避免交叉终态判断。；重试：若乐观锁冲突，最多重试 2 次；超过上限则失败，由编排器重新投递。；幂等：`batchId + pageId` 唯一约束防止同页重复累计，批次状态在事务内一致更新。

设计决策：DEC-03


# 设计决策与模式选择

## DEC-03 · 唯一约束驱动的幂等汇总

### 解决的问题

批次汇总可能因重试、崩溃恢复或并发重复执行而多次处理同一页，若仅依赖内存状态会导致累计计数重复。

### 为什么采用

通过 `batchId + pageId` 的唯一约束与已应用页记录表，能保证每个页结果最多只被累计一次；重放时直接读取已存页结果返回当前状态，不再重复加总。

### 替代方案及取舍

仅靠乐观锁更新批次行，或者由应用层保存去重缓存。乐观锁无法单独区分页级重复应用，缓存不能保证崩溃恢复后的持久正确性。

### 代价与适用边界

需要额外的已应用页表或明细记录，并处理“先写结果后更新汇总”之间的事务一致性，但能够明确支持提交后崩溃恢复和并发重放。

### 具体落点

在 MOD-03 中实现 `BatchSummaryService`，在短事务内写入 `AppliedBatchPage` 唯一记录并同步更新 `SyncBatch` 累计字段与状态。

关联任务：TASK-03
