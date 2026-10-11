<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

不同供应商的页结构、字段名与游标规则不同，同步应用不应直接依赖每个供应商协议。

### 为什么采用

将外部协议转换为统一的 BookPageDto，保留记录级数据供持久化校验，使第二供应商可在不改同步应用的前提下接入。

### 替代方案及取舍

直接在同步应用中按供应商分支解析，实现更少但协议细节扩散到业务层。

### 代价与适用边界

增加一个接口与映射层；MVP 仅有一个模拟实现，维护成本可控。仅在多供应商或协议差异明确时采用。

### 具体落点

ISupplierAdapter.FetchPage(supplierId, cursor) → BookPageDto；MVP 实现类 GutendexSimAdapter 读取 fixtures；pageId 由 supplierId 与 cursor 派生。

关联任务：TASK-01

## DEC-02 · Idempotent Receiver（页账本）

### 解决的问题

页提交后崩溃、陈旧游标重放或重试会导致同一页被重复计数。

### 为什么采用

以 (batch_id, page_id) 作为页账本主键，同一事务内写账本、书目与计数，冲突时返回已存结果，保证重放安全。

### 替代方案及取舍

仅依赖上游游标推进而不记账，实现简单但无法防止陈旧游标或并发重放造成重复计数。

### 代价与适用边界

每页多一行账本记录与一次插入；换取可证明的幂等与可审计性。适用于会累计计数的同步场景。

### 具体落点

sync_page_applies 主键 (batch_id, page_id)；INSERT ON CONFLICT DO NOTHING；冲突时读取已存 success_count 与 failed_count 返回。

关联任务：TASK-02

## DEC-03 · 批次状态机与租约

### 解决的问题

同一供应商不能并发同步，且进程崩溃后批次不能永久停留在 running。

### 为什么采用

用显式状态 running、paused、succeeded、partial_failed、failed 约束转换；running 由租约保护，过期后转为 paused，续跑通过条件更新认领批次。

### 替代方案及取舍

使用分布式锁或后台任务队列，能力更强，但对单体 MVP 引入额外组件，且不满足当前只需一个供应商的场景。

### 代价与适用边界

需要维护状态转换与租约检查；不依赖外部锁服务，单进程内规则清晰。多实例部署时需依赖数据库条件更新，本轮按单实例设计。

### 具体落点

sync_batches.status 与 lease_until；UPDATE ... WHERE status='paused' 认领续跑；部分唯一索引 (supplier_id) WHERE status='running'。

关联任务：TASK-02
