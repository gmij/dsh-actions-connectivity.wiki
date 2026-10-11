<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38127287001) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38127287001](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127287001)

# MVP 里程碑与集成发布

交付单位是可交互的里程碑；模块内任务是实现单元，单任务完成不代表 MVP 已验收或发布。

## MS-01 · 可交互同步 MVP

用户价值：运营在页面选择模拟供应商、点击同步后，看到书目列表与批次成功/失败计数。

前置里程碑：无

### 用户操作闭环

1. 打开 /sync 页面→选择模拟 Gutendex 供应商→点击同步→页面显示批次状态→查看书目列表与成功/失败数量

### 跨模块交付任务

| 模块 | 任务 | 层次 | 目标 |
|---|---|---|---|
| MOD-01 | TASK-01 | backend | 实现 Gutendex 模拟供应商 Adapter，返回保留记录级校验结果的页数据，不因单条非法拒绝整页。 |
| MOD-01 | TASK-02 | backend | 实现批次状态机、单运行批次约束、页原子提交、账本去重与崩溃恢复。 |
| MOD-01 | TASK-03 | backend | 实现供应商列表、启动同步、批次查询与书目查询四个 API，并统一错误结构。 |
| MOD-02 | TASK-04 | frontend | 实现 /sync 页面，覆盖供应商选择、同步、批次状态、书目结果与四种页面状态。 |
| MOD-02 | TASK-05 | integration | 按真实用户入口编写并执行 MS-01 的集成验收场景，覆盖正常闭环与关键异常。 |
| MOD-02 | TASK-06 | documentation | 编写运营使用指南、接口与配置说明、发布与回滚手册，使 MS-01 可按文档复现。 |

### 集成验收：正常闭环：页面到数据库再到状态展示

前置条件：测试库为空并已执行迁移；种子供应商 gutendex-mock 已配置；模拟供应商返回 1 页 3 条：2 条合法、1 条缺少 externalId，末页 hasMore=false

操作：
1. 打开 /sync 页面
2. 选择 gutendex-mock 并点击同步
3. 等待页面状态变为终态
4. 查询 GET /api/batches/{batchId}
5. 查询 GET /api/batches/{batchId}/books

预期：
- 页面 POST /api/sync 返回 202 与 batchId
- 批次 status 为 partial_failed，successCount=2，failedCount=1
- books 表新增 2 条记录，唯一键 (supplier_id, external_id) 无冲突
- 书目列表展示 2 条，页面显示成功 2、失败 1

### 集成验收：异常：混合非法记录分离入库

前置条件：同上种子，模拟页中第 3 条缺少 externalId

操作：
1. 执行正常闭环同步
2. 检查 sync_page_results 与 books

预期：
- sync_page_results 对该 pageId 记录 successCount=2、failedCount=1
- 非法记录不写入 books，且不导致整页回滚

### 集成验收：异常：API 失败时界面错误与重试

前置条件：模拟后端 POST /api/sync 返回 500 一次，随后恢复正常

操作：
1. 点击同步
2. 观察错误提示
3. 再次点击同步

预期：
- 第一次显示错误横幅，按钮恢复可用，不显示伪造批次
- 第二次点击成功进入批次状态，批次计数正确，无重复书目

### 集成验收：异常：同页重放不重复计数与提交前后崩溃恢复

前置条件：模拟供应商第 1 页可用，并可在提交事务前后注入中断

操作：
1. 在页提交事务前中断进程，重启并继续同步
2. 在页提交事务成功后、响应前中断，重启后重新 GET 批次
3. 对同一 pageId 再次调用处理

预期：
- 提交前中断：恢复后该页只应用一次，successCount 不翻倍
- 提交后中断：GET 批次返回已存计数，与数据库一致
- 重放同一 pageId 时 sync_page_results 不新增，计数不变，终态批次不再累计

### 发布门槛

- 前端页面、后端 API、迁移与种子、文档均完成设计验收
- 集成测试全部通过，包含正常闭环、混合非法记录、API 失败重试、同页重放与崩溃恢复
- 未访问真实供应商，模拟供应商可复现上述结果

### 发布方案

发布后端 API 与静态前端同源部署；执行数据库迁移（suppliers、sync_batches、sync_page_results、books 及部分唯一索引）；写入种子 gutendex-mock；按操作指南在 /sync 页面完成正常闭环验证并核对数据库计数。以上为发布规划，尚未执行。

### 回滚方案

回滚应用到上一个版本并保留数据库；迁移新增表与索引可保留，旧版本忽略新表。若 books 已写入，保留数据，不做删除式回滚；如需清理，按批次 id 手工核对后执行，且需业务确认。

