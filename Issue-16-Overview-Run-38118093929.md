<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118093929) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118093929](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118093929)

# 概要设计

慢读书库 MVP 概要设计：交付一个可独立验收与发布的同步管理闭环。运营在同源静态 Web 页面选择模拟 Gutendex 供应商并启动同步，系统按页拉取模拟元数据，保留记录级校验输入，在短事务内完成书目 upsert 与页结果落库，最终在页面展示批次状态、成功/失败数量与书目列表。当前仅覆盖单供应商、手动触发、单批次串行处理；第二供应商、定时调度与正文下载明确列入后续路线图。以下设计基于 Issue 已给定业务约束与仓库中的概要基线说明，所有 API、表结构、类与页面均为本次拟定，尚待业务确认。

## MVP 里程碑

- MS-01 · 模拟 Gutendex 手动同步首个可用闭环：运营可在一个页面上选择模拟 Gutendex 供应商并发起同步，看到书目列表、批次状态以及成功/失败数量，从而验证页面、API、同步、持久化和反馈的完整可用性。

## 模块导航

| 模块 | 职责与边界 | 涉及里程碑 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 供应商同步与持久化服务](Issue-16-Overview-Run-38118093929-MOD-01) | 负责供应商目录、启动同步、模拟 Gutendex 页获取与适配、记录级校验分离、书目 upsert、批次与页持久化、幂等与并发控制，以及供前端查询的批次和书目 API。；本模块拥有领域对象 Supplier、SyncBatch、SyncPage、Book、SyncRecordFailure 的后端数据规则与存储契约；不负责页面布局与浏览器交互，这些由 MOD-02 承担；不负责最终运行/发布手册编排，这些由 MOD-03 承担。 | MS-01 | 无 |
| [MOD-02 · 运营同步管理体验](Issue-16-Overview-Run-38118093929-MOD-02) | 负责同源静态 Web 页面 `/sync` 的路由、布局、状态流转、API 绑定、用户操作反馈、可访问性与响应式展示，使运营能直接完成同步发起与结果查看。；本模块拥有浏览器端交互和界面状态，但不拥有业务计数口径、数据库写入或并发幂等规则，这些由 MOD-01 提供；运行发布说明由 MOD-03 汇总。 | MS-01 | MOD-01 |
| [MOD-03 · 集成验收与交付文档](Issue-16-Overview-Run-38118093929-MOD-03) | 负责把模块级设计收束为可执行的验收、运行、发布与回滚文档，确保 MS-01 能按统一入口被验证与发布。；本模块不拥有业务 API 或页面实现，只组织跨模块交付基线、测试环境、操作步骤、配置说明与发布门槛。 | MS-01 | MOD-01、MOD-02 |


## 跨模块总体设计

## 1. 范围与基线
已读取事实：
- 产品是慢读书库演示业务，不是 agent 基础设施改造。
- 技术约束为 ASP.NET Core 8 / C# / PostgreSQL。
- 第一版前端采用同源静态 HTML/CSS/JavaScript。
- 本轮只交付 1 个可独立集成验收和发布的 MVP 里程碑。
- 用户闭环必须贯通：页面 → API → 同步 → 持久化 → 状态与结果反馈。
- 示例验收数据固定为模拟一页 3 条记录，其中 2 条合法、1 条缺少 externalId；最终成功 2、失败 1、批次终态 partial_failed。
- 数据键为 supplierId/externalId；pageId 由 supplierId + 请求游标稳定派生；BookPageDto 必须携带 pageId/hasMore/nextPageToken；下游 DTO 继续完整传递这些信号和 batchId。
- 记录级非法数据不能导致整页拒绝；Adapter 需保留持久化校验所需字段。
- 书目 upsert 与该页结果在同一短事务持久化；页唯一键为 batchId/pageId；重放读取已存稳定计数；已应用页去重与批次累计在同一事务完成；单供应商单批次串行；末页才终结；终态重放不再次累计。

本次拟定方案：
- 产品交互模式为 web，入口为 `/sync` 页面。
- 单体应用内拆为三个职责模块：供应商同步后端、运营体验前端、验收与交付文档。
- 同步使用“手动触发 + 服务内串行分页处理”的简单可控方案，不引入消息队列、分布式锁或后台调度器。
- 权限暂定为内网运营场景：页面与 API 处于同一受控网络，第一版不做复杂登录流；后续若接入认证，可在网关或 ASP.NET Core 鉴权层补齐。此为暂定假设，待确认。

## 2. MVP 用户闭环
目标用户：运营人员。

