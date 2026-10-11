<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# API-02 · 启动或续跑供应商同步批次


**POST `/api/sync`**


后端模块：[MOD-01](Issue-16-Overview-Run-38128528526-MOD-01)；实现任务：TASK-02


权限：第一版同源内网演示，无登录；生产前需接入运营身份（待确认）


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
| supplierId | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "供应商 ID，如 gutendex-sim"} |
| resumeBatchId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 36, "format": "uuid", "description": "续跑已暂停批次时填写；新建同步为 null"} |


示例：


```json
{
  "supplierId": "gutendex-sim",
  "resumeBatchId": null
}
```


## 响应 200 · 批次已到终态（succeeded、partial_failed 或 failed）


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| batchId | string | 是 | 否 | {"minLength": 36, "maxLength": 36, "format": "uuid", "description": "批次 ID"} |
| supplierId | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "供应商 ID"} |
| status | string | 是 | 否 | {"enum": ["running", "paused", "succeeded", "partial_failed", "failed"], "description": "批次状态"} |
| pagesApplied | integer | 是 | 否 | {"minimum": 0, "maximum": 100000, "description": "已应用页数"} |
| successCount | integer | 是 | 否 | {"minimum": 0, "maximum": 100000000, "description": "成功入库书目数"} |
| failedCount | integer | 是 | 否 | {"minimum": 0, "maximum": 100000000, "description": "失败记录数"} |
| nextPageToken | string,null | 是 | 是 | {"maxLength": 512, "description": "下一页游标，终态为 null"} |
| errors | array | 是 | 否 | {"description": "记录级错误，最多返回 20 条"} |
| errors[] | object | 是 | 否 | {} |
| errors[].externalId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64, "description": "上游 ID，缺失时为 null"} |
| errors[].pageId | string | 是 | 否 | {"minLength": 1, "maxLength": 40, "description": "所属页 ID"} |
| errors[].reason | string | 是 | 否 | {"enum": ["MISSING_EXTERNAL_ID", "MISSING_TITLE"], "description": "错误原因"} |


示例：


```json
{
  "batchId": "3f2b8c1e-6a4d-4b7e-9c1a-2d5e8f9a0b11",
  "supplierId": "gutendex-sim",
  "status": "partial_failed",
  "pagesApplied": 1,
  "successCount": 2,
  "failedCount": 1,
  "nextPageToken": null,
  "errors": [
    {
      "externalId": null,
      "pageId": "pg_3f9a1c2b7d4e5f60",
      "reason": "MISSING_EXTERNAL_ID"
    }
  ]
}
```


## 响应 400 · 请求体校验失败


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "错误码"} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "中文提示"} |
| batchId | string,null | 是 | 是 | {"maxLength": 36, "description": "关联批次 ID"} |


示例：


```json
{
  "code": "VALIDATION_FAILED",
  "message": "supplierId 不能为空",
  "batchId": null
}
```


## 响应 404 · 供应商不存在或未启用


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "错误码"} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "中文提示"} |
| batchId | string,null | 是 | 是 | {"maxLength": 36, "description": "关联批次 ID"} |


示例：


```json
{
  "code": "SUPPLIER_NOT_FOUND",
  "message": "供应商不存在或未启用",
  "batchId": null
}
```


## 响应 409 · 已有运行中或待续跑批次；BATCH_PAUSED 时需带 resumeBatchId 续跑


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "错误码，BATCH_RUNNING 或 BATCH_PAUSED"} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "中文提示"} |
| batchId | string,null | 是 | 是 | {"maxLength": 36, "description": "冲突批次 ID"} |


示例：


```json
{
  "code": "BATCH_PAUSED",
  "message": "该供应商有未完成批次，请续跑",
  "batchId": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b"
}
```


## 响应 502 · 上游重试耗尽，批次已暂停，可用 resumeBatchId 续跑


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "错误码"} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "中文提示"} |
| batchId | string,null | 是 | 是 | {"maxLength": 36, "description": "可续跑的批次 ID"} |


示例：


```json
{
  "code": "UPSTREAM_UNAVAILABLE",
  "message": "供应商暂不可用，已重试 3 次，可重试续跑",
  "batchId": "5e6f7a8b-9c0d-4e1f-8a2b-3c4d5e6f7a8b"
}
```