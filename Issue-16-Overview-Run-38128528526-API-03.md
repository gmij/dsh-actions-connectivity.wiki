<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# API-03 · 查询批次摘要


**GET `/api/batches/{batchId}`**


后端模块：[MOD-01](Issue-16-Overview-Run-38128528526-MOD-01)；实现任务：TASK-02


权限：第一版同源内网演示，无登录；生产前需接入运营身份（待确认）


## 路径参数


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| batchId | string | 是 | 否 | {"minLength": 36, "maxLength": 36, "format": "uuid", "description": "批次 ID"} |


示例：


```json
{
  "batchId": "3f2b8c1e-6a4d-4b7e-9c1a-2d5e8f9a0b11"
}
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


示例：


```json
null
```


## 响应 200 · 批次摘要，结构与 API-02 的 200 相同


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| batchId | string | 是 | 否 | {"minLength": 36, "maxLength": 36, "format": "uuid", "description": "批次 ID"} |
| supplierId | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "供应商 ID"} |
| status | string | 是 | 否 | {"enum": ["running", "paused", "succeeded", "partial_failed", "failed"], "description": "批次状态"} |
| pagesApplied | integer | 是 | 否 | {"minimum": 0, "maximum": 100000, "description": "已应用页数"} |
| successCount | integer | 是 | 否 | {"minimum": 0, "maximum": 100000000, "description": "成功入库书目数"} |
| failedCount | integer | 是 | 否 | {"minimum": 0, "maximum": 100000000, "description": "失败记录数"} |
| nextPageToken | string,null | 是 | 是 | {"maxLength": 512, "description": "下一页游标"} |
| errors | array | 是 | 否 | {"description": "记录级错误，最多 20 条"} |
| errors[] | object | 是 | 否 | {} |
| errors[].externalId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64, "description": "上游 ID，缺失为 null"} |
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


## 响应 404 · 批次不存在


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "错误码"} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "中文提示"} |
| batchId | string,null | 是 | 是 | {"maxLength": 36, "description": "请求的批次 ID"} |


示例：


```json
{
  "code": "BATCH_NOT_FOUND",
  "message": "批次不存在",
  "batchId": "3f2b8c1e-6a4d-4b7e-9c1a-2d5e8f9a0b11"
}
```


## 响应 500 · 服务内部错误


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "错误码"} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "中文提示"} |
| batchId | string,null | 是 | 是 | {"maxLength": 36, "description": "关联批次 ID"} |


示例：


```json
{
  "code": "INTERNAL_ERROR",
  "message": "服务暂不可用，请稍后重试",
  "batchId": null
}
```