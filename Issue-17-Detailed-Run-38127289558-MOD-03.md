<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38127289558) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38127289558](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127289558)

# MOD-03 · 运营同步界面与交付

职责：提供运营使用的同步管理页面 UI-01、同源静态资源、MS-01 集成验收场景与使用、运行、回滚文档。

边界：只消费 MOD-02 的接口契约，不新增业务 API；不实现协议与持久化；不声称已部署或已执行测试。

里程碑：MS-01

上游模块：MOD-02

## 模块整体设计

## 职责
- 界面：UI-01 同步管理页，展示供应商选择、同步按钮、批次状态、书目结果与记录错误。
- 交付：静态资源 wwwroot/sync 下的 index.html、sync.css、sync.js；集成测试场景说明与执行报告模板；运营文档与发布回滚文档。

## 页面结构（摘要）
单列居中容器，最大宽度 880 像素；顶部标题与说明；供应商区（下拉框与同步按钮）；状态区（批次信息卡）；书目表；记录错误折叠区。

## 数据流
页面加载 → GET /api/suppliers → 选择供应商 → POST 同步 → 根据响应更新状态卡与书目表 → GET /api/sync-batches/{id}/books 与 record-errors 拉取详情。

## 后端
不适用：静态托管由宿主 UseStaticFiles 配置（归属 MOD-02 应用宿主），业务 API 归 MOD-02。

## 前端
适用，详见 UI-01 与 frontend_markdown。

## 前端与界面设计

运营需要在界面完成选择供应商、点击同步与查看结果，本模块承担 UI-01。
## 页面与组件
- 页面 UI-01，路由 /sync。
- 组件：ProviderSelect（下拉框，选项来自 GET /api/suppliers）；SyncButton（主按钮，同步中禁用）；BatchStatusCard（batchId、状态徽标、成功/失败/已应用页数、hasMore 提示）；BookTable（列 externalId、title、authors、languages、downloadCount，分页 20 条）；RecordErrorList（折叠区，列 recordIndex、externalId、code）。

## 用户动作
1. 打开页面自动加载供应商；无供应商时显示空状态。
2. 选择供应商后，同步按钮可用。
3. 点击同步：按钮禁用，显示 loading；收到 200 显示 success；收到 202 显示「未完成，继续同步」按钮，再次点击沿用同一 batchId；收到 502 显示错误与「重试同步」按钮，保留 batchId 且不清空已显示的计数。
4. 点击书目分页与记录错误展开。

## 状态
- loading：供应商加载中，或同步请求中；同步按钮与下拉框禁用，状态文字「同步中，请勿关闭页面」。
- empty：无供应商（「暂无可用供应商」）；本批次无书目（「本批次暂无入库书目」）。
- error：网络错误、4xx/5xx、ErrorDto 的 code 与 message；提供重试按钮；GET 查询自动最多重试 2 次，固定间隔 500 毫秒。
- success：状态卡展示批次结果，书目表与错误区更新；成功计数与失败计数同时可见。

## 数据绑定与校验
- 下拉框必须选择有效 supplierId；未选择时同步按钮禁用，不发送请求。
- 同步按钮在请求进行中禁止再次提交（防重复点击）。

## 响应式与可访问性
- 窄屏（小于 640 像素）时书目表改为卡片式单列。
- 状态区使用 aria-live=polite；按钮具有可读文本；表格含 caption；颜色之外使用文字标识失败。

## 原型
本次拟定，尚未生成或确认原型，不提供在线原型链接；待确认是否需要设计稿评审。

### UI-01 · 供应商同步管理

路由：/sync

布局与组件：
单列居中容器，最大宽度 880 像素，左右留白，页面内边距紧凑。
自上而下：1) 标题「供应商同步」与一行说明；2) 供应商区：下拉框（gutendex-sim）与主按钮「同步」同行，窄屏时上下排列；3) 状态卡：批次 ID、状态徽标（运行中、已成功、部分失败、失败）、成功数、失败数、已应用页数、是否还有下一页提示；按钮「继续同步」（仅 202 时出现）与「重试同步」（仅错误时出现）；4) 书目表：列为 externalId、标题、作者、语言、下载次数，每页 20 条，底部分页按钮；5) 记录错误折叠区，默认收起，列为记录序号、externalId、错误码。
间距 8 至 12 像素，字号适中，表格行高紧凑。

