<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# 设计决策与模式选择

## DEC-01 · Adapter（端口适配器）

### 解决的问题

供应商协议字段不一致，后续需扩展第二供应商，不能让同步编排直接解析供应商 JSON。

### 为什么采用

ISupplierAdapter 把外部结构映射为统一 BookPageDto，隔离协议细节；MOD-02 只依赖统一 DTO。第一版只有一个实现，但接口形状已满足后续扩展。

### 替代方案及取舍

在同步服务内以 if/else 解析每个供应商：类更少，但协议逻辑散落在编排与持久化代码中，难以单独测试。

### 代价与适用边界

增加一个接口与一个实现的维护成本；当前收益主要在后续扩展与测试隔离。

### 具体落点

ISupplierAdapter.FetchPage(supplierId, requestCursor)；GutendexSimAdapter 实现；BookPageDto、BookRecordDto 为统一 DTO。

关联任务：TASK-01

## DEC-02 · 幂等页提交（唯一键去重 + 短事务）

### 解决的问题

页提交后崩溃、并发重放与网络重试可能导致同一页被重复计数。

### 为什么采用

以 (batch_id, page_id) 唯一键作为幂等门，页记录插入与计数更新同一事务提交，保证计数与页记录一致。

### 替代方案及取舍

仅依赖应用内去重集合：进程重启即失效，且无法防并发。

### 代价与适用边界

每页写入多行，需控制单页大小；需要 ON CONFLICT 处理。

### 具体落点

PageCommitter.CommitPage 使用 INSERT ... ON CONFLICT (batch_id,page_id) DO NOTHING，冲突时读取已存计数。

关联任务：TASK-02

## DEC-03 · 单写者租约（Lease + 部分唯一索引）

### 解决的问题

同一供应商的两个同步请求可能同时推进同一批次，导致游标错乱与重复计数。

### 为什么采用

部分唯一索引保证同一供应商只有一个 running 批次；lease_owner 与 lease_until 支持崩溃后接管，页提交时校验租约所有权。

### 替代方案及取舍

应用内 Mutex：多实例或进程重启后失效；数据库建议锁（advisory lock）：可行，但恢复语义不如租约字段直观。

### 代价与适用边界

需维护租约续期与过期接管逻辑；过期时间需大于单页最长耗时。

### 具体落点

部分唯一索引 uq_batch_running；SELECT ... FOR UPDATE 锁批次行；租约 30 秒，页提交续期；lease_owner 不匹配返回 LEASE_LOST。

关联任务：TASK-02、TASK-03
