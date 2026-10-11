<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# MVP 里程碑与集成发布

交付单位是可交互的里程碑；模块内任务是实现单元，单任务完成不代表 MVP 已验收或发布。

## MS-01 · 供应商同步闭环（第一个可用版本）

用户价值：运营可在同步管理页选择模拟供应商，点击同步后看到批次状态、成功/失败数量、书目列表及错误明细。

前置里程碑：无

### 用户操作闭环

1. 打开 /sync→供应商下拉加载 gutendex-sim→选择模拟场景「混合非法记录」→点击同步→界面显示 partial_failed、成功 2、失败 1→点击查看错误明细→看到 rawIndex=2 缺少 externalId→书目列表显示 1342 与 84

### 跨模块交付任务

| 模块 | 任务 | 层次 | 目标 |
|---|---|---|---|
| MOD-01 | TASK-01 | backend | 读取夹具或模拟页，映射为 BookPageDto，保留记录级缺失字段，不因单条记录缺失而拒绝整页。 |
| MOD-02 | TASK-02 | backend | 实现幂等页提交与 API-04、API-05 查询，保证计数不重复且与页记录一致。 |
| MOD-02 | TASK-03 | backend | 实现 API-01、API-02、API-03：启动或恢复批次，循环调用适配器与页提交，返回批次摘要与供应商列表。 |
| MOD-03 | TASK-04 | frontend | 实现 /sync 页面，完成供应商加载、同步、批次状态与书目展示、错误明细与重试，并覆盖四种界面状态。 |
| MOD-04 | TASK-05 | integration | 执行并记录五个集成场景，证明页面、API、数据库与状态展示贯通，覆盖正常、非法记录、上游失败、重放与崩溃恢复。 |
| MOD-04 | TASK-06 | documentation | 编写模块使用、接口、运行配置、测试场景、部署与回滚文档，使非作者可复现 MS-01。 |

### 集成验收：正常闭环：页面到数据库到状态展示

前置条件：PostgreSQL 已执行迁移 V001，表为空；配置 Suppliers:gutendex-sim 为 simulated，指向夹具 page-1（3 条记录：2 合法、1 缺少 id）与 page-2（空页、has_more=false）；浏览器打开 /sync

操作：
1. 等待页面加载，确认供应商下拉出现 Gutendex 模拟供应商
2. 选择 gutendex-sim，模拟场景保持「混合非法记录」
3. 点击同步按钮
4. 等待状态区出现终态

预期：
- UI 显示 status=partial_failed、successCount=2、failedCount=1、pagesApplied=2、hasMore=否
- 书目区显示 2 行，externalId 分别为 1342 与 84
- 数据库 sync_batches 有 1 行，status=partial_failed、success_count=2、failed_count=1、pages_applied=2
- sync_pages 有 2 行；books 有 2 行；batch_books 有 2 行；record_errors 有 1 行，error_code=MISSING_EXTERNAL_ID、raw_index=2

### 集成验收：异常：混合非法记录时整页不被拒绝

前置条件：与正常闭环相同的数据库与夹具配置

操作：
1. 执行同步并等待完成
2. 在页面点击查看错误明细
3. 调用 API-05 查询同一批次错误，参数 page=1、pageSize=20

预期：
- API-02 返回 200，不返回 502 或 400
- API-05 返回 items 仅 1 条，rawIndex=2，errorCode=MISSING_EXTERNAL_ID，与界面文字一致
- 两条合法记录已入库，非法记录未写入 books

### 集成验收：异常：上游失败后界面错误与重试

前置条件：数据库为空；测试开关 Simulation:FaultInjection 开启，使 gutendex-sim 第一页的前 3 次尝试均返回 503

操作：
1. 打开 /sync，选择 gutendex-sim，点击同步
2. 观察错误区域与重试按钮
3. 关闭故障注入，点击重试按钮

预期：
- 首次点击后按钮短暂禁用，随后界面显示 UPSTREAM_UNAVAILABLE 与「供应商暂不可用，请重试」，并出现重试按钮
- 数据库 sync_batches 有 1 行 status=running、pages_applied=0，lease_until 已释放；sync_pages 与 books 无新增行
- 重试后返回 200，batchId 与首次尝试一致，界面显示成功 2、失败 1，status=partial_failed

### 集成验收：异常：同页重放不重复计数

前置条件：已完成正常闭环，批次为终态 partial_failed，计数 2/1；测试入口可在不改变终态的前提下，以游标 null 重放第一页 BookPageDto

操作：
1. 通过集成测试入口调用 PageCommitter 重放同一页两次
2. 调用 API-03 查询批次

预期：
- 重放返回 replayed=true、applied=false，计数仍为 2/1
- sync_pages 对该 pageId 仍只有 1 行；books 与 batch_books 行数不变
- API-03 返回 successCount=2、failedCount=1、pagesApplied=2，与首次一致

### 集成验收：异常：页提交后进程终止并恢复

前置条件：数据库为空，夹具 page-1 的 has_more=true 且 nextPageToken=cursor-p2；测试钩子在 page-1 事务提交后、响应前模拟进程终止；测试配置 Sync:LeaseSeconds=2

操作：
1. 第一次点击同步，进程在钩子处终止，界面请求失败
2. 重启服务，等待租约过期
3. 在页面再次点击同步

预期：
- 终止后 sync_batches status=running、pages_applied=1、next_page_token=cursor-p2，sync_pages 有 1 行
- 恢复请求返回 200，batchId 与终止前相同，不新建批次
- 最终 pages_applied=2、success_count=2、failed_count=1，page-1 计数未被重复累加
- 界面显示 partial_failed 与正确计数

### 发布门槛

- TASK-01 至 TASK-06 全部完成并通过各自验收
- 上述 5 个集成场景在测试环境中按步骤复现且预期一致
- 迁移 V001 可在空库执行，并可重复执行检测（幂等）
- 部署与回滚步骤已由非作者人员按文档演练，演练结果另行记录
- 本设计不声称已运行上述测试或已发布；以实际执行结果为准

### 发布方案

1）构建单体发布包：ASP.NET Core 8 API 与 wwwroot 静态页（sync/index.html、sync.js、sync.css）。2）执行迁移 V001 创建 sync_batches、sync_pages、books、batch_books、record_errors 及唯一索引。3）配置 ConnectionStrings:Default、Suppliers:gutendex-sim:Mode=simulated、Sync:LeaseSeconds=30、Sync:MaxPagesPerBatch=200、Upstream:TimeoutMs=5000、Upstream:MaxRetries=2、Simulation:FaultInjection=false。4）部署夹具 App_Data/fixtures/gutendex-sim/。5）按 docs/sync/runbook-release-rollback.md 执行冒烟：打开 /sync、执行正常闭环、核对计数。6）发布说明与运行记录回写原 Issue。

### 回滚方案

1）将应用回退至上一版本包，数据库结构保持不变（V001 仅新增对象，不删除数据）。2）如需撤销 V001，须先确认无 running 批次，再由 DBA 手动执行反向脚本，该操作会丢失同步数据，需负责人确认。3）若回滚时存在 running 批次，旧版本不识别租约，需运营人工核对 sync_batches 后按脚本标记 failed，并记录操作人与时间。4）回滚后重新执行 MS-01 冒烟，确认页面可访问。

