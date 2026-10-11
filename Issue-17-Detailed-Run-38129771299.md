<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# 详细设计

## 慢读书库 MVP：供应商同步闭环（MS-01）

**目标用户**：运营人员。**核心场景**：打开「供应商同步」页，选择模拟 Gutendex 供应商，点击同步，看到批次状态、成功/失败数量、书目列表及记录级错误明细。

**版本路径**：本轮只设计 MS-01 一个可独立集成验收与发布的纵向增量。第二供应商、定时调度、正文下载、登录鉴权等列入后续路线图，不阻塞 MS-01。

**技术基线**：ASP.NET Core 8 / C# / PostgreSQL；前端为同源静态 HTML/CSS/JavaScript，由同一单体托管。

**状态说明**：本文为设计提案。已读取事实仅为本轮 Issue 正文与运行上下文中的需求与既有上一版草稿；仓库中未读取到慢读书库业务代码。本文中的类、表、接口、页面均为拟定方案，尚未实现、未部署、未经业务确认。

## MVP 里程碑

- MS-01 · 供应商同步闭环（第一个可用版本）：运营可在同步管理页选择模拟供应商，点击同步后看到批次状态、成功/失败数量、书目列表及错误明细。

## 模块导航

| 模块 | 职责与边界 | 涉及里程碑 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 供应商适配](Issue-17-Detailed-Run-38129771299-MOD-01) | 把模拟 Gutendex 页的元数据映射为统一 BookPageDto，供同步编排使用。；只负责外部协议读取与映射；不访问数据库、不做记录合法性拒绝、不下载正文。 | MS-01 | 无 |
| [MOD-02 · 同步与持久化](Issue-17-Detailed-Run-38129771299-MOD-02) | 同步批次生命周期、单写者租约、页提交事务、供应商列表、书目与错误查询。；不解析供应商协议；不渲染页面；运营角色鉴权暂不纳入（待确认）。 | MS-01 | MOD-01 |
| [MOD-03 · 运营同步界面](Issue-17-Detailed-Run-38129771299-MOD-03) | 同步管理页 UI-01：供应商选择、同步按钮、批次状态、书目结果、错误明细与重试。；不直接访问数据库；不持久化业务状态；不解析供应商协议。 | MS-01 | MOD-02 |
| [MOD-04 · 验收与交付](Issue-17-Detailed-Run-38129771299-MOD-04) | MS-01 集成验收执行与证据汇总、部署与回滚手册、模块使用文档的汇总。；不实现业务代码；不定义新的业务接口；不声称已运行测试或已发布。 | MS-01 | MOD-02、MOD-03 |


## 跨模块总体设计

## 一、范围与基线

- **基线来源**：本轮需求与上一版设计草稿（仅作为待修正资料，业务范围与设计意图保留）。所有类名、API、表结构均为拟定方案。
- **范围内**：单供应商 gutendex-sim（模拟）、书目元数据同步（不下载正文）、批次状态、记录级校验与错误明细、书目列表查询、同步管理页面。
- **非目标**：真实供应商访问、正文下载、多供应商、定时调度、用户登录与角色体系、导入导出、编辑书目。

## 二、MVP 里程碑与用户闭环

仅一个里程碑 **MS-01**：运营打开 /sync → 选择 gutendex-sim → 点击同步 → 页面显示批次状态、成功/失败数量与书目 → 可查看错误明细。链路：页面 → API → 同步编排 → 页提交事务 → PostgreSQL → 查询 API → 页面反馈。

## 三、架构与模块导航

| 模块 | 职责 | 前端 | 后端 |
|---|---|---|---|
| MOD-01 供应商适配 | 模拟 Gutendex 页读取、元数据映射、保留记录级缺失字段 | 否（展示由 MOD-03 承担） | 是 |
| MOD-02 同步与持久化 | 批次生命周期、单写者租约、页提交事务、供应商/批次/书目/错误接口 | 否（页面由 MOD-03 承担） | 是 |
| MOD-03 运营同步界面 | 同步管理页 UI-01、状态展示、API 绑定 | 是 | 否（接口由 MOD-02 承担） |
| MOD-04 验收与交付 | 集成验收执行、部署/回滚手册、使用文档 | 否 | 否（服务由 MOD-02 承担） |

依赖方向：MOD-03 → MOD-02 → MOD-01。MOD-01 不访问数据库；MOD-02 不解析供应商协议。

## 四、领域模型与数据所有权

- **供应商目录**：配置节 Suppliers，只读，MOD-02 通过 API-01 暴露。
- **sync_batches**（MOD-02）：id（bat_ + 32 位小写十六进制）、supplier_id、status（running/succeeded/partial_failed/failed）、pages_applied、success_count、failed_count、has_more、next_page_token、last_page_id、lease_owner、lease_until、version、created_at、updated_at。唯一约束：部分唯一索引 uq_batch_running (supplier_id) WHERE status='running'。
- **sync_pages**（MOD-02）：主键 (batch_id, page_id)；字段 request_cursor、next_page_token、has_more、success_count、failed_count。
- **books**（MOD-02）：唯一约束 (supplier_id, external_id)；字段 id、supplier_id、external_id、title、author_name、language、updated_at。
- **batch_books**（MOD-02）：主键 (batch_id, book_id)。
- **record_errors**（MOD-02）：主键 (batch_id, page_id, raw_index)；字段 error_code、message。

### pageId 派生
pageId = 'p_' + 前 32 位小写十六进制( SHA-256( UTF-8( supplierId + '|' + (requestCursor 或空串) ) ) )。同一供应商同一游标得到同一 pageId。

## 五、关键规则

