<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

# MVP 里程碑与集成发布

交付单位是可交互的里程碑；模块内任务是实现单元，单任务完成不代表 MVP 已验收或发布。

## MS-01 · 慢读书库同步 MVP：页面到持久化的完整闭环

用户价值：运营在同步管理页选择模拟供应商并点击同步，直接看到书目列表、批次状态及成功/失败数量，失败时可在页面重试。

前置里程碑：无

### 用户操作闭环

1. 打开 /sync 页面→选择 gutendex-mock→点击同步→页面轮询批次状态→看到书目列表与成功/失败计数→若失败则点击重试同步→看到续跑结果

### 跨模块交付任务

| 模块 | 任务 | 层次 | 目标 |
|---|---|---|---|
| MOD-01 | TASK-01 | backend | 将 FixtureSet 中的模拟供应商页转换为 BookPageDto，保留记录级缺失字段，不在适配器拒绝记录。 |
| MOD-02 | TASK-02 | backend | 实现批次启动、续跑、逐页抓取、页事务落库、终态判定与启动续跑，满足 DEC-02 的恰好一次效果。 |
| MOD-02 | TASK-03 | backend | 暴露供应商列表、启动同步、续跑、批次查询与书目查询接口，并在同源托管 /sync 静态页。 |
| MOD-03 | TASK-04 | frontend | 实现 /sync 页面，完成供应商选择、同步、轮询、失败重试、书目分页与四种状态展示。 |
| MOD-04 | TASK-05 | integration | 实现并执行 MS-01 的五个集成场景，证明页面、API、数据库与状态展示贯通且异常可恢复。 |
| MOD-04 | TASK-06 | documentation | 汇编并交付 MS-01 的运营使用指南、接口文档、配置迁移说明、模拟供应商说明、测试场景手册与发布回滚手册。 |

### 集成验收：正常闭环：页面同步到书目展示

前置条件：测试环境：ASP.NET Core 应用 + 临时 PostgreSQL 16 实例，数据库为空，已执行迁移；种子：suppliers 表含 gutendex-mock 启用记录；Suppliers:GutendexMock:FixtureSet=mixed-3，即单页 3 条记录（2 条合法、1 条缺少 id）且 hasMore=false

操作：
1. 浏览器打开 /sync，等待供应商下拉框加载
2. 选择 gutendex-mock，点击「同步」
3. 观察按钮禁用与状态徽标变为 running
4. 等待轮询至终态
5. 查询 GET /api/books?supplierId=gutendex-mock 与 GET /api/batches/{batchId}

预期：
- POST /api/sync 返回 202 且 batchId 非空
- 页面状态徽标最终为 partial_failed，成功数为 2，失败数为 1，已应用页数为 1
- 书目表显示 2 行合法书目，无缺失 externalId 的记录
- 数据库 books 恰有 2 行，sync_batches 中该批次 status=partial_failed、success_count=2、failed_count=1、has_more=false
- import_errors 恰有 1 行，reason_code=MISSING_EXTERNAL_ID

### 集成验收：异常：同页重放不重复计数

前置条件：与正常闭环相同的环境与种子；已完成一次 mixed-3 同步，批次终态为 partial_failed

操作：
1. 使用测试替身将同一 supplierId 与同一游标再次投递给同步应用的 ApplyPageAsync
2. 调用 GET /api/batches/{batchId}

预期：
- 重放返回已存计数，接口不产生新的 sync_pages 行
- 批次 success_count 仍为 2、failed_count 仍为 1，不因重放增加
- books 行数仍为 2，不产生重复 upsert 结果

### 集成验收：异常：Gutendex 模拟失败后页面重试续跑

前置条件：环境同上，FixtureSet=fault-first-page-2 注入：第一页的前 3 次抓取全部返回 HTTP 503，之后正常；种子同上

操作：
1. 打开 /sync，选择 gutendex-mock，点击「同步」
2. 等待批次到达终态
3. 确认页面显示错误横幅与「重试同步」按钮
4. 点击「重试同步」

预期：
- 首次同步后批次 status=failed、error_code=SUPPLIER_UNAVAILABLE，抓取恰为 3 次，页面显示“供应商暂不可用，可重试”
- 数据库 books 与 sync_pages 无该页写入，批次计数均为 0
- 点击重试后 POST /api/batches/{batchId}/resume 返回 202，批次回到 running 并完成，状态与计数与正常闭环一致
- 重试期间按钮禁用，不会产生第二个 running 批次

### 集成验收：异常：批次进行中重复启动被拒绝

前置条件：环境同上，FixtureSet=mixed-3 且抓取人为延迟 5 秒

操作：
1. 发送 POST /api/sync（supplierId=gutendex-mock）
2. 在批次 running 期间再次发送 POST /api/sync（supplierId=gutendex-mock）

预期：
- 第二次请求返回 409，error.code=SYNC_BATCH_ACTIVE，并携带首个 batchId
- 数据库中该供应商仅存在一条 status=running 记录

### 集成验收：异常：页提交前后崩溃后恢复

前置条件：环境同上，FixtureSet=mixed-3；测试注入点：在页事务 COMMIT 前强制进程退出，并在另一次运行中设置在 COMMIT 后、响应前退出

操作：
1. 启动同步，在提交前注入崩溃并重启应用
2. 确认启动扫描将 running 批次重新入队并完成
3. 再次运行 COMMIT 后崩溃场景并重启

预期：
- 提交前崩溃：重启后批次从原游标续跑，最终计数为 success=2、failed=1，books 恰 2 行，无半写入数据
- 提交后崩溃：重启后 sync_pages 已存该页，重放不重复累计，最终计数与正常闭环一致
- 两种场景下最终批次状态均为 partial_failed，且不存在两个 running 批次

### 发布门槛

- T01-T06 全部完成并各自通过单元或文档验收
- 上述 5 个集成场景在测试环境全部通过，结果附测试报告
- UI-01 状态覆盖 loading/empty/error/success 且与 API 错误码映射一致
- 文档可按步骤在干净环境复现正常闭环
- 人工业务验收确认 MS-01 范围与待确认项后，负责人关闭 Issue

### 发布方案

1) 构建同一 ASP.NET Core 应用产物，包含 API 与 wwwroot 静态页。2) 准备 PostgreSQL 16 实例，执行 EF/SQL 迁移（建表、部分唯一索引、suppliers 种子）。3) 配置 ConnectionStrings:Default、Suppliers:GutendexMock:FixtureSet=mixed-3、Sync:Worker:Enabled=true，不配置真实供应商地址。4) 部署应用，启动时自动续跑 running 批次（应为空）。5) 按 docs/user-guide-sync.md 与 docs/test-scenarios-ms01.md 执行冒烟验证：打开 /sync、同步、核对计数。6) 发布记录与运行证据回写 Issue。本次仅为设计，不声称已部署。

### 回滚方案

回滚应用版本至上一个可用构建并保持数据库结构不变；sync_batches、books 等新表向前兼容，旧版本忽略新增列与索引。若 MS-01 已产生 running 批次，回滚前先由运营确认无正在进行的同步，或将其手动置为 failed（需记录 error_code=ROLLED_BACK），避免旧版本启动时误续跑。books 数据保留，不做删除。若迁移必须撤销，仅在备份还原后执行，且需先确认数据影响。

