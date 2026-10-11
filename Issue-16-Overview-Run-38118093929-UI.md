<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118093929) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118093929](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118093929)

# 界面与交互设计


## MOD-01 · 供应商同步与持久化服务

## 前端与界面设计

真实页面由 MOD-02 统一承担，本模块只提供 UI 所需 API 与状态语义。
虽然本模块不拥有页面，但需保证向 MOD-02 提供稳定的 UI 契约：启动同步返回 batchId；批次查询返回状态、计数、页摘要；书目查询返回当前批次成功记录；错误响应包含 code/message/traceId 以便界面展示与重试。

## MOD-02 · 运营同步管理体验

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

## MOD-03 · 集成验收与交付文档

## 前端与界面设计

页面本体由 MOD-02 承担，本模块仅记录其运行与验收方法。
本模块不设计新页面，但文档需说明从浏览器访问 `/sync` 的用户入口、预期页面状态与截图/证据采集位置。