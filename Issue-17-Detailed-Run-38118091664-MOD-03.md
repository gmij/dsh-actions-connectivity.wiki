<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118091664) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118091664](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118091664)

# MOD-03 · 运营界面与交付文档

职责：负责同步管理页、前端状态与数据流、API 绑定、错误展示、集成验收编排，以及使用/运行/发布/回滚文档交付。

边界：本模块拥有用户可操作入口、页面状态、集成验证说明与交付文档；不拥有供应商协议、批次编排或数据库事务逻辑。后端接口分别由 MOD-01 和 MOD-02 提供。

里程碑：MS-01

上游模块：MOD-01、MOD-02

## 模块整体设计

## 模块职责
本模块将后端能力组织为一个真实可操作的 Web MVP。因为本轮要求同源静态 HTML/CSS/JavaScript，页面设计必须足够具体，使开发可直接按契约实现。

## 页面结构原则
- 极简舒适、紧凑居中布局，主体最大宽度建议 960px。
- 单页完成从启动到结果查看，不引入复杂导航。
- 主要区域：页面标题、说明文案、供应商选择表单、批次摘要卡片、书目结果表格、错误提示与空状态。

## 前端数据流
1. 页面加载时调用 `GET /api/ops/suppliers`。
2. 供应商列表成功后进入可操作态；若列表为空则显示 empty。
3. 用户点击开始同步后，提交 `POST /api/ops/sync/batches`。
4. 成功返回后保存 `currentBatchId`，进入轮询：
   - 每 2 秒查询 `GET /api/ops/sync/batches/{batchId}`。
   - 当状态是 `running` 时继续轮询。
   - 当状态进入终态 `succeeded|partial_failed|failed` 时，再调用 `GET /api/ops/sync/batches/{batchId}/books` 获取书目列表并停止轮询。
5. 若批次详情查询失败，页面进入错误提示，但保留 `currentBatchId`，支持“重试查询”。

## 状态设计
- `loading`：页面初始加载或重试查询中，按钮禁用，展示轻量进度文案。
- `empty`：供应商列表为空或尚无批次结果时显示说明。
- `error`：接口失败时显示卡片式错误信息和重试按钮。
- `success`：展示批次摘要和书目结果。

## 用户动作约束
- 未选择供应商时点击开始同步，前端先做表单校验，不发送请求。
- 同一时刻仅允许一个页面内活动批次轮询；再次点击开始同步前需等当前操作结束，避免 UI 造成重复启动。
- 批次失败或查询失败时，允许重试查询，不自动重发启动同步，避免重复批次。

## UI 展示字段
### 批次摘要卡片
- `batchId`
- `supplierId`
- `status`
- `successCount`
- `failureCount`
- `processedPageCount`
- `startedAtUtc`
- `finishedAtUtc`

### 书目列表列
- `externalId`
- `title`
- `authors`
- `languages`
- `downloadCount`

### 错误展示
- 列表加载失败：`供应商列表加载失败，请刷新或稍后再试。`
- 启动失败：服务端 message 优先，否则显示 `同步启动失败，请检查供应商选择。`
- 批次查询失败：`批次状态获取失败，请重试。`
- 书目查询失败：`书目结果加载失败，请重试查询。`

## 响应式与可访问性
- 窄屏下表单和摘要卡片上下堆叠；表格可横向滚动。
- 颜色对比满足基本可读性；状态标签不只依赖颜色，也显示文本。
- 按钮、下拉框、错误区域应具备可聚焦与 aria 标签。

## 文档交付
本模块需要把页面说明、集成测试步骤、运行配置、发布与回滚整理成独立文档清单，供 Issue 验收与 Wiki 发布使用。

## 待确认项
- 当前无真实原型来源，页面布局和文案为本次拟定方案，后续若生成原型应与本设计对齐校正。

## 前端与界面设计

本模块直接承载 Web MVP 的真实用户入口与交互反馈，必须包含页面设计。
前端采用同源静态 HTML/CSS/JavaScript。路由固定为 `/ops/sync`。建议文件组织：`wwwroot/ops/sync/index.html`、`wwwroot/ops/sync/styles.css`、`wwwroot/ops/sync/app.js`。页面使用单页布局：顶部标题与简短说明，中部为供应商选择与同步按钮，下方为批次摘要卡片，再下方为书目表格。JS 维护状态对象：`suppliers`、`selectedSupplierId`、`currentBatchId`、`batchDetail`、`books`、`viewState`、`errorMessage`。轮询定时器固定 2 秒，仅在 `running` 状态继续；页面离开时清理定时器。所有成功与错误状态都不得跳出当前页面。

