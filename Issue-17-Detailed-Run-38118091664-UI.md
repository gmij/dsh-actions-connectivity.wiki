<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118091664) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118091664](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118091664)

# 界面与交互设计


## MOD-01 · 供应商接入与同步编排

## 前端与界面设计

本模块不直接承载页面，所有用户可见的操作入口与结果反馈由 MOD-03 的同步管理页承担。
虽然本模块无页面实现职责，但其接口必须支持 MOD-03 的页面体验：供应商列表应足够驱动下拉框渲染，启动批次应立即返回 `batchId` 供前端进入轮询，错误码需可映射为清晰的表单或页面提示。

## MOD-02 · 书目持久化与批次状态

## 前端与界面设计

本模块只负责数据正确性和查询接口，不直接提供页面；批次状态和书目展示由 MOD-03 页面消费这些接口实现。
虽无独立页面职责，本模块仍需为 UI 提供可直接渲染的稳定字段：批次状态、成功/失败数量、处理页数、终态时间、页结果列表与书目列表。错误响应应是结构化 JSON，便于 MOD-03 做用户可读错误提示。

## MOD-03 · 运营界面与交付文档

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