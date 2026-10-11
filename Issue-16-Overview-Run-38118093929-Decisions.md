<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118093929) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118093929](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118093929)

# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

模拟 Gutendex 供应商返回的原始字段与内部书目领域模型不一致，且需要保留记录级校验所需原始数据与页级信号，不能把协议转换散落在控制器和持久化逻辑中。

### 为什么采用

采用 `GutendexMockAdapter` 统一完成协议解析与映射，可集中保留 `pageId/hasMore/nextPageToken/batchId` 以及原始记录字段，同时避免因单条非法数据在适配层直接拒绝整页，符合记录级校验分离要求。

### 替代方案及取舍

更简单的替代方案是在应用服务中直接手写字段映射，不单独建立 Adapter。这样初期文件更少，但会让协议差异、信号保留和后续第二供应商扩展分散在多处。

### 代价与适用边界

引入 Adapter 会增加一个抽象层和维护成本；但当前即使只有一个供应商，也能把协议映射与业务校验边界明确分开。适用边界是存在外部协议转换和未来多供应商扩展的同步场景。

### 具体落点

`Suppliers/GutendexMockAdapter.cs` 输出 `BookPageDto` 与 `BookRecordDto`，仅负责映射不做记录级业务拒绝。

关联任务：TASK-02

## DEC-02 · Transactional Idempotency

### 解决的问题

同步页处理既要支持书目 upsert 与页结果累计的一致性，又要处理同页重放、崩溃恢复和终态重复查询，避免 success/failure 被重复累计。

### 为什么采用

采用“页唯一键 + 短事务累计”方案：以 `(batchId,pageId)` 识别已应用页，在一个短事务中完成书目 upsert、失败明细、页状态和批次累计。这样可以同时满足幂等、防双计数和崩溃后稳定恢复。

### 替代方案及取舍

更简单的替代方案是先逐表写入，再由异步汇总任务更新批次计数。该方案实现上看似拆分清晰，但会引入额外调度、最终一致性延迟以及恢复逻辑复杂度，不适合当前单里程碑 MVP。

### 代价与适用边界

短事务方案要求谨慎设计事务边界与索引，会增加数据库约束设计成本；但换来更直接的可验证一致性。适用边界是单体、低并发、页级同步场景。若未来需要高吞吐多供应商并行，可再评估事件驱动或异步汇总。

### 具体落点

`Application/PagePersistenceService.cs` 以内聚事务处理 `(batchId,pageId)` 去重、`books` upsert、`sync_record_failures` 写入、`sync_pages` 与 `sync_batches` 更新。

关联任务：TASK-02
