<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38115050536](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38115050536)

# 详细设计

本次为慢读书库的详细设计交付，目标是为“供应商分页导入书目元数据”提供可独立实现、可验收的设计，覆盖 .NET 8 / C# / PostgreSQL 的单体应用方案。业务范围仅包括：供应商适配、分页同步编排、幂等持久化、批次状态汇总；不包括正文下载、真实外部 API 集成、代码实现或部署。

已按本轮要求将设计拆为三个有明确职责边界的模块：
- MOD-01 供应商适配与分页归一化：负责拉取 Gutendex 及未来协议不同供应商的分页数据，产出统一页 DTO。
- MOD-02 幂等持久化：负责对单页书目进行短事务校验、upsert 与页结果持久化。
- MOD-03 批次汇总：负责根据页结果与累计计数更新同步批次状态，并处理终态重放与并发重复累计。

本轮采用的概要假设与待确认点：
1. 已存在或将新增批次实体、书目实体、供应商配置实体；本设计仅定义与本需求相关的字段和接口契约，不假设既有仓库中存在具体类名。
2. 供应商分页协议可能同时存在页码和游标两种风格，因此统一页 DTO 必须携带 pageId、hasMore、nextPageToken，pageId 由 supplierId + 请求页码/游标稳定派生。
3. 任务链路采用单体内同步编排，不引入消息队列或分布式调度。
4. 批次事务不采用全量长事务；页级持久化与批次汇总分别采用短事务。

待确认事项及影响：
- 书目领域最终字段集合（如作者、标题、语言、出版年等）若与 Gutendex 字段不完全一致，需要补充归一化映射表；影响 MOD-01 的字段映射与 MOD-02 的校验规则。
- 批次状态枚举若已有统一标准，需要将本设计中的 pending/running/partial_failed/succeeded/failed 映射到既有枚举；影响 MOD-03 的状态转换表。
- 供应商凭据与限流策略若由配置中心统一管理，需要把配置输入改为外部依赖；影响 MOD-01 的输入契约。

里程碑建议：
- M1：完成 MOD-01 与 TASK-01，能够产出标准化 BookPageDto。
- M2：完成 MOD-02 与 TASK-02，实现页级 upsert、短事务落库及重放稳定结果。
- M3：完成 MOD-03 与 TASK-03，实现批次状态汇总、终态重放与并发重复累计防护。

本次详细设计严格区分业务需求与仓库 agent 基础设施：这里只设计书目同步业务本身，不把调度系统当作业务范围。

## 模块索引与依赖

| 模块 | 职责与边界 | 任务 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 供应商适配与分页归一化](Issue-17-Detailed-Run-38115050536-MOD-01) | 从不同供应商协议读取分页书目并统一输出标准页 DTO，吸收分页协议差异与基础字段归一化。；不负责书目入库、不负责页结果持久化、不负责批次状态汇总；不处理正文下载，也不处理调度层。 | TASK-01 | 无 |
| [MOD-02 · 幂等持久化](Issue-17-Detailed-Run-38115050536-MOD-02) | 对统一页 DTO 执行字段预校验、书目幂等 upsert 与页结果短事务持久化，稳定产出单页持久化结果。；不负责供应商协议转换、不负责批次状态汇总、不负责终态判定；不拉取外部数据。 | TASK-02 | MOD-01 |
| [MOD-03 · 批次汇总](Issue-17-Detailed-Run-38115050536-MOD-03) | 根据页级持久化结果更新同步批次累计计数、已应用页记录与终态状态，防止并发重复累计。；不负责供应商读取、不负责书目 upsert；只处理批次级状态与计数。 | TASK-03 | MOD-02 |

## 设计总览

本方案面向“慢读书库按供应商导入书目元数据”的单体应用实现。核心目标是把不同供应商的分页协议统一成内部页 DTO，再以页为最小持久化与汇总单位，确保：
- 供应商协议差异可通过适配器吸收；
- 书目按 `supplierId + externalId` 幂等 upsert；
- 批次结果按页累计，避免全量长事务；
- 终态可重放且不会重复累计。

### 领域范围

- 输入：供应商分页响应、批次上下文、供应商配置。
- 输出：标准化页数据、页级持久化结果、批次状态更新结果。
- 不包含：正文下载、真实外部网络调用、调度平台设计、UI 设计。

### 领域模型（概要级）

- `Supplier`：供应商配置与协议信息。
- `SyncBatch`：一次同步批次，记录批次状态、统计计数、终态时间。
- `Book`：书目元数据，复合唯一键 `supplierId + externalId`。
- `BookPageDto`：统一分页输出，包含页标识、页内书目与翻页控制。
- `PersistResultPageDto`：单页持久化结果，含页标识、插入/更新/失败数量、归一化错误。
- `BatchProgressDto`：批次累计进度与终态判断输入。

### 模块关系

```mermaid
flowchart LR
  A[MOD-01 供应商适配与分页归一化] --> B[MOD-02 幂等持久化]
  B --> C[MOD-03 批次汇总]
```

### 跨模块接口约束

1. `BookPageDto` 是 MOD-01 的输出，也是 MOD-02 的输入。
2. `PersistResultPageDto` 是 MOD-02 的输出，也是 MOD-03 的输入。
3. `BatchProgressDto` 由 MOD-03 内部读取持久化结果与批次状态后更新存储，不再回传给前序模块。

### 请求/响应示例

#### 示例 1：拉取供应商页面

`GET /suppliers/{supplierId}/books?page=1`

响应：
```json
{
  "pageId": "gutendex:page:1",
  "supplierId": "gutendex",
  "requestCursor": "1",
  "hasMore": true,
  "nextPageToken": "2",
  "items": [
    {
      "externalId": "123",
      "title": "Pride and Prejudice",
      "authors": ["Jane Austen"],
      "language": "en",
      "publishedYear": 1813
    }
  ]
}
```

#### 示例 2：页持久化结果

```json
{
  "batchId": "batch-20261011-001",
  "pageId": "gutendex:page:1",
  "insertedCount": 1,
  "updatedCount": 0,
  "failedCount": 0,
  "hasMore": true
}
```

#### 示例 3：批次状态更新

```json
{
  "batchId": "batch-20261011-001",
  "pageId": "gutendex:page:1",
  "appliedAt": "2026-10-11T10:20:30Z",
  "currentStatus": "running",
  "insertedTotal": 1,
  "updatedTotal": 0,
  "failedTotal": 0,
  "hasMore": true
}
```

### 数据所有权

- MOD-01 拥有：供应商协议适配、页标识生成规则、统一页 DTO。
- MOD-02 拥有：书目 upsert、记录校验、页结果持久化。
- MOD-03 拥有：批次状态、累计计数、终态判定、重复应用防护。

### 非功能约束

- 幂等：同一 `supplierId + externalId` 的书目重复导入必须稳定 upsert。
- 事务：页级落库使用短事务，批次汇总使用另一短事务；禁止把整个批次放入单一长事务。
- 并发：同一供应商同一批次串行处理；批次页汇总以 `batchId + pageId` 唯一约束防重复累计。
- 可观测性：每个任务记录 `batchId`、`supplierId`、`pageId`、计数与错误摘要。

### 后续详细设计需进一步细化

- 书目字段全集与归一化规则。
- 供应商协议适配的页码/游标解析细节。
- 批次状态枚举与现有存储表的对齐方式。

## 阅读导航

- [task-contracts](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536-Tasks)
- [decisions](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536-Decisions)
- [overview-update](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536-Overview-Update)
- [MOD-02](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536-MOD-02)
- [MOD-03](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536-MOD-03)
- [MOD-01](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536-MOD-01)
