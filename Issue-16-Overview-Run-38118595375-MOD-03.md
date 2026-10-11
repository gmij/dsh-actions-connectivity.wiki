<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118595375) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118595375](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118595375)

# MOD-03 · 验收与交付

职责：定义 MS-01 的集成验收场景、测试环境与种子、使用/运行/发布/回滚文档产物及验收标准。

边界：负责验收与交付文档和场景清单；不实现业务代码，也不替代 MOD-01/MOD-02 的功能实现。

里程碑：MS-01

上游模块：MOD-01、MOD-02

## 模块整体设计

## 职责
- 维护 MS-01 集成测试场景清单，明确前置、步骤与预期。
- 维护使用指南、运行配置、发布与回滚文档。
- 汇总验收证据：测试记录、数据库核对 SQL、界面截图路径。

## 与其他模块关系
依赖 MOD-01 的 API 契约与 MOD-02 的页面说明作为输入。集成场景使用真实 /sync 页面操作入口，不绕过界面直接调接口代替验收。

## 证据位置
集成测试报告与运行记录以关联 Issue 回写为准；本模块不声称已执行。

## 前端与界面设计

本模块不承担页面实现，界面由 MOD-02 承担。
本模块无前端职责。

## 后端设计

本模块不承担业务接口实现，后端由 MOD-01 承担。

本模块无后端职责。

## 前后端与跨模块契约

无新增 HTTP 接口。消费 MOD-01 的接口契约与 MOD-02 的页面绑定说明。

## 文档交付

- docs/ms-01-integration.md：四个集成场景的测试环境、种子、步骤与预期
- docs/ms-01-release.md：前后端产物、迁移、种子、配置、部署步骤与回滚说明
- docs/README.md：文档索引与运营入口

验收：
- 集成场景文档包含正常闭环、混合非法记录、API 失败界面重试、同页重放、页提交后崩溃恢复五类内容，且每项预期具体
- 发布文档包含回滚对数据影响的说明，且与 MS-01 rollback_plan 一致

## 模块内任务

- TASK-04：MS-01 端到端集成验收用例与证据；integration；MS-01
- TASK-05：使用、配置、发布与回滚文档；documentation；MS-01

# 任务输入输出与执行契约

## TASK-04 · MS-01 端到端集成验收用例与证据

将页面操作、API、数据库核对与异常注入编排为可复现的 MS-01 集成验收用例，并定义证据格式。

依赖：TASK-02、TASK-03

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApi | SyncApiContract | TASK-02.syncApi | True | 接口字段与错误码可用于断言 |
| syncPageUi | FrontendArtifact | TASK-03.syncPageUi | True | 页面路由 /sync 与四种状态可操作 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| integrationReport | IntegrationArtifact | MS-01 发布验收与关联 Issue 回写 | 包含四个场景的前置、步骤、实际结果与数据库核对 SQL；证据位置以 Issue 回写链接为准 |

### 处理步骤

1. 准备测试环境：空库执行迁移与种子 gutendex-sim；配置模拟故障开关默认关闭
2. 场景一：浏览器打开 /sync 执行正常闭环，记录批次 ID，并以 SQL 核对 books、sync_record_failures、sync_batches
3. 场景二：同页重放，调用续跑接口并核对计数不变
4. 场景三：开启故障开关，执行同步观察错误与 paused；关闭开关后续跑
5. 场景四：多页数据，在第 1 页提交后终止进程，重启后续跑并核对 pageCount 与 books 无重复
6. 汇总为 integrationReport，包含每场景的实际结果与 Pass/Fail

### 验收条件

1. 四个场景均有前置、步骤、预期与实际结果记录
2. 数据库核对 SQL 可复现计数与状态
3. 任一场景失败时报告明确标注，不被汇总为通过

### 测试场景

1. 集成：正常闭环的页面文本与 API 响应一致
2. 集成：同页重放计数不变
3. 集成：API 失败后界面显示错误并可重试成功
4. 集成：页提交后崩溃续跑无重复计数

### 异常、重试与幂等

- 场景：测试环境数据残留导致断言失败；行为：场景开始前重建空库并重新执行种子；重试：同一场景最多重跑 1 次；幂等：重建脚本可重复执行
- 场景：集成场景部分通过；行为：记录失败步骤与证据，不将 MS-01 标记为通过；重试：修复后从失败场景重跑，不得跳过；幂等：报告按场景覆盖，旧结果被标注为过期

设计决策：直接实现，无额外设计模式

## TASK-05 · 使用、配置、发布与回滚文档

编写 MS-01 的使用指南、接口与配置说明、发布与回滚手册，使运营与运维可按文档复现闭环。

依赖：TASK-02、TASK-03

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApi | SyncApiContract | TASK-02.syncApi | True | 接口字段、错误码与示例完整 |
| syncPageUi | FrontendArtifact | TASK-03.syncPageUi | True | 页面操作与状态说明可对应 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| docsArtifact | DocumentationArtifact | MS-01 发布验收与运营交付 | 包含 docs/sync-api.md、docs/sync-config.md、docs/sync-ui.md、docs/ms-01-release.md、docs/ms-01-integration.md 与 docs/README.md 的完整文本，路径与验收条目一致 |

### 处理步骤

1. 汇编接口文档：将 syncApi 的字段、示例、错误码整理为 docs/sync-api.md
2. 汇编配置文档：数据库连接、模拟故障开关、超时 5 秒、重试 2 次、间隔 1 秒、单批 50 页
3. 汇编界面文档：将 syncPageUi 的操作与四种状态整理为 docs/sync-ui.md
4. 汇编发布文档：前后端产物、迁移与种子执行顺序、配置、验证步骤与回滚说明，对应 MS-01 release_plan 与 rollback_plan
5. 汇编集成文档：复用 integrationReport 的场景定义，写入 docs/ms-01-integration.md
6. 生成 docs/README.md 索引，列出各文档路径与用途

### 验收条件

1. 按 docs/sync-api.md 可构造请求并得到示例结构的响应
2. 按 docs/sync-config.md 可切换模拟故障开关并观察 paused 状态
3. 按 docs/ms-01-release.md 可完成迁移、种子与验证步骤
4. 回滚说明明确说明保留新表及数据影响

### 测试场景

1. 人工：按 docs/sync-ui.md 完成正常闭环
2. 人工：按 docs/ms-01-release.md 在测试环境完成部署与回滚演练
3. 检查：文档中的路径与 MOD-01/MOD-02/MOD-03 定义一致

### 异常、重试与幂等

- 场景：接口字段与实现不一致；行为：文档标注为待核对并阻止发布验收，直到与 TASK-02 输出一致；重试：同步更新后重新核对；幂等：文档生成可重复执行，内容以最新契约覆盖
- 场景：回滚说明与数据影响不一致；行为：以 MS-01 rollback_plan 为准修正文档，并标注需人工确认的数据操作；重试：不自动执行回滚；幂等：文档修订不改变业务数据

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。