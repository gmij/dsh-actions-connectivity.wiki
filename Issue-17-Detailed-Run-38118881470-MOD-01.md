<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

# MOD-01 · 供应商适配

职责：把模拟 Gutendex 供应商页转换为内部 BookPageDto，隔离供应商协议细节。

边界：只负责协议解析、字段映射与数据键派生信号输出；不做记录级拒绝、不落库、不访问真实供应商、不下载正文。

里程碑：MS-01

上游模块：无

## 模块整体设计

## 模块定位
MOD-01 是同步链路的入口适配层。它接收同步应用构造的 SupplierPageRequest，从 fixtures/gutendex-mock/{FixtureSet}/ 读取页面 JSON，返回 BookPageDto。

## 内部结构（拟定）
- ISupplierAdapter：FetchPageAsync(SupplierPageRequest) 返回 BookPageDto。
- GutendexMockAdapter：实现上述接口，按 FixtureSet 与页码定位文件；页码由 cursor 映射（空游标为第 1 页，cursor 为字符串形式页码）。
- FixtureLoader：读取与校验 JSON，文件缺失时抛出 SupplierUnavailableException 供 MOD-02 计入抓取尝试。
- GutendexRecordMapper：id→externalId（数字转字符串，缺失则为 null）；authors[].name→authors；languages[0]→language；title 原样。

## 数据键与信号
- pageId 由 MOD-02 在调用前派生并随请求传入，本模块仅回传；本模块不计算 pageId（避免双方规则不一致）。Hmm：为保证单一来源，pageId 的派生规则固定由 MOD-02 实现，BookPageDto 回传。
- hasMore = next 不为空；nextPageToken = next 中 page 查询参数的字符串值，否则 null。
- 记录级缺失（如缺少 id）保留为 externalId=null，并保留 recordIndex，供持久化校验。

## 前后端
- 前端：不适用，界面由 MOD-03 承担。
- 后端：适用。无 HTTP 端点，只提供进程内接口。

## 失败与重试
- 文件缺失或 JSON 结构非法：抛 SupplierUnavailableException（不可重试的结构错误使用 SupplierPayloadException，由 MOD-02 直接将批次置 failed 并标 SUPPLIER_PAYLOAD_INVALID）。
- 本模块不做重试；3 次尝试上限由 MOD-02 统一执行。

## 测试与配置
- 配置键 Suppliers:GutendexMock:FixtureSet，取值 mixed-3（单页 3 条，2 合法 1 缺 id，hasMore=false）、two-page（用于续跑）、fault-first-page-2（前 3 次抓取抛 503）。
- 单元测试覆盖：缺 id 映射为 null、hasMore 与 nextPageToken 的派生、非法 JSON 报错。

## 前端与界面设计

页面由 MOD-03 承担；本模块仅为进程内适配器。
本模块无前端职责。页面对适配器的影响仅通过 MOD-02 API 间接体现（书目与批次状态）。

## 后端设计

拥有供应商协议解析与映射的后端职责。

## 后端设计
- 类：GutendexMockAdapter、FixtureLoader、GutendexRecordMapper，注册为 Scoped（或 Singleton，无状态）。
- 无 HTTP 端点，无数据库访问。
- 日志：仅记录 supplierId、batchId、pageId、recordCount、耗时；不记录原始 JSON 内容。
- 配置校验：启动时检查 FixtureSet 是否存在对应目录，不存在则启动失败。
- 并发：无共享可变状态，允许并发调用（MS-01 实际为单批次串行）。

## 前后端与跨模块契约

进程内接口：
- ISupplierAdapter.FetchPageAsync(SupplierPageRequest request) → Task<BookPageDto>

SupplierPageRequest（由 MOD-02 构造）：
- supplierId: string，必填，例如 gutendex-mock
- batchId: string(uuid)，必填
- cursor: string 可空，首页为 null
- pageId: string(32)，必填，由 MOD-02 派生后传入，本模块原样回传

BookPageDto（返回）：
- supplierId: string
- batchId: string
- pageId: string
- requestCursor: string 可空
- records: BookRecordDto[]，可为空数组但不可为 null
- hasMore: bool
- nextPageToken: string 可空；hasMore=false 时必须为 null

BookRecordDto：
- recordIndex: int，从 0 开始
- externalId: string 可空
- title: string 可空
- authors: string[]，无作者时为空数组
- language: string 可空

异常：SupplierUnavailableException（可重试）、SupplierPayloadException（不可重试）。

## 文档交付

- docs/adapters/gutendex-mock.md：模拟供应商字段映射表、FixtureSet 取值含义、缺 id 记录如何表示、如何新增模拟数据集。

验收：
- 读者按文档可解释 id 缺失记录在 BookPageDto 中的形态，且能说明 mixed-3 的记录分布。
- 文档明确声明不访问真实供应商、不下载正文。

## 模块内任务

