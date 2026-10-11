<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

# 详细设计

慢读书库 MS-01：运营在同步管理页选择模拟 Gutendex 供应商并点击同步，看到书目列表、批次状态及成功/失败数量。本轮只交付这一个可独立集成验收和发布的纵向增量；第二供应商与定时调度列入后续路线图，不阻塞第一版。本文为拟定设计，尚未开发、未访问真实供应商、未部署，也未经业务确认。

## MVP 里程碑

- MS-01 · 慢读书库同步 MVP：页面到持久化的完整闭环：运营在同步管理页选择模拟供应商并点击同步，直接看到书目列表、批次状态及成功/失败数量，失败时可在页面重试。

## 模块导航

| 模块 | 职责与边界 | 涉及里程碑 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 供应商适配](Issue-17-Detailed-Run-38118881470-MOD-01) | 把模拟 Gutendex 供应商页转换为内部 BookPageDto，隔离供应商协议细节。；只负责协议解析、字段映射与数据键派生信号输出；不做记录级拒绝、不落库、不访问真实供应商、不下载正文。 | MS-01 | 无 |
| [MOD-02 · 同步与持久化](Issue-17-Detailed-Run-38118881470-MOD-02) | 同步应用、批次状态机、页幂等账本、书目 upsert、HTTP API 与同源静态页托管，是 MS-01 唯一的数据所有者。；消费 ISupplierAdapter 输出，不解析供应商协议，不渲染界面；界面只通过本模块 API 交互。 | MS-01 | MOD-01 |
| [MOD-03 · 运营同步界面](Issue-17-Detailed-Run-38118881470-MOD-03) | 为运营提供同步管理页 UI-01，完成供应商选择、同步、批次状态轮询、失败重试与书目结果展示。；只调用 MOD-02 公开 API；不计算批次状态、不直接访问数据库、不新增后端端点。 | MS-01 | MOD-02 |
| [MOD-04 · 验收与交付](Issue-17-Detailed-Run-38118881470-MOD-04) | MS-01 的集成验收场景、测试环境说明，以及运行、配置、发布和回滚文档交付。；不拥有运行时数据，不实现业务代码；只消费其他模块的契约与产物。 | MS-01 | MOD-02、MOD-03 |


## 跨模块总体设计

## 范围与基线
- 基线：Issue #17 提供的概要基线（单体内供应商适配、同步应用/持久化、运营界面、验收交付四类职责）。所有类名、API、表结构均为本次拟定，尚无已交付代码或原型。
- 目标用户：运营人员，通过内网浏览器访问同步管理页。
- 技术：ASP.NET Core 8 / C# / PostgreSQL；前端为同源静态 HTML/CSS/JavaScript，由同一 ASP.NET Core 应用的 wwwroot 托管。
- 非目标（MS-01 不做）：正文下载、第二供应商、定时调度、多实例部署、登录与角色体系、书目编辑、删除同步。

## 用户闭环与版本路径
1. 打开 /sync，页面加载供应商列表与该供应商最近批次。
2. 选择 gutendex-mock，点击「同步」，页面禁用按钮并轮询批次状态。
3. 后端逐页拉取模拟数据、记录级校验、按页事务落库，末页终结批次。
4. 页面展示批次状态（running/completed/partial_failed/failed）、已应用页数、成功数、失败数及书目列表。
5. 失败时页面展示错误并提供「重试同步」，恢复该批次未完成的游标。
版本路径：MS-01 交付上述闭环；后续 MS-02 才可新增第二供应商（复用 MS-01 的 IAdapter 与持久化契约并做回归）。

## 架构与模块导航
- MOD-01 供应商适配：Gutendex 模拟适配器，将供应商页转换为内部 BookPageDto，保留记录级数据，不做落库决策。
- MOD-02 同步与持久化：同步应用服务、批次状态机、页幂等账本、书目 upsert、HTTP API、静态页宿主。唯一数据所有者。
- MOD-03 运营同步界面：页面 UI-01，只通过 MOD-02 API 交互。
- MOD-04 验收与交付：MS-01 集成测试场景与使用/接口/运行/发布/回滚文档。不拥有运行时数据。

