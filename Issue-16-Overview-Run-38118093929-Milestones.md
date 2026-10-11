<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118093929) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118093929](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118093929)

# MVP 里程碑与集成发布

交付单位是可交互的里程碑；模块内任务是实现单元，单任务完成不代表 MVP 已验收或发布。

## MS-01 · 模拟 Gutendex 手动同步首个可用闭环

用户价值：运营可在一个页面上选择模拟 Gutendex 供应商并发起同步，看到书目列表、批次状态以及成功/失败数量，从而验证页面、API、同步、持久化和反馈的完整可用性。

前置里程碑：无

### 用户操作闭环

1. 进入 `/sync` 页面
2. 页面加载可用供应商列表并默认选中 gutendex-mock
3. 点击“开始同步”后按钮进入 loading 且显示批次启动中
4. 系统创建批次并串行处理模拟页数据
5. 页面轮询批次详情与书目结果
6. 用户看到终态 `partial_failed`、成功 2、失败 1 与 2 条书目记录
7. 如接口失败，页面提示错误并允许用户重试查询或重新发起同步

### 跨模块交付任务

| 模块 | 任务 | 层次 | 目标 |
|---|---|---|---|
| MOD-01 | TASK-01 | backend | 确定供应商列表、启动同步、批次查询、书目查询的 API、DTO、状态枚举和错误响应，并固定 pageId、batchId、hasMore、nextPageToken 等必需信号的传递契约。 |
| MOD-01 | TASK-02 | backend | 把模拟 Gutendex 单页同步流程、记录级校验分离、短事务落库、同页重放幂等、单供应商单批次串行与终态规则设计成可实现的后端方案。 |
| MOD-02 | TASK-03 | frontend | 形成 `/sync` 页面、组件布局、用户动作、状态转换、API 绑定和错误反馈的完整前端概要设计。 |
| MOD-03 | TASK-04 | integration | 把 MS-01 的真实用户入口、环境、种子、操作步骤和 UI/API/数据库预期整理为可复现场景，覆盖正常闭环与关键异常。 |
| MOD-03 | TASK-05 | documentation | 形成 MS-01 需要的文档交付清单、目标路径、内容范围与验收标准，确保后续开发完成后可按文档完成部署与验收。 |

### 集成验收：正常闭环：运营从页面发起同步并看到部分失败终态

前置条件：测试环境为本地或集成环境单体应用 + PostgreSQL；数据库已执行迁移；已加载模拟供应商 gutendex-mock；模拟数据固定为 1 页 3 条记录，其中 2 条合法、1 条缺少 externalId；浏览器可访问 `/sync`

操作：
1. 打开 `/sync` 页面
2. 确认供应商下拉中存在 gutendex-mock
3. 点击“开始同步”
4. 等待页面自动刷新至终态
5. 查看批次状态卡片与书目列表
6. 查询数据库 `sync_batches`、`sync_pages`、`books`、`sync_record_failures`

预期：
- 页面最终显示批次状态 `partial_failed`
- 页面显示成功数量 2、失败数量 1
- 页面书目列表展示 2 条成功入库记录
- 数据库中 `books` 新增或更新 2 条 `supplierId/externalId` 唯一键记录
- 数据库中存在 1 条对应失败明细，失败原因标识为 externalId 缺失
- 数据库中该批次仅有 1 条页记录，页状态为 `partial_failed`

### 集成验收：关键异常：批次查询 API 临时失败时界面提示并可重试恢复

前置条件：已启动一次同步并获得有效 batchId；前端可通过测试桩或代理让首次 `GET /api/sync-batches/{batchId}` 返回 500，后续恢复正常

操作：
1. 打开 `/sync` 页面并发起同步
2. 在首次轮询时注入批次查询 500 错误
3. 观察页面错误提示
4. 点击“重试查询”或等待下一次人工触发查询
5. 恢复 API 正常响应

预期：
- 页面进入 error 状态并显示可读错误消息，不丢失当前 batchId
- 开始同步按钮不因查询失败永久锁死
- 重试后页面恢复轮询或查询成功状态
- 最终仍能显示正确终态与 2/1 计数

### 集成验收：幂等重放：同页重复处理不重复累计

前置条件：已存在一个完成处理的批次，其唯一页 `batchId/pageId` 已写入数据库；测试可通过集成接口或服务级脚本重复触发同一页应用逻辑

操作：
1. 记录当前批次 successCount 与 failureCount
2. 对同一 `batchId/pageId` 执行重放
3. 重新查询批次与页记录

预期：
- 批次 successCount 与 failureCount 保持不变
- 页记录仍为原稳定计数
- 书目表没有新增重复记录
- 日志中出现命中已应用页的幂等说明

### 集成验收：崩溃恢复：页提交后汇总前中断不会产生双计数

前置条件：测试环境允许在单页处理事务边界注入崩溃或异常；模拟页包含同样的 2 条合法、1 条非法记录

操作：
1. 发起同步，在页处理提交边界注入一次进程中断或事务异常
2. 重启应用或重新触发该批次恢复/重放逻辑
3. 重新查询批次、页和书目结果

预期：
- 若事务未提交，批次与页累计不产生脏数据，重试后得到稳定 2/1 结果
- 若事务已提交，恢复后不会再次累计同页结果
- 最终批次终态仍为 `partial_failed` 且计数准确

### 发布门槛

- MS-01 全部 5 个任务完成，且 frontend/backend/integration/documentation 四类任务齐全
- `/sync` 页面可从真实浏览器入口完成手动同步闭环
- 后端 API 与数据库行为满足 pageId、幂等、短事务、单批次串行、末页终结等约束
- 集成测试覆盖正常闭环、混合非法记录、API 失败可恢复、同页重放不重复计数、崩溃恢复
- `ui.md` 与 `documentation.md` 已提供页面契约、接口说明、运行/发布/回滚与验收步骤

### 发布方案

发布仍为设计方案：1) 产物包括 ASP.NET Core 单体应用（同时承载 API 与静态前端）和 PostgreSQL 迁移/种子脚本；2) 在目标环境配置 PostgreSQL 连接串、日志级别、mock 供应商开关与轮询相关配置；3) 执行数据库迁移并初始化供应商种子；4) 部署应用版本并确认静态页面 `/sync` 可访问；5) 按 `docs/runbook/ms-01-release.md` 执行手动验证：打开页面、选择 gutendex-mock、点击同步、核对 UI/API/数据库的 2 成功 1 失败结果；6) 保存验证证据供负责人按验收条件确认。

### 回滚方案

回滚仍为设计方案：1) 回退应用版本到上一稳定版；2) 若本次数据库迁移仅新增表/索引且无旧版本兼容问题，则保留数据结构不回滚，仅停止使用新功能；3) 若必须回滚迁移，先导出 `sync_batches`、`sync_pages`、`sync_record_failures` 与本次新增 `books` 变更，再执行受控回退脚本；4) 对已创建的批次数据不做简单删除，保留审计记录并在文档中标注该批次来自已回滚版本；5) 回滚后重新验证 `/sync` 不对外开放或恢复到上一个可用状态。

