<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

[打开本轮交互原型](http://gmij.win/dsh-actions-connectivity/previews/issue-17/runs/38129771299/)

![桌面界面](http://gmij.win/dsh-actions-connectivity/previews/issue-17/runs/38129771299/desktop.png)

[查看手机界面图](http://gmij.win/dsh-actions-connectivity/previews/issue-17/runs/38129771299/mobile.png)

# MOD-03 · 运营同步界面

职责：同步管理页 UI-01：供应商选择、同步按钮、批次状态、书目结果、错误明细与重试。

边界：不直接访问数据库；不持久化业务状态；不解析供应商协议。

里程碑：MS-01

上游模块：MOD-02

## 模块整体设计

### 页面与数据
- 单页 /sync，由同源静态资源提供。
- 页面内存状态：suppliers、selectedSupplierId、batchId、batchSummary、booksPage、booksPageSize（初始 20）、errorsPage（初始 1）、uiState（loading/empty/error/success）。

### 交互规则
- 页面加载：调用 API-01 填充下拉并默认选中唯一供应商。
- 点击同步：禁用按钮；调用 API-02；成功则展示批次摘要并调用 API-04 加载第一页；失败则展示错误并提供重试。
- 查看错误明细：调用 API-05。
- 书目分页：调用 API-04 切换页码。

## 前端与界面设计

本模块承担运营同步页面。
### 路由与布局
- 路由 /sync；居中单列卡片，最大宽约 880px，紧凑间距；390px 下统计区两列。
- 区块顺序：标题与说明；供应商选择、模拟场景选择（混合非法记录、API 失败、空数据）与同步按钮；批次状态卡片（状态、成功、失败、页数、是否还有下页）；书目结果表格与分页；错误明细区。

### 状态
- loading：同步按钮禁用并显示「同步中…」，状态区显示加载文字。
- empty：书目为空时显示「暂无书目」，统计仍显示。
- error：显示 code 与 message，显示「重试」按钮，保留上一次书目并标注未更新。
- success：显示批次状态与计数，书目列表更新。

### 表单验证
- 未选择供应商时同步按钮禁用，并提示「请选择供应商」。

### 可访问性
- 所有控件有 label；状态文本区域 aria-live=polite；表格含表头；按钮焦点可见。

### 数据流
- 同步成功后以 API-02 返回的 batchId 作为 API-03、API-04、API-05 的路径参数。

### UI-01 · 供应商同步管理

路由：/sync

布局与组件：
整体居中单列，最大宽约 880px，内边距 20px，白色卡片、浅灰背景，紧凑行距。区块自上而下：1）标题「供应商同步」与说明；2）操作行：供应商下拉、模拟场景下拉（混合非法记录 / API 失败 / 空数据）、同步按钮；3）批次状态卡片：状态文字与 batchId，下方四格统计（成功、失败、页数、是否还有下页）；4）书目结果卡片：表格（externalId、书名、作者、语言）与分页按钮；5）错误明细卡片：按钮「查看错误明细」与折叠列表。手机 390px 时统计区两列，操作行换行，页面不横向溢出。

原型依据：本轮 delivery.prototype_html，发布后由可信流水线回填 Pages 链接与截图

#### 操作与数据流

- 页面加载→供应商下拉自动加载并默认选中 gutendex-sim
- 选择模拟场景→点击同步→按钮禁用并显示同步中→成功后显示批次状态与书目
- 同步失败（502）→显示错误与重试按钮→点击重试再次同步
- 批次运行中（409）→显示 batchId→点击查看状态刷新
- 点击查看错误明细→显示 rawIndex、错误码与说明
- 书目分页→切换页码加载 API-04 数据

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- API-01 GET /api/suppliers：页面加载填充下拉
- API-02 POST /api/sync：同步按钮
- API-03 GET /api/batches/{batchId}：查看状态与刷新
- API-04 GET /api/batches/{batchId}/books：书目表格与分页
- API-05 GET /api/batches/{batchId}/record-errors：错误明细

#### 界面验收

- 默认首屏可见供应商下拉、同步按钮、批次状态区、两条示例书目与查看错误明细入口
- 点击同步后 loading 状态按钮禁用；成功后显示 partial_failed、成功 2、失败 1、页数 2
- API-02 返回 502 时显示 UPSTREAM_UNAVAILABLE 与重试按钮，重试后可进入成功状态
- 书目为空时显示「暂无书目」，统计仍显示
- 390px 宽度下无横向滚动条

## 后端设计

接口由 MOD-02 承担。

本模块不包含后端实现。

## 前后端与跨模块契约



[完整接口目录](Issue-17-Detailed-Run-38129771299-APIs) · [页面参数映射](Issue-17-Detailed-Run-38129771299-Bindings)

### 内部程序接口

消费 API-01 至 API-05，字段映射见 delivery.bindings（BIND-01 至 BIND-05）。
前端不直接访问外部供应商。

## 文档交付

- docs/sync/ui-operator-guide.md：运营操作步骤、状态含义、错误处理与重试说明

验收：
- 运营按文档可以完成正常闭环与错误重试
- 截图与 Pages 链接由可信流水线发布后回填，本文不伪造链接

## 模块内任务

- TASK-04：同步管理页 UI-01 可操作实现；frontend；MS-01

# 任务输入输出与执行契约

## TASK-04 · 同步管理页 UI-01 可操作实现

实现 /sync 页面，完成供应商加载、同步、批次状态与书目展示、错误明细与重试，并覆盖四种界面状态。

依赖：TASK-02、TASK-03

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApi | SyncApiContract | TASK-03.syncApi | True | API-01、API-02、API-03 的请求响应字段与 BIND-01、BIND-02、BIND-03 一致 |
| booksApi | BooksApiContract | TASK-02.booksApi | True | API-04、API-05 的分页字段与 BIND-04、BIND-05 一致 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| syncPage | FrontendArtifact | TASK-05 集成场景执行 | /sync 页面包含 loading、empty、error、success 四种状态，按钮与错误重试可操作 |

### 处理步骤

1. 新增 wwwroot/sync/index.html、sync.js、sync.css；页面结构遵循 MOD-03 布局
2. 页面加载调用 API-01，填充下拉并默认选中唯一供应商
3. 同步按钮点击：禁用按钮，状态设为 loading，调用 API-02，请求体 supplierId 取自下拉
4. API-02 返回 200：写入批次摘要，状态区展示 status、successCount、failedCount、pagesApplied、hasMore；调用 API-04 page=1、pageSize=20 填充书目
5. API-02 返回 409 或 502：展示 code 与 message；409 时提示批次运行中并提供「查看状态」，调用 API-03 刷新；502 时显示「重试」按钮并保留上一次书目
6. 书目为空时显示 empty 文案；点击查看错误明细调用 API-05 并展示列表
7. 手机 390px 下统计区两列，表格容器可横向滚动，页面本身不横向溢出

### 验收条件

1. 在 Chromium 桌面与 390px 视口下页面无横向溢出
2. 同步成功后界面显示 partial_failed、成功 2、失败 1，书目 2 行
3. 502 时显示错误文案与重试按钮，重试后界面刷新为成功状态
4. 加载中按钮禁用，重复点击无效

### 测试场景

1. 端到端：正常闭环展示与数据库计数一致
2. 端到端：502 错误与重试
3. 组件：空书目展示 empty 文案
4. 视觉：桌面与 390px 截图无溢出（由可信流水线截图）

### 异常、重试与幂等

- 场景：API-01 加载失败；行为：下拉显示「供应商加载失败」，同步按钮保持禁用，提示刷新页面；重试：用户手动刷新页面，不自动轮询；幂等：只读请求，无副作用
- 场景：API-02 返回 502；行为：展示 UPSTREAM_UNAVAILABLE 与 message，保留上一次书目；显示重试按钮；重试：用户点击重试后再次调用 API-02；前端不自动重试；幂等：服务端恢复同一批次，前端不生成批次标识
- 场景：API-02 返回 409；行为：显示 BATCH_RUNNING 与 batchId，允许调用 API-03 查看状态；重试：用户手动再次点击；幂等：不重复提交同一批次
- 场景：API-04 或 API-05 失败；行为：局部错误提示，不影响批次统计展示；重试：用户点击分页或错误明细按钮重试；幂等：只读请求

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。