## 关键规则（唯一方案，无待选项）
- 数据键：books 以 supplierId + externalId 唯一；缺失 externalId 的记录在持久化校验阶段被拒绝并计入失败。
- pageId：pageId = SHA-256(supplierId + '|' + 请求游标) 的前 32 位小写十六进制；首页请求游标为空串。同一游标恒得同一 pageId。
- 页事务：单页的 sync_pages 插入、books upsert、import_errors 插入、批次计数累加与游标推进，在同一个 PostgreSQL 事务（READ COMMITTED）中提交；任一步失败整体回滚。
- 页幂等：sync_pages 主键为 (batch_id, page_id)。重放同一页时命中已存行，直接读取已存计数与 nextPageToken，不再累加，也不重写书目。
- 批次串行：同一 supplier_id 仅允许一个 status=running 的批次，由部分唯一索引 UNIQUE(supplier_id) WHERE status='running' 强制。
- 终结规则：仅 hasMore=false 的页在同一事务内将批次置终态：failed_count=0 为 completed，failed_count>0 为 partial_failed。终态批次的任何后续重放不再累计。
- 供应商抓取重试：每页最多 3 次尝试（首次加 2 次重试），重试间隔固定 1 秒、2 秒，单次请求超时 10 秒，不做抖动。3 次均失败则批次置 failed、error_code=SUPPLIER_UNAVAILABLE，不写入该页，游标保留。
- 人工重试：POST /api/batches/{batchId}/resume 仅允许 failed 批次，将其原子置为 running（WHERE status='failed'），从保留游标继续；每次点击仅执行一轮 3 次抓取上限，不做后台无限重试。
- 崩溃恢复：进程启动时扫描所有 running 批次并入队续跑；未提交的页无副作用，已提交的页因游标已推进而不会重复请求，同一游标的重放由页账本拦截。
- 单实例假设：MS-01 仅部署一个应用实例，后台工作线程依赖进程内 Channel；多实例需要租约机制，列为待确认与后续路线图。

## 数据所有权
- MOD-02 拥有 suppliers、sync_batches、sync_pages、books、import_errors 五张表。
- MOD-01 不持久化，仅输出 DTO。
- MOD-03 不直接访问数据库，仅调用 API。
- MOD-04 只读消费测试产物与文档，不拥有表。

## 权限（暂定）
- MS-01 无登录，仅限内网访问；写接口（POST /api/sync、POST resume）不做角色校验。待确认：是否需要运营身份头或网关鉴权；若需要，在 MS-02 之前增加。

## 非功能需求
- 可观测：结构化日志含 batchId、supplierId、pageId、attempt、error_code；按批次输出页数、成功/失败计数。
- 配置：Suppliers:GutendexMock:FixtureSet 选择模拟数据集，禁止在 MS-01 配置真实供应商地址。
- 性能：模拟数据单页不超过 100 条；页面轮询间隔固定 1 秒，终态后停止。

## 待确认项（不视为已批准）
1. 是否接受「失败记录仅计数并入 import_errors，不展示逐条错误」的 MS-01 范围。
2. 批次终态规则中「全部失败」是否也应为 partial_failed（本设计暂定统一为 partial_failed）。
3. 运营是否需要无鉴权访问；是否要求内网部署说明。
4. 书目列表是否按供应商全量展示（本设计暂定）还是仅展示当前批次。

## 原型
本次拟定，尚未生成或确认原型；prototype_reference 为「本次拟定，尚未生成原型」，不提供任何在线链接。

## 讨论建议（需人工确认后再决定）
- 讨论主题：批次终态规则与失败记录展示深度；选项：A 仅计数（本设计）；B 逐条错误列表。取舍：A 实现简单，B 利于运营排查但增加分页与存储。

## 阅读导航

- [MVP 里程碑、集成验收与发布](Issue-17-Detailed-Run-38118881470-Milestones)
- [界面与交互](Issue-17-Detailed-Run-38118881470-UI)
- [文档交付](Issue-17-Detailed-Run-38118881470-Documentation)
- [按模块的任务索引](Issue-17-Detailed-Run-38118881470-Tasks)
- [设计决策](Issue-17-Detailed-Run-38118881470-Decisions)
- [同步后的概要模块章节](Issue-17-Detailed-Run-38118881470-Overview-Update)
