<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

# MOD-03 · 运营同步界面

职责：为运营提供同步管理页 UI-01，完成供应商选择、同步、批次状态轮询、失败重试与书目结果展示。

边界：只调用 MOD-02 公开 API；不计算批次状态、不直接访问数据库、不新增后端端点。

里程碑：MS-01

上游模块：MOD-02

## 模块整体设计

## 页面与模块定位
单页应用形态的静态页面 /sync，使用原生 HTML/CSS/JavaScript，无构建工具。页面文件位于 wwwroot/sync/，由 MOD-02 托管。

## 布局
- 极简舒适美学：白底、浅灰分隔线、单一强调色，字号 14–16px，行高 1.5。
- 紧凑居中：内容区最大宽度 880px，水平居中，顶部留白 24px；不使用全屏大图或大幅 hero。
- 结构自上而下：标题行 → 同步操作卡（供应商下拉、同步按钮、重试按钮） → 批次状态卡（状态徽标、已应用页数、成功数、失败数、更新时间） → 错误横幅（条件显示） → 书目表（分页器）。

## 用户动作
1. 页面加载：请求供应商列表，默认选中 gutendex-mock；请求该供应商 latest-batch，若存在则展示其状态。
2. 点击「同步」：POST /api/sync，成功后开始轮询；按钮禁用直至终态。
3. 轮询：每 1 秒 GET /api/batches/{batchId}，终态后停止；最多轮询 300 次（约 5 分钟），超出则提示“仍在进行，可稍后刷新”并停止轮询。
4. 点击「重试同步」：仅当批次 failed 时显示；POST /api/batches/{batchId}/resume，成功后恢复轮询。
5. 书目分页：上一页/下一页，每页 20 条，调用 GET /api/books。
6. 批次结束后刷新书目表第一页。

## 状态与数据流
- 页面状态：loading（供应商或书目加载中）、empty（无书目）、error（请求失败）、success（有结果且批次终态）。
- 批次状态来自 BatchStatusDto，前端仅映射展示文案：running=同步中，completed=已完成，partial_failed=部分失败，failed=失败。
- 书目数据来自 GET /api/books，与批次状态解耦，但在批次终态后刷新。

## 错误展示
- SYNC_BATCH_ACTIVE（409）：横幅“该供应商已有进行中的同步”，并自动切换到 error.batchId 的状态轮询。
- SUPPLIER_UNAVAILABLE（批次 errorCode）：横幅“供应商暂不可用，可点击重试同步”，显示「重试同步」按钮。
- BATCH_NOT_RESUMABLE / BATCH_NOT_FOUND：横幅显示服务返回的中文说明，并停止轮询。
- 网络错误或 5xx：横幅“服务暂时不可用”，保留上一次状态，允许手动刷新。

## 表单验证
- 供应商未选择时禁用同步按钮。
- 不提供自由输入框，因此无 supplierId 格式校验；服务端仍做 422 校验。

## 权限
- MS-01 无登录，页面不展示用户信息；写操作直接调用。

## 响应式与可访问性
- 宽度小于 640px 时书目表改为卡片列表，按钮全宽。
- 状态徽标使用文字，不只靠颜色；错误横幅使用 role=alert；按钮具备可见焦点样式；表格使用 th scope。
- 轮询结束后通过 aria-live=polite 通告终态。

## 原型
本次拟定，尚未生成或确认原型；不提供原型链接。

## 前端与界面设计

MS-01 的运营操作入口，必须有真实页面设计。
## 前端技术与文件（拟定）
- wwwroot/sync/index.html：页面结构与语义标签。
- wwwroot/sync/sync.css：紧凑居中样式与响应式断点 640px。
- wwwroot/sync/sync.js：状态机（idle/loading/running/terminal/error）、fetch 封装、轮询与分页。

## 状态机
- idle → loading（加载供应商）→ idle（已就绪）
- idle → running（POST /api/sync 成功）→ terminal（completed/partial_failed）或 failed
- failed → running（resume 成功）
- 任意状态 → error（请求失败，可手动刷新）

