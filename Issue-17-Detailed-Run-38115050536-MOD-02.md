<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38115050536](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38115050536)

# MOD-02 · 幂等持久化

职责：对统一页 DTO 执行字段预校验、书目幂等 upsert 与页结果短事务持久化，稳定产出单页持久化结果。

边界：不负责供应商协议转换、不负责批次状态汇总、不负责终态判定；不拉取外部数据。

上游模块：MOD-01

### 模块目标

本模块将 `BookPageDto` 转换为数据库中的书目记录，并把该页的处理结果以稳定方式持久化，确保重放同页不会改变结果或产生重复行。

### 存储与约束

- `books` 表：建议唯一约束 `(supplier_id, external_id)`。
- `page_results` 表：建议唯一约束 `(batch_id, page_id)`。
- 页结果必须包含插入/更新/失败计数与错误摘要。

### 拟定接口

- `IBookUpsertRepository`
  - `Task<UpsertOutcome> UpsertAsync(BookEntity entity, DbTransaction tx, CancellationToken ct)`
- `IPageResultRepository`
  - `Task<PersistResultPageDto?> FindAsync(string batchId, string pageId, DbTransaction tx, CancellationToken ct)`
  - `Task SaveAsync(PersistResultPageDto result, DbTransaction tx, CancellationToken ct)`
- `BookPersistenceService`
  - `Task<PersistResultPageDto> UpsertPageAsync(string batchId, BookPageDto page, CancellationToken ct)`

### 输入契约

- `page:BookPageDto`：必须包含 `pageId`、`supplierId`、`items`、`hasMore`。
- `batchId:string`：非空，批次级唯一标识，由编排器注入。
- `bookUpsertRepository`、`pageResultRepository`：必须参与事务。

### 输出契约

- `persistResultPage:PersistResultPageDto`
  - `batchId:string`
  - `pageId:string`
  - `insertedCount:int`
  - `updatedCount:int`
  - `failedCount:int`
  - `hasMore:boolean`
  - `errorItems:IReadOnlyList<PageItemErrorDto>`

成功保证：同一页重复执行返回同一稳定结果；数据库中不会出现同一供应商同一外部书目的重复行。

### 处理与恢复

- 进入事务前先做最小字段校验，避免无效记录拖累整页。
- 事务内先查 `page_results` 是否已有 `(batch_id, page_id)`；若已有，直接返回该页结果，不重复 upsert。
- 合法记录按 `supplier_id + external_id` upsert；非法记录进入 `failedCount` 和 `errorItems`。
- 若事务回滚，允许重新处理同一页；重放不会改变最终结果。

### 模块依赖

- 依赖 MOD-01 输出的 `BookPageDto`。
- 向 MOD-03 提供 `PersistResultPageDto`。

### 里程碑

- M2 完成页级 upsert 与结果表落库。
- M2 完成重放同页结果稳定性验证。

# 任务输入输出与执行契约

## TASK-02 · 幂等持久化 TASK-01 的输出

接收 `BookPageDto`，对页内书目进行字段预校验、幂等 upsert 与页结果持久化，在短事务内记录插入/更新/失败数量；不负责批次终态汇总。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| page | BookPageDto | TASK-01.page | True | 必须包含 `batchId`（若上游把批次标识放在上下文，则由编排器注入到本任务上下文）、`pageId`、`supplierId`、`items`、`hasMore`；`pageId` 必须稳定且非空；`items` 可为空列表但不能为 null。 |
| batchId | string | 外部批次上下文或编排器传入 | True | 非空；在整个批次内唯一；用于页结果唯一键 `batchId + pageId`。 |
| bookUpsertRepository | IBookUpsertRepository | 依赖注入的仓储接口 | True | 必须支持按 `supplierId + externalId` 查找与 upsert；仓储实现需参与事务。 |
| pageResultRepository | IPageResultRepository | 依赖注入的页结果仓储接口 | True | 必须支持按 `batchId + pageId` 唯一写入已存页结果，并能在重放时读回旧结果。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| persistResultPage | PersistResultPageDto | TASK-03 作为批次汇总输入 | 成功时返回本页持久化的稳定结果，包含 `batchId`、`pageId`、`insertedCount`、`updatedCount`、`failedCount`、`hasMore`，且重放同页时结果一致。 |

