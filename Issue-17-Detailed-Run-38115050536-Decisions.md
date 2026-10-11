<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38115050536](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38115050536)

# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

未来可能接入协议不同的供应商，当前首家 Gutendex 之外还需要支持页码或游标等不同分页规则，如果直接在同步流程中硬编码供应商协议，会导致流程与协议耦合、后续扩展成本高。

### 为什么采用

Adapter 允许把不同供应商协议转换为统一内部 `BookPageDto`，从而让后续持久化与批次汇总只依赖稳定内部模型，而不感知外部分页协议差异。

### 替代方案及取舍

直接调用供应商 SDK 或在同步流程中写 if/else 分支。直接调用的实现更简单，但会把协议差异散落到编排、校验和持久化流程中；if/else 分支在只有 Gutendex 时可行，但未来第二家协议不同供应商接入时会快速膨胀。

### 代价与适用边界

引入适配层会增加一层 DTO 映射与测试成本，但换来协议隔离、统一错误处理和更稳定的后续模块输入边界。适用边界是存在两个及以上协议不同供应商；若永远只有单一固定协议，可退化为直接实现。

### 具体落点

在 MOD-01 中实现 `ISupplierPageAdapter` 与具体 `GutendexPageAdapter`、未来 `OtherSupplierPageAdapter`；由 `SupplierSyncReader` 调用适配器并输出 `BookPageDto`。

关联任务：TASK-01

## DEC-02 · 短事务分页持久化

### 解决的问题

批次导入可能包含大量书目，若把整批书目纳入一个事务，会导致锁持有时间过长、回滚代价高、并发吞吐差。

### 为什么采用

按页落库并在每页范围内完成书目 upsert 与页结果持久化，可以把事务边界收缩到稳定的小单位，既满足幂等，又降低锁竞争。

### 替代方案及取舍

整批单事务，或先暂存文件再批处理入库。单事务在大批次下风险高；先暂存文件会引入额外中间存储和重放复杂度。

### 代价与适用边界

短事务需要额外的页级结果表/记录与重复应用防护，但更容易恢复和重放，也更适合定期分页同步场景。

### 具体落点

在 MOD-02 中实现 `BookUpsertService` 与 `PagePersistenceUnitOfWork`，在同一事务内完成合法记录校验、`Book` upsert、`PersistResultPageDto` 落库。

关联任务：TASK-02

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