## 数据流
- 启动：load suppliers → 选中第一个 enabled → load latest-batch → 若 running 则直接轮询。
- 同步：POST /api/sync → 记录 batchId → 轮询 GET /api/batches/{batchId}。
- 终态：刷新书目第一页。

## 测试要点（设计级）
- 在 MS-01 集成测试中覆盖正常闭环、重复启动 409、失败后重试、loading/empty/error/success 四态。

### UI-01 · 供应商同步管理页

路由：/sync

布局与组件：
单列居中：内容区最大宽度 880px、顶部留白 24px；自上而下为标题行（应用名与页面名）、同步操作卡（供应商下拉框、同步按钮、条件显示的重试同步按钮）、批次状态卡（状态徽标、已应用页数、成功数、失败数、更新时间四个数值）、错误横幅（条件显示，role=alert）、书目表（列：书名、作者、语言、外部编号、最近批次）及底部分页器（上一页、页码文本、下一页）。宽度小于 640px 时书目表转为卡片列表，按钮全宽。

原型依据：本次拟定，尚未生成或确认原型；不提供在线原型链接。

#### 操作与数据流

- 进入页面自动加载供应商并默认选中 gutendex-mock，若存在最近批次则展示其状态
- 点击同步：禁用按钮，发起同步，状态卡切换为同步中并每秒刷新
- 批次到达终态后停止刷新并自动加载书目第一页
- 批次为 failed 时点击重试同步，恢复轮询直至终态
- 在书目表中点击上一页或下一页切换分页
- 出现 409 横幅时自动切换为查看已有进行中的批次

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- GET /api/suppliers → SyncApiContract.suppliers，用于填充供应商下拉框
- GET /api/suppliers/{supplierId}/latest-batch → BatchStatusDto 或 204，用于初始状态
- POST /api/sync（body: supplierId）→ 202 BatchStatusDto；错误 409 SYNC_BATCH_ACTIVE 取 error.batchId
- POST /api/batches/{batchId}/resume → 202 BatchStatusDto；错误 409 BATCH_NOT_RESUMABLE
- GET /api/batches/{batchId} → BatchStatusDto，用于每秒轮询，终态停止
- GET /api/books?supplierId=gutendex-mock&page=&pageSize=20 → {items,total,page,pageSize}

#### 界面验收

- 选择 gutendex-mock 后点击同步，按钮立即禁用，状态卡显示同步中
- mixed-3 同步结束后状态卡显示 partial_failed、成功 2、失败 1、已应用页 1，书目表显示 2 行
- 注入 503 后显示 failed 状态、错误横幅“供应商暂不可用，可点击重试同步”及重试按钮；点击后可完成
- 书目为空时显示空态文案“尚无书目，请先同步”
- 书目加载失败时显示错误态与重试按钮，批次状态卡保持不变
- 重复点击同步在 running 期间无效，并发请求只产生一个批次
- 640px 与 1280px 宽度下居中、无横向滚动，焦点可见，状态徽标包含文字

## 后端设计

页面所需接口由 MOD-02 承担；本模块不新增服务端代码。

本模块无后端职责。静态文件由 MOD-02 的宿主配置提供。

## 前后端与跨模块契约

页面绑定的 MOD-02 接口：
- GET /api/suppliers → [{supplierId,name,enabled}]
- GET /api/suppliers/{supplierId}/latest-batch → BatchStatusDto 或 204
- POST /api/sync（body: {supplierId}）→ 202 BatchStatusDto；409 SYNC_BATCH_ACTIVE
- POST /api/batches/{batchId}/resume → 202 BatchStatusDto；409 BATCH_NOT_RESUMABLE
- GET /api/batches/{batchId} → BatchStatusDto
- GET /api/books?supplierId=&page=&pageSize= → {items,total,page,pageSize}

前端不定义新的服务端字段，所有字段以 MOD-02 interfaces_markdown 为准。

## 文档交付

- docs/user-guide-sync.md：操作步骤截图占位说明、四种状态的含义、如何重试。

