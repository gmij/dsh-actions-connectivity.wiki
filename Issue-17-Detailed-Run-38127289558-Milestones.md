<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38127289558) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38127289558](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127289558)

# MVP 里程碑与集成发布

交付单位是可交互的里程碑；模块内任务是实现单元，单任务完成不代表 MVP 已验收或发布。

## MS-01 · 供应商同步可用版本（模拟 Gutendex）

用户价值：运营在同步页选择模拟供应商并点击同步后，立即看到入库书目、批次状态及成功/失败数量，失败记录可查看原因。

前置里程碑：无

### 用户操作闭环

1. 打开 /sync 页面→加载供应商列表→选择 gutendex-sim→点击同步→页面显示批次状态与计数→书目列表展示本批次入库书目→查看记录级失败原因
2. 同步失败（上游临时故障）→界面展示错误与重试按钮→再次点击同步→从已持久化游标续跑并完成

### 跨模块交付任务

| 模块 | 任务 | 层次 | 目标 |
|---|---|---|---|
| MOD-01 | TASK-01 | backend | 实现 SimulatedGutendexAdapter，把固定模拟页转换为 BookPageDto，保留记录级缺失数据，不整页拒绝。 |
| MOD-02 | TASK-02 | backend | 实现 POST /api/suppliers/{supplierId}/sync-batches 的编排：校验供应商、打开或续跑批次、分页调用适配器、调用持久化、按状态机返回 200/202/502。 |
| MOD-02 | TASK-03 | backend | 实现 IBatchStore：在一个短事务内完成记录校验、书目 upsert、页记录写入、批次累计与状态迁移，并保证重放与崩溃后不重复计数。 |
| MOD-02 | TASK-04 | backend | 实现 GET 供应商列表、批次快照、本批次书目与记录错误查询，供页面绑定与集成断言使用。 |
| MOD-03 | TASK-05 | frontend | 实现 /sync 页面的供应商选择、同步按钮、批次状态、书目结果与错误展示，并绑定 MOD-02 接口。 |
| MOD-03 | TASK-06 | integration | 在测试环境中以真实操作入口（页面与接口）复现四个集成场景，验证页面、API、数据库与状态展示的一致性。 |
| MOD-03 | TASK-07 | documentation | 汇编 MOD-01、MOD-02、MOD-03 的文档交付物，形成运营、接口、配置、发布与回滚文档，供 MS-01 验收。 |

### 集成验收：正常闭环：页面→API→数据库→状态展示

前置条件：测试用 PostgreSQL 空库，已执行 MS-01 迁移并插入 suppliers 种子 gutendex-sim（enabled=true）；Supplier:Simulator:FailAttempts=0，模拟页 fixtures/gutendex/page1.json 含 3 条记录（2 条合法 externalId，第 3 条缺少 externalId）

操作：
1. 浏览器打开 /sync，确认供应商下拉框含 gutendex-sim
2. 选择 gutendex-sim，点击同步按钮
3. 等待状态区域显示批次状态
4. 查询数据库 sync_batches、batch_pages、books 表

预期：
- UI 显示 batchId、状态 partial_failed、成功 2、失败 1、已应用页 1、hasMore=否
- POST /api/suppliers/gutendex-sim/sync-batches 返回 HTTP 200，body.status=partial_failed，successCount=2，failedCount=1
- books 表新增 2 行，主键为 gutendex-sim 与对应 externalId，last_batch_id 等于返回的 batchId
- batch_record_errors 有 1 行，record_index=2，code=MISSING_EXTERNAL_ID；页面错误列表显示该记录原因

### 集成验收：异常：混合非法记录不整页拒绝

前置条件：同上正常闭环的种子与模拟页

操作：
1. 执行正常闭环同步
2. 检查 API 响应与书目列表中是否包含缺少 externalId 的记录

预期：
- 非法记录不出现在 books 与书目列表中
- 合法记录不因非法记录被回滚，成功计数正好等于合法记录数
- 批次 status 不为 failed（失败数不等于全部记录数）

### 集成验收：异常：API 失败时界面错误与重试

前置条件：测试库空库；Supplier:Simulator:FailAttempts=3（前 3 次抓取尝试失败，之后正常）

