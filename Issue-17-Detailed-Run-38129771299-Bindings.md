<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# 页面操作与后端接口映射


## UI-01 · 页面加载读取供应商列表

调用 [API-01 · GET /api/suppliers](Issue-17-Detailed-Run-38129771299-API-01)；后端 [MOD-02](Issue-17-Detailed-Run-38129771299-MOD-02) / TASK-03；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
无请求参数。

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| items[].supplierId | SupplierSelect.options.value |
| items[].displayName | SupplierSelect.options.label |

加载：下拉显示「加载中…」，同步按钮禁用

成功：填充下拉并默认选中第一项，同步按钮启用

错误：下拉显示「供应商加载失败」，同步按钮保持禁用，提示刷新页面

## UI-01 · 点击同步按钮

调用 [API-02 · POST /api/sync](Issue-17-Detailed-Run-38129771299-API-02)；后端 [MOD-02](Issue-17-Detailed-Run-38129771299-MOD-02) / TASK-03；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
| body.supplierId | SupplierSelect.value |

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| batchId | state.batchId |
| status | BatchStatus.status |
| successCount | BatchStatus.successCount |
| failedCount | BatchStatus.failedCount |
| pagesApplied | BatchStatus.pagesApplied |
| hasMore | BatchStatus.hasMore |

加载：同步按钮禁用并显示「同步中…」，状态区显示加载文字

成功：更新批次状态与统计，调用 API-04 加载第一页书目

错误：400/404 显示 message；409 显示 BATCH_RUNNING 与 batchId 并允许查看状态；502 显示 UPSTREAM_UNAVAILABLE 与重试按钮，保留上一次书目

## UI-01 · 点击查看状态或刷新状态

调用 [API-03 · GET /api/batches/{batchId}](Issue-17-Detailed-Run-38129771299-API-03)；后端 [MOD-02](Issue-17-Detailed-Run-38129771299-MOD-02) / TASK-03；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
| path.batchId | state.batchId |

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| status | BatchStatus.status |
| successCount | BatchStatus.successCount |
| failedCount | BatchStatus.failedCount |
| pagesApplied | BatchStatus.pagesApplied |
| hasMore | BatchStatus.hasMore |
| updatedAt | BatchStatus.updatedAt |

加载：刷新按钮禁用，状态区显示「刷新中」

成功：更新统计与更新时间

错误：404 显示 BATCH_NOT_FOUND 文案，清空当前 batchId

## UI-01 · 书目分页切换

调用 [API-04 · GET /api/batches/{batchId}/books](Issue-17-Detailed-Run-38129771299-API-04)；后端 [MOD-02](Issue-17-Detailed-Run-38129771299-MOD-02) / TASK-02；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
| path.batchId | state.batchId |
| query.page | state.booksPage |
| query.pageSize | state.booksPageSize |

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| items[].externalId | BookTable.rows.externalId |
| items[].title | BookTable.rows.title |
| items[].authorName | BookTable.rows.authorName |
| items[].language | BookTable.rows.language |
| total | Pager.total |

加载：表格显示加载中，分页按钮禁用

成功：替换表格行并更新分页；items 为空时显示 empty 文案

错误：局部提示「书目加载失败」，保留上一页数据并允许重试

## UI-01 · 点击查看错误明细

调用 [API-05 · GET /api/batches/{batchId}/record-errors](Issue-17-Detailed-Run-38129771299-API-05)；后端 [MOD-02](Issue-17-Detailed-Run-38129771299-MOD-02) / TASK-02；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
| path.batchId | state.batchId |
| query.page | state.errorsPage |
| query.pageSize | state.errorsPageSize |

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| items[].rawIndex | ErrorList.rows.rawIndex |
| items[].errorCode | ErrorList.rows.errorCode |
| items[].message | ErrorList.rows.message |
| total | ErrorList.total |

加载：错误明细区域显示加载中

成功：展示错误列表；无错误时显示「无错误明细」

错误：显示「错误明细加载失败」并允许再次点击