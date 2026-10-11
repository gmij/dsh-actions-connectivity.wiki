<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

[打开本轮交互原型](http://gmij.win/dsh-actions-connectivity/previews/issue-16/runs/38128528526/)

![桌面界面](http://gmij.win/dsh-actions-connectivity/previews/issue-16/runs/38128528526/desktop.png)

[查看手机界面图](http://gmij.win/dsh-actions-connectivity/previews/issue-16/runs/38128528526/mobile.png)

# MOD-02 · 运营同步界面

职责：同步管理页 UI-01：供应商选择、同步按钮、批次状态、书目结果、错误明细与重试。

边界：只调用 MOD-01 的 API，不持有业务数据，不实现同步规则；模拟模式切换仅用于原型演示，不进入生产界面。

里程碑：MS-01

上游模块：MOD-01

## 模块整体设计

## 模块整体

MOD-02 将运营操作映射为 UI-01 的交互：加载供应商、触发同步、展示批次状态与书目、展示错误明细与重试。

页面以单页静态资源方式由应用同源托管，路由为 /sync。刷新页面时若地址带 batchId 参数，则通过 API-03 恢复批次摘要，并以 API-04 加载书目。

状态数据只存在于页面内存与 URL 查询参数（batchId）中，不使用本地存储保存业务数据。

前端不做任何业务计算：成功、失败计数与状态文字均直接取自 API 响应。

## 前端与界面设计

本模块承担 UI-01 页面全部职责。
## 页面与布局

- 路由 /sync，单页，最大宽度约 880 像素，居中，内边距紧凑；移动端 390 像素宽度下竖向堆叠，不出现横向滚动。
- 顶部工具条：供应商下拉（SupplierSelect，来自 API-01，默认选中第一个启用项）、同步按钮（SyncToolbar）、重试按钮（仅在 502 或 paused 状态显示）。
- 批次状态卡（BatchStatusCard）：状态徽标、成功数、失败数、已应用页数、批次 ID（截短显示，悬停可见完整值）。
- 书目列表（BookList）：标题、作者、externalId、语言、pageId 截断；每页 50 条，提供加载更多按钮。
- 错误明细入口（ErrorDetailPanel）：按钮展开列表，展示 externalId（为空时显示「缺失」）、reason 的中文说明与 pageId。

## 用户动作

1. 页面加载：调用 API-01 填充供应商；若 URL 含 batchId，调用 API-03 与 API-04 恢复视图。
2. 选择供应商并点击同步：禁用同步与重试按钮，调用 API-02，body 为 supplierId 与 resumeBatchId null。
3. 同步成功（200）：更新批次卡，调用 API-04 刷新书目，恢复按钮。
4. 同步失败（502）：显示错误文案与批次 ID，显示重试按钮。
5. 点击重试：调用 API-02，body 携带当前 batchId 作为 resumeBatchId；成功后隐藏重试按钮。
6. 409 BATCH_RUNNING 或 BATCH_PAUSED：提示「该供应商有未完成批次」，并显示该批次 ID 的续跑入口。
7. 点击加载更多：调用 API-04，offset 递增 50，追加列表。

## 状态

- loading：同步或加载时，按钮禁用，状态区显示「同步中…」。
- empty：书目为 0 条时显示「暂无书目，请先同步」；批次为空数据时显示「本次供应商无数据」。
- error：显示 code 对应的中文文案与 message，保留批次 ID，允许重试。
- success：状态徽标与计数更新，书目列表刷新。

## 表单验证

- 未选择供应商时同步按钮禁用。
- 不向 API 发送空 supplierId。

## 可访问性

- 状态区使用 aria-live=polite 播报结果。
- 按钮有可见文字，颜色对比满足 AA，焦点环可见。

## 原型

本轮 delivery.prototype_html 为离线模拟，使用与 delivery.apis 示例一致的数据，演示正常、混合非法、空数据与失败重试四种情形。

### UI-01 · 供应商同步管理

路由：/sync

布局与组件：
单列居中容器，最大宽约 880 像素，内边距 20 像素，圆角边框，背景白色，页面背景浅灰绿。自上而下依次为：标题行；工具条（供应商下拉、同步按钮、重试按钮，窄屏换行）；批次状态卡（徽标、成功数、失败数、已应用页数、批次 ID）；书目卡（标题行含总数，列表含标题、作者、externalId、语言、pageId，末尾加载更多）；错误明细卡（按钮折叠展开）。390 像素宽度下各区块纵向堆叠，表格改为卡片式行，无横向滚动。

原型依据：本轮 delivery.prototype_html，发布后由可信流水线回填 Pages 链接与截图

#### 操作与数据流

- 页面加载→加载供应商列表与可选的 batchId 恢复
- 选择供应商→点击同步→查看批次状态与书目
- 同步失败→查看错误明细→点击重试续跑
- 点击加载更多书目
- 展开或收起错误明细

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- API-01 GET /api/suppliers：页面加载，填充 SupplierSelect（BIND-01）
- API-02 POST /api/sync：同步与重试按钮（BIND-02、BIND-03）
- API-03 GET /api/batches/{batchId}：带 batchId 刷新恢复（BIND-04）
- API-04 GET /api/books：书目首屏与加载更多（BIND-05）

#### 界面验收

- 选择 gutendex-sim 并点击同步后，按钮进入禁用加载，结束后显示成功 2、失败 1 与书目 2 条
- 502 时显示 UPSTREAM_UNAVAILABLE 对应文案，并出现重试按钮；重试成功后按钮隐藏且计数正确
- 书目为空时显示空状态文案，不显示空表格
- 390 像素宽度下无横向滚动，四种状态均可见

## 后端设计

后端 API 由 MOD-01 承担，本模块仅消费其契约。

本模块无服务端业务逻辑。静态资源由应用同源提供，不需要单独服务。

## 前后端与跨模块契约



[完整接口目录](Issue-16-Overview-Run-38128528526-APIs) · [页面参数映射](Issue-16-Overview-Run-38128528526-Bindings)

### 内部程序接口

前端内部模块：

- SyncPageController：页面状态机与事件处理，负责把 API 响应映射到视图状态。
- ApiClient：统一封装 fetch 调用，返回 status 与 JSON；只访问 delivery.apis 中定义的路径。
- 视图组件：SupplierSelect、SyncToolbar、BatchStatusCard、BookList、ErrorDetailPanel。

外部接口仅使用 API-01、API-02、API-03、API-04；字段映射见 delivery.bindings。

## 文档交付

- docs/sync-ui.md：页面入口、操作步骤、四种状态的截图位置说明（截图由流水线生成后回填）

验收：
- 按文档可从 /sync 完成一次正常同步并看到结果
- 文档中的状态与错误提示与 UI-01 的 states 一致

## 模块内任务

- TASK-03：同步管理页可操作实现；frontend；MS-01

# 任务输入输出与执行契约

## TASK-03 · 同步管理页可操作实现

实现 UI-01 同步管理页，完成供应商选择、同步、批次状态、书目与错误明细、重试与四种状态展示，并绑定 API-01 至 API-04。

依赖：TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApi | SyncApiContract | TASK-02.syncApi | True | 包含 API-01 至 API-04 的路径与响应结构；绑定字段必须存在于契约中 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| uiArtifact | FrontendArtifact | TASK-04 集成验证、TASK-05 文档 | /sync 页面可在桌面与 390 像素宽度下完成 MS-01 用户旅程，四种状态与 UI-01 验收条件一致 |

### 处理步骤

1. 加载 static/sync/index.html 与 sync.js，路由 /sync 由应用同源托管
2. 页面加载调用 API-01，填充 SupplierSelect；无供应商时同步按钮禁用
3. 读取 URL batchId，若存在则调用 API-03 与 API-04 恢复视图
4. 点击同步：禁用按钮，状态区显示同步中，调用 API-02（resumeBatchId=null）
5. 200 时更新 BatchStatusCard，调用 API-04 刷新 BookList；502 时显示错误文案、批次 ID 与重试按钮
6. 重试按钮调用 API-02，resumeBatchId 为当前 batchId；成功后隐藏重试按钮
7. 409 时显示对应提示；错误明细展开显示 externalId 与 reason 中文说明

### 验收条件

1. 选择 gutendex-sim 点击同步，能看到成功 2、失败 1、书目 2 条
2. 502 后显示重试按钮，重试成功后计数正确且无重复
3. 空数据时显示空状态文案
4. 390 像素宽度下无横向滚动，四种状态可见

### 测试场景

1. 端到端：正常同步后状态与列表与 API 响应一致
2. 端到端：502 后重试按钮出现并能续跑
3. 组件：loading 状态下同步与重试按钮禁用

### 异常、重试与幂等

- 场景：API-02 返回 502；行为：显示 UPSTREAM_UNAVAILABLE 对应文案与 batchId，保留计数，显示重试按钮；重试：由用户点击重试，最多在一次页面会话中调用 API 一次，不做自动重试；幂等：resumeBatchId 保证续跑不重复计数
- 场景：API-01 或 API-04 失败；行为：显示错误状态与重新加载按钮，不清空已有数据；重试：由用户手动重新加载；幂等：读取接口无副作用
- 场景：网络中断；行为：显示网络错误提示，恢复按钮可用；重试：用户再次点击；幂等：同步请求带 resumeBatchId 时可安全重试

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。