- TASK-01：实现模拟 Gutendex 供应商适配器；backend；MS-01

# 任务输入输出与执行契约

## TASK-01 · 实现模拟 Gutendex 供应商适配器

将 FixtureSet 中的模拟供应商页转换为 BookPageDto，保留记录级缺失字段，不在适配器拒绝记录。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| request | SupplierPageRequest | 本任务包装请求：由 MOD-02 同步应用构造，字段 supplierId/batchId/cursor/pageId；为外部输入，不是上游任务输出 | True | supplierId 非空且为 gutendex-mock；batchId 为 uuid；cursor 可空且若非空须为正整数字符串；pageId 为 32 位小写十六进制 |
| fixtures | FixtureFileSet | 仓库文件 fixtures/gutendex-mock/{FixtureSet}/page-{n}.json（外部设计基线，非运行时 DTO） | True | FixtureSet 目录存在；每个页文件是合法 JSON 且含 results 数组与 next 字段 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| bookPage | BookPageDto | TASK-02 同步应用与页事务 | 回传 supplierId/batchId/pageId/requestCursor；records 保留 recordIndex 与可空 externalId；hasMore 与 nextPageToken 依 next 派生；hasMore=false 时 nextPageToken 为 null |

### 处理步骤

1. 在 MOD-01 中新增 ISupplierAdapter 与 SupplierPageRequest/BookPageDto/BookRecordDto 类型，并与 DEC-01 的 Adapter 实现一致
2. 在 GutendexMockAdapter.FetchPageAsync 中依据 cursor 计算页码：cursor 为空则 1，否则解析整数；定位 fixtures/gutendex-mock/{FixtureSet}/page-{n}.json，不存在则抛 SupplierUnavailableException
3. 用 GutendexRecordMapper 将 results 转为 BookRecordDto：recordIndex 为数组下标；id 数字转字符串，缺失则 externalId=null；title 原样；authors 取 name 数组；languages[0] 作为 language
4. 依据 next 派生：next 为空则 hasMore=false、nextPageToken=null；否则 hasMore=true，nextPageToken 为 next 查询参数 page 的字符串值
5. 将 request 中的 supplierId、batchId、pageId、cursor 原样回填到 BookPageDto（requestCursor=cursor）
6. JSON 结构非法（缺 results 或 results 非数组）则抛 SupplierPayloadException，不做部分映射

### 验收条件

1. mixed-3 第 1 页返回 3 条记录，recordIndex 为 0、1、2；其中 1 条 externalId 为 null，其余 2 条为非空字符串
2. mixed-3 中 hasMore=false 且 nextPageToken=null
3. two-page 第 1 页返回 hasMore=true 且 nextPageToken="2"

### 测试场景

1. 单元：mixed-3 页映射后 records.Count=3，且缺失 id 的记录 externalId 为 null
2. 单元：two-page 第 1 页 nextPageToken 为 "2"，末页为 null
3. 单元：页文件缺失抛 SupplierUnavailableException
4. 单元：非法 JSON 抛 SupplierPayloadException 且不返回部分记录

### 异常、重试与幂等

- 场景：页文件缺失或 FixtureSet 不存在；行为：抛 SupplierUnavailableException，由 TASK-02 计入抓取尝试；重试：本任务不重试；MOD-02 固定最多 3 次尝试，间隔 1 秒、2 秒；幂等：读取只读，多次调用结果一致
- 场景：记录缺少 id 或 title；行为：映射为 externalId=null 或 title=null，仍放入 records，由 TASK-02 的持久化校验计为失败；重试：不重试，属于确定性数据问题；幂等：同一文件多次映射结果逐字段相同
- 场景：JSON 结构非法；行为：抛 SupplierPayloadException，TASK-02 将批次置为 failed 且 error_code=SUPPLIER_PAYLOAD_INVALID；重试：不重试；幂等：同一文件重复调用抛出相同异常

设计决策：DEC-01


# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

Gutendex 模拟数据的字段（id、authors、languages、next）与内部书目契约不一致，且后续需要接入第二供应商，协议细节不能扩散到同步应用。

### 为什么采用

通过 IsupplierAdapter 把供应商协议隔离在 MOD-01，同步应用只依赖 BookPageDto，协议变化只影响适配器。

### 替代方案及取舍

同步服务直接解析供应商 JSON。实现更少，但字段转换分散在服务中，第二供应商接入时必然复制分支逻辑。

### 代价与适用边界

增加接口与 DTO 映射代码，对 MS-01 单供应商略显繁琐；只在供应商协议需隔离时使用，不对持久化层使用。

### 具体落点

ISupplierAdapter.FetchPageAsync(SupplierPageRequest) 返回 BookPageDto；GutendexMockAdapter 读取 fixtures/gutendex-mock/{FixtureSet}/page-{n}.json；记录级字段保持可空，不在适配器拒绝记录。

关联任务：TASK-01
