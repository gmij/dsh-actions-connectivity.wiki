<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118595375) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118595375](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118595375)

# MOD-02 · 运营同步界面

职责：提供运营同步管理页 /sync，完成供应商选择、启动同步、续跑、批次状态展示与书目结果展示。

边界：只负责页面布局、交互与状态展示，通过 MOD-01 的 API 读写；不直接访问数据库，不做业务计算。

里程碑：MS-01

上游模块：MOD-01

## 模块整体设计

## 页面与组件
- 单页应用形态的静态 HTML + 原生 JavaScript，由同源 /sync 提供。
- 组件：供应商选择区、同步操作区（开始同步/继续同步按钮）、批次状态卡片（状态、页数、成功、失败）、书目列表区（分页 20 条）、全局提示条（错误/成功）。
- 布局：居中单列容器，最大宽度约 960px，间距紧凑，无装饰背景。

## 状态与数据流
- 页面加载 → GET /api/suppliers 填充下拉框。
- 点击开始同步 → POST /api/sync → 成功则以返回 batchId 轮询 GET /api/batches/{batchId}（每 2 秒）并拉取书目。
- 409 batch_open：展示“已有未完成批次”提示并显示继续同步按钮，调用 POST /api/batches/{batchId}/resume。
- 轮询在终态或离开页面时停止。

## 表单与验证
供应商必选；未选择时同步按钮禁用。

## 可访问性与响应式
按钮与下拉框有可见标签；状态变化使用 aria-live=polite 区域宣布；窄屏下计数卡片纵向排列。

## 前端与界面设计

运营交互页面由本模块承担。
## 技术
同源静态 HTML/CSS/JavaScript，无构建链要求；由 ASP.NET Core 的 wwwroot 托管。

## 页面路由
/sync（UI-01）。

## 用户动作
选择供应商、开始同步、继续同步、查看批次计数、翻页查看书目。

## 加载/空/错误/成功
- loading：同步进行中按钮禁用并显示进行中文案。
- empty：无书目时显示“本批次暂无书目”。
- error：API 失败显示错误消息与“重试”按钮，展示 message 与 fields（若有）。
- success：终态显示成功/失败计数与提示语。

## 权限
无登录，所有操作对内网运营可用（待确认）。

### UI-01 · 运营同步管理页

路由：/sync

布局与组件：
页面顶部为标题“供应商同步”；主体为居中单列容器（最大宽度约 960px，紧凑间距）。自上而下：1）同步操作行，左侧供应商下拉框，右侧“开始同步”按钮（续跑时显示“继续同步”）；2）全局提示条，用于错误与成功消息；3）批次状态卡片，展示状态徽标、已处理页数、成功数、失败数；4）书目列表表格（externalId、标题、作者），下方分页按钮。无装饰性背景与大图。

原型依据：本次拟定，尚未生成或确认原型；本设计不包含在线原型链接。待确认：是否需要在 Pages 生成原型供业务确认。

#### 操作与数据流

- 打开页面自动加载供应商列表
- 选择供应商后点击开始同步，按钮进入 loading 状态
- 同步完成后查看批次状态与成功/失败计数
- 在书目区翻页查看本批次书目
- 收到 409 batch_open 时点击继续同步，调用续跑接口
- API 失败时点击重试重新请求当前操作

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- GET /api/suppliers → 200 [{supplierId, name, enabled}] 填充下拉框
- POST /api/sync {supplierId} → 202 {batchId, status}；409 {error:"batch_open", batchId}；404 supplier_not_found
- POST /api/batches/{batchId}/resume → 200 批次对象；409 batch_terminal
- GET /api/batches/{batchId} → {batchId, supplierId, status, pageCount, validCount, failedCount, hasMore, nextPageToken, lastPageId, errorMessage}
- GET /api/batches/{batchId}/books?page&pageSize → {items:[{supplierId, externalId, title, authors}], total}

#### 界面验收

