<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# 页面操作与后端接口映射


## UI-01 · 页面加载填充供应商

调用 [API-01 · GET /api/suppliers](Issue-16-Overview-Run-38128528526-API-01)；后端 [MOD-01](Issue-16-Overview-Run-38128528526-MOD-01) / TASK-02；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
无请求参数。

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| items[].id | SupplierSelect.options[].value |
| items[].name | SupplierSelect.options[].label |

加载：供应商下拉显示加载中且同步按钮禁用

成功：默认选中第一个启用供应商，同步按钮可用

错误：下拉显示加载失败与重新加载按钮，不清空已有选项

## UI-01 · 点击同步按钮

调用 [API-02 · POST /api/sync](Issue-16-Overview-Run-38128528526-API-02)；后端 [MOD-01](Issue-16-Overview-Run-38128528526-MOD-01) / TASK-02；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
| body.supplierId | SupplierSelect.value |
| body.resumeBatchId | state.resumeBatchId（新建为 null） |

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| batchId | state.batchId |
| status | BatchStatusCard.badge |
| successCount | BatchStatusCard.successCount |
| failedCount | BatchStatusCard.failedCount |
| pagesApplied | BatchStatusCard.pagesApplied |
| errors[].externalId | ErrorDetailPanel.items[].externalId |
| errors[].reason | ErrorDetailPanel.items[].reasonText |

加载：同步按钮与重试按钮禁用，状态区显示同步中

成功：更新批次卡与错误明细，并调用 API-04 刷新书目列表，按钮恢复

错误：502 显示 message 与 batchId 并显示重试按钮；409 显示冲突提示；400 或 404 显示 message

## UI-01 · 点击重试按钮续跑

调用 [API-02 · POST /api/sync](Issue-16-Overview-Run-38128528526-API-02)；后端 [MOD-01](Issue-16-Overview-Run-38128528526-MOD-01) / TASK-02；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
| body.supplierId | SupplierSelect.value |
| body.resumeBatchId | state.batchId |

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| batchId | state.batchId |
| status | BatchStatusCard.badge |
| successCount | BatchStatusCard.successCount |
| failedCount | BatchStatusCard.failedCount |
| pagesApplied | BatchStatusCard.pagesApplied |
| errors[].externalId | ErrorDetailPanel.items[].externalId |

加载：重试按钮禁用并显示续跑中

成功：隐藏重试按钮，刷新批次卡与书目列表

错误：再次失败时保留当前 batchId 与计数，并保留重试按钮

## UI-01 · 带 batchId 打开页面恢复批次

调用 [API-03 · GET /api/batches/{batchId}](Issue-16-Overview-Run-38128528526-API-03)；后端 [MOD-01](Issue-16-Overview-Run-38128528526-MOD-01) / TASK-02；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
| path.batchId | URL.query.batchId |

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| status | BatchStatusCard.badge |
| successCount | BatchStatusCard.successCount |
| failedCount | BatchStatusCard.failedCount |
| pagesApplied | BatchStatusCard.pagesApplied |
| errors[].externalId | ErrorDetailPanel.items[].externalId |

加载：批次卡显示加载中

成功：批次卡与错误明细恢复到刷新前的状态

错误：404 时显示批次不存在并清除 batchId 参数

## UI-01 · 书目首屏与加载更多

调用 [API-04 · GET /api/books](Issue-16-Overview-Run-38128528526-API-04)；后端 [MOD-01](Issue-16-Overview-Run-38128528526-MOD-01) / TASK-02；成功响应 200。

### 请求赋值

| 后端参数 | 前端来源 |
|---|---|
| query.batchId | state.batchId |
| query.limit | constant.50 |
| query.offset | state.offset |

### 返回值消费

| 返回字段 | 前端控件或状态 |
|---|---|
| total | BookList.countText |
| items[].externalId | BookList.items[].externalId |
| items[].title | BookList.items[].title |
| items[].authors | BookList.items[].authors |
| items[].language | BookList.items[].language |
| items[].pageId | BookList.items[].pageIdShort |

加载：书目区域显示加载中，加载更多按钮禁用

成功：total 为 0 时显示空状态；否则追加列表并更新 offset

错误：显示书目加载失败与重试按钮，保留已加载列表