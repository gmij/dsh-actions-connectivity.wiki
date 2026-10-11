<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38127287001) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38127287001](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127287001)

# MOD-02 · 运营界面与交付

职责：同步管理页、端到端集成验收、使用与发布文档。

边界：负责页面与验收交付；不实现同步规则与数据库访问，数据只通过 MOD-01 的 API 获取。

里程碑：MS-01

上游模块：MOD-01

## 模块整体设计

界面以单页 /sync 承载供应商选择、同步按钮、批次状态与书目结果。集成验收覆盖页面到数据库的闭环与异常场景。交付包括操作指南与发布说明。

## 前端与界面设计

本模块承担 Web 运营页面。
页面由同源静态资源提供，路由 /sync。布局为居中紧凑单列，宽度约 720px。状态：loading 时禁用同步按钮并显示进度；empty 时提示无书目；error 时显示可读错误与重试按钮；success 时显示批次计数与书目列表。轮询 GET /api/batches/{batchId} 间隔 1 秒，终态停止。可访问性：按钮有文字标签，状态区使用 aria-live=polite，键盘可完成全部操作。

### UI-01 · 供应商同步

路由：/sync

布局与组件：
页面居中紧凑单列，宽度约 720px。顶部标题；中部供应商下拉框与同步按钮同一行；下方批次状态卡片展示 status、successCount、failedCount、hasMore；底部书目列表分页展示 externalId、title、authors，每页 20 条。

原型依据：本次拟定，尚未生成或确认原型。

#### 操作与数据流

- 打开页面自动加载供应商列表
- 选择供应商后点击同步
- 同步中观察状态并可等待终态
- 终态后翻页查看书目
- 错误时点击重试重新提交同步

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- GET /api/suppliers → [{supplierId,name,status}]
- POST /api/sync {supplierId} → 202 {batchId,status}；已有运行批次时 200 同一 batchId
- GET /api/batches/{batchId} → {batchId,supplierId,status,successCount,failedCount,hasMore,pagesApplied}
- GET /api/batches/{batchId}/books?page&pageSize → {items,total}

#### 界面验收

- 选择 gutendex-mock 点击同步后，状态区在终态显示 successCount=2、failedCount=1、status=partial_failed
- 书目列表显示 2 条合法书目
- POST 失败时显示错误文本与重试按钮，重试成功后进入批次状态
- 无供应商或无书目时显示空状态文案

## 后端设计

API 由 MOD-01 承担。

本模块无后端职责。

## 前后端与跨模块契约

消费 MOD-01 的 GET /api/suppliers、POST /api/sync、GET /api/batches/{batchId}、GET /api/batches/{batchId}/books。前端请求 header 为 Accept: application/json，错误按 code 展示。

## 文档交付

- docs/ops-guide.md：运营操作步骤与结果解读
- docs/release-runbook.md：发布、迁移、种子、验证与回滚步骤

验收：
- 按 docs/ops-guide.md 能在页面完成正常闭环
- 按 docs/release-runbook.md 能复现集成测试场景与回滚

## 模块内任务

- TASK-04：同步管理页前端；frontend；MS-01
- TASK-05：端到端集成验收套件；integration；MS-01
- TASK-06：使用、配置与发布文档；documentation；MS-01

# 任务输入输出与执行契约

## TASK-04 · 同步管理页前端

实现 /sync 页面，覆盖供应商选择、同步、批次状态、书目结果与四种页面状态。

依赖：TASK-03

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| apiContract | SyncApiContract | TASK-03.apiContract | True | 提供四个接口的路径与字段 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| pageArtifact | FrontendArtifact | TASK-05 集成验收与 TASK-06 操作指南 | 静态页面可由同源服务访问 /sync，覆盖 UI-01 所有状态与 API 绑定 |

### 处理步骤

1. 页面加载调用 GET /api/suppliers 填充下拉框；空列表显示 empty 文案
2. 点击同步调用 POST /api/sync，按钮进入 loading 禁用态
3. 拿到 batchId 后每秒调用 GET /api/batches/{batchId}，终态后停止并加载 GET books
4. POST 或 GET 失败时显示 error 文案与重试按钮；重试重新调用同一接口
5. 成功终态显示计数并渲染书目列表（每页 20 条）

