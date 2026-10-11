<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

# MOD-04 · 验收与交付

职责：MS-01 的集成验收场景、测试环境说明，以及运行、配置、发布和回滚文档交付。

边界：不拥有运行时数据，不实现业务代码；只消费其他模块的契约与产物。

里程碑：MS-01

上游模块：MOD-02、MOD-03

## 模块整体设计

## 验收职责
- 设计并组织 MS-01 的五个集成场景（正常闭环、同页重放、失败后重试、重复启动 409、崩溃恢复），场景定义见 MS-01 集成测试。
- 维护测试环境说明：临时 PostgreSQL、FixtureSet 取值、故障注入开关。

## 交付职责
- 汇编文档包：用户指南、接口文档、配置与迁移、模拟供应商说明、发布与回滚手册、测试场景手册。
- 确保文档与 MOD-01~MOD-03 的 interfaces_markdown 一致。

## 交付标准
- 文档以仓库内 docs/ 目录为准，不引用外部未读取的链接。
- 测试报告与运行证据以 Issue 回写为准，文档只引用真实运行结果路径。

## 前后端
- 前端：不适用，界面由 MOD-03 承担。
- 后端：不适用，接口与数据由 MOD-02 承担。

## 前端与界面设计

本模块不承担页面实现，页面由 MOD-03 承担。
本模块不设计页面。验收时通过浏览器执行 UI-01 场景，但页面产物归 MOD-03。

## 后端设计

本模块不承担服务端实现，接口由 MOD-02 承担。

本模块不设计后端。集成测试以 HTTP 客户端调用 MOD-02 接口，不新增服务端端点。

## 前后端与跨模块契约

无运行时接口。
消费契约：MOD-02 的六个 API 与 BatchStatusDto/BookDto；MOD-03 的 UI-01 页面产物。
产出：docs/ 目录下的 Markdown 文档包，以及 MS-01 集成测试报告结构（场景、前置、步骤、实际结果、差异）。

## 文档交付

- docs/test-scenarios-ms01.md：五个集成场景的完整步骤、前置、种子、预期与报告模板。
- docs/release-rollback-ms01.md：构建产物清单、迁移顺序、配置项、冒烟验证、回滚步骤与数据影响。

验收：
- 测试人员按场景手册可在干净环境复现五个场景，并能对照预期判定通过或失败。
- 回滚手册说明 running 批次的处理方式与 books 数据保留策略，并经负责人确认。

## 模块内任务

- TASK-05：MS-01 端到端集成验收用例与执行；integration；MS-01
- TASK-06：MS-01 使用、接口、配置与发布回滚文档包；documentation；MS-01

# 任务输入输出与执行契约

## TASK-05 · MS-01 端到端集成验收用例与执行

实现并执行 MS-01 的五个集成场景，证明页面、API、数据库与状态展示贯通且异常可恢复。

依赖：TASK-03、TASK-04

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| apiContract | SyncApiContract | TASK-03.apiContract | True | 接口与错误码可被测试直接调用 |
| uiArtifact | FrontendArtifact | TASK-04.uiArtifact | True | /sync 可访问且包含约定的元素标识 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| integrationReport | IntegrationReport | TASK-06 发布手册与 Issue 回写 | 五个场景各有通过/失败结论、实际计数与证据路径；未执行的场景明确标记未执行 |

### 处理步骤

1. 搭建测试夹具：临时 PostgreSQL 16、ASP.NET Core TestHost、浏览器自动化（Playwright 拟定）、FixtureSet 配置开关
2. 场景 1 正常闭环：浏览器打开 /sync，选择 gutendex-mock，点击同步，等待终态，核对页面计数、books 行数与 sync_batches 字段
3. 场景 2 同页重放：在 mixed-3 终态后通过测试替身重放同一游标，核对计数与 books 行数不变
4. 场景 3 失败后重试：FixtureSet=fault-first-page-2 注入三次 503，核对 failed 状态与页面横幅；点击重试后核对完成状态
5. 场景 4 重复启动：延迟 5 秒抓取，期间再次 POST /api/sync 核对 409 与 batchId 一致
6. 场景 5 崩溃恢复：在页事务提交前与提交后分别注入进程退出，重启后核对无半写入与无重复计数
7. 生成 IntegrationReport：每个场景记录前置、步骤、实际结果、差异与证据路径