### 处理步骤

1. 在进入事务前对 `page.items` 做最小结构校验：externalId、title 必填；非法记录先在内存中分离，避免把全页都判失败。
2. 开启短事务；事务范围仅覆盖该页的书目 upsert、页结果写入与必要的幂等检查。
3. 对合法记录按 `supplierId + externalId` 执行 upsert；拟定落点为 `BookPersistenceService.UpsertPageAsync(...)`。
4. 将非法记录计入 `failedCount`，并保留字段级错误摘要，作为 `PersistResultPageDto` 的一部分。
5. 以 `batchId + pageId` 为唯一键写入页结果；若发现已存在同键结果，则直接读取并返回该稳定结果，不重复执行写操作。
6. 提交事务后输出 `PersistResultPageDto` 给 MOD-03；同时记录结构化日志、页级指标与去重命中指标。

### 验收条件

1. 同一 `BookPageDto` 重放时，`PersistResultPageDto` 必须保持 `insertedCount/updatedCount/failedCount` 稳定。
2. 合法书目写入必须按 `supplierId + externalId` 幂等 upsert，不得重复创建。
3. 非法记录必须计入失败数但不能阻断合法记录写入。
4. 页结果必须以 `batchId + pageId` 唯一存储，重复调用不得二次累计。

### 测试场景

1. Given 含 2 条合法记录和 1 条缺少 externalId 的记录；When 执行持久化；Then 2 条 upsert 成功、1 条计入 failedCount，返回稳定页结果。
2. Given 同一 `BookPageDto` 连续执行两次；When 第二次命中已存在页结果；Then 返回与第一次一致的 `PersistResultPageDto`，且数据库无重复页结果。
3. Given 数据库临时故障；When 执行事务；Then 整页回滚且不写入页结果。
4. Given 同一 externalId 的更新页；When 执行持久化；Then 现有书目被更新而非插入新行。

### 异常、重试与幂等

- 场景：页内存在部分非法记录（如缺少 externalId 或 title）；行为：合法记录继续 upsert，非法记录计入失败数并返回字段级错误摘要；不因单条记录失败中止整个页。；重试：不重试单条非法记录；若页源本身被怀疑脏数据，可由 TASK-01 重拉同页后再次执行。；幂等：非法记录重复出现时仍只计入该页失败数，不生成额外持久化副作用。
- 场景：数据库唯一键冲突或并发 upsert 冲突；行为：依赖复合唯一键 `supplierId + externalId` 进行数据库级幂等，冲突时转为更新现有书目。；重试：可按事务级别自动重试 1 次；若仍冲突则失败返回。；幂等：重复处理同一页或同一书目不会产生重复行。
- 场景：页结果表已存在相同 `batchId + pageId` 记录；行为：直接读取已存在结果并返回，禁止重新累计或重写本页统计。；重试：不重试；该场景是正常重放路径。；幂等：以页结果唯一键保证一次写入、多次读取相同结果。
- 场景：事务提交失败或数据库暂时不可用；行为：整页回滚，避免出现书目写入但页结果缺失的中间态。；重试：最多重试 2 次，采用短延迟；超过上限后失败并由上游重新发起该页。；幂等：回滚后不会留下部分页结果，重放仍可安全执行。

设计决策：DEC-02


# 设计决策与模式选择

## DEC-02 · 短事务分页持久化

### 解决的问题

批次导入可能包含大量书目，若把整批书目纳入一个事务，会导致锁持有时间过长、回滚代价高、并发吞吐差。

### 为什么采用

按页落库并在每页范围内完成书目 upsert 与页结果持久化，可以把事务边界收缩到稳定的小单位，既满足幂等，又降低锁竞争。

### 替代方案及取舍

整批单事务，或先暂存文件再批处理入库。单事务在大批次下风险高；先暂存文件会引入额外中间存储和重放复杂度。

### 代价与适用边界

短事务需要额外的页级结果表/记录与重复应用防护，但更容易恢复和重放，也更适合定期分页同步场景。

### 具体落点

在 MOD-02 中实现 `BookUpsertService` 与 `PagePersistenceUnitOfWork`，在同一事务内完成合法记录校验、`Book` upsert、`PersistResultPageDto` 落库。

关联任务：TASK-02
