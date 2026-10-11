<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# 概要设计

慢读书库 MVP 概要：运营在同步管理页选择模拟 Gutendex 供应商并点击同步，页面、API、同步应用、PostgreSQL 持久化与结果反馈在单个里程碑 MS-01 内贯通。第二供应商与定时调度列入后续路线图，不阻塞第一版。

## MVP 里程碑

- MS-01 · 同步管理页可交互同步 MVP：运营在一个页面内完成模拟供应商同步，并立即看到书目列表、批次状态及成功/失败数量；失败后可查看明细并续跑。

## 模块导航

| 模块 | 职责与边界 | 涉及里程碑 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 供应商适配与同步服务](Issue-16-Overview-Run-38128528526-MOD-01) | 模拟供应商适配、同步应用、批次状态机、页账本、书目持久化及同步相关 HTTP API。；负责所有业务数据写入与 API 契约实现；不负责页面布局与交互样式（由 MOD-02 承担）；不负责验收脚本与文档（由 MOD-03 承担）。 | MS-01 | 无 |
| [MOD-02 · 运营同步界面](Issue-16-Overview-Run-38128528526-MOD-02) | 同步管理页 UI-01：供应商选择、同步按钮、批次状态、书目结果、错误明细与重试。；只调用 MOD-01 的 API，不持有业务数据，不实现同步规则；模拟模式切换仅用于原型演示，不进入生产界面。 | MS-01 | MOD-01 |
| [MOD-03 · 验收与交付](Issue-16-Overview-Run-38128528526-MOD-03) | 编排 MS-01 的端到端集成场景、运行与回滚文档、发布检查清单。；只读验证与文档输出，不修改业务代码和业务表；发布动作由人工或可信流水线执行。 | MS-01 | MOD-01、MOD-02 |


## 跨模块总体设计

## 范围与基线

- 基线：Issue #16 提供的概要基线（单体内供应商适配、同步应用/持久化、运营界面、验收交付四类职责）。所有类、API、表结构均为本次拟定，尚未开发。
- 技术：ASP.NET Core 8 / C# / PostgreSQL；前端为同源静态 HTML/CSS/JavaScript，极简舒适、紧凑居中布局。
- 目标用户：运营人员。核心场景：打开同步管理页，选择供应商，点击同步，看到批次状态、成功/失败数量与书目列表；失败时查看错误明细并重试续跑。
- 只下载元数据，不下载正文。不访问真实供应商，上游为仓库内模拟 Gutendex 固定页数据。

## MVP 版本路径

- 本轮只交付 MS-01「同步管理页可交互同步」。它是唯一的集成验收与发布单位，纵向覆盖 UI-01 → API-01..API-04 → 同步应用 → PostgreSQL → 批次状态与书目反馈。
- 后续路线图（不在本轮交付）：第二供应商（复用 ISupplierAdapter，验证协议差异与 MS-01 回归）；定时调度；运营身份与角色；书目正文下载。

## 模块划分

- MOD-01 供应商适配与同步服务：Adapter、同步应用、批次状态机、页账本、书目持久化及全部 HTTP API 的后端实现。
- MOD-02 运营同步界面：UI-01 同步管理页的路由、布局、交互、状态与 API 绑定。
- MOD-03 验收与交付：端到端集成场景、使用/接口/运行/回滚文档及发布检查清单。

## 领域模型与数据所有权

- MOD-01 独占写入：suppliers、sync_batches、sync_page_applies、books、book_batch_links、sync_record_errors。
- MOD-02 不持有数据，仅通过 API 读写。
- MOD-03 只读验证，不写业务表。

## 关键业务规则（拟定，待确认）

- 数据键：books 以 supplierId + externalId 唯一；pageId = 'pg_' + SHA-256(supplierId + '|' + (请求游标或 'first')) 的前 16 位十六进制，确定性派生。
- 记录级校验在持久化前完成：Adapter 保留缺失 externalId 的记录，由同步应用分离为错误，不因混合页整体拒绝。
- 批次状态：running / paused / succeeded / partial_failed / failed。末页完成后终结：failedCount 为 0 为 succeeded；successCount 大于 0 且 failedCount 大于 0 为 partial_failed；两者都为 0 或仅有失败为 failed；空供应商数据为 succeeded。
- 单供应商单批次串行：同一 supplierId 同时最多一个 running 批次；存在 paused 批次时新建同步返回 409 BATCH_PAUSED，需使用 resumeBatchId 续跑。

## 组件与部署关系

- 单个 ASP.NET Core 应用同时托管 /api/* 与同源静态页面；PostgreSQL 为唯一状态存储。
- 模拟上游为应用内 fixture 读取器，不发起外网请求。

## 共享接口

- 对前端：API-01 GET /api/suppliers，API-02 POST /api/sync，API-03 GET /api/batches/{batchId}，API-04 GET /api/books。结构化契约见 delivery.apis。
- 对内：ISupplierAdapter.FetchPage、ISyncApplicationService、IBatchRepository.ApplyPage；仅 MOD-01 内部使用。

## 非功能需求（拟定）

- 上游单次请求超时 5 秒；单页最多 3 次尝试，固定间隔 500 毫秒，仅超时、网络错误与 5xx 重试，4xx 不重试。
- 批次租约 5 分钟；过期的 running 批次在下次访问时转为 paused。
- 鉴权：第一版为同源内网演示，无登录；写接口的运营身份校验列为待确认项。
- 可观测性：每次页应用输出 batchId、pageId、计数与耗时日志，不记录凭据。

## 阅读导航

- [MVP 里程碑、集成验收与发布](Issue-16-Overview-Run-38128528526-Milestones)
- [界面与交互](Issue-16-Overview-Run-38128528526-UI)
- [文档交付](Issue-16-Overview-Run-38128528526-Documentation)
- [按模块的任务索引](Issue-16-Overview-Run-38128528526-Tasks)
- [设计决策](Issue-16-Overview-Run-38128528526-Decisions)


[逐接口契约](Issue-16-Overview-Run-38128528526-APIs) · [页面请求与响应映射](Issue-16-Overview-Run-38128528526-Bindings)
