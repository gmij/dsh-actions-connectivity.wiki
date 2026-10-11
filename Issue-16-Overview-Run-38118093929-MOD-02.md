<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118093929) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118093929](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118093929)

# MOD-02 · 运营同步管理体验

职责：负责同源静态 Web 页面 `/sync` 的路由、布局、状态流转、API 绑定、用户操作反馈、可访问性与响应式展示，使运营能直接完成同步发起与结果查看。

边界：本模块拥有浏览器端交互和界面状态，但不拥有业务计数口径、数据库写入或并发幂等规则，这些由 MOD-01 提供；运行发布说明由 MOD-03 汇总。

里程碑：MS-01

上游模块：MOD-01

## 模块整体设计

### 页面目标
以最小但完整的交互页面支持运营完成：选择供应商 → 发起同步 → 查看批次状态与结果书目。页面必须能表达 loading、empty、error、success 四类状态，不以开发工具或日志替代用户反馈。

### 布局拟定
- 顶部窄栏：页面标题“同步管理”、简短说明“仅同步书目元数据，不下载正文”。
- 中央卡片区域（紧凑居中，最大宽度约 960px）：
  1. 同步操作卡：供应商下拉、开始同步按钮、最近批次号提示。
  2. 批次状态卡：状态徽标、开始/结束时间、成功/失败计数、错误提示、手动重试查询按钮。
  3. 书目结果表：标题、作者、语言、externalId。
- 页脚提示：演示数据说明与待确认边界，不展示伪造原型链接。

### 前端状态流
- 初始加载：请求供应商列表，按钮禁用。
- 供应商加载成功且有数据：允许点击开始同步。
- 启动同步提交中：禁用下拉与按钮，显示 loading。
- 启动成功：保存 batchId，开始轮询批次详情和书目结果。
- 轮询成功且状态非终态：更新状态卡，继续轮询。
- 轮询成功且终态：停止轮询，展示 success 区域及书目表。
- 任一查询失败：进入 error 提示，但保留 batchId 与已知数据，允许重试查询。

### 前端数据契约
- `SupplierOption` ← `GET /api/suppliers`
- `StartBatchResponse` ← `POST /api/sync-batches`
- `BatchDetailViewModel` ← `GET /api/sync-batches/{batchId}`
- `BookListViewModel` ← `GET /api/books?batchId=...`

### 可访问性与响应式
- 所有输入具备 label；状态徽标旁有文字。
- 小屏下表格降级为堆叠列表；按钮保持整行可点击。
- 错误信息使用可聚焦提示区，支持键盘用户阅读。

## 前端与界面设计

本模块直接承担 Web MVP 的真实用户入口。
### 页面实现拟定
- 路由：`/sync`
- 静态资源：`wwwroot/sync/index.html`、`wwwroot/assets/sync.css`、`wwwroot/assets/sync.js`
- 样式原则：极简舒适、留白克制、居中紧凑卡片、表格不超宽。
- JS 状态对象：
  - `suppliersLoading:boolean`
  - `selectedSupplierId:string|null`
  - `startSubmitting:boolean`
  - `currentBatchId:string|null`
  - `batchStatus:'idle'|'loading'|'running'|'succeeded'|'partial_failed'|'failed'|'error'`
  - `books:BookItem[]`
  - `errorMessage:string|null`
- 轮询：启动后每 2 秒查询一次批次；批次进入终态后立即拉取一次书目列表并停止轮询。
- 错误展示：
  - 启动失败：显示接口 `message`
  - 批次查询失败：显示“批次状态获取失败，可重试”
  - 书目查询失败：显示“书目结果暂时不可用，请重试”
- 成功展示：批次状态卡 + 书目表同时可见。

### UI-01 · 同步管理页

路由：/sync

布局与组件：
页面采用极简舒适、紧凑居中布局。顶部为标题与说明文案“仅同步书目元数据，不下载正文”；主体为最大宽度约 960px 的单列卡片：第一张卡片包含供应商下拉与“开始同步”按钮；第二张卡片显示当前批次号、状态徽标、开始/结束时间、成功/失败计数、错误提示及“重试查询”按钮；第三张卡片为书目结果区域，桌面端用紧凑表格展示 title/authors/languages/externalId，小屏降级为堆叠列表。底部提供演示说明与待确认边界提示。

原型依据：本次拟定，尚未生成/确认原型

#### 操作与数据流

- 打开页面后等待供应商列表加载完成
- 从下拉框选择 `Gutendex（模拟）`
- 点击“开始同步”发起批次
- 查看状态卡中的运行状态、成功/失败计数与批次号
- 在查询失败时点击“重试查询”
- 同步完成后浏览书目结果列表

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- `GET /api/suppliers` → 加载供应商下拉选项
- `POST /api/sync-batches` → 创建批次并返回 batchId
- `GET /api/sync-batches/{batchId}` → 轮询批次状态与计数
- `GET /api/books?batchId={batchId}&page=1&pageSize=20` → 加载该批次成功书目列表

