<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38115050536](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38115050536)

# MOD-01 · 供应商适配与分页归一化

职责：从不同供应商协议读取分页书目并统一输出标准页 DTO，吸收分页协议差异与基础字段归一化。

边界：不负责书目入库、不负责页结果持久化、不负责批次状态汇总；不处理正文下载，也不处理调度层。

上游模块：无

### 模块目标

本模块负责把外部供应商分页协议转换为内部稳定的 `BookPageDto`。首家供应商为 Gutendex，但设计必须允许未来接入协议不同的第二家供应商，因此该模块应作为协议隔离层而非简单的 HTTP 调用包装。

### 内部接口与落点

拟定接口：
- `ISupplierPageAdapter`
  - `Task<RawSupplierPage>` FetchPageAsync(SupplierConfigDto config, SupplierPageRequestDto request, CancellationToken ct)
  - `BookPageDto Normalize(RawSupplierPage raw, SupplierConfigDto config, SupplierPageRequestDto request)
- `SupplierSyncReader`
  - `Task<BookPageDto> ReadPageAsync(string supplierId, SupplierPageRequestDto request, CancellationToken ct)`

拟定类职责：
- `GutendexPageAdapter`：解析 Gutendex 的页码分页响应，映射为内部统一页 DTO。
- `OtherSupplierPageAdapter`：未来的协议不同供应商实现。
- `PageIdFactory`：按 `supplierId + 页码/游标` 生成稳定 `pageId`。

### 输入契约

- `supplierId:string`：非空，必须能解析到具体适配器。
- `pageRequest:SupplierPageRequestDto`：页码或游标二选一；若使用页码，必须为正整数；若使用游标，必须为非空字符串。
- `supplierConfig:SupplierConfigDto`：至少包含供应商类型、基础地址、超时、重试上限、认证信息占位符。

### 输出契约

- `page:BookPageDto`：
  - `pageId:string`
  - `supplierId:string`
  - `requestCursor:string?`
  - `hasMore:boolean`
  - `nextPageToken:string?`
  - `items:IReadOnlyList<BookItemDto>`
  - `sourceName:string`
  - `sourceVersion:string?`

成功保证：输出页结构可被 MOD-02 与 MOD-03 直接消费，且同一请求重放时 `pageId` 稳定。

### 处理与恢复

- pageId 必须由 `supplierId` 与请求页码/游标稳定派生，不能基于时间戳或随机数。
- 适配器必须把供应商“是否还有下一页”的表达统一转换为 `hasMore`；若原协议没有明确 next token，可将 `nextPageToken` 置空并依赖页码递增。
- 若供应商协议返回空页但仍声明有下一页，应视为协议异常，避免死循环分页。
- 仅在读取阶段允许重试；校验失败不进入后续任务。

### 模块依赖

- 依赖供应商配置来源、HTTP 客户端抽象或模拟数据源。
- 向 MOD-02 提供 `BookPageDto`，向 MOD-03 不直接提供任何数据。

### 里程碑

- M1 完成 Gutendex 适配与 pageId 规则。
- M1 扩展到第二家供应商仅需新增适配器实现，不改动下游契约。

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


# 设计决策与模式选择

## DEC-01 · Adapter

### 解决的问题

未来可能接入协议不同的供应商，当前首家 Gutendex 之外还需要支持页码或游标等不同分页规则，如果直接在同步流程中硬编码供应商协议，会导致流程与协议耦合、后续扩展成本高。

### 为什么采用

Adapter 允许把不同供应商协议转换为统一内部 `BookPageDto`，从而让后续持久化与批次汇总只依赖稳定内部模型，而不感知外部分页协议差异。

### 替代方案及取舍

直接调用供应商 SDK 或在同步流程中写 if/else 分支。直接调用的实现更简单，但会把协议差异散落到编排、校验和持久化流程中；if/else 分支在只有 Gutendex 时可行，但未来第二家协议不同供应商接入时会快速膨胀。

### 代价与适用边界

引入适配层会增加一层 DTO 映射与测试成本，但换来协议隔离、统一错误处理和更稳定的后续模块输入边界。适用边界是存在两个及以上协议不同供应商；若永远只有单一固定协议，可退化为直接实现。

### 具体落点

在 MOD-01 中实现 `ISupplierPageAdapter` 与具体 `GutendexPageAdapter`、未来 `OtherSupplierPageAdapter`；由 `SupplierSyncReader` 调用适配器并输出 `BookPageDto`。

关联任务：TASK-01
