<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# MOD-03 · 验收与交付

职责：编排 MS-01 的端到端集成场景、运行与回滚文档、发布检查清单。

边界：只读验证与文档输出，不修改业务代码和业务表；发布动作由人工或可信流水线执行。

里程碑：MS-01

上游模块：MOD-01、MOD-02

## 模块整体设计

## 模块整体

MOD-03 把 MS-01 的四个集成场景转化为可复现的测试脚本与操作说明，并形成发布检查清单。它不改变业务契约，任何不一致都回写到 MOD-01 或 MOD-02 的设计中处理。

集成场景使用固定模拟上游与种子数据，覆盖正常闭环、混合非法记录、API 失败重试、页提交后崩溃恢复与终态重放。

交付包括 docs 目录下的使用、接口、配置、恢复与 UI 操作文档，以及一份发布检查表。

## 前端与界面设计

页面由 MOD-02 承担；本模块只验证页面结果。
本模块不实现页面。集成验证时需要驱动 UI-01，验证步骤与预期见 MS-01 的 integration_tests。

## 后端设计

API 由 MOD-01 承担，本模块不新增服务端逻辑。

本模块不新增服务端职责。测试替身与故障注入仅存在于测试项目中，禁止在生产配置启用。

## 前后端与跨模块契约



[完整接口目录](Issue-16-Overview-Run-38128528526-APIs) · [页面参数映射](Issue-16-Overview-Run-38128528526-Bindings)

### 内部程序接口

内部接口：

- 集成测试入口：按 MS-01 集成场景调用 API-01 至 API-04，并通过页面脚本验证 UI-01 的绑定结果。
- 测试替身：模拟上游故障注入接口，仅用于测试环境，不随生产包发布。

对外无新增 HTTP 接口。

## 文档交付

- docs/sync-usage.md：运营操作指南，含入口、步骤、预期结果与常见错误
- docs/release-ms01.md：MS-01 发布检查表、前后端产物、迁移与种子、配置与回滚步骤

验收：
- 按 docs/release-ms01.md 完成一次预发布检查，所有勾选项有证据
- 运营按 docs/sync-usage.md 能在无开发协助下完成正常闭环与重试

## 模块内任务

- TASK-04：MS-01 端到端集成验证；integration；MS-01
- TASK-05：MS-01 使用、接口、配置与发布文档；documentation；MS-01

# 任务输入输出与执行契约

## TASK-04 · MS-01 端到端集成验证

按 MS-01 的四个集成场景驱动页面与 API，验证页面到数据库与状态展示的完整闭环，并输出证据清单。

依赖：TASK-02、TASK-03

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApi | SyncApiContract | TASK-02.syncApi | True | 四个接口可在测试环境调用 |
| uiArtifact | FrontendArtifact | TASK-03.uiArtifact | True | /sync 页面可加载且绑定与契约一致 |
| testFixtures | SimulatedUpstreamFixture | 外部：仓库 fixtures 与测试替身配置（MOD-03 自有，非上游输出） | True | 包含正常页、混合页、失败注入与崩溃注入配置，且不访问外网 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| integrationReport | IntegrationArtifact | MS-01 发布检查与 TASK-05 文档 | 四个场景的步骤、实际 API 响应、数据库核对与页面截图记录齐全，并标注通过或失败 |

### 处理步骤

1. 准备空库，执行迁移，写入种子 gutendex-sim
2. 场景一：页面选择供应商并同步，核对 API-02 响应与 books、sync_record_errors 行数
3. 场景二：混合页同步后，用 API-04 分页核对合法书目，确认非法记录未入 books
4. 场景三：注入两次 503，核对 502、paused 状态与页面重试按钮；重试后核对计数
5. 场景四：注入第 1 页提交后崩溃，续跑后核对计数 4/1 与终态重放不变
6. 汇总报告，记录每个预期的通过或失败项

### 验收条件

1. 四个场景均有实际响应与数据库核对记录
2. 任一预期未满足则报告状态为失败，不得标记通过
3. 报告包含测试环境、种子版本与执行时间

### 测试场景

1. 场景 1 至 4 按 MS-01 integration_tests 执行
2. 回归：重复执行同一场景，计数保持一致

### 异常、重试与幂等

- 场景：场景预期不一致；行为：记录差异、保留数据库快照与请求日志，标记为失败，不修改业务代码；重试：由人工修复后重新运行全部场景；幂等：每次运行前重建测试库，保证可重复
- 场景：测试环境连接失败；行为：终止运行并输出环境错误，不生成通过结论；重试：环境恢复后手动重跑；幂等：重跑前清空测试库

设计决策：直接实现，无额外设计模式

## TASK-05 · MS-01 使用、接口、配置与发布文档

产出运营使用指南、接口与配置文档、恢复说明与发布检查表，使运营与运维可按文档完成 MS-01 的操作、验证与回滚。

依赖：TASK-02、TASK-03、TASK-04

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| syncApi | SyncApiContract | TASK-02.syncApi | True | 文档中的接口示例必须与契约一致 |
| uiArtifact | FrontendArtifact | TASK-03.uiArtifact | True | 文档中的页面步骤与 UI-01 状态一致 |
| integrationReport | IntegrationArtifact | TASK-04.integrationReport | True | 报告中的预期与文档示例一致 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| docPackage | DocumentationArtifact | MS-01 发布验收与运营交接 | 文档包含使用、接口、配置、恢复与发布检查五类文档，路径与验收项明确 |

### 处理步骤

1. 编写 docs/sync-usage.md：入口、供应商选择、同步、结果读取、错误处理、重试与常见问题
2. 编写 docs/sync-api.md：四个接口的请求、响应、错误码与示例，与 delivery.apis 一致
3. 编写 docs/sync-config.md：连接串、迁移命令、种子、租约与上游超时配置
4. 编写 docs/sync-recovery.md：状态机、续跑、崩溃恢复、人工撤销批次步骤
5. 编写 docs/release-ms01.md：发布前检查、产物列表、迁移与种子步骤、部署后验证、回滚步骤
6. 逐项核对文档与集成报告一致，并在 Issue 中回写路径

### 验收条件

1. 五类文档路径与内容完整，示例可复现
2. 发布检查表所有项都有证据链接或说明
3. 运营文档不包含开发内部实现细节

### 测试场景

1. 文档走查：按 docs/sync-usage.md 完成一次正常同步与一次重试
2. 文档核对：docs/sync-api.md 的示例通过接口调用验证

### 异常、重试与幂等

- 场景：文档与契约不一致；行为：标记为待修订并阻止发布检查通过；重试：修订后重新核对；幂等：文档以契约为唯一来源，重复核对结果一致
- 场景：缺少集成证据；行为：发布检查表对应项保持未勾选；重试：补充证据后再勾选；幂等：勾选项与证据一一对应

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

本方案采用直接实现；不为了模式而增加抽象。适用理由见设计正文。