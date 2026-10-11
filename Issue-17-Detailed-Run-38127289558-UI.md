<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38127289558) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38127289558](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127289558)

# 界面与交互设计


## MOD-01 · 供应商适配（模拟 Gutendex）

## 前端与界面设计

本模块不产生用户界面，界面由 MOD-03 的 UI-01 承担。
不适用。前端只通过 MOD-02 的 HTTP 接口间接消费本模块结果。

## MOD-02 · 同步应用、批次与持久化

## 前端与界面设计

本模块提供接口，界面由 MOD-03 的 UI-01 承担。
不适用。接口字段与错误码须与 UI-01 绑定一致。

## MOD-03 · 运营同步界面与交付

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