1. **单写者租约**：同一供应商至多一个 running 批次（部分唯一索引）。lease_until 默认 30 秒，每次页提交成功续期。POST 时若 running 批次租约未过期且 lease_owner 不是本次请求，返回 409 BATCH_RUNNING（附 batchId）；租约过期则接管，lease_owner 改为本次请求 GUID，并从 next_page_token 继续。
2. **页提交短事务**：READ COMMITTED；SELECT ... FOR UPDATE 锁批次行；校验 lease_owner 与租约；INSERT sync_pages ON CONFLICT (batch_id,page_id) DO NOTHING；插入成功才处理记录与累计计数；任一步失败整体回滚。
3. **已应用页去重**：sync_pages 冲突时不累加计数，读取该页已存计数返回 replayed=true、applied=false。
4. **记录级校验分离**：适配器不拒绝整页。externalId 为空 → MISSING_EXTERNAL_ID；title 为空 → INVALID_TITLE。非法记录写入 record_errors 并计入 failed_count；合法记录计入 success_count 并 upsert books。
5. **终态规则**：has_more=false 时，failed_count=0 → succeeded；success_count>0 且 failed_count>0 → partial_failed；success_count=0 且 failed_count>0 → failed。终态后提交返回已存结果，replayed=true。
6. **上游重试固定上限**：单页读取 1 次初始 + 最多 2 次重试（共 3 次尝试），超时 5 秒，对超时、网络错误与 5xx 重试，退避固定 200ms、400ms；4xx 与解析错误不重试。三次均失败后释放租约（lease_until=now），批次保持 running，返回 502 UPSTREAM_UNAVAILABLE；用户再次点击同步从 next_page_token 恢复，不新建批次。
7. **页数上限**：单批次最多 200 页（拟定，待确认）。超过则批次标记 failed，返回 502 SYNC_PAGE_LIMIT。
8. **崩溃场景**：页读取前后崩溃均未写库，恢复时重读同一游标得到同一 pageId；页事务提交前崩溃等同未发生，恢复时重新提交同一页；页事务提交后、响应前崩溃，sync_pages 与批次游标已一起提交，恢复从已推进的 next_page_token 继续，不重复计数；并发重放由行锁与唯一键串行化，后到者命中冲突分支。

## 六、接口概览（结构化契约以 delivery.apis 为唯一事实来源）

- API-01 GET /api/suppliers：供应商列表（TASK-03）。
- API-02 POST /api/sync：启动或恢复同步（TASK-03）。
- API-03 GET /api/batches/{batchId}：批次状态（TASK-03）。
- API-04 GET /api/batches/{batchId}/books：批次书目分页（TASK-02）。
- API-05 GET /api/batches/{batchId}/record-errors：批次记录错误分页（TASK-02）。

所有接口仅同源内网演示访问；认证与角色为暂定方案，待确认是否由网关承担。

## 七、前端设计（MOD-03，UI-01）

- 路由 /sync，单页，居中单列，最大宽约 880px，紧凑间距；390px 下统计区两列，页面不横向溢出。
- 页面加载调用 API-01 填充供应商下拉并默认选中唯一供应商。
- 点击同步调用 API-02；成功后调用 API-04 page=1、pageSize=20 填充书目；502 显示错误与重试；409 显示 batchId 并允许调用 API-03 查看状态。
- 查看错误明细调用 API-05。书目分页调用 API-04。
- 状态：loading、empty、error、success 四种，页面内存状态 suppliers、selectedSupplierId、batchId、batchSummary、booksPage、errorsPage；不使用本地存储。
- 可访问性：控件带 label，状态区 aria-live=polite，表格含表头，按钮焦点可见。

## 八、后端设计（MOD-01 / MOD-02）

- MOD-01：ISupplierAdapter.FetchPage(supplierId, requestCursor) 返回 BookPageDto；GutendexSimAdapter 读取 App_Data/fixtures/gutendex-sim/page-1.json 与 page-2.json，仅映射 results 中的 id、title、authors[0].name、languages[0]。
- MOD-02：SyncOrchestrator 处理 API-02 并循环调用适配器与 PageCommitter；BatchQueries 处理 API-01、API-03、API-04、API-05。
- 可观测性：结构化日志字段 batchId、supplierId、pageId、requestCursor、successCount、failedCount、attempt、errorCode；不记录书目全文。

## 九、AI 模型选择

本设计不需要运行时 AI 推理。

## 十、发布与回滚概要（详见 MS-01）

- 产物：单体发布包（API 与 wwwroot 静态页）、迁移脚本 V001、配置、夹具文件、操作文档。
- 回滚：回退应用版本；V001 仅新增对象，不删除数据；running 批次需运营人工核对后按脚本标记 failed（脚本责任归 MOD-04，待确认）。

## 十一、待确认问题

1. 是否需要网关认证与运营角色（当前暂定无登录，仅同源内网）。
2. SYNC_PAGE_LIMIT=200 页与租约 30 秒是否可接受。
3. 旧版本回滚时 running 批次的人工处理责任人。
4. 是否需要将本设计的讨论要点发布为 Discussion（当前不自动创建，仅作为建议）。

## 阅读导航

- [MVP 里程碑、集成验收与发布](Issue-17-Detailed-Run-38129771299-Milestones)
- [界面与交互](Issue-17-Detailed-Run-38129771299-UI)
- [文档交付](Issue-17-Detailed-Run-38129771299-Documentation)
- [按模块的任务索引](Issue-17-Detailed-Run-38129771299-Tasks)
- [设计决策](Issue-17-Detailed-Run-38129771299-Decisions)
- [同步后的概要模块章节](Issue-17-Detailed-Run-38129771299-Overview-Update)


[逐接口契约](Issue-17-Detailed-Run-38129771299-APIs) · [页面请求与响应映射](Issue-17-Detailed-Run-38129771299-Bindings)