操作场景：
1. 打开同步管理页 `/sync`。
2. 页面加载供应商列表，默认仅看到 `gutendex-mock` 可选项。
3. 运营选择供应商并点击“开始同步”。
4. 前端调用启动同步 API，后端创建批次并在请求内串行处理该供应商的模拟分页数据。
5. 后端完成当前唯一一页的落库与汇总，返回 batchId 与初始状态。
6. 前端轮询批次详情与书目列表 API，直到批次进入终态。
7. 页面展示：批次状态 `partial_failed`、成功 2、失败 1，以及 2 条已入库书目。
8. 若启动失败、查询失败或处理中断，页面显示明确错误信息并支持人工重试查询或重新发起同步。

MVP 用户价值：
- 运营可从真实操作入口验证一个供应商同步闭环已经可用。
- 可以观察同步结果而非仅查看日志。
- 可以验证混合合法/非法记录下系统的稳定计数与幂等行为。

## 3. 领域模型与数据所有权
核心领域对象均为拟定：
- Supplier：供应商定义。拥有 `supplierId`、`displayName`、`mode`、`enabled`。第一版仅内置 `gutendex-mock`。
- SyncBatch：一次手动同步批次。拥有 `batchId`、`supplierId`、`status`、`startedAt`、`finishedAt`、`successCount`、`failureCount`、`lastError`。
- SyncPage：批次内单页处理记录。拥有 `batchId`、`pageId`、`nextPageToken`、`hasMore`、`status`、`successCount`、`failureCount`、`errorMessage`、`appliedAt`。
- Book：书目主数据。业务唯一键 `supplierId + externalId`；只保存元数据，不保存正文。
- SyncRecordFailure：记录级失败明细。保存 `batchId`、`pageId`、`supplierId`、`rawExternalId`、`failureCode`、`failureMessage`、`sourceTitle` 等最小必要信息，支持追查混合页失败原因。
- BookPageDto：供应商适配后的页 DTO，必须保留 `batchId`、`supplierId`、`pageId`、`hasMore`、`nextPageToken`、`records[]`。

数据所有权：
- 供应商协议映射与页级处理状态由 `MOD-01` 拥有。
- 页面状态、轮询节奏、交互反馈由 `MOD-02` 拥有。
- 运行、发布、回滚与验收步骤文档由 `MOD-03` 拥有。
- Book 持久化主键与批次累计规则由后端独占，前端只读，不自行推导成功/失败计数。

## 4. 组件与部署关系
部署形态：单体 ASP.NET Core 8 应用 + PostgreSQL。
- ASP.NET Core 同时承载静态页面与 JSON API，避免跨域与双产物部署复杂度。
- 静态前端文件由应用同源提供：HTML/CSS/JS 放于 `wwwroot` 或等价静态目录。
- PostgreSQL 保存批次、页、书目与失败明细。
- 模拟 Gutendex 数据源不访问外网，使用服务内可配置 mock provider 或本地种子响应。

组件关系：
- 浏览器页面调用 `/api/suppliers`、`/api/sync-batches`、`/api/sync-batches/{batchId}`、`/api/books`。
- `SyncController` 调用 `SyncApplicationService`。
- `SyncApplicationService` 调用 `GutendexMockAdapter` 取页并映射为 `BookPageDto`。
- `PagePersistenceService` 在短事务中处理单页：去重页、校验记录、upsert 书目、记录失败、更新批次累计。
- `BatchQueryService` 为前端提供批次详情与书目查询视图。

## 5. 共享接口总览
拟定 API：
- `GET /api/suppliers`
  - 返回可手动同步的供应商列表。
- `POST /api/sync-batches`
  - 请求：`{ "supplierId": "gutendex-mock" }`
  - 响应 202：`{ "batchId": "bat_20261011_001", "supplierId": "gutendex-mock", "status": "running" }`
  - 若同供应商已有运行中批次，返回 409。
- `GET /api/sync-batches/{batchId}`
  - 返回批次状态、开始/结束时间、成功/失败计数、页统计、错误摘要。
- `GET /api/books?batchId={batchId}&page=1&pageSize=20`
  - 返回该批次关联的书目结果列表，仅包含成功入库书目。

拟定响应状态枚举：
- 批次：`pending`、`running`、`succeeded`、`partial_failed`、`failed`
- 页：`pending`、`applied`、`partial_failed`、`failed`

错误响应格式暂定统一为：
`{ "code": "SUPPLIER_BUSY", "message": "gutendex-mock 已存在运行中批次", "traceId": "..." }`

## 6. 核心处理规则
### 6.1 记录级校验与适配
- Adapter 只做协议解析、字段映射与页级信号保留，不因单条记录缺少 externalId 而拒绝整个页面。
- `externalId` 缺失等业务校验由持久化阶段逐条判定。
- 对非法记录写入 `SyncRecordFailure`，并增加页/批次 failureCount。