原型依据：本次拟定，尚未生成或确认原型；本设计不提供在线原型链接。待确认：是否需要设计稿评审后再实施。

#### 操作与数据流

- 进入页面：自动加载供应商列表，选择 gutendex-sim
- 点击「同步」：发起 POST 同步，按钮与下拉框禁用直至响应
- 收到 202 时点击「继续同步」：沿用同一供应商再次 POST
- 收到 502 或网络错误时点击「重试同步」：再次 POST，保留批次显示
- 切换书目分页与展开记录错误折叠区

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- GET /api/suppliers → SupplierDto[]（加载下拉框，空列表进入 empty）
- POST /api/suppliers/{supplierId}/sync-batches → 200 BatchDto｜202 BatchDto｜404/409/500/502 ErrorDto
- GET /api/sync-batches/{batchId} → BatchDto（刷新状态卡）
- GET /api/sync-batches/{batchId}/books?page=1&pageSize=20 → BookPageResult（书目表）
- GET /api/sync-batches/{batchId}/record-errors?page=1&pageSize=20 → RecordErrorPageResult（错误区）

#### 界面验收

- 正常闭环：选择 gutendex-sim 并点击同步后，状态卡显示 partial_failed、成功数 2、失败数 1，书目表显示 2 行
- loading：同步请求中同步按钮与下拉框禁用，状态文字为「同步中，请勿关闭页面」，不可重复提交
- empty：无供应商时显示「暂无可用供应商」；本批次无书目时显示「本批次暂无入库书目」，两者均不显示计数
- error：502 时显示 ErrorDto.message，保留 batchId，显示「重试同步」；计数区域不显示新的成功数字；网络错误同样处理
- success：状态卡与书目表、错误区同时更新，失败记录可展开查看 MISSING_EXTERNAL_ID
- 窄屏 375 像素下所有控件可见可点击，表格切换为卡片式单列
- 状态区使用 aria-live=polite，按钮文本可读，失败状态有文字标识而非仅颜色

## 后端设计

本模块不新增业务接口，所需 API 由 MOD-02 承担；静态托管由 MOD-02 宿主配置承担。

不适用。不新增服务端类；验收依赖 MOD-02 接口。

## 前后端与跨模块契约

消费接口（不新增）：GET /api/suppliers；POST /api/suppliers/{supplierId}/sync-batches；GET /api/sync-batches/{batchId}；GET /api/sync-batches/{batchId}/books；GET /api/sync-batches/{batchId}/record-errors。
页面路由：/sync（静态页面 /sync/index.html 同源托管，路由别名由宿主配置）。

## 文档交付

- docs/sync-operator-guide.md：运营操作步骤、截图占位（待生成）、常见错误与处理
- docs/integration-scenarios.md：MS-01 四个集成场景的前置、步骤与预期结果，附执行记录模板
- docs/release-rollback.md：发布清单、环境变量、迁移执行、验证步骤、回滚与数据影响说明
- docs/config.md：运行配置项清单与默认值

验收：
- 运营按 sync-operator-guide.md 能在测试环境完成正常闭环而不需要开发者解释
- integration-scenarios.md 中每个场景都有明确 expected，且与 MS-01 集成测试一致
- release-rollback.md 明确应用回滚与数据保留策略，并标注不可自动逆转的步骤

## 模块内任务

- TASK-05：同步管理页 UI-01 实现；frontend；MS-01
- TASK-06：MS-01 端到端集成验收场景；integration；MS-01
- TASK-07：MS-01 使用、接口与发布回滚文档交付；documentation；MS-01

# 任务输入输出与执行契约

## TASK-05 · 同步管理页 UI-01 实现

实现 /sync 页面的供应商选择、同步按钮、批次状态、书目结果与错误展示，并绑定 MOD-02 接口。

