<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

Gutendex 模拟数据的字段（id、authors、languages、next）与内部书目契约不一致，且后续需要接入第二供应商，协议细节不能扩散到同步应用。

### 为什么采用

通过 IsupplierAdapter 把供应商协议隔离在 MOD-01，同步应用只依赖 BookPageDto，协议变化只影响适配器。

### 替代方案及取舍

同步服务直接解析供应商 JSON。实现更少，但字段转换分散在服务中，第二供应商接入时必然复制分支逻辑。

### 代价与适用边界

增加接口与 DTO 映射代码，对 MS-01 单供应商略显繁琐；只在供应商协议需隔离时使用，不对持久化层使用。

### 具体落点

ISupplierAdapter.FetchPageAsync(SupplierPageRequest) 返回 BookPageDto；GutendexMockAdapter 读取 fixtures/gutendex-mock/{FixtureSet}/page-{n}.json；记录级字段保持可空，不在适配器拒绝记录。

关联任务：TASK-01

## DEC-02 · Idempotent page ledger（同事务页账本）

### 解决的问题

页面重放、进程在提交前后崩溃、以及同一游标的重复投递都可能导致书目重复计数或批次计数被多次累加。

### 为什么采用

以 sync_pages 的 (batch_id, page_id) 主键作为页账本，与书目 upsert、计数累加、游标推进处于同一事务；重放命中账本即只读已存结果，满足恰好一次的业务效果。

### 替代方案及取舍

仅在内存中累加计数并在批次结束时写入，进程崩溃即丢失且无法判重；引入分布式幂等键服务，对单库单实例 MVP 过度设计。

### 代价与适用边界

每页多一次插入与主键检查，批次行存在更新竞争；适用于单库单实例，多实例需要额外租约。

### 具体落点

SyncApplicationService.ApplyPageAsync(BookPageDto)：开启事务→插入 sync_pages（冲突则回滚并读取已存行）→批量 upsert books→写 import_errors→UPDATE sync_batches 的计数与游标 WHERE status='running'→提交。

关联任务：TASK-02