### 验收条件

1. 五个场景全部执行并给出结论
2. 正常闭环中页面、API 与数据库三方计数一致
3. 异常场景的预期均被实际结果验证
4. 报告不包含凭据或真实供应商地址

### 测试场景

1. 端到端：场景 1 至场景 5 按 docs/test-scenarios-ms01.md 顺序执行
2. 报告校验：每个场景必须有前置、步骤、预期与证据字段

### 异常、重试与幂等

- 场景：浏览器自动化元素未找到；行为：场景判定失败，报告记录元素标识与截图路径；重试：每个场景最多重跑 1 次以排除环境抖动；第二次仍失败则判定失败；幂等：每次运行前清空库并重新执行迁移与种子，保证场景独立
- 场景：崩溃注入未按预期触发；行为：场景标记为无效并报告，不计入通过；重试：由测试人员修正注入点后重跑，最多 2 次；幂等：注入开关为测试专用环境变量，默认关闭
- 场景：测试数据库残留数据；行为：运行前检测非空并中止，不静默覆盖；重试：不重试；幂等：清库脚本仅作用于测试库名

设计决策：直接实现，无额外设计模式

## TASK-06 · MS-01 使用、接口、配置与发布回滚文档包

汇编并交付 MS-01 的运营使用指南、接口文档、配置迁移说明、模拟供应商说明、测试场景手册与发布回滚手册。

依赖：TASK-03、TASK-04、TASK-05

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| apiContract | SyncApiContract | TASK-03.apiContract | True | 接口、字段、错误码与可空性完整 |
| uiArtifact | FrontendArtifact | TASK-04.uiArtifact | True | 页面路由、文件路径与状态文案与实际产物一致 |
| integrationReport | IntegrationReport | TASK-05.integrationReport | True | 五个场景均有结论；未执行场景明确标注 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| docPackage | DocumentationArtifact | MS-01 发布门槛与负责人验收 | docs/ 下文档路径完整，内容与 apiContract、uiArtifact、integrationReport 一致，并包含发布与回滚步骤 |

### 处理步骤

1. 在本任务 steps 中组合三项输入：以 apiContract 生成 docs/api-sync.md 的接口表与错误码表
2. 以 uiArtifact 生成 docs/user-guide-sync.md 的操作步骤、状态文案与重试说明
3. 以 integrationReport 生成 docs/test-scenarios-ms01.md 的结果摘要，未执行场景标注为未执行
4. 编写 docs/config-and-migration.md：连接串、FixtureSet、迁移顺序、suppliers 种子、Sync:Worker:Enabled
5. 编写 docs/adapters/gutendex-mock.md：字段映射表与缺 id 记录的表示
6. 编写 docs/release-rollback-ms01.md：产物清单、部署顺序、冒烟步骤、running 批次处理、books 保留策略、回滚步骤
7. 在 docs/README.md 建立导航链接，确保所有链接指向仓库内文件

### 验收条件

1. docs 下五个文档与 README 导航均存在且链接有效
2. 按文档可在干净环境完成正常闭环冒烟
3. 回滚手册对 running 批次与数据保留有明确决策步骤
4. 文档不声称已部署或已运行真实供应商

### 测试场景

1. 文档检查：链接有效性与路径存在性
2. 评审：负责人对照 MS-01 release_criteria 逐项勾选

### 异常、重试与幂等

- 场景：上游输入缺失或与实际产物不一致；行为：不生成对应章节，在文档中标注“待补充”并在报告中列出阻塞项；重试：由 TASK-03/04/05 修正后重新汇编，最多 2 次；幂等：文档生成基于输入快照，同一输入重复生成内容一致
- 场景：回滚时存在 running 批次；行为：文档要求先确认无进行中的同步；若需要强制处理则将批次置为 failed 并记录 ROLLED_BACK；重试：不重试；幂等：状态更新条件化执行，重复执行无副作用
- 场景：文档链接失效；行为：发布前检查失败，阻止负责人验收；重试：修正后重新检查，最多 2 次；幂等：检查为只读

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。