验收：
- 运营按文档可在页面完成同步并解释 partial_failed 的含义。
- 文档与 UI-01 的文案一致，不包含未实现的功能说明。

## 模块内任务

- TASK-04：同步管理页 UI-01 实现与状态交互；frontend；MS-01

# 任务输入输出与执行契约

## TASK-04 · 同步管理页 UI-01 实现与状态交互

实现 /sync 页面，完成供应商选择、同步、轮询、失败重试、书目分页与四种状态展示。

依赖：TASK-03

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| apiContract | SyncApiContract | TASK-03.apiContract | True | 包含供应商列表、同步、续跑、批次查询与书目查询接口的字段与错误码 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| uiArtifact | FrontendArtifact | TASK-05 浏览器集成场景与 TASK-06 用户指南 | wwwroot/sync/index.html、sync.css、sync.js 可由 /sync 访问；UI-01 的布局、动作、状态与 API 绑定一致 |

### 处理步骤

1. 编写 index.html 语义结构：标题、同步操作卡、批次状态卡、错误横幅（role=alert）、书目表与分页器
2. 编写 sync.css：白底、单一强调色、内容区最大宽度 880px 居中、640px 断点切换卡片列表、按钮可见焦点样式
3. 编写 sync.js 状态机：idle/loading/running/terminal/failed/error 与 DOM 绑定
4. 页面加载：GET /api/suppliers 填充下拉框，默认选中首个 enabled；GET latest-batch，若 204 则保持空态，否则展示其状态并在 running 时开始轮询
5. 点击同步：禁用按钮，POST /api/sync；成功则保存 batchId 并轮询；409 则展示横幅并转为轮询 error.batchId
6. 轮询：每 1000 毫秒 GET /api/batches/{batchId}，最多 300 次；终态停止并刷新书目第一页；超出次数显示“仍在进行，可稍后刷新”
7. 点击重试同步：仅 failed 时显示按钮；POST resume，成功后恢复轮询
8. 书目表：GET /api/books 每页 20 条，上一页/下一页；total 为 0 时显示空态文案
9. 错误映射：SYNC_BATCH_ACTIVE、SUPPLIER_UNAVAILABLE、BATCH_NOT_RESUMABLE、网络或 5xx 分别使用约定文案

### 验收条件

1. 页面可在 640px 与 1280px 宽度下居中、无横向滚动
2. 同步按钮在 running 期间禁用，终态后恢复
3. partial_failed 时显示成功 2、失败 1，书目表显示 2 行
4. failed 时显示“供应商暂不可用，可点击重试同步”并出现重试按钮
5. loading、empty、error、success 四态均可通过测试数据触发

### 测试场景

1. 浏览器集成：正常闭环后成功数与书目数一致
2. 浏览器集成：注入 503 后显示错误横幅与重试按钮，点击重试后完成
3. 浏览器集成：重复点击同步按钮只产生一次 POST 成功
4. 前端单元：状态映射函数对四种批次状态与 409 的文案正确

### 异常、重试与幂等

- 场景：POST /api/sync 网络错误或 5xx；行为：展示“服务暂时不可用”横幅，保留按钮可用，不开始轮询；重试：用户手动再次点击同步；页面不自动重试 POST，避免与服务端重复启动竞争；幂等：服务端唯一索引保证即使重复点击也不会产生第二个 running 批次
- 场景：轮询 GET 批次连续失败；行为：保留最后状态，横幅提示并停止轮询，显示手动刷新按钮；重试：最多自动轮询失败 3 次，间隔与正常轮询相同，之后停止；幂等：读请求幂等
- 场景：书目查询失败；行为：书目区域显示错误态与重试按钮，不影响批次状态卡；重试：用户手动重试一次请求；幂等：读请求幂等
- 场景：轮询超过 300 次仍未终态；行为：停止轮询，显示“仍在进行，可稍后刷新”；重试：用户手动刷新页面重新加载 latest-batch；幂等：读请求幂等

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。