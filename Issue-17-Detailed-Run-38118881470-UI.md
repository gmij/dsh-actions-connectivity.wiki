<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

# 界面与交互设计


## MOD-01 · 供应商适配

## 前端与界面设计

页面由 MOD-03 承担；本模块仅为进程内适配器。
本模块无前端职责。页面对适配器的影响仅通过 MOD-02 API 间接体现（书目与批次状态）。

## MOD-02 · 同步与持久化

## 前端与界面设计

页面由 MOD-03 承担；本模块仅托管其静态文件。
本模块不设计页面交互。托管路径为 /sync 与 /static，页面文件由 MOD-03 产出。

## MOD-03 · 运营同步界面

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

## MOD-04 · 验收与交付

## 前端与界面设计

本模块不承担页面实现，页面由 MOD-03 承担。
本模块不设计页面。验收时通过浏览器执行 UI-01 场景，但页面产物归 MOD-03。