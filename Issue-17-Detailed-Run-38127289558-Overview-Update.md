<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38127289558) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38127289558](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127289558)

## 概要模块章节（MVP：供应商同步，MS-01）

### MOD-01 供应商适配（模拟 Gutendex）
- 职责：将模拟供应商页协议转换为 BookPageDto，保留记录原始数据（externalId 可空），不做记录级拒绝，不写数据库。
- 边界：不决定批次状态，不提供 HTTP 接口，不访问真实供应商。
- 接口：ISupplierAdapter.FetchPageAsync(SupplierPageRequest) → BookPageDto；异常 UpstreamTransientError、SupplierProtocolError。
- 前端：不适用，页面由 MOD-03 承担。后端：适用。
- 数据所有权：无持久化数据。
- 里程碑：MS-01，任务 TASK-01。

### MOD-02 同步应用、批次与持久化
- 职责：供应商列表、启动或续跑同步、批次状态机、页级幂等持久化、批次/书目/记录错误查询。
- 接口：GET /api/suppliers；POST /api/suppliers/{supplierId}/sync-batches；GET /api/sync-batches/{batchId}；GET /api/sync-batches/{batchId}/books；GET /api/sync-batches/{batchId}/record-errors。
- 数据所有权：suppliers、sync_batches、batch_pages、batch_record_errors、books。
- 前端：不适用，界面由 MOD-03 承担。后端：适用。
- 里程碑：MS-01，任务 TASK-02、TASK-03、TASK-04。

### MOD-03 运营同步界面与交付
- 职责：UI-01 同步管理页、同源静态资源、集成验收场景、使用/运行/回滚文档。
- 接口：消费 MOD-02 的 POST 同步与 GET 查询接口，不提供新业务接口。
- 前端：适用（UI-01，路由 /sync）。后端：不适用，同源静态托管由宿主配置承担，API 由 MOD-02 承担。
- 里程碑：MS-01，任务 TASK-05、TASK-06、TASK-07。

### 共享约束
- 书目唯一键 supplierId + externalId；pageId 由 supplierId 与游标 SHA-256 前 32 位派生。
- 单供应商单批次串行；页提交与书目 upsert、批次累计同一短事务。
- MVP 仅 gutendex-sim，第二供应商与定时调度列入后续路线图，不计入 MS-01。