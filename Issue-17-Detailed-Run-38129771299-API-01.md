<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# API-01 · 供应商列表


**GET `/api/suppliers`**


后端模块：[MOD-02](Issue-17-Detailed-Run-38129771299-MOD-02)；实现任务：TASK-03


权限：暂定：仅同源内网访问，无登录；待确认是否由网关承担认证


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


## 响应 200 · 供应商列表，只读配置


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| items | array | 是 | 否 | {} |
| items[] | object | 是 | 否 | {} |
| items[].supplierId | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| items[].displayName | string | 是 | 否 | {"minLength": 1, "maxLength": 100} |
| items[].mode | string | 是 | 否 | {"enum": ["simulated"]} |


示例：


```json
{
  "items": [
    {
      "supplierId": "gutendex-sim",
      "displayName": "Gutendex 模拟供应商",
      "mode": "simulated"
    }
  ]
}
```


## 响应 500 · 服务内部错误


| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"minLength": 1, "maxLength": 64} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 200} |
| batchId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 64} |


示例：


```json
{
  "code": "INTERNAL_ERROR",
  "message": "服务暂不可用，请稍后重试",
  "batchId": null
}
```