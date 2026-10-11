<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118595375) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118595375](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118595375)

# 界面与交互设计


## MOD-01 · 供应商同步服务

## 前端与界面设计

同步页面 UI-01 由 MOD-02 承担；本模块只提供 API 契约。
本模块无前端职责。前端绑定的 API 契约在 interfaces_markdown 中明确定义，由 MOD-02 消费。

## MOD-02 · 运营同步界面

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

## MOD-03 · 验收与交付

## 前端与界面设计

本模块不承担页面实现，界面由 MOD-02 承担。
本模块无前端职责。