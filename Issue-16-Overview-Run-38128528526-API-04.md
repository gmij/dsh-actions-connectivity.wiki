<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# API-04 · 按批次分页查询书目


**GET `/api/books`**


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
| batchId | string | 是 | 否 | {"minLength": 36, "maxLength": 36, "format": "uuid", "description": "批次 ID"} |
| limit | integer | 是 | 否 | {"minimum": 1, "maximum": 100, "description": "每页条数"} |
| offset | integer | 是 | 否 | {"minimum": 0, "maximum": 100000000, "description": "偏移量"} |


示例：


```json
{
  "batchId": "3f2b8c1e-6a4d-4b7e-9c1a-2d5e8f9a0b11",
  "limit": 50,
  "offset": 0
}
```


## 请求体


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|


示例：


```json
null
```


## 响应 200 · 该批次成功入库的书目


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| total | integer | 是 | 否 | {"minimum": 0, "maximum": 100000000, "description": "该批次书目总数"} |
| items | array | 是 | 否 | {"description": "书目列表"} |
| items[] | object | 是 | 否 | {} |
| items[].externalId | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "上游 ID"} |
| items[].title | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "书名"} |
| items[].authors | array | 是 | 否 | {"description": "作者列表，可为空数组"} |
| items[].authors[] | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "作者名"} |
| items[].language | string | 是 | 否 | {"minLength": 2, "maxLength": 8, "description": "语言代码"} |
| items[].supplierId | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "供应商 ID"} |
| items[].pageId | string | 是 | 否 | {"minLength": 1, "maxLength": 40, "description": "来源页 ID"} |


示例：


```json
{
  "total": 2,
  "items": [
    {
      "externalId": "1342",
      "title": "Pride and Prejudice",
      "authors": [
        "Austen, Jane"
      ],
      "language": "en",
      "supplierId": "gutendex-sim",
      "pageId": "pg_3f9a1c2b7d4e5f60"
    },
    {
      "externalId": "84",
      "title": "Frankenstein; Or, The Modern Prometheus",
      "authors": [
        "Shelley, Mary Wollstonecraft"
      ],
      "language": "en",
      "supplierId": "gutendex-sim",
      "pageId": "pg_3f9a1c2b7d4e5f60"
    }
  ]
}
```


## 响应 400 · 查询参数不合法


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "错误码"} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "中文提示"} |
| batchId | string,null | 是 | 是 | {"maxLength": 36, "description": "关联批次 ID"} |


示例：


```json
{
  "code": "VALIDATION_FAILED",
  "message": "limit 必须在 1 到 100 之间",
  "batchId": null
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