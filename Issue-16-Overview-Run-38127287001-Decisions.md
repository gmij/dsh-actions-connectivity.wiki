<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38127287001) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38127287001](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127287001)

# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

供应商字段与分页协议不一致，需要隔离外部协议并保留记录级校验信息。

### 为什么采用

Adapter 将 Gutendex 样式的外部页映射为统一 BookPageDto，使同步应用不依赖外部协议。

### 替代方案及取舍

直接在同步服务内解析外部 JSON 较简单，但字段转换分散，第二供应商时难以扩展。

### 代价与适用边界

增加一层映射与维护成本；MS-01 只有一个供应商，但接口形态为后续扩展保留。

### 具体落点

ISupplierAdapter.FetchPage(supplierId, cursor) 返回 BookPageDto；SupplierAdapter 为模拟 Gutendex 实现，在 TASK-01 中实现。

关联任务：TASK-01

## DEC-02 · 幂等页账本（Idempotent Page Ledger）

### 解决的问题

页提交后、响应前崩溃或并发重放时，需要防止书目与计数重复累计。

### 为什么采用

以 (batchId, pageId) 唯一键记录已应用页，并与书目 upsert、批次计数同事务提交，重放时直接读取已存计数。

### 替代方案及取舍

仅依赖书目唯一键去重无法修正批次计数；使用消息队列或分布式协调的方案复杂度更高，超出 MVP。

### 代价与适用边界

每页多一条账本记录；单供应商串行时竞争低，维护成本可接受。

### 具体落点

SyncApplicationService.ApplyPage(batchContext, BookPageDto) 在单事务内执行 INSERT sync_page_results ON CONFLICT DO NOTHING，并据此决定是否累计；部分唯一索引限制单供应商单运行批次。

关联任务：TASK-02