### 验收条件

1. 在模拟后端下选择 gutendex-mock 并同步，终态显示成功 2、失败 1、partial_failed
2. POST 失败后显示错误并可重试，重试后正常进入状态区

### 测试场景

1. 前端组件：四种状态渲染正确
2. 端到端手工脚本：点击同步后状态区显示计数

### 异常、重试与幂等

- 场景：POST /api/sync 返回 500；行为：显示错误横幅，按钮恢复可用，不显示伪造批次；重试：用户点击重试，前端不自动重试；幂等：服务端对运行中批次幂等返回同一 batchId
- 场景：轮询超过 10 分钟仍未终态；行为：停止轮询并提示可稍后刷新查看；重试：用户刷新页面后重新查询同一 batchId；幂等：GET 查询无副作用

设计决策：直接实现，无额外设计模式

## TASK-05 · 端到端集成验收套件

按真实用户入口编写并执行 MS-01 的集成验收场景，覆盖正常闭环与关键异常。

依赖：TASK-03、TASK-04

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| apiContract | SyncApiContract | TASK-03.apiContract | True | 接口路径与字段可用于测试断言 |
| pageArtifact | FrontendArtifact | TASK-04.pageArtifact | True | /sync 页面可访问并覆盖四种状态 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| integrationReport | IntegrationReport | TASK-06 发布说明与 MS-01 发布门槛 | 记录每个集成场景的前置、步骤、实际 API/数据库/UI 结果与通过状态 |

### 处理步骤

1. 准备测试库与种子 gutendex-mock，模拟供应商按示例 3 条数据配置
2. 执行正常闭环：页面点击同步→API→数据库→状态与书目展示
3. 执行混合非法记录场景并核对 sync_page_results 与 books
4. 执行 API 500 后重试场景，核对界面错误与重试结果
5. 执行同页重放与提交前后崩溃恢复场景，核对计数不翻倍

### 验收条件

1. 五个场景全部给出实际结果与预期一致的证据
2. 报告包含 API 响应、数据库计数与页面截图路径占位，明确为待执行

### 测试场景

1. 集成：正常闭环
2. 集成：混合非法记录
3. 集成：API 失败与重试
4. 集成：同页重放与崩溃恢复

### 异常、重试与幂等

- 场景：某场景失败；行为：记录失败步骤、实际响应与数据库快照，不标记通过；重试：修复后整套重跑一次；不做多次掩盖性重试；幂等：测试库每次执行前按种子重置
- 场景：崩溃注入不可用；行为：标记该场景为阻塞，不计为通过；重试：由环境负责人补齐注入点后重跑；幂等：注入点只影响测试进程

设计决策：直接实现，无额外设计模式

## TASK-06 · 使用、配置与发布文档

编写运营使用指南、接口与配置说明、发布与回滚手册，使 MS-01 可按文档复现。

依赖：TASK-03、TASK-05

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| apiContract | SyncApiContract | TASK-03.apiContract | True | 接口字段与错误码可引用 |
| integrationReport | IntegrationReport | TASK-05.integrationReport | True | 场景列表与预期已记录 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| docPackage | DocumentationPackage | MS-01 发布验收与 Wiki 设计同步 | 包含 docs/ops-guide.md、docs/release-runbook.md 等清单文件的内容与验收步骤 |

### 处理步骤

1. 依据 apiContract 编写接口说明与错误码表
2. 依据 integrationReport 编写测试场景与操作步骤
3. 编写发布、迁移、种子、配置与回滚步骤，注明数据不可简单逆转之处

### 验收条件

1. 按 docs 能完成 MS-01 操作与验证
2. 回滚说明覆盖应用版本与 books 数据保留策略

### 测试场景

1. 文档走查：按 ops-guide 操作得到与 integrationReport 一致的结果

### 异常、重试与幂等

- 场景：文档与接口字段不一致；行为：以 apiContract 为准修正文档，并记录待确认项；重试：不重试；幂等：文档生成无副作用

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。