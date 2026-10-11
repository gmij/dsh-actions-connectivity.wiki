<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38127289558) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38127289558](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127289558)

# MOD-01 · 供应商适配（模拟 Gutendex）

职责：把模拟 Gutendex 供应商的分页元数据转换为统一的 BookPageDto，并保留记录级原始信息供持久化层校验。

边界：只负责协议读取、模拟器与归一化；不写数据库，不决定批次状态与终态，不提供 HTTP 接口，不下载正文，不访问真实供应商。

里程碑：MS-01

上游模块：无

## 模块整体设计

## 职责与边界
MOD-01 是 DEC-01 Adapter 的唯一实现模块。输入为 SupplierPageRequest（supplierId 与游标），输出为 BookPageDto（携带 pageId、hasMore、nextPageToken 与 records）。

## 数据
无持久化。内存 DTO：BookPageDto{supplierId, pageId, requestCursor, hasMore, nextPageToken, records[]}；BookRecord{index, externalId（可空）, title（可空）, authors（可空）, languages（可空）, downloadCount（可空）}。

## 模拟数据
仓库内固定文件 fixtures/gutendex/page1.json，包含 3 条记录，第 1、2 条有 id，第 3 条缺少 id；next 为 null。另有 multi_page_a.json 与 multi_page_b.json 供崩溃恢复场景使用。

## 行为
- 游标 null 表示首页；非 null 游标仅支持模拟器提供的固定游标值，否则视为协议错误。
- Supplier:Simulator:FailAttempts 为进程内计数，前 N 次抓取尝试抛出 UpstreamTransientError，用于集成失败验证。
- 记录缺少 id、空白 id 时 externalId 置 null，不抛异常，不拒绝整页。

## 错误与重试
- 瞬时错误（模拟超时、5xx 语义）：适配器内最多额外重试 2 次，固定间隔 300 毫秒，共最多 3 次尝试，仍失败抛出 UpstreamTransientError。
- 协议错误（未知游标、结构缺失 results 数组）：不重试，抛出 SupplierProtocolError。

## 幂等
相同游标与相同 fixture 版本得到相同 BookPageDto（pageId 与记录顺序稳定）。

## 前端
不适用：页面由 MOD-03 承担。

## 后端
适用。以接口形式注册到 DI 容器，生产环境配置选择模拟实现；未来真实适配器以新实现替换，不改变 BookPageDto。

## 前端与界面设计

本模块不产生用户界面，界面由 MOD-03 的 UI-01 承担。
不适用。前端只通过 MOD-02 的 HTTP 接口间接消费本模块结果。

## 后端设计

本模块承担供应商协议适配与模拟数据的服务端职责。

## 类与文件（拟定）
- Adapters/ISupplierAdapter.cs：接口与 DTO。
- Adapters/SimulatedGutendexAdapter.cs：读取 fixture、模拟失败计数、归一化记录、派生 pageId。
- Adapters/PageIdFactory.cs：pageId = supplierId + ":" + SHA-256(UTF-8(cursor ?? "")) 的前 32 位十六进制。

## 处理步骤
1. 校验 request.supplierId 非空；cursor 为 null 视为首页。
2. 检查模拟失败计数，若剩余失败次数大于 0 则递减并抛出瞬时错误进入重试逻辑。
3. 读取 fixture JSON，解析 results 数组；缺失则抛出 SupplierProtocolError。
4. 每条记录映射 externalId（trim，空白视为 null）、title、authors（作者名用分号连接）、languages、download_count；只读取元数据字段。
5. 计算 pageId，hasMore 取 next 是否非空，nextPageToken 取 next 原值。

## 数据与配置
无数据库访问。配置键见 interfaces_markdown。

## 可观测性
日志字段：supplierId、requestCursor 是否为空、记录数、耗时、重试次数；不输出外部原始 JSON。

## 前后端与跨模块契约

进程内接口（非 HTTP）：
- ISupplierAdapter.FetchPageAsync(SupplierPageRequest request, CancellationToken ct) → BookPageDto。
- SupplierPageRequest{supplierId: string 非空, cursor: string|null}。
- BookPageDto{supplierId: string, pageId: string 长度 40 左右的 supplierId:前缀加 32 位十六进制, requestCursor: string|null, hasMore: bool, nextPageToken: string|null, records: BookRecord[]}。
- BookRecord{index: int 从 0 开始, externalId: string|null, title: string|null, authors: string|null, languages: string|null, downloadCount: int|null}。
- 异常：UpstreamTransientError（可重试类，已耗尽重试）；SupplierProtocolError（不可重试）。
配置：Supplier:Simulator:FixturePath（string）、Supplier:Simulator:FailAttempts（int，默认 0，仅测试环境使用）。

## 文档交付

- docs/adapter-simulator.md：模拟供应商的 fixture 位置、字段映射表、失败计数配置、如何新增模拟页

