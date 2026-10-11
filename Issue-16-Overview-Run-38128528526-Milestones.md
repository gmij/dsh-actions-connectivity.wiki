<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# MVP 里程碑与集成发布

交付单位是可交互的里程碑；模块内任务是实现单元，单任务完成不代表 MVP 已验收或发布。

## MS-01 · 同步管理页可交互同步 MVP

用户价值：运营在一个页面内完成模拟供应商同步，并立即看到书目列表、批次状态及成功/失败数量；失败后可查看明细并续跑。

前置里程碑：无

### 用户操作闭环

1. 打开 /sync 同步管理页，看到供应商下拉与最近批次状态
2. 选择模拟供应商 gutendex-sim
3. 点击同步，按钮进入加载状态
4. 看到批次状态、成功与失败数量及书目列表
5. 若出现上游失败，查看错误并点击重试续跑，结果不重复计数

### 跨模块交付任务

| 模块 | 任务 | 层次 | 目标 |
|---|---|---|---|
| MOD-01 | TASK-01 | backend | 实现 ISupplierAdapter 的模拟实现，按游标返回固定页，保留全部记录并标注缺失 externalId 的记录，供同步应用使用。 |
| MOD-01 | TASK-02 | backend | 实现批次启动、续跑、页幂等应用、终态规则与 API-01 至 API-04 的全部后端接口，使前端可通过同一 SyncApiContract 完成 MS-01 闭环。 |
| MOD-02 | TASK-03 | frontend | 实现 UI-01 同步管理页，完成供应商选择、同步、批次状态、书目与错误明细、重试与四种状态展示，并绑定 API-01 至 API-04。 |
| MOD-03 | TASK-04 | integration | 按 MS-01 的四个集成场景驱动页面与 API，验证页面到数据库与状态展示的完整闭环，并输出证据清单。 |
| MOD-03 | TASK-05 | documentation | 产出运营使用指南、接口与配置文档、恢复说明与发布检查表，使运营与运维可按文档完成 MS-01 的操作、验证与回滚。 |

### 集成验收：正常闭环：页面→API→数据库→状态展示

前置条件：测试库为空，已执行迁移；种子 suppliers 含 gutendex-sim，enabled=true；模拟上游单页 3 条：第 1 条合法，第 2 条缺少 externalId，第 3 条合法，hasMore=false

操作：
1. 打开 /sync，确认供应商下拉出现 Gutendex 模拟供应商
2. 选择 gutendex-sim 并点击同步
3. 观察按钮禁用与加载文字
4. 等待完成后读取状态区与书目列表

预期：
- API-02 返回 200，status 为 partial_failed，successCount 为 2，failedCount 为 1，pagesApplied 为 1，nextPageToken 为 null
- errors 含 1 条 reason 为 MISSING_EXTERNAL_ID 的记录，externalId 为 null
- books 表新增 2 条，book_batch_links 为该批次 2 条，sync_record_errors 为 1 条
- 页面状态区显示部分失败，成功 2、失败 1；书目列表显示 2 条，按钮恢复可用

### 集成验收：混合非法记录不阻断合法入库

前置条件：同上测试库，模拟上游固定页与正常闭环相同；执行前 books 中无 externalId 1342 与 84

操作：
1. 在页面选择 gutendex-sim 并同步
2. 查询 API-04 按该批次分页读取书目
3. 检查错误明细入口

预期：
- 合法记录的 externalId 为 1342 与 84 均入库，title、authors、language 与 supplierId 非空
- 非法记录未写入 books，仅写入错误表
- 错误明细入口展示 1 条缺失 externalId 的记录，无整页拒绝

### 集成验收：API 失败时界面错误与重试续跑

前置条件：模拟上游对首页前两次尝试返回 503，第三次返回合法固定页；测试库为空

操作：
1. 选择 gutendex-sim 并点击同步
2. 等待 502 结果并观察错误提示与重试按钮
3. 点击重试，携带 resumeBatchId 再次调用 API-02

预期：
- 首次 API-02 返回 502，code 为 UPSTREAM_UNAVAILABLE，batchId 有值，批次为 paused
- 页面显示错误文案并保留批次 ID，同步按钮可再次点击，重试按钮可见
- 重试返回 200，status 为 partial_failed，successCount 为 2，failedCount 为 1，不再产生额外上游请求
- 页面错误提示消失，状态区更新为部分失败，书目数量为 2

### 集成验收：同页重放与页提交后崩溃恢复不重复计数

前置条件：模拟上游两页：第 1 页 hasMore=true，2 条合法；第 2 页 hasMore=false，3 条中 1 条缺失 externalId；在第 1 页事务提交后、响应返回前注入进程崩溃；测试库为空

操作：
1. 触发同步，第 1 页提交后服务崩溃
2. 等待租约过期后，页面查看该批次为 paused，成功 2、失败 0
3. 点击重试续跑 API-02 resumeBatchId
4. 再次用同一游标重放第 1 页的应用请求
5. 对终态批次再次调用 API-02 resumeBatchId

预期：
- 崩溃后 sync_page_applies 中仅有第 1 页一行，batch.successCount 为 2，nextPageToken 指向第 2 页
- 续跑只请求第 2 页，最终 successCount 为 4，failedCount 为 1，status 为 partial_failed，pagesApplied 为 2
- 重放第 1 页时账本冲突，返回已存计数，batch 计数保持 4 与 1 不变
- 终态再次调用不发起上游请求，返回与最终结果一致的摘要，计数不增加
- books 中 externalId 不重复，唯一约束未被破坏

### 发布门槛

- TASK-01 至 TASK-05 全部完成并提交验收产物
- 四个集成场景在测试环境全部按预期通过，并附 API 与页面证据
- UI-01 在桌面与 390px 手机宽度下无横向溢出，四种状态均可见
- API-01 至 API-04 的响应与 delivery.apis 结构一致，错误结构统一
- 文档可按步骤复现正常闭环与重试流程
- 发布前由负责人确认后，才可在 Issue 中关闭对应验收项

### 发布方案

1. 构建 ASP.NET Core 应用与静态页面产物，单包发布。2. 配置环境变量：数据库连接串、上游模拟开关固定为 true、同步租约 300 秒、上游超时 5 秒。3. 执行 EF 迁移并写入种子数据 suppliers 中的 gutendex-sim。4. 部署后按 docs/sync-usage.md 执行正常闭环，检查 /api/suppliers 与 /sync 页面。5. 由可信流水线发布 Pages 原型并回填 Wiki 链接与截图。

### 回滚方案

回滚应用到上一个版本包，保留数据库结构（迁移只增不删，回滚不执行反向迁移）。sync_batches 中处于 running 的记录由回滚后的租约检查转为 paused，运营可续跑或保留为历史。books 与 book_batch_links 数据不删除；若需撤销某批次，需人工按 batchId 删除关联行，该操作不可由应用自动逆转，须在运维文档中按确认流程执行。

