<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# API-05 · 批次记录错误分页


**GET `/api/batches/{batchId}/record-errors`**


后端模块：[MOD-02](Issue-17-Detailed-Run-38129771299-MOD-02)；实现任务：TASK-02


权限：暂定：仅同源内网访问，无登录；待确认


## 路径参数


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| batchId | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |


示例：


```json
{
  "batchId": "bat_4f1c9a2e7b3d4e5f8a6b0c1d2e3f4a5b"
}
```


## 查询参数


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| page | integer | 是 | 否 | {"minimum": 1} |
| pageSize | integer | 是 | 否 | {"minimum": 1, "maximum": 50} |


示例：


```json
{
  "page": 1,
  "pageSize": 20
}
```


## 请求体


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|


示例：


```json
null
```


## 响应 200 · 本批次记录级错误列表


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| items | array | 是 | 否 | {} |
| items[] | object | 是 | 否 | {} |
| items[].rawIndex | integer | 是 | 否 | {"minimum": 0} |
| items[].pageId | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| items[].errorCode | string | 是 | 否 | {"enum": ["MISSING_EXTERNAL_ID", "INVALID_TITLE"]} |
| items[].message | string | 是 | 否 | {"minLength": 1, "maxLength": 200} |
| page | integer | 是 | 否 | {"minimum": 1} |
| pageSize | integer | 是 | 否 | {"minimum": 1, "maximum": 50} |
| total | integer | 是 | 否 | {"minimum": 0} |


示例：


```json
{
  "items": [
    {
      "rawIndex": 2,
      "pageId": "p_9f3a0c1d2e4b5a6f7c8d9e0f1a2b3c4d",
      "errorCode": "MISSING_EXTERNAL_ID",
      "message": "缺少 externalId，已跳过入库"
    }
  ],
  "page": 1,
  "pageSize": 20,
  "total": 1
}
```


## 响应 400 · 分页参数非法


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200} |
| batchId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64} |


示例：


```json
{
  "code": "VALIDATION_FAILED",
  "message": "page 必须为正整数",
  "batchId": null
}
```


## 响应 404 · 批次不存在


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200} |
| batchId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64} |


示例：


```json
{
  "code": "BATCH_NOT_FOUND",
  "message": "批次不存在",
  "batchId": null
}
```