### UI-101 · 同步管理页

路由：/ops/sync

布局与组件：
页面采用居中紧凑单栏布局，主体容器最大宽度约 960px。自上而下分为：1）标题区：页面名“书库同步管理”与一句说明“选择供应商并查看本次同步结果”；2）操作区卡片：供应商下拉框、开始同步按钮、当前批次 ID 辅助文本；3）批次摘要卡片：状态标签、成功数、失败数、处理页数、开始/结束时间；4）结果区：书目列表表格；5）错误/空状态区：在对应场景替换结果区内容。桌面端表单控件横向排列，窄屏时改为纵向堆叠。整体视觉偏轻量、留白适中，不使用大屏铺满式展示。

原型依据：本次拟定，尚未生成/确认原型

#### 操作与数据流

- 进入页面后等待系统自动加载供应商列表
- 在下拉框选择“模拟 Gutendex”
- 点击“开始同步”发起一次批次
- 在处理中观察批次状态变化
- 批次查询失败时点击“重试查询”重新获取状态
- 查看终态后的书目列表和成功/失败数量

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- GET /api/ops/suppliers -> 初始化 suppliers 下拉框数据
- POST /api/ops/sync/batches -> 提交 supplierId，返回 batchId/supplierId/status/startedAtUtc
- GET /api/ops/sync/batches/{batchId} -> 轮询批次状态、计数、页摘要
- GET /api/ops/sync/batches/{batchId}/books?page=1&pageSize=20 -> 拉取终态后的书目列表

#### 界面验收

- 页面在首次加载时显示 loading，并在供应商返回后进入可操作态
- 未选择供应商时点击开始同步，会显示前端校验提示且不会发送 POST 请求
- 启动成功后页面显示 batchId，并在同页展示批次状态与结果，不跳转
- 示例数据下最终展示 status=partial_failed、successCount=2、failureCount=1 和 2 条书目
- 批次查询接口首次失败时页面进入 error，点击重试查询后可恢复到 success
- 窄屏下表单纵向排列，书目表格可横向滚动且不遮挡主要操作

## 后端设计

本模块消费 MOD-01 与 MOD-02 提供的 API，不新增独立后端业务职责。

本模块不拥有后端实现，但需要对相邻模块提出契约要求：供应商列表必须可直接渲染；批次详情必须返回终态与计数；书目查询必须支持简单分页；错误响应需要 `code/message/traceId` 三字段，以便页面统一展示。

## 前后端与跨模块契约

## 前端绑定接口
- `GET /api/ops/suppliers`：填充供应商下拉框。
- `POST /api/ops/sync/batches`：启动批次，返回 `batchId`。
- `GET /api/ops/sync/batches/{batchId}`：轮询批次状态与计数。
- `GET /api/ops/sync/batches/{batchId}/books?page=1&pageSize=20`：读取书目列表。

## 前端请求与响应约束
### 启动同步请求
```json
{
  "supplierId": "gutendex-sim"
}
```

### 启动同步成功响应
```json
{
  "batchId": "bth_20261011_0001",
  "supplierId": "gutendex-sim",
  "status": "running",
  "startedAtUtc": "2026-10-11T10:00:00Z"
}
```

### 统一错误响应拟定
```json
{
  "code": "batch_query_failed",
  "message": "批次状态获取失败，请重试。",
  "traceId": "00-abcd1234"
}
```
页面只显示 `message`，`traceId` 作为辅助排障信息可折叠展示。

## 文档交付

- ui.md：同步管理页路由、布局、交互、状态、API 绑定与验收
- documentation.md：使用、接口、运行配置、集成验证、发布与回滚文档清单
- docs/runbooks/mvp-sync-release.md：发布前检查、部署步骤、人工验证、回滚说明
- docs/testing/mvp-sync-integration.md：测试环境、种子、场景步骤、预期结果

验收：
- ui.md 明确写出供应商选择、同步按钮、批次状态、书目列表以及 loading/empty/error/success 四态
- documentation.md 包含文档路径、用途与验收标准，而不是笼统写“补充文档”
- 发布与回滚文档说明前后端产物、数据库迁移/种子/配置和不可简单逆转的数据影响

## 模块内任务

- TASK-105：设计同步管理页与前端状态流；frontend；MS-01
- TASK-106：编排 MVP 端到端集成验证场景；integration；MS-01
- TASK-107：整理使用、接口、运行配置、发布与回滚文档；documentation；MS-01

# 任务输入输出与执行契约

## TASK-105 · 设计同步管理页与前端状态流

