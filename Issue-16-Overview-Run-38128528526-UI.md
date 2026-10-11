<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

[打开本轮交互原型](http://gmij.win/dsh-actions-connectivity/previews/issue-16/runs/38128528526/)

![桌面界面](http://gmij.win/dsh-actions-connectivity/previews/issue-16/runs/38128528526/desktop.png)

[查看手机界面图](http://gmij.win/dsh-actions-connectivity/previews/issue-16/runs/38128528526/mobile.png)

# 界面与交互设计


## MOD-01 · 供应商适配与同步服务

## 前端与界面设计

页面由 MOD-02 承担；本模块只提供 JSON API。
本模块无页面职责。UI-01 对本模块的依赖已在 delivery.apis 与 delivery.bindings 中明确；前端不得直接访问数据库。

## MOD-02 · 运营同步界面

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

## MOD-03 · 验收与交付

## 前端与界面设计

页面由 MOD-02 承担；本模块只验证页面结果。
本模块不实现页面。集成验证时需要驱动 UI-01，验证步骤与预期见 MS-01 的 integration_tests。

[逐接口契约](Issue-16-Overview-Run-38128528526-APIs) · [页面请求与响应映射](Issue-16-Overview-Run-38128528526-Bindings)
