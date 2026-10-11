<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118091664) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118091664](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118091664)

# MVP 里程碑与集成发布

交付单位是可交互的里程碑；模块内任务是实现单元，单任务完成不代表 MVP 已验收或发布。

## MS-01 · 模拟 Gutendex 同步管理 MVP

用户价值：运营可以通过页面启动一次模拟 Gutendex 同步，并直接看到批次状态、成功/失败数量以及同步入库的书目列表，具备真实可操作、可集成验收、可独立发布的第一版能力。

前置里程碑：无

### 用户操作闭环

1. 运营打开 /ops/sync 页面，页面自动加载可用供应商列表
2. 运营选择“模拟 Gutendex”并点击“开始同步”
3. 前端调用启动接口获得 batchId，并显示处理中状态
4. 后端按单批次串行规则处理该批次第一页模拟数据
5. 处理完成后前端轮询批次详情与书目列表
6. 运营在同一页面看到 batch 状态为 partial_failed、成功 2、失败 1，并看到 2 条合法书目

### 跨模块交付任务

| 模块 | 任务 | 层次 | 目标 |
|---|---|---|---|
| MOD-01 | TASK-101 | backend | 提供运营页面可直接使用的供应商列表与启动批次接口契约，并明确供应商可用性校验、权限要求和启动响应字段。 |
| MOD-01 | TASK-102 | backend | 定义模拟 Gutendex 数据读取、pageId 稳定派生、分页 DTO 传递、单批次串行执行和供应商读取失败重试规则。 |
| MOD-02 | TASK-103 | backend | 定义 batch_pages、books、rejected_book_records 和 sync_batches 的事务写入规则，保证记录级非法数据分离、同页重放不重复累计、终态重放稳定。 |
| MOD-02 | TASK-104 | backend | 向前端提供可直接渲染的批次摘要与书目列表接口，并统一结构化错误响应以支撑页面错误展示与重试。 |
| MOD-03 | TASK-105 | frontend | 定义同源静态前端页面、组件布局、表单校验、轮询与错误重试行为，使运营可以从页面完成一次同步并查看结果。 |
| MOD-03 | TASK-106 | integration | 将页面、API、数据库和崩溃恢复要求组织成可复现的集成测试设计，确保里程碑发布前可做真实入口验收。 |
| MOD-03 | TASK-107 | documentation | 形成本轮设计交付所需文档清单与验收标准，覆盖 UI 说明、接口契约、配置、测试、发布和回滚。 |

### 集成验收：正常用户闭环：页面启动模拟同步并展示结果

前置条件：测试环境为本地或测试服务器：ASP.NET Core 8 单体应用 + PostgreSQL 空库；已执行数据库迁移；已导入供应商种子 supplierId=gutendex-sim, displayName=模拟 Gutendex, isEnabled=true；模拟供应商返回单页 3 条记录，其中 2 条合法、1 条 externalId 缺失；浏览器已具备内网运营访问权限，所有 API 请求携带 X-Internal-Operator

操作：
1. 访问 /ops/sync
2. 确认页面展示供应商下拉框与开始同步按钮
3. 选择“模拟 Gutendex”并点击“开始同步”
4. 等待页面自动轮询批次详情和书目列表直到显示终态
5. 查看数据库 sync_batches、batch_pages、books、rejected_book_records

预期：
- 页面从 loading 进入 success 状态，不跳转到其他页面
- 页面展示批次状态 partial_failed、成功数量 2、失败数量 1、处理页数 1
- 页面书目表格展示 2 条合法书目，字段包含 externalId、title、authors、languages、downloadCount
- sync_batches 中存在 1 条批次记录，status=partial_failed
- batch_pages 中存在 1 条页面结果，success_count=2 且 failure_count=1
- books 中存在 2 条记录，唯一键为 supplierId/externalId
- rejected_book_records 中存在 1 条记录，reason_code=missing_external_id

### 集成验收：混合非法记录不拒绝整页

前置条件：同正常闭环的测试环境与种子；模拟供应商固定返回 2 条合法记录和 1 条 externalId 缺失记录

操作：
1. 调用 POST /api/ops/sync/batches 启动同步
2. 轮询 GET /api/ops/sync/batches/{batchId} 到终态
3. 查询 GET /api/ops/sync/batches/{batchId}/books
4. 检查 rejected_book_records

预期：
- 启动接口返回 202 Accepted 与有效 batchId
- 终态不是 failed，而是 partial_failed
- 书目列表返回 2 条合法记录而不是 0 条
- 非法记录被单独审计，且不会阻断合法记录落库