### 6.2 pageId 与幂等
- `pageId = SHA256(supplierId + ':' + normalizedCursor)`，其中首页空游标统一规范化为固定值 `FIRST`。
- `SyncPage` 唯一键：`(batch_id, page_id)`。
- 若同一 `batchId/pageId` 被重放：
  - 若该页已 `applied` 或 `partial_failed`，直接读取持久化成功/失败计数并返回，不再次累计到批次。
  - 若批次已终态，查询接口仍返回稳定终值，不触发重算。

### 6.3 事务与并发
明确选定方案：
- 单应用实例内对“同供应商启动同步”采用 PostgreSQL 事务 + 运行中批次唯一约束控制，不使用分布式锁。
- 规则：`sync_batches` 上建立“同供应商运行中唯一索引”概念约束（例如基于终态字段或运行标记），`POST /api/sync-batches` 在事务内创建批次；违反约束则返回 409。
- 单批次内部页处理在应用服务中串行循环，每次只处理一页。
- 单页处理的书目 upsert、失败明细写入、页状态更新、批次累计在一个短事务内完成。

### 6.4 重试与崩溃恢复
明确选定规则：
- 对模拟供应商调用失败固定重试 2 次，总尝试 3 次；仅对可归类为上游暂时失败的错误重试，参数校验失败不重试。
- 若“页提交成功后、批次汇总前”发生进程崩溃：由于页状态更新与批次累计在同一事务，事务未提交则全部回滚；事务已提交则页唯一键与已应用标记保证重放不重复累计。
- 若批次已终态，再次查询或重放仅返回已存结果，不再次改写 success/failure 计数。

## 7. 非功能要求
- 可观测性：每次批次与页处理记录结构化日志，日志键至少含 `batchId`、`supplierId`、`pageId`、`traceId`。
- 响应体验：启动同步按钮在提交中禁用；轮询间隔暂定 2 秒；终态即停止轮询。
- 可访问性：按钮、表单、错误区具备可读标签；状态区支持文本而非仅颜色表达。
- 视觉：极简舒适、紧凑居中布局，避免大屏铺满。
- 安全：仅暴露演示必要字段；不返回原始失败记录中的敏感内容。当前为演示环境，权限为暂定方案，待确认是否需要登录鉴权。

## 8. 模块导航
- `MOD-01 供应商同步与持久化服务`：负责供应商列表、启动同步、分页处理、持久化、批次/书目查询 API 与幂等并发规则。
- `MOD-02 运营同步管理体验`：负责 `/sync` 页面、状态管理、API 绑定、错误反馈与结果展示。
- `MOD-03 集成验收与交付文档`：负责运行配置、接口说明、集成验证脚本说明、发布步骤与回滚方案文档。

## 9. 待确认项
以下不是已批准事实，需后续 Discussion 或 Issue 确认：
1. 权限是否接受第一版“内网受控访问、无独立登录页”的暂定方案。
2. `GET /api/books` 是否仅返回当前批次成功书目，或需支持全库视图切换。当前按前者设计。
3. 失败明细是否需要在 MVP 页面直接展开展示。当前仅展示失败数量与批次摘要，不单列失败记录页。
4. 模拟 Gutendex 响应数据是内置代码常量还是数据库种子。当前倾向内置 mock provider + 文档种子说明。

## 10. 讨论建议（可复制）
### 建议 Discussion 主题
慢读书库 MVP 第一版权限与失败明细展示边界确认

### 背景与目标
确认概要设计中的两项暂定方案，避免实现阶段对页面范围和 API 安全边界产生返工。

### 已知事实
- MVP 仅做单供应商 gutendex-mock 手动同步。
- 页面需展示批次状态、成功/失败计数和书目结果。
- 目前设计把失败明细落库但不在 UI 单独展开。
- 目前权限暂定为同源内网受控访问，不做登录流。

### 待确认问题
1. 第一版是否接受无登录页的受控访问方案？
2. 失败明细是否只保留在数据库和日志，还是需要页面级列表？
3. 书目列表是否仅看本批次结果，还是要兼顾全库浏览入口？

### 当前提案
- 保持 MVP 聚焦闭环：只展示本批次书目成功结果与批次汇总。
- 失败记录先落库留痕，不增加额外页面。
- 权限以后续统一认证接入为扩展点。

## 阅读导航

- [MVP 里程碑、集成验收与发布](Issue-16-Overview-Run-38118093929-Milestones)
- [界面与交互](Issue-16-Overview-Run-38118093929-UI)
- [文档交付](Issue-16-Overview-Run-38118093929-Documentation)
- [按模块的任务索引](Issue-16-Overview-Run-38118093929-Tasks)
- [设计决策](Issue-16-Overview-Run-38118093929-Decisions)