依赖：TASK-02、TASK-04

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApi | SyncApiContract | TASK-02.syncApi | True | POST 同步接口的 200/202/404/409/502/500 响应结构与字段名固定 |
| queryApi | QueryApiContract | TASK-04.queryApi | True | 供应商列表、批次快照、书目与记录错误接口的字段与分页参数固定 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| uiArtifact | FrontendArtifact | TASK-06 集成场景执行，TASK-07 操作文档 | wwwroot/sync/index.html、sync.css、sync.js 可通过同源路径访问；UI-01 的四种状态与文档一致 |

### 处理步骤

1. 新建 wwwroot/sync/index.html，结构为标题、供应商区、状态区、书目区、错误折叠区
2. sync.js 启动时 GET /api/suppliers；空列表显示空状态；错误显示错误区与重试按钮
3. 选择供应商后启用同步按钮；点击时禁用按钮与下拉框，状态区进入 loading
4. POST 同步：200 显示 success 与最终计数；202 显示继续同步按钮并保留 batchId；502 或其他错误显示 ErrorDto.message 与重试按钮，保留已展示计数
5. 成功或 202 后调用 GET 批次快照、books（第 1 页）、record-errors（第 1 页）刷新界面
6. sync.css 设置最大宽度 880 像素居中，间距紧凑，小屏切换为卡片布局

### 验收条件

1. 页面可在桌面与 375 像素宽度下完整展示供应商、按钮、状态卡、书目表与错误区
2. 正常闭环：选择 gutendex-sim→点击同步→状态卡显示 partial_failed、成功 2、失败 1，书目表 2 行
3. 502 时显示错误文案与重试按钮，计数区域不显示成功数字
4. loading、empty、error、success 四种状态均可复现且文字与 ui.md 一致

### 测试场景

1. 前端单元：ErrorDto 渲染函数对 code 与 message 的展示
2. 前端单元：同步进行中按钮禁用，重复点击只发出一次 POST
3. 手动或端到端：按 integration-scenarios.md 的步骤执行，记录截图与结果

### 异常、重试与幂等

- 场景：供应商列表加载失败；行为：显示 error 状态与重试按钮；自动最多重试 2 次，间隔 500 毫秒；重试：GET 最多自动 2 次，之后由用户点击重试；幂等：只读请求，重复加载结果一致
- 场景：同步请求 502 或网络断开；行为：显示错误文案，保留 batchId，同步按钮恢复；重试时沿用同一供应商并再次 POST，由服务端续跑；重试：用户点击重试，不做界面自动循环；幂等：服务端续跑与页幂等保证不重复累计
- 场景：用户重复点击同步；行为：请求进行中按钮禁用，忽略重复点击；重试：无；幂等：前端防重；服务端仍以 running 唯一约束兜底
- 场景：书目或错误列表加载失败；行为：仅该区域显示 error，不清空状态卡；重试：同 GET 规则；幂等：只读

设计决策：直接实现，无额外设计模式

## TASK-06 · MS-01 端到端集成验收场景

在测试环境中以真实操作入口（页面与接口）复现四个集成场景，验证页面、API、数据库与状态展示的一致性。

依赖：TASK-03、TASK-05

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| uiArtifact | FrontendArtifact | TASK-05.uiArtifact | True | /sync 页面可访问，四种状态可复现 |
| batchSnapshot | BatchDto | TASK-03.batchSnapshot | True | 用于断言数据库与接口快照字段一致 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| integrationReport | IntegrationReport | MS-01 发布门槛，Issue 回写证据 | 每个场景有通过或失败的明确结论、请求与数据库断言摘要、截图或日志引用 |

### 处理步骤

