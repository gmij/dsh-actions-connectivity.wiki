<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38115050536](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38115050536)

# 任务输入输出与执行契约

## TASK-01 · 拉取与归一化供应商分页

从供应商端拉取分页书目元数据，并将不同协议归一化为统一的 `BookPageDto`，供后续持久化与批次汇总使用；仅覆盖分页读取与标准化，不负责写库。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| supplierId | string | 外部批次上下文或任务编排器传入 | True | 非空；应匹配已配置供应商标识；用于生成 pageId 与日志关联。 |
| pageRequest | SupplierPageRequestDto | 外部批次上下文或任务编排器传入 | True | 必须包含 `pageNumber` 或 `pageToken` 二选一；`pageNumber` 为正整数；`pageToken` 为非空字符串时不得为空白；不能同时缺失。 |
| supplierConfig | SupplierConfigDto | 配置仓储或配置注入 | True | 必须包含供应商类型、基础地址、认证信息占位符、超时与重试配置；当前不访问真实 API 时可用模拟配置。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| page | BookPageDto | TASK-02 作为页级持久化输入，TASK-03 作为批次汇总输入 | 成功时返回统一页结构，包含稳定 pageId、hasMore、nextPageToken、items、sourceCursor；页内书目字段已完成基础归一化。 |

### 处理步骤

1. 解析 `supplierConfig` 选择具体 `ISupplierPageAdapter` 实现；若供应商类型未知则直接失败。
2. 根据 `pageRequest` 构造外部协议请求，拟定落点为 `SupplierSyncReader.ReadPageAsync(...)` 与适配器 `FetchPageAsync(...)`。
3. 调用适配器获取原始分页响应并映射到统一 `BookPageDto`；pageId 由 `supplierId + 请求页码/游标` 稳定派生。
4. 对页级数据执行基础校验：`items` 不能为空列表时允许空页，但 `hasMore=false` 与空页需与协议一致；每个 item 至少应有 `externalId` 与 `title`。
5. 将供应商协议中的下一页信息转换为 `hasMore` 与 `nextPageToken`；若协议没有下一页令牌则在末页返回 `hasMore=false`。
6. 记录结构化日志与指标，包含 supplierId、pageId、页大小、是否还有下一页、适配器名称。

### 验收条件

1. 给定合法 supplierId、分页请求与供应商配置，输出的 `BookPageDto` 必须包含稳定 `pageId`、`hasMore`、`nextPageToken` 与统一 `items`。
2. 对同一供应商同一页请求，重复执行必须生成相同 `pageId`，并保持页内书目归一化结果一致。
3. 当供应商协议不同但字段可映射时，输出 DTO 结构必须一致，后续任务不感知协议差异。
4. 当页面缺少必填书目字段时，任务必须失败且不产生后续持久化输入。

### 测试场景

1. Given 有效 Gutendex 页码请求；When 拉取并归一化；Then 返回 `BookPageDto`，`pageId` 形如 `gutendex:page:1`，items 中每项有 externalId/title。
2. Given 同一 pageRequest 重放；When 重复执行两次；Then `pageId` 与 items 归一化结果相同。
3. Given 不支持的 supplierType；When 调用任务；Then 立即失败且不进入重试流程。
4. Given 供应商返回空页且 hasMore=false；When 归一化；Then 返回空 items 的末页 DTO，后续可终止分页。

### 异常、重试与幂等

- 场景：供应商类型未知或找不到适配器；行为：立即失败并返回配置错误，不进入重试队列；上游应终止该批次或标记配置失效。；重试：不重试；此类错误为静态配置/路由错误，需人工修正后重新发起。；幂等：不会产生持久化副作用；相同输入再次执行仍失败，行为稳定。
- 场景：网络超时、DNS 失败或模拟外部源不可达；行为：抛出可诊断的瞬时故障，允许上游按批次重试策略重新拉取同一页。；重试：最多重试 3 次，采用指数退避；超过上限后失败返回，不继续自动重试。；幂等：pageId 由 supplierId + 页码/游标派生，重复读取同一页不会改变输出语义。
- 场景：适配后页数据缺少 externalId 或 title；行为：将该页判定为协议或数据质量错误，失败返回并附带字段级错误摘要；不向下游输出不完整页。；重试：若为上游临时脏数据，可按同页重试 1 次；仍失败则停止该页处理。；幂等：相同原始页在相同映射规则下重复失败，避免生成不同结果。
- 场景：空页与 hasMore=true 的协议异常；行为：记录协议异常并失败返回，防止死循环分页；上游可重新拉取或标记供应商异常。；重试：最多重试 1 次以确认是否为瞬态协议抖动。；幂等：若供应商持续返回矛盾分页信号，则重复执行保持相同失败结论。