定义同源静态前端页面、组件布局、表单校验、轮询与错误重试行为，使运营可以从页面完成一次同步并查看结果。

依赖：TASK-101、TASK-104

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApiContract | SyncApiContract | TASK-101.syncApiContract | True | 必须包含供应商列表与启动批次接口路径、字段、状态码 |
| batchQueryContract | BatchQueryContract | TASK-104.batchQueryContract | True | 必须包含批次详情、书目列表、错误体与终态字段 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| uiSpec | UiSpecification | 集成测试任务、文档任务与页面实现验收 | 页面路由、布局、行为、状态、API 绑定和错误展示规则完整 |

### 处理步骤

1. 定义 `/ops/sync` 页面布局、组件区块和文案，写入 `ui.md` 与 `page_records`
2. 定义前端状态对象：suppliers、selectedSupplierId、currentBatchId、batchDetail、books、viewState、errorMessage
3. 定义初始加载逻辑：调用供应商列表接口并在 loading/empty/error/success 间切换
4. 定义表单校验：未选供应商不得发起 POST，请求过程中按钮禁用
5. 定义批次启动成功后保存 batchId，并以 2 秒固定间隔轮询批次详情，终态后再读取书目列表
6. 定义错误处理：启动失败、批次查询失败、书目查询失败分别展示用户可读文案，其中批次查询失败支持“重试查询”且不重新创建批次
7. 补充响应式与可访问性要求：窄屏堆叠、表格可横向滚动、按钮与表单具备 aria 标签

### 验收条件

1. 页面设计能完整覆盖供应商选择、同步按钮、批次状态、结果列表四个关键区域
2. 页面具备 loading/empty/error/success 四态且行为明确
3. API 绑定与后端契约一一对应，不出现前端引用未定义接口

### 测试场景

1. 前端状态测试：供应商加载成功后下拉框出现 gutendex-sim
2. 前端状态测试：未选择供应商点击按钮只显示校验提示
3. 前端流程测试：启动成功后保存 batchId 并进入轮询
4. 前端异常测试：批次查询失败进入 error，点击重试查询后恢复 success

### 异常、重试与幂等

- 场景：用户未选择供应商即点击开始同步；行为：前端在表单下方显示校验提示，不调用 POST 接口；重试：用户选择供应商后可立即再次提交，无自动重试；幂等：无网络请求产生，无副作用
- 场景：批次详情查询返回 503；行为：页面进入 error 区域并显示保留 batchId 的错误信息，提供“重试查询”按钮；重试：仅在用户点击重试查询时重新请求同一 batchId，固定继续使用当前上下文；幂等：重试只读查询，不创建新批次，不修改服务器计数

设计决策：直接实现，无额外设计模式

## TASK-106 · 编排 MVP 端到端集成验证场景

将页面、API、数据库和崩溃恢复要求组织成可复现的集成测试设计，确保里程碑发布前可做真实入口验收。

依赖：TASK-102、TASK-103、TASK-104、TASK-105

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| pageSyncContract | PageSyncContract | TASK-102.pageSyncContract | True | 必须包含 pageId 规则和模拟种子页结构 |
| persistenceContract | PersistenceContract | TASK-103.persistenceContract | True | 必须包含事务、唯一键、批次累计和重放幂等规则 |
| batchQueryContract | BatchQueryContract | TASK-104.batchQueryContract | True | 必须包含批次详情和书目列表响应字段 |
| uiSpec | UiSpecification | TASK-105.uiSpec | True | 必须包含页面操作步骤、错误重试和状态切换 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| integrationPlan | IntegrationPlan | MS-01 发布验收与测试文档 | 覆盖正常闭环、混合非法记录、API 失败重试、同页重放幂等、提交后崩溃恢复的场景设计完整 |

### 处理步骤

1. 整理测试环境基线：ASP.NET Core 8 应用、PostgreSQL、模拟供应商种子、内网请求头权限
2. 编写端到端场景清单与每个场景的 preconditions/steps/expected，落地到 `docs/testing/mvp-sync-integration.md`
3. 定义 UI、API、数据库三层共同核对点，例如 batchId、status、successCount、failureCount、books 数量、rejected 记录数量
4. 加入 API 失败后前端错误展示与重试场景，强调不得重新创建批次
5. 加入同页重放不重复计数场景，明确如何对 batch_pages 和 sync_batches 进行数据库验证
6. 加入页提交后汇总前崩溃恢复场景，说明通过测试桩或故障注入模拟崩溃再重放
7. 定义发布前人工验收最小步骤，确保非开发人员也可按文档执行