1. 准备测试环境：空 PostgreSQL 库、执行迁移、种子 gutendex-sim，设置 FixturePath 指向 page1.json
2. 场景一：打开 /sync，选择 gutendex-sim，点击同步，断言页面、POST 响应、books 与 batch 表
3. 场景二：断言混合非法记录不入库、不整页拒绝、成功计数为 2
4. 场景三：设置 FailAttempts=3，首次同步断言 502 与界面错误，再次点击断言 200 且 batchId 相同
5. 场景四：使用 multi_page_a 与 multi_page_b，同页重放与崩溃恢复分别执行，断言计数与首页不重复抓取
6. 将结果汇总为 IntegrationReport，包括环境、种子版本、每个场景的通过与失败项

### 验收条件

1. 四个场景均有明确执行结论与证据引用
2. IntegrationReport 不包含未执行场景的通过声明
3. 若任一场景失败，发布门槛标记为未通过

### 测试场景

1. 端到端：正常闭环场景的页面与数据库一致性断言
2. 端到端：混合非法记录场景的计数与书目断言
3. 端到端：API 失败与重试场景的 502 与续跑断言
4. 端到端：同页重放与崩溃恢复场景的计数不重复断言

### 异常、重试与幂等

- 场景：场景中断（测试进程崩溃或环境不可用）；行为：标记该场景为未完成并保留数据库现场，不删除表，便于复现；重试：由测试负责人重新执行整套场景，不做自动循环；幂等：每次执行前重建空库，保证可重复
- 场景：断言失败；行为：记录实际与预期差异，阻断 MS-01 发布门槛；重试：修复后重新执行全部场景；幂等：同一种子与步骤得到同一结论

设计决策：直接实现，无额外设计模式

## TASK-07 · MS-01 使用、接口与发布回滚文档交付

汇编 MOD-01、MOD-02、MOD-03 的文档交付物，形成运营、接口、配置、发布与回滚文档，供 MS-01 验收。

依赖：TASK-02、TASK-04、TASK-05

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApi | SyncApiContract | TASK-02.syncApi | True | 同步接口的请求、响应与错误码完整 |
| queryApi | QueryApiContract | TASK-04.queryApi | True | 查询接口与分页参数完整 |
| uiArtifact | FrontendArtifact | TASK-05.uiArtifact | True | 页面路由、状态与操作步骤可供文档引用 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| documentationArtifact | DocumentationArtifact | MS-01 发布门槛与运营交付 | docs 目录中的文件清单、各文件用途与验收标准齐全；与接口、界面、迁移的实际内容一致 |

### 处理步骤

1. 编写 docs/sync-operator-guide.md：页面入口、选择供应商、点击同步、读取状态卡与书目表、处理 502 与 202
2. 编写 docs/sync-api.md 与 docs/data-model.md（汇编 MOD-02 文档交付物）：接口示例、错误码表、表结构与唯一约束
3. 编写 docs/adapter-simulator.md（汇编 MOD-01 文档交付物）：fixture 位置与字段映射、FailAttempts 配置
4. 编写 docs/config.md：ConnectionStrings:Default、Supplier:Simulator:FixturePath、Supplier:Simulator:FailAttempts 等默认值与用途
5. 编写 docs/integration-scenarios.md 与 docs/release-rollback.md：引用 TASK-06 场景，列出发布步骤与回滚数据策略
6. 在每份文档开头标注所对应里程碑 MS-01 与状态为设计交付，不声称已实现或已部署

### 验收条件

1. 运营文档可指导非开发人员完成正常闭环与一次失败重试
2. API 文档中的 curl 示例与 sync-api.md 的字段一致
3. release-rollback.md 明确区分应用回滚与数据保留，不可逆步骤有人工确认标注

### 测试场景

1. 文档审阅：按 sync-operator-guide.md 逐步检查截图或描述是否可复现
2. 文档审阅：curl 示例与接口契约字段逐项比对
3. 发布前检查：release-rollback.md 中的 SQL 与迁移脚本一致

### 异常、重试与幂等

- 场景：文档与接口实现不一致；行为：以实际接口为准修订文档，并在 Issue 回写差异列表，不隐瞒；重试：修订后重新核对；幂等：文档可重复生成，内容以契约为准
- 场景：文档缺少回滚数据说明；行为：视为未通过验收，补充后再交付；重试：同上；幂等：同上

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。