设计决策：DEC-01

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

## TASK-03 · 汇总 TASK-02 的结果更新同步批次状态

接收单页持久化结果并在短事务内更新同步批次的累计计数、页面应用记录与终态，防止并发重复累计；不负责拉取或写入书目本身。

依赖：TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| persistResultPage | PersistResultPageDto | TASK-02.persistResultPage | True | 必须包含 `batchId`、`pageId`、`insertedCount`、`updatedCount`、`failedCount`、`hasMore`；`pageId` 必须与已持久化页结果完全一致。 |
| batchRepository | IBatchRepository | 依赖注入的批次仓储接口 | True | 必须支持读取批次当前状态、累计计数与写回终态。 |
| appliedPageRepository | IAppliedPageRepository | 依赖注入的已应用页仓储接口 | True | 必须支持按 `batchId + pageId` 唯一记录已应用页，并在重放时判断是否已累计。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| batchProgress | BatchProgressDto | 批次状态存储与上游编排器/调用方 | 成功时返回当前批次状态、累计计数与终态信息；同一页结果重放不会改变总数。 |

### 处理步骤

1. 在事务外先读取批次现状，用于判断当前页是否已终结；若已终态且当前页已应用，则直接返回当前状态。
2. 开启短事务，按 `batchId + pageId` 尝试写入已应用页记录；若已存在则视为重放，读取批次当前状态后直接返回。
3. 若本页尚未应用，则将 `insertedCount/updatedCount/failedCount` 累加到批次统计字段。
4. 依据 `hasMore` 与当前错误计数更新批次状态：`hasMore=false` 时若失败数为 0 则置为 `succeeded`，否则置为 `partial_failed`；若仍有下一页则维持 `running`。
5. 若批次已终态且再次收到重放结果，仅返回当前状态，不再更改累计计数。
6. 提交事务后返回 `BatchProgressDto`，并记录批次状态变更日志与唯一应用指标。

### 验收条件

1. 同一页结果重复汇总时，批次累计计数必须保持不变。
2. 当 `hasMore=false` 且无失败记录时，批次最终状态必须为 `succeeded`。
3. 当 `hasMore=false` 且存在失败记录时，批次最终状态必须为 `partial_failed`。
4. 在并发重放下，批次累计计数与终态不能出现重复加总或倒退。

### 测试场景

1. Given 已应用过的页结果再次提交；When 执行汇总；Then 返回当前批次状态且不增加累计计数。
2. Given 最后一页 `hasMore=false` 且失败数为 0；When 汇总；Then 批次状态变为 `succeeded`。
3. Given 最后一页 `hasMore=false` 且失败数大于 0；When 汇总；Then 批次状态变为 `partial_failed`。
4. Given TASK-02 提交后 TASK-03 前崩溃再重放；When 再次汇总同一页；Then 只累计一次并恢复正确状态。

### 异常、重试与幂等

- 场景：同一 `batchId + pageId` 被重复汇总；行为：识别已应用记录后不再累计，直接返回当前批次状态，确保重放幂等。；重试：不重试；该场景属于正常重放或并发重复触发。；幂等：依赖唯一约束与已应用记录保证只累计一次。
- 场景：TASK-02 提交后、TASK-03 提交前崩溃；行为：下次收到同一页结果时先查已应用记录；若尚未写入则安全补累计，若已写入则直接返回，恢复批次状态一致性。；重试：可按编排器再次投递同一页结果；重复执行不会重复加总。；幂等：通过事务内写入已应用记录与累计计数确保恢复路径可重复执行。
- 场景：TASK-03 提交后、确认前崩溃；行为：下次重放同一页结果时读取批次与已应用页状态并返回当前终态，不再重复更新。；重试：允许上游重试确认；不会改变批次统计。；幂等：终态与累计计数在持久层中已固定。
- 场景：并发处理同一批次的不同页；行为：批次仓储使用行级锁或乐观锁控制累计写入，保证计数一致；同一批次仍要求逻辑串行，避免交叉终态判断。；重试：若乐观锁冲突，最多重试 2 次；超过上限则失败，由编排器重新投递。；幂等：`batchId + pageId` 唯一约束防止同页重复累计，批次状态在事务内一致更新。

设计决策：DEC-03