### 验收条件

1. 测试计划覆盖题目要求的 5 类关键场景
2. 每个场景都包含测试环境、种子、操作步骤和明确预期
3. 场景中同时校验 UI、API 和数据库，而不是只验证单层

### 测试场景

1. 文档审查：正常闭环场景是否包含页面->API->数据库->页面回显全链路
2. 文档审查：异常场景是否包含 503 错误后的前端重试
3. 文档审查：重放幂等场景是否明确查询 batch_pages 唯一键结果
4. 文档审查：崩溃恢复场景是否定义故障注入点为“事务提交后、响应前”

### 异常、重试与幂等

- 场景：集成测试环境缺少模拟供应商种子；行为：测试计划要求先阻断执行并补齐种子，不允许带缺失前置条件得出通过结论；重试：修复环境后重新执行完整场景，不做局部口头通过；幂等：环境修复后场景按相同步骤重复执行应得到一致结果
- 场景：故障注入能力缺失，无法验证提交后崩溃恢复；行为：在测试计划中将该项标记为未完成，不得用普通成功路径代替；同时提出需讨论的测试桩补充建议；重试：待测试桩补齐后重新执行该场景；幂等：补测只验证同一设计场景，不改变业务契约

设计决策：直接实现，无额外设计模式

## TASK-107 · 整理使用、接口、运行配置、发布与回滚文档

形成本轮设计交付所需文档清单与验收标准，覆盖 UI 说明、接口契约、配置、测试、发布和回滚。

依赖：TASK-101、TASK-102、TASK-103、TASK-104、TASK-105、TASK-106

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApiContract | SyncApiContract | TASK-101.syncApiContract | True | 必须包含供应商列表与启动批次接口定义 |
| pageSyncContract | PageSyncContract | TASK-102.pageSyncContract | True | 必须包含 pageId 派生和重试规则 |
| persistenceContract | PersistenceContract | TASK-103.persistenceContract | True | 必须包含表结构、幂等与恢复说明 |
| batchQueryContract | BatchQueryContract | TASK-104.batchQueryContract | True | 必须包含批次详情与书目查询契约 |
| uiSpec | UiSpecification | TASK-105.uiSpec | True | 必须包含页面布局、状态和 API 绑定 |
| integrationPlan | IntegrationPlan | TASK-106.integrationPlan | True | 必须覆盖 5 类验收场景 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| documentationBundleSpec | DocumentationBundleSpec | Issue 回写、Wiki 同步与里程碑发布验收 | 文档路径、内容范围、验收标准、发布和回滚说明完整可读 |

### 处理步骤

1. 整理 `ui.md`：页面路由、布局、交互、状态、API 绑定、待确认原型说明
2. 整理 `documentation.md`：列出所有文档路径、用途、读者和验收标准
3. 整理 `docs/api/*.md`：供应商、启动批次、批次详情、书目查询接口示例
4. 整理 `docs/configuration/sync-provider-settings.md`：数据库连接、模拟供应商开关、种子模式、内网请求头校验开关
5. 整理 `docs/testing/mvp-sync-integration.md`：集成测试环境、场景步骤与预期
6. 整理 `docs/runbooks/mvp-sync-release.md`：前后端产物、迁移/种子、部署步骤、人工验证与回滚
7. 在回滚说明中明确 books upsert 导致的元数据更新不可简单逆转，需受控补偿脚本而非直接删除

### 验收条件

1. 文档清单完整覆盖使用、接口、配置、测试、发布、回滚
2. 每份文档都能对应到本轮设计中的具体模块和里程碑门槛
3. 明确声明页面原型为本次拟定，尚未生成/确认原型，不伪造链接

### 测试场景

1. 文档审查：ui.md 是否明确写出 loading/empty/error/success 四态
2. 文档审查：documentation.md 是否列出具体文档路径和验收标准
3. 文档审查：发布文档是否包含前后端产物、迁移/种子/配置、验证步骤和回滚限制
4. 文档审查：集成测试文档是否引用正确的 API 契约和示例数据

### 异常、重试与幂等

- 场景：文档缺少真实路径或验收标准；行为：视为交付不完整，不能宣称里程碑具备发布条件；重试：补齐缺失文档条目后重新审查；幂等：补充文档不会改变业务契约，只完善交付表达
- 场景：发布文档未说明数据库影响和回滚限制；行为：标记为高风险缺口，阻断发布门槛通过；重试：完善不可逆数据影响与补偿方案说明后再复核；幂等：反复审查同一文档应得到一致的风险判断

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。