- 选择 gutendex-sim 并点击开始同步后，按钮进入 loading 且禁用，直到批次终态
- 正常闭环场景下页面显示 partial_failed、成功 2、失败 1，书目列表显示 2 条
- API 返回 500 或超时时显示错误提示与重试按钮，点击重试可再次请求
- 重复点击同步在有开放批次时显示 batch_open 提示与继续同步按钮，不产生新批次
- 终态后轮询停止；刷新页面后仍可通过 batchId 查询到最近批次结果（若运营记住 batchId）
- 窄屏宽度下布局保持单列可读，按钮与下拉框可通过键盘操作，状态变化可被屏幕阅读器宣布

## 后端设计

所有后端接口由 MOD-01 承担。

本模块无后端职责。

## 前后端与跨模块契约

消费 MOD-01 的 GET /api/suppliers、POST /api/sync、POST /api/batches/{batchId}/resume、GET /api/batches/{batchId}、GET /api/batches/{batchId}/books。前端不定义新的后端接口。

## 文档交付

- docs/sync-ui.md：页面操作步骤、状态说明与错误提示含义
- 截图或说明文字不作为设计交付物；实际截图仅在实现后补充

验收：
- 按 docs/sync-ui.md 可在浏览器完成选择供应商、同步、查看计数与书目的完整操作

## 模块内任务

- TASK-03：运营同步页 /sync 实现；frontend；MS-01

# 任务输入输出与执行契约

## TASK-03 · 运营同步页 /sync 实现

实现 UI-01 同步管理页的供应商选择、同步、续跑、批次计数与书目列表，全部状态可见且可重试。

依赖：TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApi | SyncApiContract | TASK-02.syncApi | True | 包含五个接口的请求与响应字段；错误结构包含 error 与 message |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncPageUi | FrontendArtifact | TASK-04 集成验收与 TASK-05 文档 | wwwroot/sync/index.html 与配套 CSS/JS 实现 UI-01 全部动作与四种状态；按 batchId 完整传递与轮询 |

### 处理步骤

1. 页面加载调用 GET /api/suppliers 填充下拉框；失败显示 error 状态与重试按钮
2. 供应商未选择时禁用开始同步按钮
3. 点击开始同步：按钮进入 loading；调用 POST /api/sync；202 时保存 batchId 并开始每 2 秒轮询 GET /api/batches/{batchId}
4. 409 batch_open：展示提示与继续同步按钮，点击后调用 POST /api/batches/{batchId}/resume
5. 轮询结果更新 pageCount、validCount、failedCount 与状态徽标；终态停止轮询并显示 success 提示
6. 书目区调用 GET /api/batches/{batchId}/books，按 page/pageSize 翻页；total 为 0 时显示 empty 状态
7. 网络或 5xx 错误显示 error 状态及重试按钮，重试沿用上一次动作参数

### 验收条件

1. 正常闭环场景下页面显示 partial_failed、成功 2、失败 1，书目列表显示 2 条
2. API 失败时显示错误与重试按钮，重试后可恢复
3. 409 时显示继续同步按钮，续跑后状态更新
4. 键盘可完成选择供应商与同步操作，状态区域使用 aria-live=polite

### 测试场景

1. 端到端：按 MS-01 集成场景在浏览器中执行正常闭环
2. 端到端：模拟 500 后界面显示错误并可重试
3. 组件：loading/empty/error/success 四种状态渲染检查

### 异常、重试与幂等

- 场景：供应商列表加载失败；行为：显示 error 提示与重试按钮，下拉框禁用；重试：用户点击重试一次请求一次，不自动循环；幂等：GET 请求无副作用
- 场景：同步请求 API 失败；行为：显示 error 提示与重试按钮，按钮恢复可用；重试：用户手动重试；界面不自动重复 POST；幂等：后端 409 与唯一索引防止重复开放批次
- 场景：轮询失败；行为：保留最后已知状态并显示错误提示，轮询暂停，可点击重试恢复；重试：用户手动恢复；不自动无限重试；幂等：GET 请求无副作用
- 场景：续跑返回 batch_terminal；行为：刷新批次状态并隐藏继续同步按钮；重试：不重试；幂等：终态不再累计

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。