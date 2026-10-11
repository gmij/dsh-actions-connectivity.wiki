<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# API-02 · 启动或恢复供应商同步


**POST `/api/sync`**


后端模块：[MOD-02](Issue-17-Detailed-Run-38129771299-MOD-02)；实现任务：TASK-03


权限：暂定：仅同源内网访问，无登录；待确认


## 路径参数


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|


示例：


```json
{}
```


## 查询参数


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|


示例：


```json
{}
```


## 请求体


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| supplierId | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |


示例：


```json
{
  "supplierId": "gutendex-sim"
}
```


## 响应 200 · 同步完成或本次已推进到终态；计数来自批次行


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| batchId | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| supplierId | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| status | string | 是 | 否 | {"enum": ["running", "succeeded", "partial_failed", "failed"]} |
| pagesApplied | integer | 是 | 否 | {"minimum": 0} |
| successCount | integer | 是 | 否 | {"minimum": 0} |
| failedCount | integer | 是 | 否 | {"minimum": 0} |
| hasMore | boolean | 是 | 否 | {} |
| lastPageId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64} |
| updatedAt | string | 是 | 否 | {"format": "date-time"} |


示例：


```json
{
  "batchId": "bat_4f1c9a2e7b3d4e5f8a6b0c1d2e3f4a5b",
  "supplierId": "gutendex-sim",
  "status": "partial_failed",
  "pagesApplied": 2,
  "successCount": 2,
  "failedCount": 1,
  "hasMore": false,
  "lastPageId": "p_1c7e5b2d9a4f40e8b6d3c2a1f0e9d8c7",
  "updatedAt": "2026-10-11T09:00:00Z"
}
```


## 响应 400 · 请求体校验失败


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200} |
| batchId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64} |


示例：


```json
{
  "code": "VALIDATION_FAILED",
  "message": "supplierId 必填",
  "batchId": null
}
```


## 响应 404 · 供应商不存在于配置


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200} |
| batchId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64} |


示例：


```json
{
  "code": "SUPPLIER_NOT_FOUND",
  "message": "供应商不存在",
  "batchId": null
}
```


## 响应 409 · 同一供应商已有租约有效的运行批次


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200} |
| batchId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64} |


示例：


```json
{
  "code": "BATCH_RUNNING",
  "message": "该供应商已有同步正在进行",
  "batchId": "bat_4f1c9a2e7b3d4e5f8a6b0c1d2e3f4a5b"
}
```


## 响应 502 · 上游三次尝试失败（UPSTREAM_UNAVAILABLE），批次保持 running 可恢复；或达到页数上限（SYNC_PAGE_LIMIT），批次为 failed


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200} |
| batchId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64} |


示例：


```json
{
  "code": "UPSTREAM_UNAVAILABLE",
  "message": "供应商暂不可用，请重试",
  "batchId": "bat_4f1c9a2e7b3d4e5f8a6b0c1d2e3f4a5b"
}
```