操作：
1. 打开 /sync，选择 gutendex-sim，点击同步
2. 观察界面错误区域，记录显示的 batchId
3. 再次点击同步按钮（重试）

预期：
- 第一次 POST 返回 HTTP 502，body.code=UPSTREAM_UNAVAILABLE，retryable=true，body.batchId 非空
- 界面显示错误文案与重试按钮，同步按钮恢复可点击，不显示成功计数
- 数据库中该批次 status=running，next_page_token 为空，books 无新增行
- 第二次点击后返回 HTTP 200 且 status=partial_failed，batchId 与第一次一致（续跑同一批次）

### 集成验收：异常：同页重放不重复计数

前置条件：测试库空库，Supplier:Simulator:FailAttempts=0；已完成正常闭环获得 batchId

操作：
1. 使用同一 batchId 与同一游标（首页空游标）再次调用页应用的集成入口，模拟网络重放
2. 查询 sync_batches 的 success_count、failed_count、applied_pages
3. 在终态后再次点击页面同步（新批次不会与终态批次合并）

预期：
- 重放响应 replayed=true，计数与首次一致（success=2，failed=1，applied_pages=1）
- batch_pages 对 (batchId,pageId) 仅 1 行；books 行数不变
- 终态批次未被重新打开，status 仍为 partial_failed

### 集成验收：异常：覆盖页提交后汇总前崩溃恢复

前置条件：测试库空库；模拟页为多页数据（fixtures/gutendex/multi_page_a.json 第一页 hasMore=true、nextPageToken=cursor-2；第二页 hasMore=false）；测试挂钩在第一页事务提交后、批次响应返回前使进程退出

操作：
1. 发起同步，第一页提交后进程被终止
2. 重启应用，打开 /sync，选择 gutendex-sim，点击同步
3. 检查 sync_batches 与 batch_pages 中第一页记录

预期：
- 重启前数据库中第一页已提交：batch_pages 有 1 行，next_page_token=cursor-2，success_count 已累计
- 重启后续跑不重新抓取第一页（模拟器调用计数中首页游标只出现一次）
- 第二页完成后批次 status 为终态，累计计数与两页之和一致，无重复书目行
- 若进程在事务提交前终止，则 batch_pages 无第一页记录，续跑会重新抓取同一游标并得到同一 pageId，结果与无崩溃一致

### 发布门槛

- TASK-01 至 TASK-07 全部完成并通过各自验收条件
- 上述 4 个集成场景在测试环境全部按预期通过（记录执行证据到 Issue）
- 页面可在桌面与移动宽度下完成正常闭环，无控制台阻断错误
- 迁移脚本可在空库与已有 MS-01 库上幂等执行
- 文档 docs/sync-operator-guide.md 与 docs/release-rollback.md 经负责人按步骤复核

### 发布方案

1) 构建后端发布包与 wwwroot 前端静态资源，产物版本号与 Git 提交一致。2) 配置环境变量：ConnectionStrings:Default（PostgreSQL）、Supplier:Simulator:FailAttempts=0、Supplier:Simulator:FixturePath、ASPNETCORE_URLS。3) 执行迁移 V1（建表、部分唯一索引、suppliers 种子 gutendex-sim）。4) 启动服务，访问 /sync 与 /api/suppliers 健康检查。5) 按 docs/sync-operator-guide.md 执行正常闭环与一个失败重试的人工验证，记录 batchId。6) 将验证证据回写 Issue，由负责人确认关闭。注意：本设计不声称已部署或已运行上述测试。

### 回滚方案

回滚应用：将后端与前端静态资源切回上一个发布版本（MS-01 之前无用户可见同步功能，回滚即下线 /sync 与同步 API）。数据：迁移 V1 仅新增表与种子，回滚应用时保留这些表与数据，不删除 books 与批次记录，避免运营数据丢失。若必须回退结构，需先人工导出 sync_batches、batch_pages、books 数据备份，再执行 DROP 脚本，该步骤不可由应用自动逆转，需要负责人显式确认。对运行中批次：回滚前先将 running 批次标记为 failed 并记录 last_error_code=ROLLBACK（需人工 SQL 并留痕），避免新版本误续跑旧游标。

