<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38127289558) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38127289558](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127289558)

# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

模拟 Gutendex 页协议字段与统一书目 DTO 不一致，同步应用不应依赖外部协议细节。

### 为什么采用

适配器隔离外部协议与字段命名，同步应用只消费 BookPageDto；未来第二供应商可新增适配器而不修改同步编排。

### 替代方案及取舍

在同步服务中直接解析模拟 JSON。较简单，但字段转换与协议异常分散到应用层，后续扩展时难以维护。

### 代价与适用边界

增加一层接口与 DTO，MVP 只有一个实现，维护成本略增；但保证协议细节集中在 MOD-01。仅在存在多协议或需替换数据源时使用。

### 具体落点

ISupplierAdapter.FetchPageAsync(SupplierPageRequest) 返回 BookPageDto；SimulatedGutendexAdapter 读取固定 fixture 文件，实现 pageId 派生与记录归一化。

关联任务：TASK-01

## DEC-02 · Idempotent Receiver（页级幂等键 + 同事务计数）

### 解决的问题

网络重放、崩溃续跑可能导致同一页被重复应用，造成书目或批次计数重复累计。

### 为什么采用

以 (batchId, pageId) 作为页唯一键，在与书目 upsert 同一事务中写入页记录并累计批次计数，重放时直接返回已存计数，既幂等又保证原子性。

### 替代方案及取舍

仅依赖书目 upsert 的幂等而不记录页。书目可幂等，但批次累计计数无法区分重放，会重复累计失败与成功数。

### 代价与适用边界

每页多一张表与一次插入；页事务需要行锁。适用于需要精确计数与断点续跑的同步场景。

### 具体落点

batch_pages 主键 (batch_id, page_id)；PageApplier.ApplyPage 在 FOR UPDATE 锁定批次行后检查页记录，存在则返回快照。

关联任务：TASK-03

## DEC-03 · State Machine（批次状态机）

### 解决的问题

批次需要在 running、succeeded、partial_failed、failed 之间明确迁移，并防止终态被重新打开或重复累计。

### 为什么采用

将状态迁移集中在持久化层与编排层的明确规则中，终态不可回退，末页才判定终态，便于测试与界面展示。

### 替代方案及取舍

用布尔字段 isFinished 与失败计数拼接判断。实现简单，但状态含义分散，难以表达 failed 与 partial_failed 的区别。

### 代价与适用边界

需要编写迁移规则与测试矩阵；收益是界面和集成验收的状态一致。

### 具体落点

sync_batches.status 检查约束；OpenOrResume 只续跑 running；ApplyPage 在 has_more=false 时按累计计数设定终态；FailBatch 仅作用于 running。

关联任务：TASK-02、TASK-03