验收：
- 按文档可以找到 fixtures/gutendex/page1.json 并解释其中 3 条记录的 externalId 差异
- 文档中的失败计数配置说明与代码配置键一致

## 模块内任务

- TASK-01：模拟供应商适配器与页归一化；backend；MS-01

# 任务输入输出与执行契约

## TASK-01 · 模拟供应商适配器与页归一化

实现 SimulatedGutendexAdapter，把固定模拟页转换为 BookPageDto，保留记录级缺失数据，不整页拒绝。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| pageRequest | SupplierPageRequest | 本设计拟定的跨模块接口基线（由 MOD-02 编排调用时构造，非本任务上游运行时输出）：supplierId 字符串与 cursor 字符串或 null | True | supplierId 非空；cursor 为 null 表示首页；非 null 时必须为模拟器已知游标，否则协议错误 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| bookPage | BookPageDto | TASK-02 同步编排的分页调用结果 | 包含 supplierId、pageId、requestCursor、hasMore、nextPageToken 与按原始顺序的 records；记录缺少 id 时 externalId 为 null 而不是丢弃 |

### 处理步骤

1. 校验 pageRequest.supplierId 非空，计算 requestCursor（null 或字符串）
2. 若 Supplier:Simulator:FailAttempts 剩余次数大于 0，则递减并抛出 UpstreamTransientError，进入固定重试逻辑
3. 读取 Supplier:Simulator:FixturePath 指向的 JSON，解析 results 数组；缺失则抛出 SupplierProtocolError
4. 对每条记录生成 BookRecord：index 从 0 递增；externalId 取 id 的字符串形式并 trim，空白置 null；title、authors（作者名用分号连接）、languages、download_count 按字段名映射，缺失为 null；不读取正文字段
5. 使用 PageIdFactory：pageId = supplierId + ":" + 十六进制 SHA-256(UTF-8(requestCursor ?? 空串)) 的前 32 位
6. hasMore 取 next 是否非空，nextPageToken 取 next 原值，组装 BookPageDto 返回

### 验收条件

1. 对 fixtures/gutendex/page1.json 调用首页，返回 3 条记录，index 为 0、1、2，第 3 条 externalId 为 null
2. 返回的 pageId 对相同游标稳定，对不同游标不同，且前缀为 supplierId 加冒号
3. FailAttempts=3 时第一次调用抛出 UpstreamTransientError 且实际尝试次数为 3；FailAttempts=2 时第三次尝试成功返回

### 测试场景

1. 单元：固定 fixture 解析得到 3 条记录，第 3 条 externalId 为 null，其余字段映射正确
2. 单元：相同游标两次调用 pageId 相同；不同游标 pageId 不同
3. 单元：FailAttempts=3 抛出 UpstreamTransientError 且尝试 3 次；FailAttempts=2 时第 3 次成功
4. 单元：未知游标抛出 SupplierProtocolError 且不重试

### 异常、重试与幂等

- 场景：上游瞬时错误（模拟超时或 5xx 语义）；行为：适配器内重试，首次尝试失败后额外重试最多 2 次，固定间隔 300 毫秒，总计最多 3 次尝试；全部失败后抛出 UpstreamTransientError 给 TASK-02，由其返回 502；重试：最多 3 次尝试，固定 300 毫秒间隔，不做指数退避；幂等：抓取只读，同一游标重试得到相同 BookPageDto
- 场景：协议不符（未知游标、results 缺失、JSON 解析失败）；行为：抛出 SupplierProtocolError，不返回部分记录，由 TASK-02 将批次置为 failed，错误码 SUPPLIER_PROTOCOL；重试：不重试；幂等：同一输入重复调用得到相同异常类型
- 场景：单条记录缺少或空白 externalId；行为：该记录 externalId 为 null，其余记录正常返回；不抛异常，不拒绝整页，记录级拒绝留给 TASK-03；重试：无需重试；幂等：相同 fixture 返回相同 null 位置与记录顺序

设计决策：DEC-01


# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

模拟 Gutendex 页协议字段与统一书目 DTO 不一致，同步应用不应依赖外部协议细节。

### 为什么采用

适配器隔离外部协议与字段命名，同步应用只消费 BookPageDto；未来第二供应商可新增适配器而不修改同步编排。

### 替代方案及取舍

在同步服务中直接解析模拟 JSON。较简单，但字段转换与协议异常分散到应用层，后续扩展时难以维护。

### 代价与适用边界

增加一层接口与 DTO，MVP 只有一个实现，维护成本略增；但保证协议细节集中在 MOD-01。仅在存在多协议或需替换数据源时使用。

### 具体落点

ISupplierAdapter.FetchPageAsync(SupplierPageRequest) 返回 BookPageDto；SimulatedGutendexAdapter 读取固定 fixture 文件，实现 pageId 派生与记录归一化。

关联任务：TASK-01
