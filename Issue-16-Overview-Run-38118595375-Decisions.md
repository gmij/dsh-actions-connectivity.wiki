<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118595375) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118595375](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118595375)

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
