<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# MOD-04 · 验收与交付

职责：MS-01 集成验收执行与证据汇总、部署与回滚手册、模块使用文档的汇总。

边界：不实现业务代码；不定义新的业务接口；不声称已运行测试或已发布。

里程碑：MS-01

上游模块：MOD-02、MOD-03

## 模块整体设计

### 职责
- 依据 MS-01 集成场景组织测试环境、种子与预期，汇总执行证据。
- 编写部署、回滚与操作文档的目录与验收要点。
- 汇总各模块文档产物位置。

### 测试环境
- PostgreSQL 16 空库；应用本地启动；Simulation:FaultInjection 仅测试环境开启；浏览器 Chromium 桌面与 390px 视口。

## 前端与界面设计

页面由 MOD-03 承担；本模块只通过浏览器验证页面行为。
本模块不包含前端实现。集成验收通过浏览器操作 MOD-03 的页面。

## 后端设计

服务与接口由 MOD-02 承担；本模块只执行集成验收与文档交付。

本模块不包含后端实现。

## 前后端与跨模块契约



[完整接口目录](Issue-17-Detailed-Run-38129771299-APIs) · [页面参数映射](Issue-17-Detailed-Run-38129771299-Bindings)

### 内部程序接口

消费 TASK-03 的 SyncApiContract 与 TASK-05 的 IntegrationEvidence；不定义新的业务接口。

## 文档交付

- docs/sync/test-scenarios.md：五个集成场景的操作与预期
- docs/sync/runbook-release-rollback.md：部署、迁移、种子、配置、冒烟与回滚步骤
- docs/sync/README.md：模块索引与文档导航

验收：
- 非作者人员可按 runbook 完成部署与冒烟
- 测试场景与 MS-01 集成场景一一对应
- 回滚步骤包含 running 批次处理与数据影响说明

## 模块内任务

- TASK-05：MS-01 端到端集成验收执行与证据；integration；MS-01
- TASK-06：MS-01 部署、使用与回滚文档；documentation；MS-01

# 任务输入输出与执行契约

## TASK-05 · MS-01 端到端集成验收执行与证据

执行并记录五个集成场景，证明页面、API、数据库与状态展示贯通，覆盖正常、非法记录、上游失败、重放与崩溃恢复。

依赖：TASK-02、TASK-03、TASK-04

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncPage | FrontendArtifact | TASK-04.syncPage | True | 页面路由 /sync 可访问，四种状态可触发 |
| pageCommit | PageCommitDto | TASK-02.pageCommit | True | 重放场景可由测试入口触发 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| integrationReport | IntegrationEvidence | TASK-06 运行手册与验收记录 | 每个场景记录环境、步骤、实际结果与数据库查询快照，失败场景附原始日志路径 |

### 处理步骤

1. 搭建测试环境：空 PostgreSQL 16，执行迁移 V001，部署夹具 page-1 与 page-2，按场景开启 Simulation:FaultInjection
2. 场景 1：浏览器执行正常闭环，记录界面与数据库查询结果
3. 场景 2：执行混合非法记录，核对 API-05 与 books 行数
4. 场景 3：开启故障注入，执行 502 与重试，核对 batchId 不变
5. 场景 4：通过测试入口重放同一页，核对计数不变
6. 场景 5：配置租约 2 秒，在 page-1 提交后终止进程，重启后恢复，核对计数
7. 汇总为 IntegrationEvidence，标注每项为通过、失败或未执行

### 验收条件

1. 五个场景全部标记通过，且证据可复现
2. 证据包含 UI 截图路径与数据库查询结果
3. 本设计不声称已执行；执行结果以本任务输出为准

### 测试场景

1. E2E：正常闭环
2. E2E：混合非法记录
3. E2E：上游失败与重试
4. 集成：同页重放
5. 集成：崩溃恢复

### 异常、重试与幂等

- 场景：场景执行环境不可用；行为：标记为未执行，不计入通过；重试：环境恢复后重新执行整套场景；幂等：每次执行前清空测试库并重新迁移
- 场景：场景预期与实际不一致；行为：记录差异、附数据库快照与日志，阻止 MS-01 发布门槛；重试：修复后重新执行失败场景及正常闭环；幂等：测试库每次重建

设计决策：直接实现，无额外设计模式

## TASK-06 · MS-01 部署、使用与回滚文档

编写模块使用、接口、运行配置、测试场景、部署与回滚文档，使非作者可复现 MS-01。

依赖：TASK-03、TASK-05

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| integrationReport | IntegrationEvidence | TASK-05.integrationReport | True | 包含五个场景的状态与证据路径 |
| syncApi | SyncApiContract | TASK-03.syncApi | True | 接口文档与 delivery.apis 一致 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| runbook | DocumentationArtifact | MS-01 发布验收与原 Issue 回写 | 文档包含部署、冒烟、回滚与 running 批次处理步骤，路径为 docs/sync/ |

### 处理步骤

1. 编写 docs/sync/README.md 索引与模块文档链接
2. 编写 docs/sync/api.md，逐接口列出请求、响应、错误码与 curl 示例
3. 编写 docs/sync/runbook-release-rollback.md：迁移、种子、配置项、部署、冒烟、回滚与 running 批次人工核对
4. 编写 docs/sync/test-scenarios.md，与 TASK-05 的五个场景一一对应
5. 在运行手册中列明配置默认值：LeaseSeconds=30、MaxPagesPerBatch=200、TimeoutMs=5000、MaxRetries=2、FaultInjection=false

### 验收条件

1. 非作者按运行手册可在空库完成部署与冒烟
2. 回滚步骤包含 running 批次人工核对与数据不可逆说明
3. 文档路径与 MOD-01 至 MOD-04 的交付清单一致

### 测试场景

1. 文档走查：按运行手册执行部署与冒烟
2. 文档核对：接口文档字段与 delivery.apis 一致
3. 文档核对：测试场景与 TASK-05 一致

### 异常、重试与幂等

- 场景：文档与实际接口不一致；行为：以 delivery.apis 为准修订文档，并在验收中记录差异；重试：修订后重新做文档走查；幂等：同一版本文档覆盖更新，历史版本由版本库保留
- 场景：TASK-05 存在失败场景；行为：文档标注已知问题与临时操作，不得写为已通过；重试：失败场景修复后更新；幂等：文档内容随证据更新

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。