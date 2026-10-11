<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# API-01 · 查询启用的供应商列表


**GET `/api/suppliers`**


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


示例：


```json
null
```


## 响应 200 · 启用供应商列表，按 id 升序


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| items | array | 是 | 否 | {"description": "启用的供应商，MVP 中仅包含 gutendex-sim"} |
| items[] | object | 是 | 否 | {} |
| items[].id | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "供应商 ID"} |
| items[].name | string | 是 | 否 | {"minLength": 1, "maxLength": 120, "description": "展示名称"} |
| items[].mode | string | 是 | 否 | {"enum": ["simulated"], "description": "MVP 仅支持模拟模式"} |
| items[].enabled | boolean | 是 | 否 | {"description": "是否启用"} |


示例：


```json
{
  "items": [
    {
      "id": "gutendex-sim",
      "name": "Gutendex 模拟供应商",
      "mode": "simulated",
      "enabled": true
    }
  ]
}
```


## 响应 500 · 服务内部错误


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64, "description": "错误码"} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200, "description": "面向运营的中文提示"} |
| batchId | string,null | 是 | 是 | {"maxLength": 36, "description": "关联批次 ID，无则为 null"} |


示例：


```json
{
  "code": "INTERNAL_ERROR",
  "message": "服务暂不可用，请稍后重试",
  "batchId": null
}
```