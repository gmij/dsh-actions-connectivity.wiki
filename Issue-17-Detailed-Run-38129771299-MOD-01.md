<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# MOD-01 · 供应商适配

职责：把模拟 Gutendex 页的元数据映射为统一 BookPageDto，供同步编排使用。

边界：只负责外部协议读取与映射；不访问数据库、不做记录合法性拒绝、不下载正文。

里程碑：MS-01

上游模块：无

## 模块整体设计

### 职责与边界
- 输入：supplierId 与 requestCursor，经 ISupplierAdapter 调用 GutendexSimAdapter。
- 输出：BookPageDto，包含 pageId、supplierId、requestCursor、hasMore、nextPageToken、records。
- 记录字段：externalId（id 转字符串，缺失为 null）、title（可为 null）、authorName（authors[0].name，可为 null）、language（languages[0]，可为 null）、rawIndex（results 下标）。

### 数据所有权
无持久化数据。夹具 page-1.json 与 page-2.json 由本模块拥有。

### 错误处理
整页无法解析（JSON 非法或 results 非数组）返回 UPSTREAM_PARSE_ERROR，不重试。单条记录缺字段不视为整页错误。

## 前端与界面设计

本模块无页面职责，由 MOD-03 承担同步管理页展示。
本模块不包含前端。页面中的供应商名称与模式由 MOD-02 的 API-01 提供。

## 后端设计

供应商协议读取与映射属于后端职责。

- 实现 ISupplierAdapter 与 GutendexSimAdapter。
- 超时 5 秒；对超时、网络错误、5xx 最多重试 2 次（共 3 次），退避固定 200ms、400ms；4xx 与解析错误不重试。
- 无数据库访问，无 HTTP 端点。
- 日志仅记录 supplierId、requestCursor、attempt、errorCode。

## 前后端与跨模块契约



[完整接口目录](Issue-17-Detailed-Run-38129771299-APIs) · [页面参数映射](Issue-17-Detailed-Run-38129771299-Bindings)

### 内部程序接口

内部接口：ISupplierAdapter.FetchPage(supplierId: string, requestCursor: string 或 null) → BookPageDto。
实现：GutendexSimAdapter 读取夹具；Simulation:FaultInjection 开启时按计数返回 503（仅测试环境）。
BookPageDto 字段以 TASK-01 输出为准。HTTP 契约不在本模块定义。

## 文档交付

- docs/sync/adapter-gutendex-sim.md：夹具格式、字段映射表、故障注入开关说明

验收：
- 按文档可以说明 page-1 的 3 条记录中哪一条会被标记为缺少 externalId（rawIndex=2）
- 文档字段映射与 TASK-01 输出一致

## 模块内任务

- TASK-01：模拟 Gutendex 页读取与记录映射；backend；MS-01

# 任务输入输出与执行契约

## TASK-01 · 模拟 Gutendex 页读取与记录映射

读取夹具或模拟页，映射为 BookPageDto，保留记录级缺失字段，不因单条记录缺失而拒绝整页。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| rawPage | GutendexPageJson | 外部：模拟 Gutendex 夹具 page-1.json 或 page-2.json，仅使用 results 与 next 字段 | True | results 必须为数组；JSON 非法或 results 非数组则返回 UPSTREAM_PARSE_ERROR |
| supplierConfig | SupplierConfig | 外部：appsettings Suppliers 配置节 | True | supplierId 非空；Mode 为 simulated |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| bookPage | BookPageDto | TASK-02 页提交；TASK-03 分页循环 | pageId 按 supplierId 与 requestCursor 稳定派生；hasMore、nextPageToken、requestCursor 原样携带；记录缺 id 时 externalId 为 null 且记录保留 |

### 处理步骤

1. 在 GutendexSimAdapter 中根据 supplierId 与 requestCursor 选择夹具页：null 对应 page-1，cursor-p2 对应 page-2
2. 解析 JSON，逐条映射 results：externalId=id 字符串或 null；title 原样或 null；authorName=authors[0].name 或 null；language=languages[0] 或 null；rawIndex=数组下标
3. 按派生规则计算 pageId：'p_' + SHA-256(supplierId + '|' + (requestCursor 或空串)) 前 32 位小写十六进制
4. hasMore=next 非空；nextPageToken 为 page-1 的 cursor-p2，page-2 为 null
5. 返回 BookPageDto，不做 externalId 或 title 合法性拒绝

### 验收条件

1. page-1 映射得到 3 条 records，rawIndex=2 的 externalId 为 null，另外两条 externalId 为 1342 与 84
2. 同一 supplierId 与游标的 pageId 稳定，不随调用次数变化
3. 无 externalId 的记录不会导致整页失败

### 测试场景

1. 单元：page-1 映射后 records 长度为 3，rawIndex=2 的 externalId 为 null
2. 单元：相同 supplierId 与 cursor 两次映射 pageId 相同
3. 单元：results 非数组返回 UPSTREAM_PARSE_ERROR
4. 单元：故障注入前两次 503、第三次成功时适配器共调用 3 次

### 异常、重试与幂等

- 场景：上游超时、网络错误或 5xx；行为：适配器内重试；三次均失败后抛出 UPSTREAM_UNAVAILABLE 给 TASK-03；重试：最多 2 次重试（共 3 次），超时 5 秒，退避固定 200ms、400ms；幂等：读取操作无副作用；同一 requestCursor 返回同一 pageId 与 records
- 场景：夹具 JSON 非法或 results 非数组；行为：抛出 UPSTREAM_PARSE_ERROR，不产生部分 BookPageDto；重试：不重试；幂等：同一输入每次返回相同错误
- 场景：单条记录缺少 id；行为：该条 externalId=null 并保留，交由 TASK-02 校验为 MISSING_EXTERNAL_ID；重试：不适用；幂等：映射结果稳定

设计决策：DEC-01


# 设计决策与模式选择

## DEC-01 · Adapter（端口适配器）

### 解决的问题

供应商协议字段不一致，后续需扩展第二供应商，不能让同步编排直接解析供应商 JSON。

### 为什么采用

ISupplierAdapter 把外部结构映射为统一 BookPageDto，隔离协议细节；MOD-02 只依赖统一 DTO。第一版只有一个实现，但接口形状已满足后续扩展。

### 替代方案及取舍

在同步服务内以 if/else 解析每个供应商：类更少，但协议逻辑散落在编排与持久化代码中，难以单独测试。

### 代价与适用边界

增加一个接口与一个实现的维护成本；当前收益主要在后续扩展与测试隔离。

### 具体落点

ISupplierAdapter.FetchPage(supplierId, requestCursor)；GutendexSimAdapter 实现；BookPageDto、BookRecordDto 为统一 DTO。

关联任务：TASK-01
