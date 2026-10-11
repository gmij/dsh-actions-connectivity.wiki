<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118595375) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118595375](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118595375)

# MVP 里程碑与集成发布

交付单位是可交互的里程碑；模块内任务是实现单元，单任务完成不代表 MVP 已验收或发布。

## MS-01 · 可交互同步 MVP

用户价值：运营在同步页选择模拟供应商并同步，立即看到书目列表与成功/失败数量，失败可感知并可续跑。

前置里程碑：无

### 用户操作闭环

1. 打开 /sync → 选择模拟 Gutendex 供应商 → 点击开始同步 → 页面显示批次状态与计数 → 查看书目列表 → 异常时看到错误并可重试或续跑

### 跨模块交付任务

| 模块 | 任务 | 层次 | 目标 |
|---|---|---|---|
| MOD-01 | TASK-01 | backend | 实现 ISupplierAdapter 与 GutendexSimAdapter，将模拟页映射为 BookPageDto，保留记录级数据供持久化校验，并派生稳定 pageId。 |
| MOD-01 | TASK-02 | backend | 实现同步启动、续跑、单页事务落库、批次状态机及书目/批次查询接口，使同步结果可被界面展示且支持崩溃恢复。 |
| MOD-02 | TASK-03 | frontend | 实现 UI-01 同步管理页的供应商选择、同步、续跑、批次计数与书目列表，全部状态可见且可重试。 |
| MOD-03 | TASK-04 | integration | 将页面操作、API、数据库核对与异常注入编排为可复现的 MS-01 集成验收用例，并定义证据格式。 |
| MOD-03 | TASK-05 | documentation | 编写 MS-01 的使用指南、接口与配置说明、发布与回滚手册，使运营与运维可按文档复现闭环。 |

### 集成验收：正常闭环：模拟一页 3 条记录（2 条合法、1 条缺 externalId）

前置条件：测试环境部署 MS-01 应用，PostgreSQL 为空库并已执行迁移；种子：suppliers 中存在 supplierId=gutendex-sim 且 enabled=true；模拟 fixture 为单页、hasMore=false、3 条记录

操作：
1. 浏览器打开 /sync
2. 在供应商下拉框选择 gutendex-sim
3. 点击开始同步
4. 等待页面状态变为终态
5. 查看书目列表
6. 调用 GET /api/batches/{batchId} 核对数据

预期：
- 页面显示批次状态 partial_failed，成功 2、失败 1
- books 表新增 2 条记录，分别为合法的 externalId
- sync_record_failures 表新增 1 条记录，reason 为缺少 externalId
- 书目列表显示 2 条书目，总数为 2
- 批次 pageCount 为 1，hasMore 为 false

### 集成验收：异常：同页重放不重复计数

前置条件：完成正常闭环场景后保留同一批次数据

操作：
1. 再次调用 POST /api/batches/{batchId}/resume
2. 再次查询 GET /api/batches/{batchId}

预期：
- 接口返回终态批次，状态仍为 partial_failed
- validCount 仍为 2，failedCount 仍为 1，pageCount 仍为 1
- books 与 sync_record_failures 行数不变

### 集成验收：异常：外部 API 失败时界面错误与重试

前置条件：测试环境通过配置开关令模拟供应商第一页连续 3 次超时；数据库为空库

操作：
1. 打开 /sync 并选择 gutendex-sim
2. 点击开始同步
3. 观察错误展示
4. 关闭故障开关后点击继续同步

预期：
- 首次同步在 3 次总尝试（间隔固定 1 秒）后返回错误，页面显示错误提示与重试按钮，批次状态为 paused
- 数据库无新增 books，sync_pages 无记录
- 故障恢复后点击继续同步，批次完成并显示计数，状态为 partial_failed

### 集成验收：异常：页提交后崩溃的恢复

前置条件：测试环境使用多页模拟数据：第 1 页 hasMore=true，第 2 页 hasMore=false；在第 1 页事务提交后、返回响应前注入进程终止

操作：
1. 触发同步直到进程终止
2. 重启应用后打开 /sync 并选择同一供应商
3. 页面显示开放批次提示后点击继续同步

预期：
- 重启后 sync_pages 仅有第 1 页记录，next_page_token 已推进到第 2 页
- 续跑从第 2 页开始，不重新计入第 1 页的计数
- 最终 pageCount 为 2，validCount 与 books 行数一致，无重复 books 行

### 发布门槛

- TASK-01 至 TASK-05 全部完成且各自验收通过
- 四类任务 frontend/backend/integration/documentation 均有交付物
- 上述 4 个集成场景在测试环境全部按预期通过
- 数据库迁移与种子可重复执行
- 使用文档按步骤可复现正常闭环

### 发布方案

1）构建并发布 ASP.NET Core 应用，包含 wwwroot 静态页面与 /api。2）在 PostgreSQL 执行迁移脚本创建 suppliers、sync_batches、sync_pages、sync_record_failures、books 及唯一索引。3）执行种子脚本写入 gutendex-sim 供应商。4）配置项：数据库连接串、模拟供应商故障开关（默认关闭）、HTTP 超时 5 秒、最大重试 2 次、重试间隔 1 秒、单批最多 50 页。5）按 docs/sync-usage.md 执行验证步骤。

### 回滚方案

回滚应用到上一版本镜像或制品，静态页面随应用一起回退。数据库迁移为新增表与索引，回滚时保留新表以避免数据丢失；若必须回退结构，需先导出 books 与 sync_batches 数据，且仅在确认无运营依赖时删除新表。该变更不改动已有数据，应用回退不会破坏已有数据。

