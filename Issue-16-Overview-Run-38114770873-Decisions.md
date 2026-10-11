<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38114770873) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38114770873](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38114770873)

# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

不同书目供应商的分页响应、字段命名和分页终止条件不同，若直接在同步流程中处理会把协议差异污染业务编排层。

### 为什么采用

题目已明确未来会接第二家协议不同的供应商，因此需要把原始协议转换为统一的内部 DTO；Adapter 能在不改变同步主流程的前提下隔离差异。

### 替代方案及取舍

更简单的替代方案是每个供应商直接实现统一的读取接口（例如 ISupplierReader），由同步服务直接消费；但随着供应商数量增长，这种方式会让同步主流程承担更多映射分支。

### 代价与适用边界

增加一层映射与接口会带来少量样板代码和维护成本，但换来供应商接入与协议变更时的局部修改；适用边界是供应商协议确实存在差异且预计会新增。

### 具体落点

在供应商集成模块中定义 ISupplierAdapter，将 Gutendex 原始分页响应映射为 SupplierPageDto / SupplierBookDto，同步编排层只依赖统一 DTO，不直接解析供应商原始 JSON。

关联任务：TASK-02

## DEC-02 · Strategy

### 解决的问题

不同供应商的分页终止条件与下一页表示方式可能不同（页码、游标、空页结束等），需要将“如何继续分页”的决策从编排中分离。

### 为什么采用

Strategy 适合承载“下一页如何计算/是否继续”的可变算法，使同步循环只依赖统一的分页决策接口。

### 替代方案及取舍

更简单的替代方案是把分页终止逻辑直接写在同步服务里，并在每个供应商分支中判断；但这会导致同步服务随着供应商增加而膨胀。

### 代价与适用边界

Strategy 引入额外对象和配置解析，但能把分页规则与供应商协议变化局部化；适用边界是分页规则差异会影响同步循环而不仅是字段映射。

### 具体落点

在 Catalog Sync Module 中定义分页决策接口（如 IPageContinuationPolicy），由 GutendexPolicy、FutureSupplierPolicy 实现，SyncBatchOrchestrator 仅调用该策略判断是否拉取下一页。

关联任务：TASK-03