#### 界面验收

- loading：首次进入页面时，供应商区域显示加载中，开始同步按钮禁用
- empty：当供应商列表为空时，页面显示“当前没有可同步供应商”，不展示可点击的开始同步按钮
- error：当启动同步或查询批次失败时，页面在状态卡内显示可读错误消息，并保留重试入口
- success：对示例数据完成同步后，页面显示批次状态 `partial_failed`、成功数量 2、失败数量 1，且书目列表展示 2 条记录
- 页面不需要跳转到其他路由即可完成整个闭环
- 所有状态文本均有明确文字，不仅靠颜色区分

## 后端设计

后端 API、数据口径和事务逻辑由 MOD-01 提供。

本模块不新增后端职责，但要求 MOD-01 的接口稳定支持前端状态切换、错误展示与轮询停止条件。

## 前后端与跨模块契约

### 与后端接口绑定
- 页面初始化：`GET /api/suppliers`
- 发起同步：`POST /api/sync-batches`
- 查询批次：`GET /api/sync-batches/{batchId}`
- 查询书目：`GET /api/books?batchId={batchId}&page=1&pageSize=20`

### 页面显示规则
- 当 `status=running`：显示“同步进行中”，书目表可先显示空状态或已返回部分数据。
- 当 `status=partial_failed`：显示黄色/中性警示徽标与文本“部分失败”，同时展示 successCount/failureCount。
- `failureCount > 0` 时，在状态卡中显示“存在记录级失败，详见后端记录”，MVP 不展开失败明细列表。
- 当 `GET /api/suppliers` 返回空列表：显示 empty 状态与“当前没有可同步供应商”。
- 当启动接口返回 409：显示“该供应商已有运行中的同步任务”，不自动重试。

## 文档交付

- docs/ui/ui.md：同步管理页路由、布局、状态、API 绑定与界面验收说明
- docs/ui/state-flow.md：前端状态机、轮询节奏、错误恢复与可访问性说明

验收：
- UI 文档足以让开发实现 `/sync` 页面而无需补猜字段或状态
- 状态流文档明确 loading/empty/error/success 的入口、退出条件与按钮禁用规则

## 模块内任务

- TASK-03：定义同步管理页与前端状态流；frontend；MS-01

# 任务输入输出与执行契约

## TASK-03 · 定义同步管理页与前端状态流

形成 `/sync` 页面、组件布局、用户动作、状态转换、API 绑定和错误反馈的完整前端概要设计。

依赖：TASK-01、TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApiContract | SyncApiContract | TASK-01.syncApiContract | True | 必须提供页面初始化、启动批次、批次查询和书目查询接口字段 |
| syncFlowDesign | SyncFlowDesign | TASK-02.syncFlowDesign | True | 必须提供批次状态、终态、错误恢复和轮询停止条件 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncUiContract | SyncUiContract | TASK-04 集成测试设计与 TASK-05 UI/使用文档 | 页面路由、布局、状态、用户动作、API 绑定与验收标准完整 |

### 处理步骤

1. 定义 `/sync` 页面信息架构与紧凑居中布局
2. 定义页面状态机：供应商加载、同步提交中、批次轮询中、查询失败、终态展示
3. 将后端状态枚举映射为用户可读文案和颜色/样式变体
4. 定义按钮禁用、错误提示、空状态、成功结果表格与移动端堆叠展示规则
5. 说明前端如何保留 `batchId` 并在查询失败后执行人工重试

### 验收条件

1. 页面至少覆盖 supplier 选择、同步按钮、批次状态、成功/失败计数与书目结果列表
2. 状态集合包含 loading/empty/error/success 且有明确进入条件
3. 页面 API 绑定字段与 TASK-01 契约完全一致，无前端自造字段

### 测试场景

1. 设计校对：从用户点击到看到 2 条书目和 2/1 计数的路径完整
2. 设计校对：API 错误时页面仍保留可恢复入口

### 异常、重试与幂等

- 场景：启动同步接口返回 409 或 400；行为：页面在状态卡中展示后端 message，不进入轮询；保留下拉框供用户重新选择或稍后再试；重试：不自动重试，需用户再次点击；幂等：同一失败响应不会改变已展示的成功结果
- 场景：批次查询接口返回 500；行为：页面进入 error 状态并保留当前 batchId，提供“重试查询”入口；重试：用户点击重试后重新调用查询接口；不做无限自动重试；幂等：重试仅重新获取服务器状态，不在前端重复累计任何计数

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。