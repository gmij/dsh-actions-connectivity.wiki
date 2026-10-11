<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38127289558) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38127289558](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127289558)

# 详细设计

# 慢读书库 MVP：供应商同步管理（MS-01）详细设计

## 范围与基线
- 基线来源：Issue #17 需求与概要基线（单体内供应商适配、同步应用/持久化、运营界面、验收交付四类职责）。所有类名、API、表结构均为本设计拟定，尚未实现。
- 目标：运营打开「供应商同步」页，选择模拟 Gutendex 供应商，点击同步，看到书目列表、批次状态及成功/失败数量。页面、API、同步、持久化、结果反馈一次贯通。
- 技术：ASP.NET Core 8 / C# / PostgreSQL；前端为同源静态 HTML/CSS/JavaScript，不引入前端框架。
- 只下载元数据，不下载正文；不访问真实供应商，数据来自仓库内固定模拟页。
- 非目标（本里程碑不做）：第二供应商、定时调度、正文抓取、多用户权限体系、批量导出。

## 已确认事实与拟定假设
- 已读取事实：Issue 中的需求与验收数据（模拟一页 3 条，2 条合法、1 条缺少 externalId，合法入库 2 条，失败 1 条，末页 partial_failed）。
- 拟定：批次同步采用「同步请求内顺序分页、页级短事务提交、同页游标幂等」的方案，单次请求最多处理 50 页，超出返回 202 由界面继续。
- 待确认：运营身份与权限（MVP 暂定内网同源访问、无登录，见后文）。

## MVP 里程碑

- MS-01 · 供应商同步可用版本（模拟 Gutendex）：运营在同步页选择模拟供应商并点击同步后，立即看到入库书目、批次状态及成功/失败数量，失败记录可查看原因。

## 模块导航

| 模块 | 职责与边界 | 涉及里程碑 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 供应商适配（模拟 Gutendex）](Issue-17-Detailed-Run-38127289558-MOD-01) | 把模拟 Gutendex 供应商的分页元数据转换为统一的 BookPageDto，并保留记录级原始信息供持久化层校验。；只负责协议读取、模拟器与归一化；不写数据库，不决定批次状态与终态，不提供 HTTP 接口，不下载正文，不访问真实供应商。 | MS-01 | 无 |
| [MOD-02 · 同步应用、批次与持久化](Issue-17-Detailed-Run-38127289558-MOD-02) | 编排一次同步请求（供应商校验、批次打开或续跑、分页调用适配器、页级幂等持久化），维护批次状态机，并提供供应商、批次、书目与记录错误查询接口。；拥有 suppliers、sync_batches、batch_pages、batch_record_errors、books 数据；不实现协议解析（属 MOD-01）；不实现页面（属 MOD-03）；不提供身份认证（MVP 暂定内网）。 | MS-01 | MOD-01 |
| [MOD-03 · 运营同步界面与交付](Issue-17-Detailed-Run-38127289558-MOD-03) | 提供运营使用的同步管理页面 UI-01、同源静态资源、MS-01 集成验收场景与使用、运行、回滚文档。；只消费 MOD-02 的接口契约，不新增业务 API；不实现协议与持久化；不声称已部署或已执行测试。 | MS-01 | MOD-02 |


## 跨模块总体设计

# 总体架构与模块导航

## 模块导航
- MOD-01 供应商适配（模拟 Gutendex）：后端，把模拟页协议转换为统一书目页 DTO，保留记录级原始数据，不做整页拒绝。
- MOD-02 同步应用、批次与持久化：后端，负责供应商列表、启动/续跑同步、批次状态机、页级幂等持久化、批次与书目查询 API。
- MOD-03 运营同步界面与交付：前端 + 集成 + 文档，负责 UI-01 页面、同源静态托管的页面资源、集成验收场景与发布运行文档。

## 数据所有权
- suppliers（种子数据，MOD-02 拥有）：供应商配置，MVP 仅 gutendex-sim 一条。
- sync_batches、batch_pages、batch_record_errors、books（MOD-02 拥有）：批次、页幂等记录、记录级错误、书目主数据。
- MOD-01 不持有任何持久化数据，仅产生内存 DTO。

## 关键业务规则（跨模块）
1. 键：书目唯一键为 supplierId + externalId；externalId 缺失或空白的记录不入库，计入失败。
2. pageId 派生：pageId = supplierId + ":" + 十六进制 SHA-256(UTF-8(请求游标 或 空串)) 的前 32 位。同一游标得到同一 pageId，与 batchId 组成页唯一键。
3. 信号传递：BookPageDto 携带 pageId、hasMore、nextPageToken；ApplyPageCommand 与 BatchDto 完整传递 batchId、pageId、hasMore、nextPageToken。
4. 单供应商单批次串行：数据库部分唯一索引保证同一供应商至多一个 running 批次；末页（hasMore=false）才进入终态。
5. 页提交与书目 upsert、页计数、批次累计在同一短事务内完成；终态批次或已应用页的重放不再累计。
6. 批次终态规则（末页提交时按累计计数判定）：累计失败为 0 → succeeded；累计失败大于 0 且累计成功大于 0 → partial_failed；累计成功为 0 且累计失败大于 0 → failed。协议类致命错误直接置 failed。

## 并发与重试固定规则
- 上游瞬时错误（超时、5xx、网络中断）：适配器在首次尝试后最多额外重试 2 次，固定间隔 300 毫秒，总计最多 3 次尝试；仍失败则返回 502，批次保持 running，游标不前移。
- 数据库事务冲突（SQLSTATE 40001、40P01）：整笔页事务最多 3 次尝试，固定间隔 100 毫秒；仍失败返回 500 DB_UNAVAILABLE（retryable=true），事务回滚，无部分写入。
- 并发 POST 同一供应商：唯一索引冲突（23505）的一方重新读取 running 批次并续跑，不新建批次。
- 并发应用同一批次的页：以 sync_batches 行锁（SELECT FOR UPDATE）串行化；请求游标与库内 next_page_token 不一致视为陈旧请求，不写入，返回当前快照。

## 部署与配置
- 单体 ASP.NET Core 应用，同源托管 wwwroot 静态页面与 /api 接口；PostgreSQL 单实例。
- 配置项见 MOD-02 与 MOD-03 文档交付物。

## 非功能需求（MVP）
- 性能：模拟页 3 条，页事务应在 1 秒内完成；50 页上限保证单请求不长时间占用。
- 可观测性：结构化日志包含 batchId、supplierId、pageId、请求游标是否为空、成功/失败计数、错误码；不记录外部原始正文。
- 安全：MVP 为内网同源，无登录；待确认是否需要运营身份，若需要则在 MS-01 之后增加。

## 阅读导航

- [MVP 里程碑、集成验收与发布](Issue-17-Detailed-Run-38127289558-Milestones)
- [界面与交互](Issue-17-Detailed-Run-38127289558-UI)
- [文档交付](Issue-17-Detailed-Run-38127289558-Documentation)
- [按模块的任务索引](Issue-17-Detailed-Run-38127289558-Tasks)
- [设计决策](Issue-17-Detailed-Run-38127289558-Decisions)
- [同步后的概要模块章节](Issue-17-Detailed-Run-38127289558-Overview-Update)