### 集成验收：批次查询 API 临时失败时界面展示错误并支持重试

前置条件：前端页面与批次启动接口正常；测试环境可通过开关让第一次 GET /api/ops/sync/batches/{batchId} 返回 503，后续请求恢复 200

操作：
1. 访问 /ops/sync 并启动同步
2. 让首次批次详情查询返回 503
3. 观察页面错误提示
4. 点击页面“重试查询”按钮
5. 等待后续查询成功

预期：
- 页面进入 error 状态区域，保留 batchId 与已选供应商，不丢失上下文
- 错误文案明确为“批次状态获取失败，请重试”或等效语义，不显示未处理异常堆栈
- 点击重试后页面重新进入 loading，再在成功后显示最终 partial_failed 结果
- 不会重复创建新批次，不会因为前端重试而增加数据库计数

### 集成验收：同页重放不重复计数

前置条件：已创建一个运行中的批次 batchId=B1；页面幂等键 pageId 由 supplierId + 请求游标稳定派生，第一页 pageId 固定；数据库允许手工或测试桩重复调用页持久化应用服务

操作：
1. 首次处理 batchId=B1 的 pageId=P1
2. 记录 sync_batches.success_count/failure_count 与 batch_pages 结果
3. 以相同 batchId=B1、pageId=P1、相同记录内容再次调用页处理
4. 重新查询 sync_batches 与 batch_pages

预期：
- 第二次调用返回已存在页面结果或等效稳定响应
- sync_batches.success_count 仍为 2，failure_count 仍为 1，processed_page_count 仍为 1
- batch_pages 中仍只有 1 条 (batchId,pageId) 记录
- books 表无重复记录，rejected_book_records 不新增重复累计记录

### 集成验收：页提交后汇总前崩溃恢复

前置条件：测试桩可在 batch_pages 与 books 事务提交成功后、HTTP 响应前模拟应用崩溃；批次 batchId=B2 的第一页内容与示例数据一致

操作：
1. 启动批次 B2 的第一页处理并在提交后模拟崩溃
2. 重启应用或重新调用同一页处理入口
3. 查询 sync_batches、batch_pages、books 与批次详情 API

预期：
- 恢复后根据已存在的 (batchId,pageId) 识别该页已应用，不再次累计
- 批次最终仍为 partial_failed，成功 2、失败 1
- 数据库中 books 总数与该批次结果保持一次处理的数量，不出现双倍计数
- 批次详情 API 返回稳定终态，前端可正常展示

### 发布门槛

- MS-01 所有 frontend/backend/integration/documentation 任务完成且验收通过
- 供应商列表、启动同步、批次查询、书目查询 4 个接口契约与页面绑定一致
- 按集成测试场景验证正常闭环、混合非法记录、API 失败重试、同页重放幂等、提交后崩溃恢复
- 数据库迁移、供应商种子、环境配置、操作步骤、回滚方案均已写入文档并可复述执行
- 页面在桌面窄宽布局下可操作，具备 loading/empty/error/success 四态

### 发布方案

前端产物为同源静态文件：`wwwroot/ops/sync/index.html`、`styles.css`、`app.js`；后端产物为 ASP.NET Core 8 单体应用，包含供应商目录、同步 API、批次与书目查询 API、模拟供应商适配器、事务持久化服务。发布前执行 PostgreSQL 迁移，导入 `gutendex-sim` 供应商种子，配置 `ConnectionStrings:AppDb`、`SyncProviders:GutendexSim:Enabled=true`、`SyncProviders:GutendexSim:SeedMode=sample-page-3-records`、运营入口请求头校验开关。发布步骤：1）部署后端应用版本；2）部署同源静态资源；3）执行数据库迁移与种子；4）按 `docs/runbooks/mvp-sync-release.md` 打开 `/ops/sync` 完成一次人工验证；5）记录批次 ID、API 响应与数据库截图作为发布证据。

### 回滚方案

若发布后页面或 API 不可用，先回滚应用版本到前一稳定版本并恢复上一版静态资源；若本次数据库迁移仅新增表/索引且向后兼容，则保留结构不回退，避免破坏已写入的批次与书目数据。若必须阻止新流量，先关闭 `SyncProviders:GutendexSim:Enabled` 配置并返回维护提示。对已写入的同步数据不做简单删除回滚；如需清理，只允许按批次 ID 执行受控补偿脚本并保留审计记录，防止误删历史书目。因为 books 采用 upsert，回滚应用版本不会自动恢复被新批次更新的元数据，需在文档中明确这是不可简单逆转的数据影响。

